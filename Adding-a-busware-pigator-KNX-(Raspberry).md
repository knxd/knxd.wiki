## About
This wiki page is about enabling an extension board for KNX bus access sold by http://busware.de for the Raspberry 1b+ and 2 (and presumably also 3)

<img alt="Picture of hardware" src="http://shop.busware.de/images/IMG_4727.jpg" width="160" height="107">

## Prerequisites
When developing this wiki page, I had the following configuration:

- Raspbian Jessie (Lite)
- knxd installed according to README

## Installation
After physical installation of the board, and powering of the raspberry pi, the knx interface will become /dev/ttyAMA0, which is owned by root. Comparable to the [Installation of the TUL](https://github.com/knxd/knxd#adding-a-tpuart-usb-interface) we need to change that.

First we collect two parameters of the interface, we query them with:
````bash
$ sudo udevadm info -a /dev/ttyAMA0 | grep KERNELS.*uart
````
It is supposed to answer something like `KERNELS=="3f201000.uart"`
````bash
$ sudo udevadm info -a /dev/ttyAMA0 | grep \{id\}
````
The answer is most likely `ATTRS{id}=="00241011"`

Keep these two results in a handy place, you'll need them in the next step:
Edit the udev file for the knx interface:
````bash
sudo nano /etc/udev/rules.d/70-knxd.rules
````
The active contents of this file contains of just one line (if you have one knx interface). Make that line look like
````
ACTION=="add", SUBSYSTEM=="tty", ATTRS{id}=="00241011", KERNELS=="3f201000.uart", SYMLINK+="ttyKNX1", OWNER="knxd"
````
It is important that the **KERNELS==** and the **ATTRS{id}==** entries exactly match your results from the query above!
After a reboot you will have an device link */dev/ttyKNX1* which is owned by knxd and can be used for the knxd **--layer2:tpuarts:/dev/ttyKNX1**


