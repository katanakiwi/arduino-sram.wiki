EEPROM non-erase:
Set the high fuse bit #3 to low.
For default settings this means the following change:
`high_fuses=0xD6` 
to 
`high_fuses=0xDE`. Requires recompilation of bootloader.  
Calculations of fusebits via http://www.engbedded.com/fusecalc/  
documentation https://www.allaboutcircuits.com/projects/atmega328p-fuse-bits-and-an-external-crystal-oscillator/
  
<EEPROM.h>: https://www.microchip.com/webdoc/AVRLibcReferenceManual/group__avr__eeprom.html

https://www.arduino.cc/en/Tutorial/ArduinoISP  
https://www.arduino.cc/en/Hacking/Bootloader  
https://github.com/arduino/ArduinoCore-avr

compile error optiboot: https://github.com/Optiboot/optiboot/commit/31cd92f1c9869f2ee9c383ea4476ef77a02fe8bd

optiboot_flash (EEPROM SUPPORT)  
https://github.com/MCUdude/optiboot_flash/blob/master/optiboot_flash.c