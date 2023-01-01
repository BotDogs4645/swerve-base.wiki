## JoystickAxisAIO
#### What is it?
A custom take on taking values from an axis. I have added a few features to the class to make it a bit more useful in pretty much every scenario.

### How do I use it?
Use the new ```getAxis(JoystickAxisID id)``` method that stems from ControllerAIO. You can use any one of the axises present in the JoystickAxisID enum. Very similar to the way to get Joystick buttons. These enums are universal, and can be used on any controller.    
![image](https://user-images.githubusercontent.com/93739747/209422239-05834d73-fbf7-4e66-9a25-7c4c0e6d37c1.png)    
___
### Constructors
There are different constructors for this class, but they should all stem from an instance of a ```ControllerAIO``` class. All are listed below:
1. ```JoystickAxisAIO joyx = controller.getAxis(JoystickAxisID id)```: This constructor is to just simply get the axis with no filters. The deadzone is zero, and the line function is linear.
2. ```JoystickAxisAIO joyx = controller.getAxis(JoystickAxisID id, LineFunction line_function)```: This asks to get the axis with a line function attached. The line function is automatically applied when you use ```getValue()``` on an ```JoystickAxisAIO``` object. 
3. ```JoystickAxisAIO joyx = controller.getAxis(JoystickAxisID id, double deadzone)```: This asks to get the axis with a deadzone. If the joystick IN is not beyond the deadzone value in either negative or positive values, then the value is automatically set to zero. This is only required for joysticks that have some sort of ghosting and cause inputs without touching the axis' joycon.
4. ```JoystickAxisAIO joyx = controller.getAxis(JoystickAxisID id, LineFunction line_function, double deadzone)```: Asks to get an axis with a line function and a deadzone.    

### LineFunctions
![image](https://user-images.githubusercontent.com/93739747/209425639-e5012916-c17b-4a95-82b6-ad5d7195df90.png)    
These are line functions. The In variable represents the actual joystick input, and then it is put through the selected equation. The output, the y, is then actually used as the axis' value. They actually look like this, graphed in Desmos:    
![image](https://user-images.githubusercontent.com/93739747/209425647-626288bd-8038-41cf-b33c-5110f9c2d638.png)    
You'll notice that as you go along the equations, you will will get a gentler and gentler curve until you hit cubic. Anything larger than a cubic leading polynomial will result in lines that are simply too gentle. The 3 values in the middle, named aggressive, intermediate and gentle, are probably going to be in that range that a driver will want.