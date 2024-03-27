参考该链接：
+ <https://lukaszgemborowski.github.io/articles/minimalistic-linux-system-on-qemu-arm.html>
+ <http://loverpi.wikidot.com/faq:sbc:libre-aml-s805x-minimal-rootfs>（参考该链接安装交叉工具链即可）

ARM aarch64 compiler for Linux 12.3 replaced with the following:
```
sudo apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
```
and replace the `aarch64-none-linux-gnu-` with `aarch64-linux-gnu-`.

Need to download:

* Linux kernel 5.9.9 [here](https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.9.9.tar.xz)
* glibc 2.38 [here](https://ftp.gnu.org/gnu/glibc/glibc-2.38.tar.xz)
* busybox 1.36.1 [here](https://busybox.net/downloads/busybox-1.36.1.tar.bz2)
* ARM aarch64 compiler for Linux 12.3 [here](https://developer.arm.com/-/media/Files/downloads/gnu/12.3.rel1/binrel/arm-gnu-toolchain-12.3.rel1-x86_64-aarch64-none-linux-gnu.tar.xz?rev=cf8baa0ef2e54e9286f0409cdda4f66c&hash=4E1BA6BFC2C09EA04DBD36C393C9DD3A)
* minimal virt defconfig from buildroot [here](https://raw.githubusercontent.com/buildroot/buildroot/master/board/qemu/aarch64-virt/linux.config)

Unpack everything in folder.

Add toolchain bin path to PATH

```
e.g. PATH=$PATH:/home/deploy/hqemu_docker/linux/sdk/bin/
```

How build busybox:

```
Change build type to static, navigating in menuconfig to Busybox Settings -> Build Options and checking “Build BusyBox as a static binary (no shared libs)” option.
```

备注通过修改"Config.in"中的构建选项，选择Static Build

```
cd busybox-1.36.1
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- defconfig
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- menuconfig
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- -j$(nproc --all)
    mkdir BUSYBOX
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- install CONFIG_PREFIX=./BUSYBOX
```


**How build Linux:**


```
cp linux.config linux-5.9.9/arch/arm64/configs/qemu_defconfig
    cd linux-5.9.9
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- qemu_defconfig
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu- -j$(nproc --all)
```

**How build glibc:**

```
cd glibc-2.38
    mkdir GLIBC; mkdir build; cd build;
    ../configure aarch64-none-linux-gnu --target=aarch64-none-linux-gnu --prefix= ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu-
    make ARCH=arm64 CROSS_COMPILE=aarch64-none-linux-gnu-  -j$(nproc --all)
    make install DESTDIR=${BUILDPATH}/glibc-2.38/GLIBC
```

**How build image:**

```
cd ${BUILDDIR};
   cp linux-5.9.9/arch/arm64/boot/Image . ;
   rm -rf rootfs;
   mkdir rootfs;
   cp -r  busybox-1.36.1/BUSYBOX/* rootfs/;
   cp -r glibc-2.38/GLIBC/* rootfs/;
   mkdir -pv rootfs/{bin,sbin,etc,proc,sys,usr/{bin,sbin}};
   cd rootfs;
   find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../rootfs.cpio.gz ;
```
根目录下/init脚本：
```
#!/bin/sh

mount -t proc none /proc
mount -t sysfs none /sys
mknod -m 660 /dev/mem c 1 1

echo -e "\nHello!\n"

exec /bin/sh
```

**Run qemu with built image:**

```
LLVM_MODE="hybridm" LLVM_CMD="-threads 4" ./qemu-system-aarch64 -machine virt -cpu cortex-a57 -machine type=virt -nographic -smp 4 -m 4096 -kernel ${BUILDDIR}/Image -initrd ${BUILDDIR}/rootfs.cpio.gz -serial mon:stdio -append "root=/dev/mem serial=ttyAMA0" -nographic
```
`-monitor telnet::8888,server,nowait`用于qemu monitor, `telnet 127.0.0.1 8888`

---

```
aarch64-none-linux-gnu-g++ test.cpp --sysroot=/home/deploy/hqemu_docker/linux/aarch64/rootfs/ -I/home/deploy/hqemu_docker/linux/aarch64/rootfs/include/ -o addr_test -nostdlib -L/home/deploy/hqemu_docker/linux/aarch64/rootfs/lib/ -lc
```

linux.config:

```

CONFIG_SYSVIPC=y
CONFIG_POSIX_MQUEUE=y
CONFIG_NO_HZ_IDLE=y
CONFIG_HIGH_RES_TIMERS=y
CONFIG_TASKSTATS=y
CONFIG_MEMCG=y
CONFIG_BLK_CGROUP=y
CONFIG_CPUSETS=y
CONFIG_CGROUP_DEVICE=y
CONFIG_CGROUP_CPUACCT=y
CONFIG_SCHED_AUTOGROUP=y
CONFIG_PROFILING=y
CONFIG_ARCH_VEXPRESS=y
CONFIG_COMPAT=y
CONFIG_ACPI=y
CONFIG_MODULES=y
CONFIG_MODULE_UNLOAD=y
CONFIG_BLK_DEV_BSGLIB=y
CONFIG_BINFMT_MISC=y
CONFIG_TRANSPARENT_HUGEPAGE=y
CONFIG_NET=y
CONFIG_PACKET=y
CONFIG_PACKET_DIAG=y
CONFIG_UNIX=y
CONFIG_NET_KEY=y
CONFIG_INET=y
CONFIG_IP_MULTICAST=y
CONFIG_IP_ADVANCED_ROUTER=y
CONFIG_BRIDGE=m
CONFIG_NET_SCHED=y
CONFIG_VSOCKETS=y
CONFIG_PCI=y
CONFIG_PCI_HOST_GENERIC=y
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y
CONFIG_FW_CFG_SYSFS=y
CONFIG_FW_CFG_SYSFS_CMDLINE=y
CONFIG_VIRTIO_BLK=y
CONFIG_BLK_DEV_SD=y
CONFIG_CHR_DEV_SG=y
CONFIG_SCSI_CONSTANTS=y
CONFIG_SCSI_LOGGING=y
CONFIG_SCSI_SCAN_ASYNC=y
CONFIG_SCSI_VIRTIO=y
CONFIG_ATA=y
CONFIG_NETDEVICES=y
CONFIG_DUMMY=y
CONFIG_MACVLAN=y
CONFIG_VIRTIO_NET=y
CONFIG_NLMON=y
CONFIG_INPUT_EVDEV=y
CONFIG_SERIAL_AMBA_PL011=y
CONFIG_SERIAL_AMBA_PL011_CONSOLE=y
CONFIG_VIRTIO_CONSOLE=y
CONFIG_HW_RANDOM=y
CONFIG_HW_RANDOM_VIRTIO=y
CONFIG_TCG_TPM=y
CONFIG_TCG_TIS=y
CONFIG_DRM=y
CONFIG_DRM_VIRTIO_GPU=y
CONFIG_FB=y
CONFIG_RTC_CLASS=y
CONFIG_RTC_DRV_PL031=y
CONFIG_VIRTIO_PCI=y
CONFIG_VIRTIO_INPUT=y
CONFIG_VIRTIO_MMIO=y
CONFIG_VIRTIO_MMIO_CMDLINE_DEVICES=y
CONFIG_MAILBOX=y
CONFIG_PL320_MBOX=y
CONFIG_ARM_SMMU_V3=y
CONFIG_EXT4_FS=y
CONFIG_FUSE_FS=y
CONFIG_VIRTIO_FS=y
CONFIG_OVERLAY_FS=y
CONFIG_TMPFS=y
CONFIG_TMPFS_POSIX_ACL=y
CONFIG_INITRAMFS_SOURCE=""
CONFIG_CMDLINE="console=ttyAMA0"
CONFIG_BLK_DEV_INITRD=y
CONFIG_ARM64_WORKAROUND_SPECULATIVE_AT=n
CONFIG_ARM64_ERRATUM_1165522=n
CONFIG_ARM64_ERRATUM_1319367=n
CONFIG_ARM64_ERRATUM_1530923=n
```
交叉编译：
```
aarch64-none-linux-gnu-g++ test.cpp --sysroot=/home/deploy/hqemu_docker/linux/aarch64/rootfs/ -I/home/deploy/hqemu_docker/linux/aarch64/rootfs/include/ -o addr_test -nostdlib -L/home/deploy/hqemu_docker/linux/aarch64/rootfs/lib/ -lc
```

**备注：**
1、编译linux内核时gnu bc报错（"/bin/sh: bc: command not found"）：

```
sudo apt install bc
```

2、编译glibc时报错（These critical programs are missing or too old: gawk）：

```
sudo apt install gawk
```

[https://www.linuxquestions.org/questions/linux-from-scratch-13/error-while-compiling-glibc-2-20-lfs-7-6-a-4175528013/](https://www.linuxquestions.org/questions/linux-from-scratch-13/error-while-compiling-glibc-2-20-lfs-7-6-a-4175528013/)

3、cpio.gz文件解压：

[https://www.linuxquestions.org/questions/red-hat-31/extract-cpio-gz-file-816262/](https://www.linuxquestions.org/questions/red-hat-31/extract-cpio-gz-file-816262/)

<https://unix.stackexchange.com/questions/745516/kernel-panic-not-syncing-vfs-unable-to-mount-root-fs-on-unknown-block0-0>

参考：<https://zhuanlan.zhihu.com/p/77564702>

<https://blog.jm233333.com/linux-kernel/build-and-run-a-tiny-linux-kernel-on-qemu>