#How to move the drone
##AutoPilot
The AutoPilot([[Drone.DroneController.AutoPilot.AutoPilot|AutoPilot]]) allows you to move to a specific set of coordinates relative to the center of the "world" (Location.centerWorld...see [[Sensors|Sensors]]). To initialise the AutoPilot it must be constructed using a Location object and a CommandManager object. In order to move the drone to the target coords you can something like the following:  

```java
myLocation = new Location(); //or some other location instance
myCommandManager = new CommandManager(); //or some other CommandManager instance

float x = some value in meters;
float y = some value in meters;
float z = some value in meters;

Coordinates myTarget = new Coordinates(x,y,z);

AutoPilot myAutoPilot = new AutoPilot(myLocation, myCommandManager);
myAutoPilot.moveToTarget(myTarget);
```

##CommandManager
The CommandManager(Drone.DroneCommands.CommandManager) class is responsible for the interaction between the user and the hardware. It provides methods to let you execute basic commands for a specified period of time, i.e. `backward(1000)`would move the drone backwards for 1 second. This class is the context class for a GOF [[command pattern|Command Pattern]] that controls the nuts and bolts of sending the drone commands.

```java
CommandManager myCommandManager = new CommandManager();

myCommandManager.backward(1000);
myCommandManager.forward(500);
myCommandManager.left(100);
```

The above instanciates a new CommandManager and then instructs it to move the drone backwards for 1 second, forward for half a second and lastly left for 0.1 second.