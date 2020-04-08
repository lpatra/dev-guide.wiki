---

### Memory Usage
```bash
free -h

# example
> free -h
             total       used       free     shared    buffers     cached
Mem:          480G        68G       412G       172K       489M        61G
-/+ buffers/cache:       6.4G       473G
Swap:           0B         0B         0B
```

---

### Disk Usage
```bash
df -h

# example
> df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/xvda1            9.8G  2.1G  7.7G  22% /
tmpfs                 241G     0  241G   0% /dev/shm
/dev/xvdj            1008G  5.0G  952G   1% /local
/dev/md0              5.2T  231G  5.0T   5% /local_1
```