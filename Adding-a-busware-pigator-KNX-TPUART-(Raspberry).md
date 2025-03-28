## About

This wiki page is about enabling an extension board for KNX bus access sold by http://busware.de for the Raspberry 1b+ and 2 (and also 3, see [below](https://github.com/knxd/knxd/wiki/Adding-a-busware-pigator-KNX-TPUART-(Raspberry)#make-it-work-on-a-raspberry-pi3))

<img alt="Picture of hardware" src="http://shop.busware.de/images/IMG_4727.jpg" width="160" height="107">

## Prerequisites
When developing this wiki page, I had the following configuration:

- Raspbian Jessie (Lite)
- knxd installed according to README

## Installation
After physical installation of the board, and powering of the raspberry pi, the knx interface will become /dev/ttyAMA0, which is owned by root. Comparable to the [Installation of the TUL](https://github.com/knxd/knxd#user-content-adding-a-tpuart-usb-interface-serial-usb) we need to change that, and we need to change the fact that any tty Interface is automatically used by the `getty` service that allows terminal services on serial lines. If you do need that service (you connect to your raspberry pi with a terminal over a serial line (and not via (w)lan) you need to figure out a different approach!

### Disabling getty:
````bash
$ sudo raspi-config
````
<ins>Jessy:</ins>
>In `9 Advanced` go to `A8 Serial` and disable the service.

<ins>Buster:</ins>
>In `5 Interfacing Options` go to `P6 Serial` and disable the serial login shell, but **not** the serial interface itself.

### udev configuration of the interface
First we collect two parameters of the interface, we query them with:

<ins>Jessy:</ins>
>````bash
>$ sudo udevadm info -a /dev/ttyAMA0 | grep KERNELS.*uart
>````
>
>It is supposed to answer something like `KERNELS=="3f201000.uart"`

<ins>Buster:</ins>
>````bash
>$ sudo udevadm info -a /dev/ttyAMA0 | grep KERNELS.*serial
>````
>
>It is supposed to answer something like `KERNELS=="fe201000.serial"`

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

After a reboot you will have a device `/dev/ttyAMA0` which is owned by knxd, it has a new link `/dev/ttyKNX1` which can be used for the knxd **--layer2:tpuarts:/dev/ttyKNX1**

````bash
pi@raspberry:~ $ ls -ahl /dev/ttyKNX1
lrwxrwxrwx 1 root root 7 Mär 19 21:36 /dev/ttyKNX1 -> ttyAMA0
pi@raspberry:~ $ ls -ahl /dev/ttyAMA0
crw-rw---- 1 knxd dialout 204, 64 Apr  3 21:22 /dev/ttyAMA0
````

## Make it work on a Raspberry Pi3
Out of the box the pigator TPUART does not run on the Pi3, since the PI3 uses the ttyAMA0 serial port for bluetooth and instead maps the corresponding GPIO pins to UART1 (UART0 on PI 1+2), which is a software UART. Unfortunately this software UART's baudrate depends on the CPU clock, which can change under load conditions.
The most straight forward solution is to switch off Bluetooth and map the pins back to the same UART as in older versions. See also: https://openenergymonitor.org/emon/node/12311

The solution applies to Raspbian Jessy with systemd (default on Jessy) as initialization backend.

First update your Pi
````bash
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get dist-upgrade
$ sudo rpi-update
````
Then disable the onboard Pi3 Bluetooth and restore UART0/ttyAMA0 over GPIOs 14 & 15 modify

````bash
$ sudo nano /boot/config.txt
````

Add to the end of the file

````bash
dtoverlay=pi3-disable-bt
````

We also need to disconnect the BT modem from the UART

````bash
$ sudo systemctl disable hciuart
````

After reboot your Pi3 is prepared to run the pigator TPUART module.