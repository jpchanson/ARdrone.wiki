#Introduction
This page is dedicated to Low level information about the Parrot AR Drone 2.0. It has been collated from a variety of sources both official Parrot docs as well as other unofficial sources.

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

##Ports
The following ports are used for the specified purposes:

| Port Number | Port Type | Use  |
| ----------- | :-------: | :--: |
| 5554        | UDP       | Nav Data sent from drone on this port  |
| 5555        | TCP       | Video streamed from the drone on this port |
| 5556        | UDP       | AT Commands sent to drone on this port |
| 5559        | TCP       | Control Port, for critical data |

###NavData
Information about the drone (like its status,  its position, speed, engine rotation speed,  etc.),called navdata, are sent by the drone to its client on UDP port 5554. These navdata also include tags detection information that can be used to create augmented reality games.  They are sent approximatively 15 times per second in demo mode, and 200 times per second in full (debug)mode.

###Video
A video stream is sent by the AR.Drone to the client device on port 5555 (UDP for AR.Drone1.0 , TCP for AR.Drone 2.0 ). Images from this video stream can be decoded using the codec included in this SDK. 

###AT Commands
Controlling and configuring the drone is done by sending AT commands on UDP port 5556.The  transmission  latency  of  the  control  commands  is  critical  to  the  user  experience.   Those commands are to be sent on a regular basis (usually 30 times per second).

###Control 
A fourth communication channel, called control port, can be established on TCP port 5559 to transfer critical data, by opposition to the other data that can be lost with no dangerous effect.It is used to retrieve configuration data, and to acknowledge important information such as the sending of configuration information.

##AT Commands
The commands sent to the drone are formatted in the following way:  
`<AT Command>=<sequence No>,<argument1>,<argument2>,...<argumentN>`

|  AT Command   | Arguments  | Description |
|:-------------:|:----------:|:-----------:|
| AT*REF        | input      |Takeoff, Landing and Emergency stop commands|
| AT*PCMD       | flag, roll, pitch, gaz, yaw | general movement|
| AT*PCMD_MAG   | flag, roll, pitch, gaz, yaw, psi, psi accuracy|general movement with absolute control support|
| AT*FTRIM      | N/A        |Sets the reference for the horizontal plane (must beon ground)|
| AT*CONFIG     | Key value  |Configuration of the AR.Drone 2.0|
| AT*CONFIG_IDS | Session, User, Application ID's|Identifiers for AT*CONFIG commands|
| AT*COMWDG     | N/A|Reset the communication watchdog|
| AT*CALIB      | Device Number|Ask   the   drone   to   calibrate   the   magnetometer(must be flying)|

The most commonly used commands will be those starting `AT*PCMD` as these are the general movement commands. These, specifically, are of the form:  
`AT*PCMD=seq,1,0,0,0,0`  
* where `seq` is the (total number of commands up to this point)+1
* everything after `seq` are the arguments:
  * The first argument is the progressive command flag 1=on 0=off, in range[-1,1]
  * The second argument is the tilt value, -ve=left, +ve=right, in range[-1,1]
  * The third argument is the pitch value, -ve=nose down, +ve=nose up, in range[-1,1]
  * The fourth argument is the vertical speed(gaz), -ve=down, +ve=up, in range[-1,1]
  * The fifth argument is the angular spin(rotation), -ve=left spin, +ve=right spin, in range[-1,1].

So in the case of the above command it does nothing but hover. However by changing the arguments to appropriate values you can make the thing move more or less as you wish.

###Important  
* The values given in the arguments must be integer representations of floating point numbers, see my [[helper class|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/Helpers/IntToFloat.java]] for details.
* The value given for sequence must be greater than zero or else the command will not work.

#Notes
[[Parrot Developers Guide| https://github.com/jpchanson/ARdrone/blob/master/docs/ARdroneDevGuide.pdf]]
