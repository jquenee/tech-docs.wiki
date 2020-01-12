Based on: Lubuntu 18.04.1, xpad kernel module 5.0.0-37

# Installation
* Set N30Pro in xinput (xbox device mode) / hold X+start
* Install X-Box pad driver
```bash
cat /etc/modules
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.

# ID 045e:028e Microsoft Corp. Xbox360 Controller
# Work fine with N30pro
xpad
```
# Debug
Check the device connection and mode
```bash
lsusb
Bus 002 Device 004: ID 045e:028e Microsoft Corp. Xbox360 Controller
```
Check the driver is loaded
```bash
lsmod | grep -E "xpad|joydev"
joydev                 28672  0
xpad                   40960  0
ff_memless             20480  1 xpad
```
Calibrate gamepad
```bash
sudo apt install jstest-gtk
jstest-gtk
```
# Useful links
* https://www.8bitdo.com/n30pro-2/
* https://github.com/paroj/xpad
* https://doc.ubuntu-fr.org/joystick
* https://doc.ubuntu-fr.org/jscal-jstest