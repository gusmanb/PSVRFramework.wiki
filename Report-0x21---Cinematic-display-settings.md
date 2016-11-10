Report 0x21 configures the cinematic mode settings:

* 00: byte, unknown, presumes bit-field
* 01: byte, screen size, range from 26 to 80
* 02: byte, screen distance, range from 20 to 50
* 03: byte?, unknown, range from 0 to 41
* 04: byte?, unknown
* 05: byte?, unknown
* 06: byte?, unknown
* 07: byte?, unknown
* 08: byte?, unknown
* 09: byte?, unknown
* 0A: byte, brightness, range from 0 to 32
* 0B: byte, mic feedback (sidetone), range from 0 (mute) to 5 (max)
* 0C: byte? unknown, max value 4
* 0D: byte? unknown, max value 2
* 0E: byte, unknown, max value 1
* 0F: byte? unknown

(max values are inferred from https://github.com/gusmanb/PSVRFramework/issues/23, in which the PSVR will return an error report if 'illegal' values are set)

## VR Mode
In VR mode is it noted that setting Byte 0x0E will cause the headset and Social Screen to 'resync', showing a cirle of dots for a short time. It is unknown what is changing.