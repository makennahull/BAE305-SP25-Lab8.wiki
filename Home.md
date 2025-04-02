# Laboratory Report for Lab 8 of BAE305 Spring 2025
# Lab 8 - There’s an App for That: App Development
* By: Makenna Hull and Leah Moylan
* Date Submitted: April 2nd, 2025

# Summary
For this lab, the goal was to create an app for our previous code. This app allows a mobile device to run the car via Bluetooth and serial communication. The app acts as a remote control for the car. App Inventor is an application used for basic app development and is what we used in this lab. 

# Materials
- Computer running Arduino IDE and Chrome Browser
    - SparkFun Inventor’s kit
    -	RedBoard
    -	Ultrasonic sensor
    -	Two motors
    -	Motor Driver
    -	Battery pack
    -   2 wheels
    -   velcro
    -   scissors
-An HC-05 Bluetooth UART Module


# Assembly Procedures
## Part 1 - Assemble and test your robot
1. Build the circuit we used in Lab 6 to drive 2 motors. See Lab 6 repository for details.

2. Attach the two motors to the bottom of the robot using velcro. Attach one wheel to each motor. Attach the battery pack to the bottom of the robot using velcro.

## Part 2 - Develop the App
1. Create an account on the App Inventor 2 Web-based tool (https://ai2.appinventor.mit.edu).

2. Create a new project with a unique name.

3. In the Designer environment, insert a button to initialize serial communications, a label to display if communication is being received from the Arduino, a drop down to select motor speed (fast, medium, or slow), and a drop down to select robot direction (left, right, forward, backward). 

4. Click on the connectivity section and add a serial component. Click on the Sensors section and add a clock component. The app should look like Figure 1. 

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/Lab 8 Part 2 App Design.png">
</p>
<p align="center">
  <em>Figure 1. Part 2 App Design</em>
</p>

4. Switch to the Blocks environment and add the blocks shown in Figure 2. Change variable names to match your own.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/Lab 8 Part 2 Block code.png">
</p>
<p align="center">
  <em>Figure 2. Part 2 Block Code (taken from Lab 8 Manual)</em>
</p>

5. Add your own blocks to code the speed and direction drop down menus to interact with the speed and direction of the robot motors. See Results section Figure 7 for our code to accomplish this.

## Part 3 - Wireless Remote
1. Wire the HC-05 module according to Figure 3. Our circuit is shown in Results Figure 8.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/Lab 8 bluetooth schematic.png">
</p>
<p align="center">
  <em>Figure 3. Schematic for HC-05 (taken from Lab 8 Manual)</em>
</p>


3. In the App Inventor, go to Designer environment. From connectivity, add Bluetooth Client. From User Interface add ListPicker and a Label to show the status of the Bluetooth connection.

4. Download "GetApiLevel" from King Jarro's GitHub account. Open Extension, click import extension, and import the file. Add the object GetApiLevel. From Storage add TinyDB. Your app should look like Figure 5.

<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/Part 3 App Design.png">
</p>
<p align="center">
  <em>Figure 5. Part 3 App Design </em>
</p>

5. Switch to the Blocks environment and add the blocks shown in Figure 6. Change variable names to match your own.
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/lab 8 part 3 provided code.png">
</p>
<p align="center">
  <em>Figure 6. Part 3 Block Code (taken from Lab 8 Manual) </em>
</p>

6. For your speed and direction blocks, add an if then statement so they run when the BluetoothClient is connected. See Results Figure 9 for our code to accomplish this.


# Test Equipment
- A smartphone running an Android OS with the MIT AI2 Companion app installed.
- A cable/adaptor to connect the smartphone to the RedBoard.


# Test Procedures
## Part 1
1. Use the code in cjarro-uky/BAE305-Lab-Template/RobotSerialRC_BLU_Complete.ino and Arduino IDE serial communications to test that the robot moves left, right, forward, and backward.

## Part 2
1. Build your app by clicking Build>Android App.
2. Connect your phone to the robot using the Arduino cable and a USB-C to USB-A adapter.
3. Scan the QR code and test the features of the app.
4. MOST IMPORTANT STEP: Yell "Oh Yeah!" when it works and you're the first group in class that it works for because you are better than everyone else.

## Part 3
1. Follow Part 2 steps 1-3 to test your app again.
2. Show your beautiful app to Czar Jarro and bask in his approval.


# Test Results
## Part 1
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/lab 8 part 3 robot part 1.jpg">
</p>
<p align="center">
  <em>Figure 6. Robot build </em>
</p>

## Part 2
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/Lab 8 Part 2 own code.png">
</p>
<p align="center">
  <em>Figure 7. Block code for Speed and Direction control </em>
</p>

## Part 3
<p align="center">
<img width=50% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/lab 8 part 3 robot part 3.jpg">
</p>
<p align="center">
  <em>Figure 8. Circuit including HC-05 module </em>
</p>

<p align="center">
<img width=80% src="https://github.com/makennahull/BAE305-SP25-Lab8/blob/main/lab 8 part 3 own code.png">
</p>
<p align="center">
  <em>Figure 9. Block code for Bluetooth control of speed and direction </em>
</p>
 We added an if then statement so the speed and direction drop down menus work when the app is connected to Bluetooth and speed and direction signals are sent to the robot via Bluetooth.

# Discussion

When holding up the complete car up in the air, the tires will move at a minimum speed of around 25. Once the complete car is sitting on the ground, a minimum speed of approximately 100 is required to move the car. When testing, we had to make sure that the motors and wheels were attached with enough room to move to their full potential. 

# Conclusion

In conclusion, we created an app in this lab to use the code built in lab 6. To do this, we had to construct the complete robot and adjust our code to make sure it worked correctly. Then, we built an app to connect an Android cell phone to the robot via serial communication. Finally, we modified this app to connect the phone via Bluetooth serial communications. 


