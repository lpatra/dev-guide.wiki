# Arch Linux Installation guide for EFI based systems

## Introduction
Refer the [official installation guide](https://wiki.archlinux.org/index.php/Installation_guide) for latest updates. This wiki outlines some general customisations. 

---
### Install vim
* install package
```bash
pacman -S vim
```
* point vi to vim
```bash
...
```

---
### Adding user
* Create the user `optimus`
```bash
useradd -m optimus
```
* Set passwd for `optimus`
```bash
passwd optimus
```
* Add `optimus` to various groups
```bash
usermod -aG wheel,audio,video,optical,storage,uucp optimus
```
---
### Install sudo
- install the package
```bash
pacman -S sudo
```
* edit the sudo config using the `visudo` command and allow access for `wheel` group

---
### Setup a swap file
* setup a swap file of 2GB
```bash
fallocate -l 2G /swapfile
mkswap /swapfile
chmod 600 /swapfile
swapon /swapfile
```
* add it to fstab
```bash
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```