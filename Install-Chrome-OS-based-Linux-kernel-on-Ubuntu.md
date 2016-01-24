As with Fedora and Arch the default kernel will not support sound.  You can install the [linux-samus][] kernel to enable sound:

```
$ sudo apt-get install git
$ git clone --depth 1 https://github.com/raphael/linux-samus
$ ( cd linux-samus/build/debian && sudo dpkg -i *.deb )
$ ( cd linux-samus/scripts/setup/touchpad && ./setup.systemd.sh )
$ reboot
```

Make sure you run `./setup.systemd.sh` because otherwise the touchpad won't work when you reboot.

```
$ (cd linux-samus/scripts/setup/xorg && ./xaccel.sh )
$ (cd linux-samus/scripts/setup/sound && ./sound.sh )
$ reboot
```

The [linux-samus][] project also bundles the [xf86-input-cmt][] driver which works better than the synaptics driver:

```
$ sudo apt-get install libjsoncpp-dev xutils-dev xserver-xorg-dev
$ ( cd linux-samus/scripts/setup/touchpad && ./touchpad-cmt.sh )
```

[linux-samus]: https://github.com/raphael/linux-samus
[xf86-input-cmt]: https://github.com/hugegreenbug/xf86-input-cmt