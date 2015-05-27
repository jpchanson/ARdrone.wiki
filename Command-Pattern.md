The Drone.DroneCommands.* follows a classic GOF Command Pattern, with one exception; the execute() method of the commands takes a parameter, time(in millis). This allows the Invoker to set a sequence number for the individual commands being sent.

![Command UML](http://upload.wikimedia.org/wikipedia/commons/5/52/Command_design_pattern.png)

The rough gist of the command pattern is the following: The "Command Interface" defines a common type for the "concrete commands", this allows them to be passed and stored in the "Invoker" by the "Client" which then calls _invoker.execute(time t)_ to execute the command stored in the invoker. The "Concrete Commands" act upon the "Reciever" to actually fulfill their task, i.e. the "Receiver" is the actual hardware interaction point.

All command pattern code can be found in the Drone.DroneCommands package.

#Client 
The Client([[code docs |http://jpchanson.github.io/ARdrone/docs/html/class_drone_1_1_drone_commands_1_1_a_t___command___manager.html]]) in this instance is the AT_Command_Manager as described in [[Controls|Controls]] it is the point of contact for any user wishing to give the drone any kind of command. it does this by keeping a local copy of all the concrete commands as well as an instance of the invoker. In order to execute a command it stores the command in the invoker with something like: 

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
The invoker is responsible for storing and executing the commands passed to it via the setCommand() method using its own execute() method. In our case it is also responsible for providing the concrete commands with the 

#Reciever


#Command Interface


#Concrete Commands
([[for more info see specifications|Parrot AR Drone 2.0]])