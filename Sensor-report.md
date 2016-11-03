##Six axis sensor model BMI055
* Accelerometer configured at  ± 2g 1024 LSB/g
* Gyroscope configured at 131.2f ± 250°/s: 131.2 LSB/°/s (need confirmation)
* Accelerometer data is raw data from the sensor, it must be displaced 4 bits to the right preserving sign

##These are the sensor report fields:
* 00: byte, Button status mask, b0 = unknwon, b1 = volume down, b2 = volume up, b3 = mute
* 01: byte, Unknown
* 02: byte, Volume, 0 to 50
* 08: byte, Status mask
*       b0 = Worn 
*       b1 = Display on
*       b2 = Unknown
*       b3 = Mute
*       b4 = Earphone
*       b5 = Unknown
*       b6 = Unknown
*       b7 = Unknown

---First sensor group---

* 18: short, Sensor 1 group sequence

-Gyroscope 1

* 20: short, Yaw
* 22: short, Pitch
* 24: short, Roll

-Accelerometer 1

* 26: short, X axis //It's the X value of the sensor, but it's mounted rotated on the headset
* 28: short, Y axis //Corrected
* 30: short, Z axis
* 32: short?, Unknown

---Second sensor group---

* 34: short, Sensor 2 group sequence

-Gyroscope 2

* 36: short, Yaw
* 38: short, Pitch
* 40: short, Roll

-Accelerometer 2

* 42: short, X axis //Corrected
* 44: short, Y axis //Corrected
* 46: short, Z axis //Corrected
* 47: byte, Unknown

--General data--

* 48: byte, Calibration status? 255 = boot, 0-3 calibrating? 4 = calibrated, maybe a bit mask with sensor status? (0 bad, 1 good)?
* 49: byte, Sensors ready
* 50: byte?, Unknown
* 51: byte?, Unknown
* 52: byte?, Unknown
* 53: byte, Voltage reference? starts in 0 and suddenly jumps to 3
* 54: byte, Voltage value? starts on 0, ranges very fast to 255, when switched from VR to Cinematic and back varies between 255 and 254 and sometimes oscillates between them
* 55: short, Infrared headset sensor, 0 to 1023, used to measure distance between the face/head and visor
* 57: byte?, Unknown
* 58: byte?, Unknown
* 59: byte?, Unknown
* 60: byte?, Unknown
* 61: byte?, Unknown
* 62: byte?, Unknown
* 63: byte, Packet sequence

