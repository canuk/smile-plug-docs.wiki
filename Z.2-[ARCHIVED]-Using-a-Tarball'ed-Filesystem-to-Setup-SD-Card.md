###Micro SD Card Creation

* Insert a micro SD card into your computer.

* Find out which device identifier it is (`dmesg | tail`)

* Make sure it's not mounted (`sudo umount /dev/sdX*` or `sudo umount /dev/mmcblk*`)

 * Start fdisk to partition the SD card:
`sudo fdisk /dev/sdX`

* At the fdisk prompt, create the new partitions:

* Type `n`, then `p` for primary, `1` for the first partition on the drive, ENTER to accept the default starting sectors, and `+100M` for the ending sector.

* Type `t` to set the type, then `c` to set it to FAT.

* Type `n`, then `p` for primary, `2` for the second partition, and press ENTER twice to accept default values.

* Exit by typing `w`

Create and mount the vfat filesystem:

	sudo mkfs.vfat /dev/sdX1 
	mkdir boot 
	sudo mount /dev/sdX1 boot
	
Create and mount the ext4 filesystem:

	sudo mkfs.ext4 /dev/sdX2 
	mkdir root 
	sudo mount /dev/sdX2 root
	
* Download the latest Smile software root filesystem: [smile_plug_image_1.tar](
https://drive.google.com/file/d/0B8yMtup2FSLbQ3Rzalg1MUxvVTg/edit?usp=sharing)

Mount your Downloads folder on your mac to ~/Mac on Elementary:
ex: `sudo mount -t vboxsf -o uid=1000 Downloads ~/Mac`

* Extract the root filesystem: `sudo tar -xmvf smile_plug_image_5.tar -C root --owner ~/root --group root --no-same-owner`

* Copy boot files to the boot partition: `sudo cp root/boot/* boot`

* Unmount the partitions: `sudo umount boot root`

* Remove the micro SD card from your computer and insert it into the SMILE Plug next to the power switch.