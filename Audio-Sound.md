The PSVR has a 3mm stereo jack for connecting headphones (audio buds provided in kit). There are volume up, volume down and mute buttons on the headset's chord. These operate independently of the PC/PS4, muting on headset will prevent audio data being sent to PC/PS4 (good news for you privacy advocates).

Part of the PU's function is to render 3D audio, which moves/tracks in the virtual space.

## HDMI Audio 
By default, the PSVR will play the audio from the HDMI interface through the headphones. This will be stereo from the PC, in Cinematic mode the location of the audio does not change as the headset is turned. When switched to VR Mode the audio from HDMI will be muted.

As noted in the EDID section, if the Social screen device supports AC-3 audio then this is advertised to the PC. It is currently unknown whether the PSVR will play audio decoded by the social screen, via the Audio Return Channel.

## USB Audio
Among the USB interfaces there are:

    INTERFACE 0: Vendor Specific - PS VR 3D Audio
    INTERFACE 1: Audio - PS VR Audio (Mic)
    INTERFACE 3: Audio - PS VR Audio Chat
    INTERFACE 6: Vendor Specific - PS VR H.264 (with audio??)

We have not located a control/trigger to make the USB Audio be output via the headphones, but it seems to be related to HDMI audio. If the HDMI input (to PU unit) is not stream audio, or the HDMI output is dis-connected, then the USB audio appears to stop. In addition if the unit is switched into VR mode, then USB audio also stops.

As inferred in the USB interface's name, the USB audio is intended for chat. It is not believed that it can be output to the Social Screen.

## 3D Audio
In VR Mode the Processing Unit renders 3D audio, and positions it in the sound scape. This audio is transfered via in USB in a propriatory format.
https://www.audiokinetic.com/products/wwise-vr/

## H.264
When the Social Screen is intended for co-op play, the PS4 sends a H.264 (compressed Video/Audio) via USB. It is presumed that H.264 is only output to the Social Screen, and it is unlikely to be supported as the wrapping/streaming technique is not known.

## Linux 
Linux can play and record to the device whilst in Cinematic mode, you can specify a card number rather than name (which causes errors). This audio is mixed together with the audio from the HDMI stream and output via the headset, but not to the 'Social Screen'.

    $ aplay -D "hw:CARD=1,DEV=0" --dump-hw-params -V stereo -c 2 -f S16_LE -r 48000 test.raw
    $ arecord -D "hw:1,0" -c 1 -f S16_LE -r 48000 -V mono temp.raw

The mixer ('$ alsamixer -c1') shows adjustable sliders for pcm and mic, these not to affect the sound at all.

The Mic output can be muted via the button on the chord-bump, this mutes at the headset (not at the PS4/PC end) which is a 'good thing' for privacy. The chord-bump also has Vol-Up and Vol-Down buttons, which again work at the headset end.

In VR Mode, the audio (both HDMI and USB) is muted to the headset. The social screen continues to play the HDMI audio. Mic recording from the headset (to USB) continues to function OK.

Normally in VR mode the PU would specially render sounds in a 3D landscape (as PS4 is not capable of this). It's probably unlikely that this will be supported on Linux as the format is propitiatory.