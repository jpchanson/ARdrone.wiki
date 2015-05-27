#TODO
* create Model package
* move Drone.DroneController.Location to Model

#Model
The Model consists of the Hardware interaction code as well as the code for working out the location of the drone.  
* Drone.Hardware.* - The hardware interaction code: SensorManager, AT_Command_Reciever
* Drone.DroneController.Location - needs moving to another package
* Drone.DroneCommands.* - The [[Command Pattern|Controls]] classes used for [[controlling|Controls]] the drone.

#View
Contains all the code for displaying information to the user, there is currently a test [[GUI|GUI]] contained in Drone.View.BasicSwingView, as well as an View Interface to standardise the usage of views.

#Controller
Contains the code responsible for controlling the behaviour of the drone on a macroscopic level. It includes an AutoPilot([[Drone.DroneController.AutoPilot.AutoPilot|AutoPilot]]) class  which can move the drone to a target coordinate.

Any controller code should be added in this package.