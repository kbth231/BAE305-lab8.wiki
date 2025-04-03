# Laboratory Report for BAE 305 Lab 8
# Lab 8-There's an App for That: App Development
By: Kynady Thomas and Natalie Cupples

# Introduction
The goal of this lab was to learn a simple method of creating an "app" for mobile devices. App Inventor 2 was used to create the app. The app was created to remotely control for the SparkFun Robot car that we have been working on since Lab 5. In addition, the goal was to use Bluetooth modules in its simplest application to replace the USB wiring as the communications medium. 

# Materials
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

![IMG_1736](https://github.com/user-attachments/assets/81f5a192-dfac-46d6-8acc-961ed35e64a1) 

**_Figure 1: The assembled robot_**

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
3. In the Designer environment, insert one button to initialize serial communications, one label to display communication string received from the arduino. In addition, add as many user interface objects as needed to move the car forward, backward, left, and right and at a three different speeds. Our layout screen is displayed in **_Figure 5** in Results.
4. From the Connectivity section, add a serial component. From the Sensors section, add a clock component.

![](https://media-hosting.imagekit.io/1296f2a2c2974c4d/Screenshot%202025-04-02%20at%207.44.13%E2%80%AFPM.png?Expires=1838245573&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=e3Z2xgkVx3SO-nqVVJfedvC~wqVgTKRwBhafFvP9SVls5vo5a0j6xayu7q0rHiviY9AG0f~OhbcKy7m7HgHf9yCypi6M7BCwj4PHgfP0iiXI3AcHofK22T9ts~LpH7247mOKCrtAxURKNj6Ym8ah14RKQ7PjN31PLOHBYQau2tbUcgZONG1PI0XvHAl1onQTkWTt8sVH8~rz67KpSmqyu56mtSpJGDTL1p8hzvDQTyJM8l4yviG2iNDricvk-zIRM0jAfbOFox6fXxTzY1mzulK3EZ23-897XvLNBzKmeQLTBFWVdOiw817zWsg~Md7Wbx8O0Antny61DV19ZEJ1Rg__)

**_Figure 2: The User Interface_**

5. Using the Blocks environment, add the blocks shown in the lab manual to establish the communications after clicking the serial communications button. 
6. Using the block "call _serialObject_.WriteSerial.data" and a "text" block to send the commands to the Redboard. What was built using the Blocks environment is shown in **_Figure 6_** in Results.

![]( https://media-hosting.imagekit.io/059ad8330e31406d/Picture1.png?Expires=1838246080&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=UKZmqAGYX7Qu4cEt~lDxvSKHh2xGcKhJ0n~tCuoKZkUWISDp126BYCLg8OQEjzgg35rCwLnPwT0ZKlGRGaEXuEQ2ekn5KPp8vwQLnDVVVDirtAi9~asfkjHZy8xKm5Ybw8ONtMC~vGOdtP7~oNP78Lf9l9SAN2C2N9mjGqOhT9QrigkvmEl80GivuryVex7rGqf9Yclu8hEfqHBbmVGQjaPA4gRwAUiVV3GFStPdOQIiXU0JOlyJ-r3QAe4orgsluyrwJPZjeLPMWssbP8U138B8wIFYtEZKy505fMLGzT8X8Vlru9ZYNudyyl90j~VUtDAJJKSkoi9VqsMet6tYnw__)

**_Figure 3: An example section of Blocks from the lab document_**

7. Build the app and use the QR code to install it on the phone to test. Connect the battery pack and test your remote control. 

### Part 3- Wireless Remote
1. Use the image below to create a similar model on your breadboard. Make sure to use pins 2 and 3 for Rx and Tx. Also, don't forget to add a 1 kOhm-2kOhm voltage divider.

![](https://media-hosting.imagekit.io/26cedd366c924968/Picture2.png?Expires=1838249552&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=FkXF85YM~rNCP16wc83dBQFdSvNob1-JfW3qqOEvKyLDT0dP-YZ3~PHsJUxz20oQcuCRyh~r7Qzg5eS2DGJn0fEgjrRywVNKIyt5k-XeAI2ah3OM806bmdG93jeaEAnuNoqun16N41aavj4-t1-KyonrFrB6svvCmSKrH3-5XSYCEUUa2DW8-b8f7DmeAbhEZivlM-4gdAB0SAUP0OyogbicNYDq-Exx-V8KHvkaZA6tDcGTe0v~P79RhNJxZF0LX4sEj7cGi2xPEZu-CxsdFd4ZP9MKJxB5jyhzGlG6nJBZBfO9wdkewkNxYSFSeZYjKqyoGFQvSqy3FSAJ17QRyg__)

**_Figure 4: Wiring diagram for Bluetooth app_**

2. Open the same App Inventor 2 website as before and save the previous design.
3. In the Connectivity section, add BluetoothClient to your screen. In the User Interface section, add a ListPicker and Label. In the Storage section, add TinyDB.
4. Use a link from your instructor's GitHub to download and import an Extension called GetApiLevel.
5. A semi-completed version of our interface and Blocks design is seen in **_Figure 7_** and **_Figure 8_** in Results.

**Unfortunately, we were only able to complete Parts 1, 2, and some of Part 3 of this lab due to time constraints.**


# Results

### Part 1- Assemble and test your robot
After following the instructions from the lab document, we were able to successfully complete Part 1. This section asked us to verify that the car could move in 4 different directions while at 3 different speeds and we found that the minimum speed it can perform these functions is at 65. A final view of our SparkFun car is shown in **_Figure 1_**

### Part 2- Develop the app
Part 2 of this lab asked us to develop an app and connect it to a mobile device in order to control the robot car. While we were able to build the app, there was a problem getting the phone to communicate with the car. Nonetheless, we inserted pictures of our app and block design below. **_Figure 5_** shows the interface that was displayed on the phone screen after downloading the app. **_Figure 6_** shows the block design that we created to run this app.

![Screenshot 2025-04-01 212708](https://github.com/user-attachments/assets/1ef1208c-61c6-468c-b8b0-247e6d30f1b8) 

**_Figure 5: Our app interface_**

![Screenshot 2025-03-26 165055](https://github.com/user-attachments/assets/b5f55910-fec9-4db4-a7f3-7c5c59aee156)
![Screenshot 2025-03-26 165104](https://github.com/user-attachments/assets/8a1a04d3-395a-48d9-b34e-91c094befde5) 

**_Figure 6: Our blocks section for Part 2_**

### Part 3- Wireless Remote
For Part 3, we were only able to modify the blocks section of our App Inventor 2 workspace. Shown in **_Figure 7_** are the new interface components that had to be added to use Bluetooth on the robot car. **_Figure 8_** shows the blocks design for these new components.

![](https://media-hosting.imagekit.io/39fe5a223910441f/Screenshot%202025-04-02%20at%209.25.35%E2%80%AFPM.png?Expires=1838251544&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=f5mcXJS8h8n8768mHg9K1efwl0Bu5PI2GGDdc3RZbiFIEhAOf1JklcYpD3G-wmD37PytKqOpJD0KGUZLioh5oA79huenElwEp6SECW1Srcn1bJS7NilNGlHi1XjqppQ0Ajo84stVv~g2bwnuaU6QTwrAbdhJn3n8uyx9MbH0Gvi9jXN5UThgYRwRHl7U9SD1NOnpjq471Knwb64FBz9bqU0d4gJD~QqgxlRZilGGSQyGWdIbi~8rzgQPkdsSj3nzflw-XKC-El6CBY1Y0zM5VmcrDWnGoBlKU2~huO-05-7L8w5rkmXIVZSh52o5hwqgMt0MPOeCgOPtpxtcEaZ2EA__)

**_Figure 7: Our partially completed bluetooth app interface from Part 3_**

![](https://media-hosting.imagekit.io/3f308bba3c1947f6/Screenshot%202025-04-02%20at%208.31.15%E2%80%AFPM.png?Expires=1838248590&Key-Pair-Id=K2ZIVPTIP2VGHC&Signature=pQ25eyen28w-xOArNhAIX14YFmBjW9Np38587xwx9E0hEVWs-LmuGMXHZPEJ1A5Labck~cehJKtoumcFZQw8KxThUlxmKEzfxcA0Ee5rFnS1n~w~ZQMm2UnnxZxiqI1BElU7IFBafQPVK6oMeRqY57j9yuQfFrWy0TImyiZ3wdkS0e6mazMb5jPMBKysZL9mpMOhmO9iIcZOMK9UibN6ABUR78I7~l-NjYez-UjY-zFPNWBE7OiOTQkcoFwnitMU8SFJDEzV2713w6mAV5W109jlmxRt0Ub7hVgzaY6Gg1u6n9UjLYA5pRbKKsgjtTFSOuK860Yi8nd7pX3NEY5nwA__) 

**_Figure 8: Our partially completed bluetooth app block design from Part 3_**

# Discussion
**In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?**
We found that the minimum speed that will move the motors is 65. At this speed, the car can move in all 4 directions but is just barely crawling. We set our "slow" speed in the app to 100 to ensure that the car will drive properly.

# Conclusion
Overall, this lab taught us how to create a simple app for mobile devices. In order to use this app, we modified pre-written code to connect to a robot car that we built using pieces from our SparkFun kit. After this was built we ran the code, took a few measurements, and set it aside to be connected to the App Inventor 2 website. In this interface, we designed an app that can move the car forwards, backwards, right, and left at any of the three pre-selected speeds. However, while we successfully built the car and app, there was a problem getting it to perform certain controls and we were not able to see the functioning product. We chose to continue with the lab and created another app for Bluetooth connections but due to time constraints, could not see the final result. 
