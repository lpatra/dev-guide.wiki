### Adding user
* Create the user `optimus`
```
useradd -m optimus
```
* Set passwd for `optimus`
```
passwd optimus
```
* Add `optimus` to various groups
```
usermod -aG wheel,audio,video,optical,storage,uucp optimus
```