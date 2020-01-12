Based on: Lubuntu 18.04.1,xmodmap 1.0.9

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
cat.xmodmaprc 
keycode 94 = at numbersign
keycode 49 = less greater
```
Set this new mapping at each startup
```bash
cat .bashrc
...
xmodmap ~/.xmodmaprc
```
