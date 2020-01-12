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
Check more detail tech
```bash
evtest
No device specified, trying to scan all of /dev/input/event*
Not running as root, no devices may be available.
Available devices:
/dev/input/event2:	Microsoft X-Box 360 pad
Select the device event number [0-2]: 2
...
```
Check vibration effect
```bash
fftest /dev/input/event2
Force feedback test program.
HOLD FIRMLY YOUR WHEEL OR JOYSTICK TO PREVENT DAMAGES

Device /dev/input/event2 opened
Features:
  * Absolute axes: X, Y, Z, RX, RY, RZ, Hat 0 X, Hat 0 Y, 
    [3F 00 03 00 00 00 00 00 ]
  * Relative axes: 
    [00 00 ]
  * Force feedback effects types: Periodic, Rumble, Gain, 
    Force feedback periodic effects: Square, Triangle, Sine, 
    [00 00 00 00 00 00 00 00 00 00 03 07 01 00 00 00 ]
  * Number of simultaneous effects: 16

Setting master gain to 75% ... OK
Uploading effect #0 (Periodic sinusoidal) ... OK (id 0)
Uploading effect #1 (Constant) ... Error: Invalid argument
Uploading effect #2 (Spring) ... Error: Invalid argument
Uploading effect #3 (Damper) ... Error: Invalid argument
Uploading effect #4 (Strong rumble, with heavy motor) ... OK (id 1)
Uploading effect #5 (Weak rumble, with light motor) ... OK (id 2)
Enter effect number, -1 to exit
4
```
# Useful links
* https://www.8bitdo.com/n30pro-2/
* https://github.com/paroj/xpad
* https://doc.ubuntu-fr.org/joystick
* https://doc.ubuntu-fr.org/jscal-jstest
* https://askubuntu.com/questions/1139960/how-to-enable-a-vibration-in-a-pc-gamepad-in-xubuntu-18-10