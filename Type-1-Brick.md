Plug your microsd card to your linux computer

Run the following commands and replace YOURMICROSD with your microsd’s mountpoint (you can view it with gparted)

`$ cd sdcard`

`$ ./create_recovery_sdcard.py -o recovery_sdcard.bin -s sboot.bin`

`$ dd if=recovery_sdcard.bin of=YOURMICROSD`

`$ sync`