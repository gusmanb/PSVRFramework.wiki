# EDIDs 
The EDID system communicates to the PC what screen sizes that it supports, this has been standards since the CRT days - where sending a wrong screen size (vertical/horizontal refresh rate could actually kill a monitor)! For HDMI (and VGA) the EDIDs are read via I2C, normally out of an EEPROM in the device.

The PSVR returns this binary:
> 00 ff ff ff ff ff ff 00 4d d9 03 b4 01 01 01 01
> 30 18 01 03 80 10 09 78 0a 3d a5 a9 56 3d b6 22
> 0c 50 54 20 00 00 d1 c0 01 01 01 01 01 01 01 01
> 01 01 01 01 01 01 02 3a 80 18 71 38 2d 40 58 2c
> 45 00 a0 5a 00 00 00 1e d6 09 80 a0 20 e0 2d 10
> 10 60 a2 00 a0 5a 00 00 00 18 00 00 00 fc 00 53
> 43 45 49 20 48 4d 44 20 2a 30 38 0a 00 00 00 fd
> 00 17 3d 1a 44 0f 00 0a 20 20 20 20 20 20 01 d0
> 02 03 25 f0 4c 90 1f 05 14 20 04 13 02 03 11 12
> 01 23 09 07 07 83 01 00 00 68 03 0c 00 21 00 00
> 1e 0f e2 00 6a 00 00 00 00 00 00 00 00 00 00 00
> [and lots more zeros]

This is decoded as this...

The EDID reported, however, appears to change when an external display is connected to the PSVR. Most noticably here, when the AC-3 decoder in my TV is advertised. I am assuming that this is because the TV support ARC (Audio >Return Channel).
>  Audio data block
>    AC-3, max channels 5
>    Supported sample rates (kHz): 48 44.1 32
>    Maximum bit rate: 56 kHz
>    Linear PCM, max channels 1
>    Supported sample rates (kHz): 48 44.1 32
>    Supported sample sizes (bits): 24 20 16

With another display attached I get another slightly different response.

# Hey, where's the 90Hz mode?
Good questions, come back here when you find out and explain it to use all ;-)


