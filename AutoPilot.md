The Drone.DroneController.Autopilot package contains a GOF state pattern that acts as an autopilot of sorts. AutoPilot.java is the context class, i.e. the class that changes its behaviour depending on the state. The Concrete States define how it behaves at any given point, and the AutoPilotState.java is the State Interface.

![state UML](http://upload.wikimedia.org/wikipedia/commons/9/90/State_Design_Pattern_UML_Class_Diagram.png)

#Context
AutoPilot.java([[code|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneController/AutoPilot/AutoPilot.java]]) is the context class in this state pattern it's behaviour changes depending on its state (see below). It has one public method, moveToTarget(Coordinates target) which is all the user will see. It also has the protected method setState(AutoPilotState state), which is the important one as far as the flow of execution is concerned. This method allows the AutoPilot to transition to a state chosen by the state object it currently has in its possession, i.e. it transitions to a different state depending on what state its in. This is allowed in java because protected variables are also accessible by classes in the same package.

For this reason, most of the local fields are also protected, allowing the various state objects to manipulate them while maintaining package based encapsulation. I know that this is a bit of a code smell, but as this is for a competition it is something i will come back to and make nice when i have the time.....ehem. 

#States
The states are where the actual behaviour of the AutoPilot class is encapsulated, the AutoPilot object starts in "ThinkingState" by default.

##AutoPilotState
This is the interface([[code|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneController/AutoPilot/AutoPilotState.java]]) defining the concrete states of the pattern, the only difference between this interface and the one in the diagram is that the handle() method of the diagram is called adjustAction(AutoPilot autopilot) in this implementation, it takes an AutoPilot object as a parameter ("this" when called from AutoPilot object) allowing it access to the protected fields contained within. The other public method it defines is the toString() method, this returns a string representation of what the state is/is doing (not really used so far).

##ThinkingState
This is the default state([[code|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneController/AutoPilot/ThinkingState.java]]) of the AutoPilot, it is responisble for identifying which state the autopilot should be in and transitioning to it. It does this through a 4 part conditional statement (if, else if, else if, else), and calculates which axes are off from the target coords. i.e. if the X coord is off from the target value, thinking state transitions to AdjustXState etc.

__NB//__ As a conditional statement is used there is a hierarchy to the selection, first it tests the X value, then the Y value, then the Z value. If none of these are off (+/- error value) then it prints "target reached" to the console and returns to its calling function.

##AdjustXState
This state([[code|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneController/AutoPilot/AdjustXState.java]]) uses another conditional statement to determine whether the X value is too positive or too negative (+/- Error value), if it is too positive it moves the drone in the negative X direction, and if it is too negative it moves the drone in the positive X direction.

However the movement is one unit long (i.e. 30ms or so), so after this movement has been completed the state transitions back to the ThinkingState and the process repeats until the X coord is within acceptable limits.

##AdjustYState
This adjusts the Y state([[code|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneController/AutoPilot/AdjustYState.java]]), in a more or less identical way to the above.

##AdjustZState
This adjusts the Z state([[code|https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneController/AutoPilot/AdjustYState.java]]), in a more or less identical way to the above.