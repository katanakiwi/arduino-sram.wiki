EEPROM non-erase:
Set low_fuse bit #3 to low.
For default settings this means the following change:
```
uno2.bootloader.low_fuses=0xFF
uno2.bootloader.high_fuses=0xD6
uno2.bootloader.extended_fuses=0xFD
```
to  
```
uno2.bootloader.low_fuses=0xFF
uno2.bootloader.high_fuses=0xD**E**
uno2.bootloader.extended_fuses=0xFD 
``` 