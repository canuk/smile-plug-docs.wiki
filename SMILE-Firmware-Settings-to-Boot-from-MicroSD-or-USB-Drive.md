Boot into the `Marvell>>` prompt.

Note the difference between booting from SD card is `/dev/sda1` instead of `dev/sda2` for USB drive.

### Boot from SD Card
Use SD Card with a single EXT4 partition for rootfs. 

    printenv
    setenv bootargs 'console=ttyS0,115200 root=/dev/sda1 rw rootwait'
    setenv bootcmd 'mmcinfo; usb start; fatload mmc 0:1 0x6400000 uImage; if fatload usb 0 0x6000000 uinit-emmc; then fatload usb 0 0x6400000 uImage-emmc; bootm 0x6400000 0x6000000; else bootm 0x6400000; fi'
    printenv [check that values are correct for bootargs and bootcmd parameters]
    saveenv
    reset

### Boot from USB
    printenv
    setenv bootargs 'console=ttyS0,115200 root=/dev/sdb1 rw rootwait'
    setenv bootcmd 'mmcinfo; usb start; fatload mmc 0:1 0x6400000 uImage; if fatload usb 0 0x6000000 uinit-emmc; then fatload usb 0 0x6400000 uImage-emmc; bootm 0x6400000 0x6000000; else bootm 0x6400000; fi'
    printenv [check that values are correct for bootargs and bootcmd parameters]
    saveenv
    reset
