# Arch Linux installation guide for EFI based systems

## Introduction
Refer the [official installation guide](https://wiki.archlinux.org/index.php/Installation_guide) for latest updates. This wiki outlines some general customisations. 

---
### pacstrap lts version
```bash
pacstrap /mnt base base-devel linux-lts linux-lts-headers linux-lts-firmware
```

---
### install grub
* download packages
```bash
pacman -S grub efibootmgr
```
* mount EFI partition
```bash
mkdir /boot/efi
mount /dev/sda1 /boot/efi
```

* install grub
```
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=grub_efi 
```

* configure grub
```bash
grub-mkconfig -o /boot/grub/grub.cfg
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