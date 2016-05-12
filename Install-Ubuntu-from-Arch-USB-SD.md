If you want to replace Chrome OS with any other Linux you need to put the pixel into Developer Mode and enable legacy and USB boot.

Then I burned the Arch installation image to USB/SD and booted off it.  As with the Arch installation process the first thing you do is enable networking and setup the Pacman mirrors:

```
# Networking, etc.
$ wifi-menu
$ vi /etc/pacman.d/mirrorlist
```

I then erased the SSD and made a `bios_boot` partition and a root partition:

```
$ gdisk /dev/sda
  o, y
  n, enter, enter, +1M, ef02
  n, enter, enter, enter, enter
  w, y
$ mkfs.ext4 /dev/sda2
```

To make it easy to remove the Arch chroot once I have Ubuntu installed I did some double-mounting and bind-mounting.  `pacstrap` will refuse to install to a non-mount directory so the `bind` mount fakes out `pacstrap`.

```
$ mkdir /mnt/ubuntu /mnt/arch
$ mount /dev/sda2 /mnt/ubuntu
$ mount /dev/sda2 /mnt/arch
$ mkdir /mnt/ubuntu/arch-chroot
$ mount -o bind /mnt/arch/arch-chroot /mnt/ubuntu/arch-chroot
```

Then I `pacstrap` into my Arch chroot:

```
$ pacstrap /mnt/ubuntu/arch-chroot base
```

Now mount the root partition inside the Arch chroot so we can `debootstrap` it later:

```
$ mount /dev/sda2 /mnt/ubuntu/arch-chroot/mnt
```

Might as well use `genfstab` to generate our `/etc/fstab`:

```
$ mkdir /mnt/ubuntu/etc
$ genfstab -U /mnt/ubuntu/arch-chroot/mnt > /mnt/ubuntu/etc/fstab
```

Now enter the Arch chroot and prepare it so we can `debootstrap` Ubuntu:

```
$ arch-chroot /mnt/ubuntu/arch-chroot /bin/bash
$ pacman -Sy --needed base-devel vim
$ useradd -m -s /bin/bash builder
$ visudo
  builder ALL=(ALL) NOPASSWD: ALL
```

Next we need to install `deboostrap`.  When this was written it was only available in the AUR so required manual build steps.  However it is now in community so should be installable using `pacman`,

```
$ pacman -Sy debootstrap
```

> If that doesn't work then here are the old directions using the AUR which no longer work but may provide clues to getting it working.  For example, [Ryan Michael][] got it working by updating the `PKGBUILD` and `.SRCINFO` for v1.0.80.

[Ryan Michael]: https://github.com/nnutter/ubuntu-samus/issues/3

> ```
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

`debootsrap` Ubuntu:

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

Create a local, admin user:

```
$ useradd -m -s /bin/bash nnutter
$ usermod -aG sudo nnutter
$ passwd nnutter
$ passwd
```

Install Ubuntu Desktop and remove the Ubiquity installer:

```
$ apt-get install ubuntu-desktop ubuntu-standard
$ apt-get remove ubiquity ubiquity-casper
```

All done, reboot:

```
$ logout # leave arch-chroot
$ reboot
```

Once you log into Ubuntu you should enable other Ubuntu software repositories in System Settings > Software & Updates because only the core repo will have been enabled.

Then see [[Install Chrome OS based Linux kernel on Ubuntu]] to get audio working and a better touchpad driver.