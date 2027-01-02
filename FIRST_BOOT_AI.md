# Y900（TB522FU）首次启动指南 · AI 助手版

目标是让平板从 Arch Linux ARM 启动，扩容根文件系统，安装从本机 Android vendor 提取的固件，并在重启后验证网络。手动操作可参考[人类版](FIRST_BOOT_HUMAN_FRIENDLY.md)。

维护者于 2026-12-31 重新刷机，确认首次启动、固件提取与安装、SSH 登录可完成。协助其他设备时，仍以当前设备的实际输出为准。

## 执行约定

接手设备时，先读 KIDult226 的 [y900-porting 入口 SKILL](https://github.com/KIDult2226/Y900-13-TB522FU-Linux-Mainline/blob/main/.agents/skills/y900-porting/SKILL.md)，区分从 Android 首刷和维护已有 Arch 系统两条路线。查设备支持情况、发布资产及后续桌面配置时，从[上游 README](https://github.com/KIDult2226/Y900-13-TB522FU-Linux-Mainline/blob/main/README.md) 进入。使用本仓库镜像时，固件打包和内核更新分别按本文第 6、8 节操作。

- 先确认型号、当前阶段和已有输出。从第一个尚未完成的步骤继续。已进入系统时跳过刷写，已有用户时跳过创建，已安装固件时先验收。
- 区分电脑与平板。除镜像准备、刷写和打开串口外，命令均在平板执行。没有设备访问权限时，一次给出当前步骤，等用户反馈关键输出再继续。
- 命令失败或检查不符时停在当前步骤。记录执行身份、命令和错误输出，先排查原因。密码由用户在终端交互输入，无需发到对话里。

## 1. 准备镜像与刷写（电脑）

**趁 Android 还能启动，先记录当前启动槽位。** 本方案目前不支持刷入 Linux 后切换槽位。若已启用 USB 调试并授权电脑，可在电脑上查询。

```sh
adb shell getprop ro.boot.slot_suffix
```

把返回的 `_a` 或 `_b` 和对应的 `boot_a` 或 `boot_b` 记在电脑上，留给第 8 节核对。若结果为空或无法确认当前槽位，先停止刷写。上游复现流程中的 `boot_b` 有特定槽位和固件版本前提，不能直接套用。

确认设备为 Lenovo Y900（TB522FU），Bootloader 已解锁。优先使用本仓库同次发布的配套镜像。若单独获取镜像，先核对内核版本与 rootfs 中的模块版本是否一致。

[linux-y900](https://github.com/MerCuJerry/linux-y900) 维护内核源码。[tb522fu-bsp](https://github.com/MerCuJerry/tb522fu-bsp) 从源码构建 initramfs 中的工具，并将内核和模块打包为 `linux-y900`，供第 8 节更新内核时使用。首刷需要完整的 Android boot 镜像。若只有裸内核 `Image` 或 pacman 软件包，先停止刷写。

| 来源 | 解压后 | 写入目标 |
| --- | --- | --- |
| 本仓库 Release | Linux boot 镜像，如 `linux-y900-*.img` | Android 当前启动槽位对应的 `boot_a` 或 `boot_b` |
| [alarm-imagebuilder](https://github.com/MerCuJerry/alarm-imagebuilder/tree/y900) | `arch.img`，卷标为 `arch` 的 ext4 裸镜像 | `userdata` |

若使用 imagebuilder 的 `alarm-image-aarch64` 产物，在解开归档后的目录校验并解压。

```sh
sha256sum -c SHA256SUMS && zstd -d arch.img.zst
```

**写入 userdata 会覆盖原有用户数据，写入 boot 会替换所选槽位的启动镜像。** 写入前向用户列出设备、镜像和目标分区，确认已备份、目标槽位明确且用户授权刷写。缺少任一项就停止。

9008 操作参考 KIDult226 的 [y900-porting 复现流程](https://github.com/KIDult2226/Y900-13-TB522FU-Linux-Mainline/blob/main/docs/REPRODUCE.md)。按本机分区表和解压后的实际镜像大小确定写入范围，不照搬示例扇区数。fastboot 路径未经本项目验证。刷完从写入 Linux boot 的槽位启动。

## 2. 串口登录（平板 · root）

电脑通过 USB 连接平板，用 PuTTY 或 screen 打开对应串口。Linux 上通常是 `/dev/ttyACM0`，参数为 115200 8N1。若打开串口后一片空白，先按两次回车，仍无响应再核对端口和串口参数。

使用临时账号 `root`、密码 `arch` 登录。若已改密，使用现有密码。若停在 initramfs 维护终端，先检查启动日志，勿继续扩容。

首次登录先修改临时密码。

```sh
passwd
```

```sh
findmnt -no SOURCE,FSTYPE /
cat /etc/y900-arch-root
df -hT / /var/tmp
```

确认根文件系统为 ext4，标记文件包含 `board=lenovo-tb522fu` 和 `root=arch`。

## 3. 扩容根文件系统（平板 · root）

写入较小的 `arch.img` 后，按当前根挂载定位设备。文件系统已占满分区时跳过。

```sh
dev=$(findmnt -nro MAJ:MIN /)
if [ "$(findmnt -nro FSTYPE /)" = ext4 ] &&
    grep -qx 'PARTNAME=userdata' "/sys/dev/block/$dev/uevent" &&
    [ "$(blkid -s LABEL -o value "/dev/block/$dev")" = arch ]; then
    resize2fs "/dev/block/$dev" && df -hT / /var/tmp
else
    echo "Unexpected root device; skipping resize" >&2
fi
```

若出现 `Unexpected root device`，停止并核对根设备。扩容后确认容量符合本机 userdata 大小，且 `/var/tmp` 有空间存放解出的 vendor 镜像。

## 4. 准备打包用户（平板 · root）

以下统一用 `y900`，改名时同步替换用户名和家目录。先检查账号与目录。

```sh
getent passwd y900
ls -A /home
```

账号和家目录均不存在时创建。已有账号则确认其家目录和 wheel 组权限，保留现有密码及文件。

```sh
useradd -m -G wheel,video,render,input,audio -s /bin/bash y900 && passwd y900
```

将镜像内的打包源码和本地清单复制到用户家目录。若目标已存在，先核对内容，避免覆盖或嵌套复制。

```sh
cp -R /root/linux-firmware-y900 /home/y900/ &&
    cp /root/firmware-manifest.tsv /home/y900/ &&
    chown -R y900: /home/y900/linux-firmware-y900 /home/y900/firmware-manifest.tsv
```

如需设置主机名，在切换用户前执行。

```sh
echo 'y900-arch' > /etc/hostname
```

```sh
su - y900
```

## 5. 提取并挂载 vendor（平板 · 普通用户）

选择含完整 Android vendor 的槽位，示例用 `a`。Linux boot 槽位不能单独决定 vendor 槽位。

```sh
sudo /root/y900-mount-vendor a
findmnt -R -o TARGET,SOURCE,OPTIONS --mountpoint /mnt/vendor
```

确认脚本成功，挂载树包含以下三个只读挂载点（选项含 `ro`）。三个分区必须来自同一槽位。

| 挂载点 | 来源（以 A 槽为例） |
| --- | --- |
| `/mnt/vendor` | 从 `super` 提取的 `vendor_a`，通常显示为 loop 设备 |
| `/mnt/vendor/firmware_mnt` | `modem_a` |
| `/mnt/vendor/bt_firmware` | `bluetooth_a` |

若只看到顶层挂载，先核对镜像内的挂载脚本是否支持两个子挂载。若所选槽位缺少有效固件，确认原挂载已卸载后可换另一槽位重试。新版脚本在挂载后删除临时镜像的目录项，卸载后释放空间。

## 6. 打包并安装固件（平板 · 普通用户）

`makepkg` 必须由普通用户运行。使用本地清单和已挂载的 vendor。以下命令包含安装步骤，无需再次执行 `pacman -U`。

```sh
cd ~/linux-firmware-y900 &&
    FIRMWARE_MANIFEST="$HOME/firmware-manifest.tsv" VENDOR_DIR=/mnt/vendor makepkg -sir --noconfirm
```

当前清单所需文件齐全时，固件脚本可离线完成，日志应显示 `0 remote`。若出现下载，先区分 pacman 安装构建依赖与固件脚本下载。若是固件脚本请求下载，先回到第 5 节核对三个挂载点，再检查本地清单路径、音频固件和 CDSP 文件。CDSP 缺件会触发整组下载。修复挂载或补齐本机固件后重新打包，无需重刷系统。文件齐全仍触发下载时，保留日志并反馈给维护者。

```sh
pacman -Q linux-firmware-y900
pacman -Qk linux-firmware-y900
```

确认包已安装且缺失文件数为 0。确认挂载树内只有本次固件提取使用的挂载点。告知用户串口会断开，确认可以重启平板后执行。

```sh
sudo umount -R /mnt/vendor && sudo systemctl reboot
```

## 7. 重启验收（平板 · 普通用户）

重新连接串口并登录。检查根容量、固件包和无线接口。

```sh
df -hT /
pacman -Qk linux-firmware-y900
nmcli device status
```

出现 Wi-Fi 接口后，用实际网络名替换 `YOUR_SSID`，按提示输入密码。

```sh
nmcli device wifi list
nmcli --ask device wifi connect "YOUR_SSID"
ip addr
```

确认无线接口已连接并获得 IP 后，立即初始化 pacman 密钥环并导入 Arch Linux ARM 的签名密钥。

```sh
sudo pacman-key --init
sudo pacman-key --populate archlinuxarm
```

确认两条命令均成功后再安装或升级软件包。若初始化或导入失败，保留报错并排查，勿关闭签名验证。

需要 SSH 时，从电脑用普通用户连接平板的实际地址。若没有无线接口，先收集以下输出，按日志核对固件路径和内核模块版本。

```sh
uname -r
ls /usr/lib/modules
sudo journalctl -b -k -g 'firmware|ath12k|failed'
```

交接时分别记录启动、根容量、固件、联网、pacman 密钥环初始化和 SSH 登录的验证结果。未实际登录时，将 SSH 标为未验证。提醒用户首次更新内核前完成第 8 节配置。

## 8. 首次更新内核前配置 y900-bootimg（平板 · 普通用户）

首次启动无需重新安装内核。以后安装或升级 `linux-y900` 前，先配置 `/etc/y900-bootimg.conf`。系统升级若包含内核，也会触发刷写。

**先确认本次 Linux 实际从哪个 boot 槽位启动。** 对照第 1 节保存的 Android 槽位、实际刷写目标和本次启动记录，不能根据第 5 节挂载的 vendor 槽位推断。槽位不明或信息冲突时，停止配置和升级。

```sh
ls -l /dev/disk/by-partlabel/boot_{a,b}
sudo cat /etc/y900-bootimg.conf
```

分区链接只能确认设备映射。向用户列出模板来源和目标分区，确认后再用平板上已有的编辑器修改配置，例如 `sudo vim /etc/y900-bootimg.conf`。保留已核实的配置，勿整段覆盖。

| 配置项 | 填写原则 |
| --- | --- |
| `kernel` | 当前发行包使用 `/boot/Image`。计划将内核文件改名为 `vmlinux-y900`，请勿提前修改配置。新版本发布后，按对应软件包的安装路径和配置模板核对。自定义内核按实际路径填写。 |
| `template` | 必填。优先使用单独保存的本机原始 boot 镜像，如已提取的 `/boot/boot.img`。也可使用已确认兼容的另一槽 boot 分区或提取出的 VBMeta。允许与 `device` 相同，但建议保留独立模板。 |
| `device` | 必填。当前 Linux 从 A 槽启动时填 `/dev/disk/by-partlabel/boot_a`，从 B 槽启动时填 `/dev/disk/by-partlabel/boot_b`。写错可能覆盖 Android，或导致重启后内核与已安装模块不匹配。 |
| `backup` | 保留 `/boot/boot.img.bak`。这是单份滚动备份，父目录必须存在，勿用作固定模板。 |

保存后检查配置。检查通过仍需核对目标槽位。

```sh
sudo y900-bootimg check
```

仅协助首启或配置时，到此结束。用户授权更新后，正常安装或升级 `linux-y900` 即可。pacman 对安装或升级 `boot/Image` 的事务执行两个钩子。

1. 事务前执行 `y900-bootimg check`。失败会中止事务，先修正配置，勿绕过检查。
2. 事务后执行 `y900-bootimg flash`。若失败，软件包可能已更新，**先不要重启**。保留滚动备份和报错输出，排查刷写失败原因。

刷写成功并重启后，用 `uname -r` 和 `ls -d "/usr/lib/modules/$(uname -r)"` 核对运行中的内核版本及对应模块目录。

## 9. 后续配置

继续配置桌面和设备功能时，参考 [y900-porting 复现流程](https://github.com/KIDult2226/Y900-13-TB522FU-Linux-Mainline/blob/main/docs/REPRODUCE.md) 第 2.8 节及后续内容。
