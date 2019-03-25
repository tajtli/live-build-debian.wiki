Welcome to Live Build Debian Wiki!

```sh
user@workstation:~$ lb -v
5.0~a11-1
```

```sh
user@workstation:~$ git clone https://github.com/tajtli/live-build-debian.git
```

```sh
user@workstation:~$ cd live-build-debian
```

```sh
user@workstation:~/live-build-debian$ sudo lb build
```

```sh
user@workstation:~/live-build-debian$ ls
auto    cache   chroot.files             chroot.packages.live  live-image-amd64.contents  live-image-amd64.hybrid.iso        live-image-amd64.packages  README.md
binary  chroot  chroot.packages.install  config                live-image-amd64.files     live-image-amd64.hybrid.iso.zsync  local
```

```sh
user@workstation:~/live-build-debian$ qemu-img create disk.img +30G
```

```sh
user@workstation:~/live-build-debian$ qemu-system-x86_64 -enable-kvm -machine accel=kvm -hda disk.img -boot d -cdrom live-image-amd64.hybrid.iso -m 4096
```