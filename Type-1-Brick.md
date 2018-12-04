Plug your microsd card to your linux computer

Run the following commands and replace YOURMICROSD with your microsd’s mountpoint (you can view it with gparted)

`$ cd sdcard`

`$ ./create_recovery_sdcard.py -o recovery_sdcard.bin -s sboot.bin`

`$ dd if=recovery_sdcard.bin of=YOURMICROSD`

`$ sync`

Now we have to enter download mode:

1. Insert the SD card to your device, insert the battery, press power+volume down+home buttons for approx. 2-3 seconds, release all of them and press the volume up button once. You might see some funky stuff on the phone's screen -- just ignore it.

2. Press power+volume down+home buttons for approx. 2-3 seconds, release all of them and press the volume up button once.

3. Run the following command in order to low-level format the eMMC and install the new firmware: `exploit/sboot_exploit.py --shellcode shellcode/write_fw.bin -e 0xf7.bin`

4. Your device no longer has sboot installed in its boot partition, so you must prepare a recovery SD card with sboot XXELLA if not already done before. Insert it into your device and boot into download mode as usual (you'll see nothing on screen, but device will show under lsusb).