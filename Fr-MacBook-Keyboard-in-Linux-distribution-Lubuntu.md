Based on: Lubuntu 18.04.1 and 19.04, xmodmap 1.0.9, VMWare 11.5

# Installation
Set the correct default keyboard settings
```bash
cat /etc/default/keyboard
# KEYBOARD CONFIGURATION FILE
# Consult the keyboard(5) manual page.
XKBMODEL="macbook79"
XKBLAYOUT="fr"
XKBVARIANT=""
# XKBOPTIONS="lv3:alt_switch"
XKBOPTIONS="altwin:ctrl_win"

BACKSPACE="guess"
```
Remap the wrong default mapping keys "@" and "<"
```bash 
cat .xmodmaprc 
keycode 94 = at numbersign
keycode 49 = less greater
```
Set this new mapping at each startup
```bash
cat .bashrc
...
xmodmap ~/.xmodmaprc
```
Caution in VMWare env, we must set "Mac Profile" keyboard in order to not mess up the setting
# Debug
To check keyboard tech detail and connection
```bash
lsusb
Bus 002 Device 005: ID 05ac:0250 Apple, Inc. Aluminium Keyboard (ISO)
Bus 002 Device 003: ID 05ac:1006 Apple, Inc. Hub in Aluminum Keyboard
```
To check the current setting
```bash
$ setxkbmap -query
rules:      evdev
model:      macbook79
layout:     fr
variant:    
options:    altwin:ctrl_win
```
To check the current mapping
```bash
xmodmap -pke
```
To capture keycode info
```bash
xev | awk -F'[ )]+' '/^KeyPress/ { a[NR+2] } NR in a { printf "%-3s %s\n", $5, $8 }'
```
# Useful links
* https://wiki.archlinux.org/index.php/xmodmap
* http://debian-facile.org/doc:environnements:x11:xmodmap
* https://wiki.archlinux.org/index.php/Keyboard_input
* https://manpages.ubuntu.com/manpages/precise/man1/setxkbmap.1.html