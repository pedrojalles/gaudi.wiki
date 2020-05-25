## Installing Raspbian

First and foremost is the process of installing [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) on the 8 Raspberry Pis.

In order to quickly flash all of the SD cards we used [Etcher](https://www.balena.io/etcher/). One issue that one may run into is lack of a display or keyboard to connect to the Pis, to circumvent this problem we simply need to have SSH enabled on the Pis. This is due to fact that the more recent models no longer come with SSH enabled by default, after a security update in 2016 ([read about it in this Raspberry Pi blog post](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/)).

To enable SSH on boot, create a file called `ssh` in the `/boot/` directory of each of the newly flashed SD cards containing Raspbian.

`cd boot`  
`touch ssh`

This will enable SSH on boot, with the default user `pi` and password `raspberry`.

Once all of the SD cards have been flashed, we can start booting up one Pi at a time. After turning on each Pi repeat the following process:

* Check the newly booted Pi's IP address on your router's web interface






