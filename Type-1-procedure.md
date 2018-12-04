First of all you need to have a linux-based distro - debian based recommended like Ubuntu 18.04 (a VM works also)
* Then install these packages :

`sudo apt install python3 python3-libusb1 libusb-1.0-0 gcc-arm-none-eabi binutils-arm-none-eabi build-essential`

* Then go to his github repo https://github.com/oranav/i9300_emmc_toolbox and download the repo as zip and extract it to your home directory. 

* Then run this command inside it: 
make -C shellcode
