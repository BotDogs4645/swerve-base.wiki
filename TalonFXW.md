## TalonFXW
#### What is it?
TalonFXW stands for TalonFX Wrapper. It is the BotDog's special talon class, which builds off WPI_TalonFX, the CTRE class to control CAN bus related Falcon 500s. Using this class simplifies some of the harder parts of programming a motor, like moving units to different types of units and applying gearing ratios.    

#### How do I use it?
TalonFXW requires one instance beforehand to be created. That class is the ```TalonFXWConfiguration``` class. This class is used to represent two things: the gearing of the motor and the diameter of the object being used in inches. The "object" could refer to a shaft, a wheel, etc. If calculations are needed for both a shaft and a wheel connected, there is a method to just grab the falcon shaft rotations after gearing, which you can then multiply by (pi * the object you need's diameter.) A TalonFXWConfiguration class can be shared across multiple Talon's. For example, if you are using TalonFXW for a drivetrain motor, you can create a TalonFXWConfiguration for drivetrain motors, and then use that for every single one. There are two constructors for TalonFXWConfiguration: 
1. ```TalonFXWConfiguration(double diameter)```: Which takes in only the diameter of the "object" that you want to measure. It assumes that the gearing is one, which is common place on things like shooters.
2. ```TalonFXWConfiguration(double diameter, double gearing)```: Takes in both the diameter of the "object," and the gearing    

After you create your TalonFXWConfiguration, you can create a ```TalonFXW.``` 