**Connect JTAG on OSX**

You might have to unload OSX10.10's built in ftdi driver first: https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers/mac#yosemite

[Download the Driver from FTDI](http://www.ftdichip.com/Drivers/VCP.htm)

Then install the driver. You may need to reboot after installing.

[Download the Patch](https://www.dropbox.com/s/kbgtplftavci4a7/Info.plist.patch)

*Note that you may need to check the `<key>`s for the `<idProduct>` and `<idVendor>`*

Do this by About this Mac -> More Info -> System Report -> USB then look at the JTAG device and get the Product ID and Vendor ID. You will need to convert these to decimal and then put in the <key> values in the patch file if they don't match what's in there.

Patch the Driver to be the right one for your JTAG device:

`sudo patch -p0 < ~/Desktop/Info.plist.patch`

Unload the driver:

`sudo kextunload /System/Library/Extensions/FTDIUSBSerialDriver.kext`

Re-load the driver:

`sudo kextload /System/Library/Extensions/FTDIUSBSerialDriver.kext`

Find your device name in `/dev`

Then load the terminal emulation from Terminal using `screen`:

some examples:
							
`screen /dev/tty.usbserial-FTWKUEYAB 115200`

`screen /dev/tty.usbserial-FTXOUTI5 115200`

*note that the FTWKUEYAB part may be different with your JTAG module*

## Yosemite Notes

The FTDI drivers are not authorized.

You have to put your Mac into developer mode, where it won't check for signing authorization from any driver
`sudo nvram boot-args="kext-dev-mode=1"`

http://www.esthermofet.com/?p=1509