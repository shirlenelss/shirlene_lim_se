+++
date = '2026-11-27T16:10:56+01:00'
draft = false
title = 'Linux space usage and some docker cleanup'
tags = ["linux","homelab","docker"]
+++

While trying to download some AI models I checked the space I had available    
And discovered that my linux homelab machine with 220G had used 160G already.  
That was a great surprise.
I have dual booted the machine with windows. But that's not related. 
But to get to the source of unnecessary space used. I continue digging


My first steps was to check if the mnt is off
```
df -hT    # 
Filsystem      Storlek Använt Ledigt Anv% Monterat på
/dev/nvme0n1p9    220G   163G    46G  78% /home

lsblk -f
```
It looks fine with snap loops that's not that big. And it lists the partitions to my windows and the ext4 I use for linux

## old snap cleanup
```
sudo snap set system refresh.retain=2
snap list --all | awk '/disabled/{print $1, $3}' | while read n r; do sudo snap remove "$n" --revision="$r"; done
sudo journalctl --vacuum-size=500M
sudo apt clean
```

## digging into mnt9 which is my partition for linux
```
findmnt -o TARGET,SOURCE,FSTYPE | grep nvme0n1p9
/                                                 /dev/nvme0n1p9         ext4
├─/mnt/p9                                         /dev/nvme0n1p9         ext4
├─/home                                           /dev/nvme0n1p9[/home]  ext4
├─/data                                           /dev/nvme0n1p9[/data]  ext4
├─/var                                            /dev/nvme0n1p9[/var]   ext4
```
and it looks like top of partition is / and /mnt/p9 mounts same partition twice. so duplicate view but it doesn't count twice
so I ran
```
sudo du -xh --max-depth=1 --exclude=/mnt/p9 / 2>/dev/null | sort -rh | head -15
```
### Explanation on flags
-x is so it stays on linux and don't follow into other disks or partitions mounted inside the folder eg windows or snap loop devices
-h human readable
-max-depth include 2 levels down
the directory i'm scanning
2>/dev/null throw away errors
| head -30 print first 30 lines

```result
129G /home/shirl  
102G /home/shirl/.local
... # it continues
```
so what stands out is  my home/shirl/.local was way to big

so I run on .local to see whats the space eater
```
du -h --max-depth=3 ~/.local 2>/dev/null | sort -rh | head -20
```

```result
102G    /home/shirl/.local/share
102G    /home/shirl/.local
99G     /home/shirl/.local/share/rancher-desktop
98G     /home/shirl/.local/share/rancher-desktop/lima
2,0G    /home/shirl/.local/share/JetBrains
... # it continues 
```

so then what uses the .local hunch? docker  
![df](/assets/images/df_result.png)  

ouch 70G of images :D

## clean up finally
docker system prune -a
got the warning
WARNING! This will remove:
- all stopped containers
- all networks not used by at least one container
- all images without at least one container associated to them
- all build cache

yes
that reduced the size to the images i'm actually using :D
great however running df -hT it look the same  
So rancher needed to be coaxed to give up the memory back


```
rdctl shell sudo fstrim -v /mnt/data  
rdctl shell sudo fstrim -v /  
du -sh ~/.local/share/rancher-desktop/lima  
/mnt/data: 89462165504 bytes trimmed  
fstrim: ioctl 0xc0185879 failed: Not a tty  
Error: exit status 1  
17G /home/shirl/.local/share/rancher-desktop/lima

docker system prune -a && docker builder prune -a
rdctl shell sudo fstrim -v /mnt/data
```

test again
```
Filsystem      Typ      Storlek Använt Ledigt Anv% Monterat på
/dev/nvme0n1p9 ext4        220G    79G   131G  38% /
```
Använt(used) 163G -> 79G

![sucess.png](/assets/images/success.png)