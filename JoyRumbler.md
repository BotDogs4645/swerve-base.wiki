## JoyRumbler
#### What is it?
JoyRumbler is a custom event based rumbler. It can notify you of a specific set of events happening, or in certain set scenarios can rumble when something is accomplished. This allows an array of functionalities that are very useful to notifying drivers when things are ahppening in code.

### How do I use it?
To use it, you're going to want to call ```getRumbleController()``` on an instance of the ```ControllerAIO``` class. Here is the usage:    
```java
JoyRumbler rumbler = driver.getRumbleController(
   driver.getToggleBooleanSupplier(JoystickButtonID.kB, 1.0)
);
```
In this constructor, you have another call to driver, which is to get a ToggleBooleanSupplier. The way it reads the mute button is constantly at the beginning of every loop, and therefore it must be a toggle button to mute. The easiest way to accomplish that is by using the already created ToggleBooleanSupplier.
___
### Methods
Here are some of the actual methods that you can use with the JoyRumbler class.
- ```addRumbleScenario(BooleanSupplier suppl, RUMBLE_TYPE type)```: The first part is the actual supplier. When that supplier returns true, the RUMBLE_TYPE scenario will begin to play. The two RUMBLE_TYPEs include:
  - LEFT_SHAKER
  - RIGHT_SHAKER    

These two types of rumble play on the left and right sides of the joystick. For example, if you want to assign the Robot browning out, you might assign that booleansupplier to the left side. Now, when the left side rumbles, the driver knows that he's browning out and can let off the robot. This design can be tailored to allow essentially two very important booleans to be monitored at all times. Things that can be directly changed by the driver should be assigned. Things that require maintence and be displayed on shuffleboard but should NOT be added to a rumble. 
    
- ```removeRumbleScenario(BooleanSupplier suppl, RUMBLE_TYPE type)```: Removes a rumble supplier
- ```setSpecificRumble(BooleanSupplier suppl)```: This adds a specific rumble condition. It also disables what I call "analysis mode" which is what addRumbleScenario adds to. Therefore, there are two loop types: analysis mode and specific mode.    

In analysis mode, the controller will respond to every booleansupplier set with addRumbleScenario.    
In specific mode, you supply a booleansupplier. That is the ONLY booleansupplier that will be considered when rumble is activated or deactivated. Therefore, you can use it in scenarios where the Driver might not know when things are ready to go. For example, if a shooter has to rev up to speed and reach a certain threshold, then you can set the specific rumble to when that threshold has been reached, and the driver can then press the button to activate the indexer to index a ball to the shooter.
- ```disableSpecificRumble()```: Turns back on analysis mode and resets the specific rumble that was connected last.
