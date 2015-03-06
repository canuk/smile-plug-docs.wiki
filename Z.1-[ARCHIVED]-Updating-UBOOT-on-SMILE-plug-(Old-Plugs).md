###Update U-Boot
 
*Updating firmware to experimental 3.0 version*

Set up a TFTP server on your computer to set up to transfer the new U-Boot image to the SMILE plug. 

This example uses a network IP Range: 192.168.1.x 

`Marvell>> setenv ipaddr 192.168.1.200`

`Marvell>> setenv netmask 255.255.255.0`
  
`Marvell>> setenv gatewayip 192.168.1.1` 

*(This is your Router address)*  

Find out your computer's IP (Mac OS: Settings -> Network Preferences) (For this example let's use 192.168.1.9)

`Marvell>> setenv serverip 192.168.1.9`

**Start the TFTP server (OS X)**
  
TFTP Boot:  
`sudo launchctl load -F /System/Library/LaunchDaemons/tftp.plist`
  
`sudo launchctl start com.apple.tftpd`

Download the [U-Boot Binary](http://archlinuxarm.org/builder/mira/uboot.bin) and put in the TFTP Directory for OS X. `/private/tftpboot`

TFTP transfer uboot.bin to the device (from the Plug)

`tftpboot 0x6400000 192.168.1.9:uboot.bin`

*(Use your computer's IP address, set as serverip on the Smile Plug)*

You should seem something like this:

	phyaddr= 0  
	Using egiga0 device  
	TFTP from server 10.3.0.91; our IP address is 10.3.0.94  
	Filename 'uboot.bin'. 
	Load address: 0x6400000
	Loading: ##############################################
	done
	Bytes transferred = 724536 (b0e38 hex) 

If the image transferred successfully, then you need to flash it. 

**THIS CAN BRICK IT: CAREFUL TO TYPE EXACTLY (or copy-paste)!**

type: `nand erase 0x0 0x400000`

should respond with:

	NAND erase: device 0 offset 0x0, size 0x400000
	Erasing at 0x380000 -- 100% complete.
	OK

type: `nand write 0x6400000 0x0 0x100000` 

should respond with:

    NAND write: device 0 offset 0x0, size 0x100000
    1048576 bytes written: OK

Type `reset` and press enter to reboot the system into the new bootloader version. Interrupt the auto-boot sequence to get to a command prompt for later steps. 

Run the following commands to back up the original NAND boot settings, and apply the new SD card boot settings

`setenv bootcmd_nand "nand read 0x6400000 0x400000 0x400000; run bootargs_nand; bootm 0x6400000"`

`setenv bootargs_nand "setenv bootargs console=ttyS0,115200"`

`setenv bootcmd_mmc "mmc rescan 0; fatload mmc 0:1 0x6400000 uImage; run bootargs_mmc; bootm 0x6400000"`

`setenv bootargs_mmc "setenv bootargs console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait"`

`setenv bootcmd "mmc rescan 0; fatload mmc 0:1 0x6400000 uImage; run bootargs_mmc; bootm 0x6400000"`

`saveenv`

Type `boot` and hit enter, and the system will boot to SD card. The default `root` password is `root`. 