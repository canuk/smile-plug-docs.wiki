* Insert a micro SD card into your computer.
* Find out which device identifier it is (`dmesg | tail`)
* Make sure it's not mounted (`sudo umount /dev/sd[X*]` or `sudo umount /dev/mmcblk*`)
* Start fdisk to partition the SD card:
`sudo fdisk /dev/sd[X]`
* At the fdisk prompt, create the new partitions:
* Type `n`, then `p` for primary, `1` for the first partition on the drive, and press ENTER twice to accept default values.
* Exit by typing `w`
	
Create and mount the ext4 filesystem:

	sudo mkfs.ext4 /dev/sdX1 
	mkdir root 
	sudo mount /dev/sdX2 root