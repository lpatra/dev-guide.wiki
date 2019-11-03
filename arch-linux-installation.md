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