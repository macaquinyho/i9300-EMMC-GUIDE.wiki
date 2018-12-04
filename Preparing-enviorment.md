First of all you need to have: 

* a micro sd card if you have a **type 1 or 3** brick (minimum 1GB) 

* a linux-based distro - debian based recommended like Ubuntu 18.04 (a VM works also)

Follow this instructions when you have the stuff listed above:

* Install these packages :

  `sudo apt install python3 python3-libusb1 libusb-1.0-0 gcc-arm-none-eabi binutils-arm-none-eabi build-essential`

* Download this repo as zip and extract it to your home folder.

* Run this command inside it: `make -C shellcode`

Then [download](https://mega.nz/#!L0Z1EAII!Q-xYAevmKMALgI73bZeW44Fzrstbgs7A-1_5QwCf9XM) a good EMMC firmware (also refeered as 0xf7)(bad is 0xf1).
