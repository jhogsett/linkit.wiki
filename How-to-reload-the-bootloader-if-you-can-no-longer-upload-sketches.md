I ran into an issue where a sketch I uploaded somehow trashed the boot loader, even though the program is using < 60% of the available flash memory, and I'm under the RAM limit (though just barely).

The instructions on this page worked for me: https://labs.mediatek.com/site/global/developer_tools/mediatek_linkit_smart_7688/training_docs/arduino/duo_update_arduino_bootloader/index.gsp

We needed to fix two Linkits and only one had the original OpenWrt one it (the other had Nerves/Elixir/Erlang). We found both procedures successful.

You only need the bootloader if you intend to program the Arduino via the direct USB connection. Typically the Arudino IDE shows the board via IP address in the Port menu and you can program it over WiFi.

----

I found the .hex file needed here:

/Users/jerryhogsett/Library/Arduino15/packages/LinkIt/hardware/avr/0.1.7/bootloaders/caterina
/Caterina-smart7688.hex

----

I wrote this script to quickly reflash the bootloader in OpenWrt when I need it:

```bash
!/bin/sh

avrdude -p m32u4 -c linuxgpio -v -e -U flash:w:Caterina-smart7688.hex -U lock:w:0x0f:m 
```
