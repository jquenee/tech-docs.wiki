Based on: lubuntu-19.10 64bit

# Introduction
For updating GCW Zero, we need to generate lot of different binary files as
* **gcw0-toolchain**   : libraries and binaries that allow us to compile application targeted for GCW0 device
* **rootfs.squashfs**  : applications on top of linux kernel 
* **uzImage.bin**      : linux kernel for GCW0 device
* **modules.squashfs** : linux drivers for GCW0 device
* **ubiboot-*.bin** : boot system to start linux kernel
* **mininit-syspart** : filesystem tool for reading squashfs files

# Buildroot compilation
## That step will output gcw0-toolchain and rootfs.squashfs
Install tools for doing the compilation
```
sudo apt install python mercurial make gcc g++ patch git curl m4
```
Clone buildroot OpenDingux repository
```
git clone --depth 1 -b opendingux https://github.com/OpenDingux/buildroot.git
```
Update the configuration to use gzip instead of zstd
```
configs/od_gcw0_defconfig:BR2_TARGET_ROOTFS_SQUASHFS4_GZIP=y
```
Start the compilation
```
cd buildroot
sudo chmod 777 /opt
export CONFIG=gcw0
./rebuild.sh
```
In case of this following compilation error
```
/opt/gcw0-toolchain/usr/mipsel-gcw0-linux-uclibc/sysroot/usr/include/EGL/eglplatform.h:134:10: fatal error: X11/Xlib.h: No such file or directory
  134 | #include <X11/Xlib.h>
```
Edit the file eglplatform.h and add in header
```
#define EGL_NO_X11
```
Check rootfs.squashfs compression and structure
```
unsquashfs -s ./output/images/rootfs.squashfs
unsquashfs -l ./output/images/rootfs.squashfs
```
# Linux kernel compilation
## That step will output uzImage.bin and modules.squashfs
Install tools for doing the compilation
```
sudo apt install flex bison openssl libssl-dev u-boot-tools
```
Clone linux kernel OpenDingux repository
```
git clone --depth 1 -b jz-5.5-gcw0 https://github.com/OpenDingux/linux.git
```
Include gcw0-toolchain into PATH
```
export PATH=/opt/gcw0-toolchain/usr/bin/:$PATH
```
Compile the kernel
```
cd linux
make ARCH=mips gcw0_defconfig
make ARCH=mips CROSS_COMPILE=mipsel-gcw0-linux-uclibc- uzImage.bin
```
Add device tree into boot kernel image
```
mv uzImage.bin uzImage.bin.org
cat uzImage.bin.org ./arch/mips/boot/dts/ingenic/gcw0.dtb > uzImage.bin
```
Compile the modules (drivers)
```
make ARCH=mips CROSS_COMPILE=mipsel-gcw0-linux-uclibc- modules
```
Package modules
```
./create_modules_fs.sh
```
Check rootfs.squashfs structure
```
unsquashfs -l modules.squashfs
```
# UBIBoot compilation
## That step will output ubiboot-*.bin
Clone UBIBoot repository
```
git clone https://github.com/gcwnow/UBIBoot.git
```
Compile
```
cd UBIBoot
make ARCH=mips CROSS_COMPILE=mipsel-gcw0-linux-uclibc- CONFIG=gcw0
```
# Mininit compilation
## That step will output mininit-syspart
Clone Mininit repository
```
git clone https://github.com/OpenDingux/mininit.git
```
Compile
```
cd mininit
make CC=mipsel-gcw0-linux-uclibc-gcc
```
# Build opk updater
## That step will output gcw0-update-*.opk
Clone updater repository
```
git clone https://github.com/gcwnow/updater.git
```
Build opk
```
cd updater
cp ../UBIBoot/output/gcw0/*bin .
cp ../mininit/mininit-syspart .
cp ../linux/uzImage.bin .
cp ../linux/modules.squashfs .
cp ../buildroot/output/images/rootfs.squashfs .
./create_updater.sh
```
Check gcw0-update-*.opk structure
```
unsquashfs -l output/gcw0-update-*.opk
```
# Upgrade GCW Zero
* plug gcw0 in usb to your computer
* backup your files
```
scp -r root@10.1.1.2:/media/data gcw0-backup
```
* upload the updater
```
scp gcw0-update-*.opk root@10.1.1.2:/media/data/apps
```
* restart gcw0 console
* open OS Update app
# Known Issues
* buildroot compilation failed where filesystem is hosted in remote (e.g. sshfs)
* GCW USB communication is not stable from VMWare OS (e.i. ingenic-boot)
* Opendingux lower than 4.5 needs to be upgraded manually, see the following procedure: https://github.com/gcwnow/linux/wiki
* Low level GCW battery can crash USB update procedure (e.i. ingenic-boot). Plug to power-supply.
* squashfs zstd compression is not yet supported
# Recovery GCW Zero
## Soft procedure
* press reset button
* hold X+Y buttons
* upload working updater
## Hardcore procedure
* https://github.com/gcwnow/ingenic-boot/wiki
## Very Hardcore procedure
* open gcw device: https://www.youtube.com/watch?v=RDTiTtX1aYg
* remove SD card
* flash SD card with binary bootable image (TODO)
# Useful links and resources
* http://www.gcw-zero.com/
* https://vak.dreamwidth.org/511087.html
* https://github.com/gcwnow/linux/wiki
* https://github.com/gcwnow/ingenic-boot/wiki
* https://buildroot.org/downloads/manual/manual.html
* http://www.linuxfromscratch.org/lfs/view/stable/
* https://blog.filippo.io/converting-a-partition-image-to-a-bootable-disk-image/
* http://www.gcw-zero.com/news.php?id=13 (qemu package)
* http://prizma.bmstu.ru/~exmortis/posts/2015-05-02-gcw0-qemu.html