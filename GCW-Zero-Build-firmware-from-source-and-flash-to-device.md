Based on: lubuntu-19.05 64bit, gcc 8.3.0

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
sudo apt install python mercurial
```
Clone buildroot OpenDingux repository
```
git clone --depth 1 -b od-gcw0-test https://github.com/OpenDingux/buildroot.git
```
Prepare the environment before to start compilation (fix some issues not taken in account yet)
```
cd buildroot
vim rebuild.sh # replace rs90 by gcw0
cp 0001-cmake-compilation-libopk.patch buildroot/package/libopk
cp 0001-cmake-compilation-gmenu2x.patch buildroot/package/gmenu2x
```
Start the compilation
```
sudo chmod 777 /opk
./rebuild.sh
```
Check rootfs.squashfs structure
```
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
* scp gcw0-update-*.opk to apps/
* open OS Update
* update
# Useful links and resources
* http://www.gcw-zero.com/
* https://github.com/gcwnow/linux/wiki
* https://github.com/gcwnow/ingenic-boot/wiki