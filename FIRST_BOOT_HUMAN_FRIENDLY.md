# 为人类编写的 Y900（TB522FU）首次刷入启动流程

> 既然点开这里了，你肯定是人类，对吧？

## 负一、我最喜欢的写在前面

这段话是AI小姐写的，我觉得有我九成功力：
> 2026.12.31 更新
>
> 本人已经亲自把自己正在使用的 Arch Linux ARM 删掉，按照自己写的教程重新刷了一遍。
>
> ~~事实证明自己写的教程自己也不一定能跑通。~~
>
> 目前已经成功完成首次启动、固件提取、安装以及 SSH 登录。
>
> 理论上你只需要一台电脑、一根数据线、一台已经解锁 BL 的 Y900 和一定的耐心。

首先，本人不为任何刷机失败负责，我想玩机的各位应该也都能理解。

有问题可以在本仓库提 issue 告诉我。如果我很久没有回复，可以 ping 我一下。

最后，你可以参考 KIDult226 佬的仓库 [**y900-porting**](https://github.com/KIDult2226/Y900-13-TB522FU-Linux-Mainline) 中的复现流程，对照我的流程看看，以防我有一些没说清楚的地方。

## 〇、准备的准备阶段

想要刷 Arch Linux ARM，目前看来还是只能解锁 BL。你可以看看酷安关于免官方解锁 BL 的流程和帖子。

以及，这里基本上要准备一些基础的刷机工具，例如 9008 和 adb 工具。

然后非常建议你，在这里记录下你当前是以哪个槽位启动的安卓，刷写了linux之后目前暂时还是不能切换槽位的。

## 一、准备阶段

### 1. 下载资产

先记住这仨仓库。

- [**linux-y900**](https://github.com/MerCuJerry/linux-y900) 是我个人维护的 Y900 内核源码。跟上游 KIDult226 的区别在于这个分支会含有我自己对于源码的精简和移植，而且去掉了所有构建流程脚本以及树外模块，会在上游发布正式版以及Release Candidate的时候跟进，但不会激进的合并还未合并进上游的任何提交以及还没有正式发布的提交。
- [**tb522fu-bsp**](https://github.com/MerCuJerry/tb522fu-bsp) 是我个人维护的 Y900 内核构建包。这个仓库会生成 `linux-y900` 软件包，供 `y900-bootimg` 内核更新工具使用。所有会放在initramfs的工具全部从头构建而不是提供来源不明的二进制包，保证二进制干净而且可自定义。
- [**alarm-imagebuilder**](https://github.com/MerCuJerry/alarm-imagebuilder/tree/y900) 用来生成 Arch Linux ARM 的首次启动镜像。`y900` 分支含有 Y900 需要的配置和镜像。

**本仓库的 Release 应该也会提供第一次启动用的内核镜像和 rootfs 镜像。** ~~没有就是我忘了~~

### 2. 刷入镜像

> [!WARNING]
> AI 和我说，**写入 `userdata` 会清空原有用户数据，记得提前备份。**

~~都愿意看人类写的东西了，大哥哥不会还没有记得备份数据吧，不会吧~~

下载并解压完毕之后，应该能看到类似下面这两个文件。

| 文件 | 用途 | 刷入位置 |
| --- | --- | --- |
| `linux-y900-*.img` | boot 镜像 | 当前槽位的 `boot` 分区 |
| `arch.img` | rootfs 镜像 | `userdata` 分区 |

然后使用 9008 或者 fastboot（**未经测试**），按上表刷入镜像。

## 二、首次启动

### 1. 串口登录

幸运的话，你能看到屏幕上在跑字了。同时 USB 串口也会被拉起，你可以插上电脑操作。

串口可以使用 PuTTY 或者 `screen` 等各种各样的方式连接，我就不多说了，不会的话可以查百度（

- 串口设备为 `/dev/ttyACM0`，参数为 `115200 8N1`。
- 默认用户名为 `root`，密码为 `arch`。

>如果你打开串口之后发现什么都没有，先按两下回车。
>
>真的，先按两下回车。

能登录上串口的话，恭喜你进入下一步。

默认 root 密码我建议你这个时候就改了，不然你一会儿忘了，就有神秘兜帽男要来登录你的 Y900 帮你搞耍你的平板了（

```sh
passwd
```

> 这 AI 小姐又让我加 `passwd`，大哥哥都看人类教程了，总会用 `passwd` 吧（

### 2. 扩容 rootfs

直接丢命令。先查一下当前容量。

```sh
df -hT /
```

然后扩容。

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

扩容后，根文件系统的容量应该接近本机 `userdata` 分区的大小。

### 3. 创建用户并 su 过去

下面用 `y900` 作为用户名，记得把命令里的用户名和家目录一起换成你喜欢的名字。

```sh
useradd -m -G wheel,video,render,input,audio -s /bin/bash y900
passwd y900
cp -R /root/linux-firmware-y900 /home/y900/
cp /root/firmware-manifest.tsv /home/y900/
chown -R y900: /home/y900/linux-firmware-y900
chown -R y900: /home/y900/firmware-manifest.tsv
```

这个时候你也可以顺手改一下主机名。同样，`y900-arch` 也可以换成你喜欢的名字。

```sh
echo 'y900-arch' > /etc/hostname
```

然后 `su` 过去，或者重新登录到刚刚创建的用户。

```sh
su - y900
```

### 4. 提取 vendor 并临时挂载

我的 rootfs 镜像中应该自带了提取 vendor 固件的实用工具。

挂载哪个槽位的 vendor 分区就看你了，我个人认为 `a` 和 `b` 并无太多差别。不过挂载失败可以试试另一个槽位。

```sh
sudo /root/y900-mount-vendor a
findmnt --mountpoint /mnt/vendor
```

这样就把 vendor 分区挂载到了 `/mnt/vendor` 上，为提取固件做准备。

### 5. 打包本机专用的 linux-firmware-y900

这里面包含了 Wi-Fi 固件、音频固件之类的，**请务必安装**。

```sh
cd ~/linux-firmware-y900
FIRMWARE_MANIFEST="$HOME/firmware-manifest.tsv" VENDOR_DIR=/mnt/vendor makepkg -sir --noconfirm
```

> AI 同志告诉我，这里应该提醒你本地 manifest 会触发固件下载。
>
> 但是我极其极其极其极其确认，vendor 完整的情况下是一定不会触发固件下载的。如果真的触发了，请务必提 issue（

> 我就触发固件下载了。我是基米。
>
> Android的/vendor分区是由vendor, modem和bluetooth三个分区共同挂载出来的，虽然我现在已经修复了挂载脚本，但是如果makepkg仍然想访问网络的话，请检查一下挂载。
>
> 实在搞不定就向AI姐姐求助吧，毕竟实际上到这里了你肯定不用重刷，只需要想个办法提取你平板里的固件就行了。

再确认一遍 `linux-firmware-y900` 是否真的安装成功。

```sh
pacman -Q linux-firmware-y900
pacman -Qk linux-firmware-y900
```

应该能看到「xxx 全部文件，**0 缺失文件**」。

### 6. 连接网络

确认固件安装完毕后，**卸载vendor并重启平板**。
```sh
sudo umount -R /mnt/vendor
```

再次启动后，看看网卡接口。

```sh
ip addr
```

如果你能看到 `wlp1s0` 或者类似的网卡接口，就说明你的驱动安装成功了。

接着就可以使用 `nmcli` 之类的工具连接网络，然后 SSH 进去就行。

同时附加一点，连上网后以防自己会忘先执行
```sh
sudo pacman-key --init
sudo pacman-key --populate archlinuxarm
```
初始化一下pacman密钥

> 如果你现在已经能够通过 SSH 连接到你的 Y900，那么恭喜你，本文最折磨人的部分已经结束了。
>
> 接下来你可以出去摸一些草, 和你的朋友聊天，并享受你的生活。
>
> 不过接下来还有一章比较重要的建议你读完（

### 三、更新内核（请一定看）

在你以后需要更新内核的时候，虽然可以通过直接安装`linux-y900`内核软件包来更新，但还是要首先完成配置

```sh
sudo nano /etc/y900-bootimg.conf
```
文件内容大概如下：
### **而 · 且 · 一 · 定 · 不 · 要 · 照 · 抄**
 
```conf
# Uncompressed arm64 kernel with built-in initramfs.
kernel=/boot/Image
```
> 会在未来和linux-y900的软件包的内核存放地址一起修改为vmlinux-y900
> 不建议改，当然你是小众嘉豪自己打包就无视建议（

```conf
# Read a boot partition, a full boot image or extracted VBMeta.
# Required for flash. Example: /dev/disk/by-partlabel/boot_b
template=
```

> 理论上来说可以和下面的devices=填写一样，但不建议。你可以自己提取原始boot.img放到boot下面然后填写 `/boot/boot.img`，也可以填写另一个槽位的描述符。

```conf
# Writable boot partition. Changing this can overwrite Android.
# Required for backup and flash. Example: /dev/disk/by-partlabel/boot_b
device=
```

> 这里切记，填写的时候一定要填当前槽位的boot！！！不然就更新棍木了，而且还会导致modules出现问题。

> AI比我写的好：当前 Linux 从 A 槽启动时填 `/dev/disk/by-partlabel/boot_a`，从 B 槽启动时填 `/dev/disk/by-partlabel/boot_b`。写错可能覆盖 Android，或导致重启后内核与已安装模块不匹配。

```conf
# One rolling backup. Its parent directory must exist.
backup=/boot/boot.img.bak
```

> 同样不建议改

### 四、最后

> 折腾硬件哪来的最后，大哥哥别做梦了。

但是接下来的步骤我有点懒了，而且和原仓库区别不大，可以参考 [**y900-porting**](https://github.com/KIDult2226/Y900-13-TB522FU-Linux-Mainline) 的复现流程中 **2.8** 之后的内容。