#### The Story

This will, at least initially, just be a [wiki][] documenting how to get Ubuntu installed on a 2015 Chromebook Pixel.  The 2015 Chromebook Pixel is sometimes also referred to by it's codename, Samus, or by it's high-end configuration LS (ludicrous speed).

I wasn't interested in dual-booting Ubuntu and Chrome SO so [chrx][] wasn't a good fit.  Nor was I interested in running Ubuntu in a chroot with [crouton][].  I was able to boot from, and install, Fedora 23 and Arch 2016.01.01.

The [linux-samus][] project does support Arch so Arch was a pretty good choice.  With Fedora 23 the audio did not work and the keyboard backlight would not work after waking from sleep.

The [linux-samus][] project does support Ubuntu but none of the Ubuntu installation images would boot for me.  I used information from [Installation/FromLinux][1] to install Ubuntu from the Arch installation image.  This process is detailed in [[Install Ubuntu from Arch USB SD]].

[wiki]: https://github.com/nnutter/ubuntu-samus/wiki
[chrx]: https://chrx.org/
[crouton]: https://github.com/dnschneid/crouton
[linux-samus]: https://github.com/raphael/linux-samus
[1]: https://help.ubuntu.com/community/Installation/FromLinux