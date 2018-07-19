EEPROM non-erase:
Set the high fuse bit #3 to low.
For default settings this means the following change:
`high_fuses=0xD6` 
to 
`high_fuses=0xDE`. Requires recompilation of bootloader.
