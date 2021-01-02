## How to update

This describes the steps to update your current version with
a new build. You must have an ext ernal USB backup device available
e.g. USB stick 

1) download new image to your PC

### Create userdata backup
First make sure your display is conncted to HDM1
Recovery will only show black screen on HDM2

If you have changed anything in boot or system or vendor partition
make sure you have a backup and know how to apply again

Backup is only from userdata partition which contains
all apps you installed all the config and changes you made in
android system and settings

Especially backup all changes you did to boot partiton config.txt.* files
make sure you have a backup of those. You need to restore them later
especially if you use an USB boot device

2) reboot to recovery
- Advanced settings and set boot mode to recovery then reboot
- press cancel when asked for password

3) insert USB backup device -> mount usb
4) select backup -> select storage -> manually choose backup name -> backup
5) go back to top level menu -> umount USB device and remove -> Reboot shutdown

### Flash new image
Remove boot device from your raspi

6) flash the new image to your boot device by your preferred method
e.g. dd or balena etcher
7) mount the new image on your PC and apply the needed changes to
ALL the config.txt.* files if needed

### Boot new image
We now boot the new clean image once just to reboot into recovery
and restore the backup

8) after boot is complete with default settings
do again 2) and reboot into recovery

9) resize userdata parttion using Install -> up on level -> userdata_resize
10) go back to top level menu and insert your USB backup storage device and mount
11) select restore -> select storage usb -> select your backup made in 4 -> restore
12) remove your USB backup device
13) go back to top level menu and switch boot to rom using Install -> up on level -> switch_boot_rom
14) select Reboot -> System
15) hopefully it will boot into the same setup that you had before you started :)

