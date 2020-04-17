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
# Linux Game Desktop
TODO