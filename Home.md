# Laboratory Report for BAE 305 Lab 8
# Lab 8-There's an App for That: App Development
By: Kynady Thomas and Natalie Cupples
# Introduction DONE
The goal of this lab was to learn a simple method of creating an "app" for mobile devices. App Inventor 2 was used to create the app. The app was created to remotely control for the SparkFun Robot car that we have been working on since Lab 5. In addition, the goal was to use Bluetooth modules in its simplest application to replace the USB wiring as the communications medium. 

# Materials DONE
* A computer capable of running Arduino IDE and chrome
* A smartphone running an Android OS with the MIT AI2 Companion app 
* RedBoard
* Ultrasonic sensor
* Two motors
* Motor Driver
* Battery pack
* An adaptor to connect the smartphone to the RedBoard
* An HC-05 Bluetooth UART Module

# Methods
## Assembly/Test Procedures
### Part 1-Assemble and test your robot
1. The robot was assembled by attaching the wheels to the motors used in lab 6. Figure 1 shows the assembled robot.

![IMG_1736](https://github.com/user-attachments/assets/81f5a192-dfac-46d6-8acc-961ed35e64a1) **_Figure 1: The assembled robot_**

2. We verified that the robot moves forward, backward, right, and left according to the commands sent by serial communications using the code from Lab 6 Part 2. The code is below:

`//the right motor will be controlled by the motor A pins on the motor driver`
`const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor`
`const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor`
`const int PWMA = 11;            //speed control pin on the motor driver for the right motor`

`//the left motor will be controlled by the motor B pins on the motor driver`
`const int PWMB = 10;           //speed control pin on the motor driver for the left motor`
`const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor`
`const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor`

`int switchPin = 7;             //switch to turn the robot on and off`
  
`//it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches`

`const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree`
`//it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees`

`//Note: these numbers will vary a little bit based on how you mount your motors, the friction of the`
`//surface that your driving on, and fluctuations in the power to the motors.`
`//You can change the driveTime and turnTime to make them more accurate`
`String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)`
`String Strspeed;               //the speed to travel at in each direction`
`int Intspeed;`
`/********************************************************************************/`
`void setup()`
`{`
  `pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped`

  `//set the motor control pins as outputs`
  `pinMode(AIN1, OUTPUT);`
  `pinMode(AIN2, OUTPUT);`
  `pinMode(PWMA, OUTPUT);`

  `pinMode(BIN1, OUTPUT);`
  `pinMode(BIN2, OUTPUT);`
  `pinMode(PWMB, OUTPUT);`

  `Serial.begin(9600);           //begin serial communication with the computer`

  `//prompt the user to enter a command`
  `Serial.println("Enter a direction followed by a speed of 100, 200, or 255.");`
  `Serial.println("f = forward, b = backward, r = turn right, l = turn left");`
  `Serial.println("Example command: f 100");`
`}`

`/********************************************************************************/`
`void loop()`
`{`
  `if (digitalRead(7) == LOW)`
  `{                                                     //if the switch is in the ON position`
    `if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard`
    `{`
      `botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space`
      `Strspeed = Serial.readStringUntil(' ');            // changed to speed ADDED`
                              `//read the characters in the command until you reach the second space`

      `//print the command that was just received in the serial monitor`
      `Serial.print(botDirection);`
      `Serial.print(" ");`
      `(Strspeed.toInt());`
      `Intspeed = Strspeed.toInt();`

      `if (botDirection == "f")                         //if the entered direction is forward`
      `{`
        `rightMotor(Intspeed);                                //drive the right wheel forward`
        `leftMotor(Intspeed);  `
        `delay (10000);`
        `rightMotor(0);                                  //turn the right motor off`
       `leftMotor(0);                                //drive the left wheel forward`
                                      `//turn the left motor off`
      `}`
      `else if (botDirection == "b")                    //if the entered direction is backward`
      `{`
        `rightMotor(-Intspeed);                               //drive the right wheel forward`
        `leftMotor(-Intspeed); `
        `delay (10000); `
        `rightMotor(0);                                  //turn the right motor off`
        `leftMotor(0);                               //drive the left wheel forward`
                   `//drive the motors long enough travel the entered distance`
      `}`
      `else if (botDirection == "r")                     //if the entered direction is right`
      `{`
        `rightMotor(-Intspeed);                               //drive the right wheel forward`
        `leftMotor(255);    `
        `delay (10000);`
        `rightMotor(0);                                  //turn the right motor off`
        `leftMotor(0);                              //drive the left wheel forward`
                   `//drive the motors long enough turn the entered distance`
                                `//turn the left motor off`
      `}`
      `else if (botDirection == "l")                   //if the entered direction is left`
      `{`
        `rightMotor(255);                                //drive the right wheel forward`
        `leftMotor(-Intspeed); `
        `delay (10000);`
        `rightMotor(0);                                  //turn the right motor off`
        `leftMotor(0);                                //drive the left wheel forward`
      `}`
    `}`
  `}`
  `else`
  `{`
    `rightMotor(0);                                  //turn the right motor off`
    `leftMotor(0);                                   //turn the left motor off`
  `}`
`}`

`/********************************************************************************/`
`void rightMotor(int motorSpeed)                       //function for driving the right motor`
`{`
  `if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)`
  `{`
    `digitalWrite(AIN1, HIGH);                         //set pin 1 to high`
    `digitalWrite(AIN2, LOW);                          //set pin 2 to low`
  `}`
  `else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)`
  `{`
    `digitalWrite(AIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(AIN2, HIGH);                         //set pin 2 to high`
  `}`
  `else                                                //if the motor should stop`
  `{`
    `digitalWrite(AIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(AIN2, LOW);                          //set pin 2 to low`
  `}`
  `analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed`
`}`

`/********************************************************************************/`
`void leftMotor(int motorSpeed)                        //function for driving the left motor`
`{`
  `if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)`
  `{`
    `digitalWrite(BIN1, HIGH);                         //set pin 1 to high`
    `digitalWrite(BIN2, LOW);                          //set pin 2 to low`
  `}`
  `else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)`
  `{`
    `digitalWrite(BIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(BIN2, HIGH);                         //set pin 2 to high`
  `}`
  `else                                                //if the motor should stop`
  `{`
    `digitalWrite(BIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(BIN2, LOW);                          //set pin 2 to low`
  `}`
  `analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed`
`}` `

3. Ensure that the battery pack located on the bottom of the robot is not touching the floor when the binder clip is attached.

### Part 2-Develop the App
1.Create an account and log in to App Inventor 2.
2. We created a new project and named it BAE 305-Lab 8.
3. In the Designer environment, insert one button to initialize serial communications, one label to display communication string received from the arduino. In addition, add as many user interface objects as needed to move the car forward, backward, left, and right and at a three different speeds. The layout screen is displayed in **_Figure 2_**.
4. From the Connectivity section, add a serial component. From the Sensors section, add a clock component.

![](https://media-hosting.imagekit.io/1296f2a2c2974c4d/Screenshot%202025-04-02%20at%207.44.13%E2%80%AFPM.png?Expires=1838245573&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=e3Z2xgkVx3SO-nqVVJfedvC~wqVgTKRwBhafFvP9SVls5vo5a0j6xayu7q0rHiviY9AG0f~OhbcKy7m7HgHf9yCypi6M7BCwj4PHgfP0iiXI3AcHofK22T9ts~LpH7247mOKCrtAxURKNj6Ym8ah14RKQ7PjN31PLOHBYQau2tbUcgZONG1PI0XvHAl1onQTkWTt8sVH8~rz67KpSmqyu56mtSpJGDTL1p8hzvDQTyJM8l4yviG2iNDricvk-zIRM0jAfbOFox6fXxTzY1mzulK3EZ23-897XvLNBzKmeQLTBFWVdOiw817zWsg~Md7Wbx8O0Antny61DV19ZEJ1Rg__)
**_Figure 2: The User Interface_**

5. Using the Blocks environment, add the blocks shown in the lab manual to establish the communications after clicking the serial communications button. 
6. Using the block "call _serialObject_.WriteSerial.data" and a "text" block to send the commands to the Redboard. What was built using the Blocks environment is shown in **_Figures 3 and 4_** ###########

![]( https://media-hosting.imagekit.io/059ad8330e31406d/Picture1.png?Expires=1838246080&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=UKZmqAGYX7Qu4cEt~lDxvSKHh2xGcKhJ0n~tCuoKZkUWISDp126BYCLg8OQEjzgg35rCwLnPwT0ZKlGRGaEXuEQ2ekn5KPp8vwQLnDVVVDirtAi9~asfkjHZy8xKm5Ybw8ONtMC~vGOdtP7~oNP78Lf9l9SAN2C2N9mjGqOhT9QrigkvmEl80GivuryVex7rGqf9Yclu8hEfqHBbmVGQjaPA4gRwAUiVV3GFStPdOQIiXU0JOlyJ-r3QAe4orgsluyrwJPZjeLPMWssbP8U138B8wIFYtEZKy505fMLGzT8X8Vlru9ZYNudyyl90j~VUtDAJJKSkoi9VqsMet6tYnw__)

7. Build the app and use the QR code to install it on the phone to test. Connect the battery pack and test your remote control. 

Unfortunately, we were only able to complete parts 1 and 2 of lab 8.


# Results

![Screenshot 2025-04-01 212708](https://github.com/user-attachments/assets/1ef1208c-61c6-468c-b8b0-247e6d30f1b8) **_Figure 3: Our app interface_**

![Screenshot 2025-03-26 165055](https://github.com/user-attachments/assets/b5f55910-fec9-4db4-a7f3-7c5c59aee156) **_Figure 4_**


![Screenshot 2025-03-26 165104](https://github.com/user-attachments/assets/8a1a04d3-395a-48d9-b34e-91c094befde5) **_Figure 5_**

![](https://media-hosting.imagekit.io/3f308bba3c1947f6/Screenshot%202025-04-02%20at%208.31.15%E2%80%AFPM.png?Expires=1838248590&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=pQ25eyen28w-xOArNhAIX14YFmBjW9Np38587xwx9E0hEVWs-LmuGMXHZPEJ1A5Labck~cehJKtoumcFZQw8KxThUlxmKEzfxcA0Ee5rFnS1n~w~ZQMm2UnnxZxiqI1BElU7IFBafQPVK6oMeRqY57j9yuQfFrWy0TImyiZ3wdkS0e6mazMb5jPMBKysZL9mpMOhmO9iIcZOMK9UibN6ABUR78I7~l-NjYez-UjY-zFPNWBE7OiOTQkcoFwnitMU8SFJDEzV2713w6mAV5W109jlmxRt0Ub7hVgzaY6Gg1u6n9UjLYA5pRbKKsgjtTFSOuK860Yi8nd7pX3NEY5nwA__) **_Figure 6: Our partially completed bluetooth app interface_**

Results: Data or outcome from the work. Should include:
Tables
Drawings
Pictures
Modified Schematics
Modified Code

# Discussion
**In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?**
We found that the minimum speed that will move the motors is 65.

# Conclusion
