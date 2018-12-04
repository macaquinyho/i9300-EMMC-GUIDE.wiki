First of all you need to have: 

* a micro sd card (minimum 1GB) 

* a linux-based distro - debian based recommended like Ubuntu 18.04 (a VM works also)

Follow this instruction when you have the stuff listed above:

* Then install these packages :

  `sudo apt install python3 python3-libusb1 libusb-1.0-0 gcc-arm-none-eabi binutils-arm-none-eabi build-essential`

* Then download this repo as zip and extract it to your home folder.

* Then run this command inside it: 
`make -C shellcode`
