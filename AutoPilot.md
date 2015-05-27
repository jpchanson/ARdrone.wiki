The Drone.DroneController.Autopilot package contains a GOF state pattern that acts as an autopilot of sorts. AutoPilot.java is the context class, i.e. the class that changes its behaviour depending on the state. The Concrete States define how it behaves at any given point, and the AutoPilotState.java is the State Interface.

![state UML](http://upload.wikimedia.org/wikipedia/commons/9/90/State_Design_Pattern_UML_Class_Diagram.png)

#Context
AutoPilot.java is the context class in this state pattern

#States

##AutoPilotState

##ThinkingState


##AdjustXState


##AdjustYState


##AdjustZState


#Flow Of Execution