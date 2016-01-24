#### The Story

This wiki will document how I got Ubuntu installed on a 2015 Chromebook Pixel.  The 2015 Chromebook Pixel is sometimes also referred to by it's codename, Samus, or by it's high-end configuration LS (ludicrous speed).

I wasn't interested in dual-booting Ubuntu and Chrome SO so [chrx][] wasn't a good fit.  Nor was I interested in running Ubuntu in a chroot with [crouton][].  I tried installing Fedora 23, Arch 2016.01.01, and various Ubuntu flavors/versions.  None of the Ubuntu flavors/versions would even get past the bootloader.  Fedora 23 installed fine and ran pretty well but the audio did not work and the keyboard backlight would not work after waking from sleep.  Arch ran perfectly once I installed [linux-samus4][] and [xf86-input-cmt][].

The [linux-samus][] project also supports Ubuntu but since none of the Ubuntu flavors/versions would boot I used information from [Installation/FromLinux][1] to install Ubuntu from the Arch installation image.  This process is detailed in [[Install Ubuntu from Arch USB SD]].

[chrx]: https://chrx.org/
[crouton]: https://github.com/dnschneid/crouton
[linux-samus]: https://github.com/raphael/linux-samus
[linux-samus4]: https://aur.archlinux.org/packages/linux-samus4/
[xf86-input-cmt]: https://aur.archlinux.org/packages/xf86-input-cmt
[1]: https://help.ubuntu.com/community/Installation/FromLinux