If you want to replace Chrome OS with any other Linux you need to put the pixel into Developer Mode and enable legacy and USB boot.  Then I burned the Arch installation image to USB/SD and booted off it.

As with the Arch installation process the first thing you do is enable networking and setup the Pacman mirrors:

```
# Networking, etc.
$ wifi-menu
$ vi /etc/pacman.d/mirrorlist
```

```
# Erase all partitions, create a bios_boot partition and a root partition
$ gdisk /dev/sda
  o, y
  n, enter, enter, +1M, ef02
  n, enter, enter, enter, enter
  w, y
$ mkfs.ext4 /dev/sda2
```

```
# Trick to make pacstrap into installing into a non-root directory
$ mkdir /mnt/ubuntu /mnt/arch
$ mount /dev/sda2 /mnt/ubuntu
$ mount /dev/sda2 /mnt/arch
$ mkdir /mnt/ubuntu/arch-chroot
$ mount -o bind /mnt/arch/arch-chroot /mnt/ubuntu/arch-chroot
```

```
$ pacstrap /mnt/ubuntu/arch-chroot base
```

```
# Mount /dev/sda2 into the arch-chroot so we can install Ubuntu from inside
$ mount /dev/sda2 /mnt/ubuntu/arch-chroot/mnt

$ mkdir /mnt/ubuntu/etc
$ genfstab -U /mnt/ubuntu/arch-chroot/mnt > /mnt/ubuntu/etc/fstab
```

```
$ arch-chroot /mnt/ubuntu/arch-chroot /bin/bash
$ pacman -Sy --needed base-devel vim
$ useradd -m -s /bin/bash builder
$ visudo
  builder ALL=(ALL) NOPASSWD: ALL
```

```
$ su - builder
$ curl -LO "https://aur.archlinux.org/cgit/aur.git/snapshot/gnupg1.tar.gz"
$ curl -LO "https://aur.archlinux.org/cgit/aur.git/snapshot/debootstrap.tar.gz"
$ curl -LO "https://aur.archlinux.org/cgit/aur.git/snapshot/ubuntu-keyring.tar.gz"
$ gpg --keyserver pgpkeys.mit.edu --recv-keys 2071B08A33BD3F06
$ tar -zxvf gnupg1.tar.gz
$ ( cd gnupg1 && makepkg -sri )
$ tar -zxvf debootstrap.tar.gz
$ ( cd debootstrap && makepkg -sri )
$ tar -zxvf ubuntu-keyring.tar.gz
$ ( cd ubuntu-keyring && makepkg -sri )
$ logout # leave builder
```

```
# https://help.ubuntu.com/community/Installation/FromLinux
$ debootstrap wily /mnt
$ mount --bind /dev /mnt/dev
$ mount --bind /dev/pts /mnt/dev/pts
$ mount -t proc proc /mnt/proc
$ mount -t sysfs sys /mnt/sys
```

```
$ chroot /mnt /bin/bash
$ export PATH=/bin:/sbin:/usr/bin:/usr/sbin:$PATH
$ echo 'LANG="en_US.UTF-8"' > /etc/default/locale
$ echo 'America/Chicago' > /etc/timezone
$ echo 'pixel.home.nnutter.com' > /etc/hostname
$ locale-gen en_US.UTF-8
$ dpkg-reconfigure -f non-interactive tzdata
$ apt-get update
$ apt-get install language-pack-en-base
$ apt-get install grub-pc linux-image-generic
```

```
$ useradd -m -s /bin/bash nnutter
$ usermod -aG sudo nnutter
$ passwd nnutter
$ passwd
```

```
$ apt-get install ubuntu-desktop ubuntu-standard
$ apt-get remove ubiquity ubiquity-casper
```

```
$ logout # leave arch-chroot
$ reboot
```

```
# Optional, install
$ sudo apt-get install git
$ git clone --depth 1 https://github.com/raphael/linux-samus
$ ( cd linux-samus/build/debian && sudo dpkg -i *.deb )
$ ( cd linux-samus/scripts/setup/touchpad && ./setup.systemd.sh )
$ reboot

$ (cd linux-samus/scripts/setup/xorg && ./xaccel.sh )
$ (cd linux-samus/scripts/setup/sound && ./sound.sh )

# xf86-input-cmt
$ sudo apt-get install libjsoncpp-dev xutils-dev xserver-xorg-dev
$ ( cd linux-samus/scripts/setup/touchpad && ./touchpad-cmt.sh )
```

```
# Enable other Ubuntu software repositories in System Settings > Software & Updates
```