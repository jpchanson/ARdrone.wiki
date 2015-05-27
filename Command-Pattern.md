The Drone.DroneCommands.* follows a classic GOF Command Pattern, with one exception; the execute() method of the commands takes a parameter, time(in millis). This allows the Invoker to set a sequence number for the individual commands being sent.

![Command UML](http://upload.wikimedia.org/wikipedia/commons/5/52/Command_design_pattern.png)

The rough gist of the command pattern is the following: The "Command Interface" defines a common type for the "concrete commands", this allows them to be passed and stored in the "Invoker" by the "Client" which then calls _invoker.execute(time t)_ to execute the command stored in the invoker. The "Concrete Commands" act upon the "Reciever" to actually fulfill their task, i.e. the "Receiver" is the actual hardware interaction point.

#Client
The Client in this

#Invoker


#Reciever


#Command Interface


#Concrete Commands