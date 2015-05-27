The Drone.DroneCommands.* follows a classic GOF Command Pattern, with one exception; the execute() method of the commands takes a parameter, time(in millis). This allows the Invoker to set a sequence number for the individual commands being sent.

![Command UML](http://upload.wikimedia.org/wikipedia/commons/5/52/Command_design_pattern.png)

The rough gist of the command pattern is the following: The "Command Interface" defines a common type for the "concrete commands", this allows them to be passed and stored in the "Invoker" by the "Client" which then calls _invoker.execute(time t)_ to execute the command stored in the invoker. The "Concrete Commands" act upon the "Reciever" to actually fulfill their task, i.e. the "Receiver" is the actual hardware interaction point.

All command pattern code can be found in the Drone.DroneCommands package(except for the reciever which is in Drone.Hardware.ATReciever).

#Client 
The Client([[code |http://jpchanson.github.io/ARdrone/docs/html/class_drone_1_1_drone_commands_1_1_a_t___command___manager.html]]) in this instance is the AT_Command_Manager as described in [[Controls|Controls]] it is the point of contact for any user wishing to give the drone any kind of command. it does this by keeping a local copy of all the concrete commands as well as an instance of the invoker. In order to execute a command it stores the command in the invoker with something like: 

```java 
invoker.setCommand(backward) 
```

And executes it with:

```java
invoker.execute()
```

for the commands takeoff, land and hover that are absolute commands(see Concrete Commands) and take no arguments this is pretty much all it does, however movement commands execute for 30ms at a time and so are wrapped in a while loop and a time value is passed into the method as a 
parameter.

#Invoker
The invoker([[code |https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneCommands/ATInvoker.java]]) is responsible for storing and executing the commands passed to it via the setCommand() method using its own execute() method. In our case it is also responsible for providing the concrete commands with a sequence number(starting at 1 from the moment the invoker is instanciated).

#Reciever
This is the actual code([[code |https://github.com/jpchanson/ARdrone/blob/master/src/Drone/Hardware/ATReciever.java]]) that interfaces with the drone, it is controlled by the concrete commands ONLY, and takes care of the nuts and bolts of actually getting the drone to do what is requested of it.

#Command Interface
The Command Interface([[code |https://github.com/jpchanson/ARdrone/blob/master/src/Drone/DroneCommands/ATCommand.java]]) defines a common interface that all concrete commands should adhere to. It specifies that each concrete command should have an execute() method, and thats it.

#Concrete Commands
The concrete commands encapsulate the data(AT command and arguments) needed by the receiver to perform a specific action(hover, move forward, etc) they take an integer parameter which represents the sequence number(provided by the invoker). When instantiating a concrete command it must be passed an InetAddress and a DatagramSocket (provided by the client)  

| Concrete Command | AT Command (let sequence No = 314)|
|:----------------:|:---------------------------------:|
| Cmnd_TakeOff     | AT*REF=314,290718208              |
| Cmnd_AutoLand    | AT*REF=314,290717696              |
| Cmnd_Hover       | AT*PCMD=314,1,0,0,0,0             |
| Cmnd_MoveLeft    | AT*PCMD=314,1,-1.0f,0,0,0         |
| Cmnd_MoveRight   | AT*PCMD=314,1, 1.0f,0,0,0         |
| Cmnd_MoveForward | AT*PCMD=314,1,0,-1.0f,0,0         |
| Cmnd_MoveBackward| AT*PCMD=314,1,0, 1.0f,0,0         |
| Cmnd_MoveUp      | AT*PCMD=314,1,0,0, 1.0f,0         |
| Cmnd_MoveDown    | AT*PCMD=314,1,0,0,-1.0f,0         |
| Cmnd_TurnLeft    | AT*PCMD=314,1,0,0,0,-1.0f         |
| Cmnd_TurnRight   | AT*PCMD=314,1,0,0,0, 1.0f         |

__NB//__ it is worth noting that in the above table, where you see a floating point number, this value is actually a 32bit signed int representation of an ieee 754 single precision floating point value.
([[for more info see specifications|Parrot AR Drone 2.0]])