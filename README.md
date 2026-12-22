# BerserkArch Main Profile

![BerserkArch Main Profile](https://placehold.co/800x200/282a36/f8f8f2?text=BerserkArch+Main+ISO)

Repo: [https://github.com/berserkarch/berserkarch](https://github.com/berserkarch/berserkarch)

Official Website: [https://berserkarch.org/](https://berserkarch.org)

Official Wiki/Docs: [https://berserkarch.org/wiki](https://berserkarch.org/wiki)

## What it is

The [archiso](https://wiki.archlinux.org/title/Archiso) profile the Berserk Arch ISO is built from. The live system is terminal only; `sudo falconia` installs a desktop edition.

Repos for the build are in `src/pacman.conf`. Installed systems get theirs from `/etc/pacman.d/berserkarch.conf`, which `src/airootfs/etc/pacman.conf` includes and the `berserk-mirrorlist` package updates.

```sh
make build   # needs root; the ISO lands in out/
make all     # build, checksums and torrent
make clean
```

## Creator

[Gaurav Raj](https://www.google.com/search?q=thehackersbrain)

Portfolio: [https://thehackersbrain.dev](https://thehackersbrain.dev)

Blog: [https://blog.thehackersbrain.dev](https://blog.thehackersbrain.dev)
