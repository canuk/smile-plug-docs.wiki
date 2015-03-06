**Accessing USB microSD card Reader in Virtual Box under OSX**

[Download the VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads)

* Install the Extension Pack
* plug the USB drive into your computer (host)
* open the settings on the virtual machine
* choose the Ports tab
* USB sub-tab
* Check 'enable USB controller' and 'enable USB 2.0 (EHCI) Controller
* click the usb+ icon under the filters area and add the USB card reader (On my machine it was just called USB Reader 100)
* hit OK

Boot your Virtual Machine, and the USB card reader should be recognized. (You may have to manually mount it)

TIP: An easy way to see the storage devices attached to your computer and what their names are is to use GParted.

**Accessing a Shared Folder**

[See this website](http://www.valibuk.net/2009/03/accessing-mac-os-x-harddrive-from-ubuntu-in-virtualbox-via-shared-folders/)

Essentially: 

1. Choose in the VitualBox’s menu: Devices -> Shared Folders...
2. Click on the Add new shared folder button.
3. Choose a Folder Path - a folder on your Mac harddrive, e.g. `/Users/username/Downloads`.
4. Choose a Folder Name - a name that identifies this shared folder in Ubuntu (as a host system), e.g. `Downloads`.
5. Select Make Permanent - if you would like to persist this shared folder definition.
6. Click on OK.
7. Click OK to close the list of shared folders.

**Mount Shared Folder**

Mount the created shared folder into a folder with permissions for your user. 

Open a Terminal window on in your linux virtual box and:

Create a folder where will be the shared folder mounted. (Skip this step if have already a folder for this.)
e.g. (in /~)

`mkdir Mac`

Get your user uid:

`id`
The result will be something like:

    uid=1000(ondrej)gid=1000(ondrej)groups=4(adm),20(dialout),24(cdrom),46(plugdev),112(lpadmin),119(admin),120(sambashare),1000(ondrej)

so uid of this user is `1000`.

Mount the shared folder SHARED_FOLDER_NAME into folder MOUNTED_FOLDER with ownership for user with uid USER_ID as root:
`sudo mount -t vboxsf -o uid=USER_ID SHARED_FOLDER_NAME MOUNTED_FOLDER`

ex: `sudo mount -t vboxsf -o uid=1000 Downloads ~/Mac`

Specifying the `uid` parameter enables writing to the shared folder for your user.