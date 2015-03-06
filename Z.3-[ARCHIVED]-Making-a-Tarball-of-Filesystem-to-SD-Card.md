###To create an Image of your SD Card

load its SD card onto a Linux box and make a new image with: 

`tar -cvfzp image.tar /[path to SD card]/*`

This way you can share the image. 

`mkdir smile_plug_image`

	tar -xvmf smile_plug_image_1.tar --exclude '/usr/share/nginx/khan/*' --exclude '/usr/share/nginx/ck12/*' --exclude '/usr/share/nginx/gutenberg/*' --exclude '/usr/share/kiwix/*' -C smile_plug_image