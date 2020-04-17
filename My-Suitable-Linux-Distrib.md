# VMWare Server System No Desktop
* https://lubuntu.me/downloads/
* NetWork Adapter Bridged (for fixing ip address)
* Keyboard MacProfile
Package selections
```
sudo apt autoremove ark libreoffice-* skanlite
sudo apt autoremove lxde lubuntu-desktop firefox xul-ext-ubufox xscreensaver
sudo apt update
sudo apt upgrade
sudo apt install net-tools openssh-server sshfs htop unar unzip zip p7zip-full
```
Remote folder access
```
ssh joris@192.168.0.26
sudo mkdir /mnt/mac
sudo sshfs -o allow_other xxxx@192.168.0.9:/ /mnt/mac
```
# Ultra light distrib
* http://ftp.sh.cvut.cz/slax/Slax-9.x/slax-64bit-9.11.0.iso
* Boot ISO (CD or USB)
* Install on hard-drive
```
fdisk /dev/sda
n 1 w
mkfs.ext4 /dev/sda1
cp -r /media/sr0/slax /media/sda/
/media/sda1/slax/boot/bootinst.sh
reboot
```
* set the keyboard layout 
```
dpkg-reconfigure keyboard-configuration
service keyboard-setup restart
echo "setxkbmap fr" >> ~/.bashrc
reboot
```
# Linux Game Desktop
TODO