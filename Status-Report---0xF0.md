In reaction to a configuration change the PSVR will send the 0xF0 report.

     f0 00 aa 10 55 16 00 00 00 ff 00 00 12 00 00 00 00 00 00 00

                                         ** ?
                                       * VR mode (1 vr, 0 cine)
                                ** ?
                    ** Vol (00..32)
                 ** Status Bit field
                      80 - ?? Seen in USB logs...  
                      40 - HDCP?
                      20 - Mute active (chord button)
                      10 - Headphones connected
                      08
                      04 - Cinematic mode
                      02 - Headset Worn
                      01 - Power On