# How to access sensor data
The sensor data is managed by the SensorManager(Drone.Hardware.SensorManager), it provides methods to retrieve various sensor values. Most of the get methods of the SensorManager are static, so you only need to have one instance in any program. the following snippet is an example of how to get the current X-velocity:  

```java
SensorManager mySensorManager = new SensorManager();
mySensorManager.getXvelocity();
```

If you need access directly to the SensorManager object once it has been created you can use the  get instance method:

```java
SensorManager sensorManagerInstance = mySensorManager.getInstance();
```

The SensorManager class is really just a facade for the NavData class located in workspace.ARdroneNavData.NavData. However the NavData class, like the rest of the classes in the workspace package are uncommented, very dense and poorly designed(), So this wrapper makes it easier to get hold of the sensor data. Ultimately the idea is to understand what is going on in that class and make a nicer, simpler way to access the data.

__NB//__ Until you initialise a SensorManager object, all values returned from get.....() methods will be ZERO.

#Location
__TODO__ move location to the Model(MVC)
The Location(Drone.DroneController.Location) class (oddly enough), gives you access to the Methods that update your location, get your location, Velocity and allow you to centre the world.

##X,Y & Z Coordinates
The Location class uses the updateLocation() method to update its location, for accurate results this must be done frequently as it works out the drones location from the current x,y,z velocities and the previous x,y,z, velocities using the SUVAT equations of motion, specifically: S = 1/2(u+v)t. The values returned from the getX() getY() getZ() methods are floating point values.

##X,Y & Z Velocities
The Location object also allows you to retrieve the X,Y and Z velocities in the form of a Coordinate Object which itself provides get methods for these values.

##Usage
below is some pseudocode hopefully explaining how to use the Location object:
```
Input) target X coord

1)Repeat
2)   updateLocation
3)   move in X direction
4)until measured X coord = target X coord

Output) the drone is at the target
```

##Centre world
the centerWorld() method sets the current X,Y and Z coordinates to (0,0,0), this can be used for initialising the drones location or for intermediary calculations depending on what your needs are. 