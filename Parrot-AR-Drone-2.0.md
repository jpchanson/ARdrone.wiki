#Introduction
This page is dedicated to Low level information about the Parrot AR Drone 2.0.

#Hardware Specification
##System
* 1GHz 32 bit ARM Cortex A8 processor with 800MHz video DSP TMS320DMC64x
* 1Gbit DDR2 RAM at 200MHz
* USB 2.0 high speed for extensions
* Linux 2.6.32
* Wi-Fi b,g,n

##Sensors
###Movement
* 3 axis gyroscope 2000°/second precision
* 3 axis accelerometer +/- 50mg precision
* 3 axis magnetometer 6° precision

###Camera
* HD Camera. 720p 30fps (forward facing)
* Wide angle lens : 92° diagonal
* H264 encoding base profile
* 60 fps vertical QVGA camera(ground facing)

###Other
* Pressure sensor +/- 10 Pa precision
* Ultrasound sensors for ground altitude measurement

##Communication

##Motors
* 4 brushless inrunner motors. 14.5W 28,500 RPM
* 1/8.75 propeller reductor gears
* 8 MIPS AVR CPU per motor controller
* Fully reprogrammable motor controller
* Water resistant motor’s electronic controller

##Battery
* 3 elements 1000 mA/H LiPo rechargeable battery (Autonomy: 12 minutes)


#Software Interface
The drone operates as a mini wifi AP/router, in order to send commands to the drone the users Computer must be connected to the drone's network, from there one can send AT Commands to certain UDP ports and the drone will respond to them

##UDP ports
The following ports are used for the specified purposes:

| Port Number | Port Type | Use  |
| ----------- | :-------: | :--: |
| 5554        | UDP       | Nav Data sent from drone on this port  |
| 5555        | TCP       | Video streamed from the drone on this port |
| 5556        | UDP       | AT Commands sent to drone on this port |
| 5559        | TCP       | Control Port, for critical data |

##AT Commands

#Notes