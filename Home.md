# Lab 6: Moving with Purpose: Sensing and Mobility 
Group Members: Noah Gallegos and Kyler Kromer 
Date Submitted: 3/12/2025 
## Introduction: 
The objective of this lab was to gain hands-on experience with coding while working with an ultrasonic sensor. This sensor detects distances by emitting sound waves and measuring their reflection. While it has various applications, in this experiment, it was used as a safety mechanism. Specifically, we programmed it to cut power to a pair of electric motors once they reached a predefined boundary. Additionally, we evaluated the sensor’s accuracy and resolution to better understand its capabilities. We also programmed motors to move in multiple directions (forward, reverse, left, and right) and at multiple speeds. It was found the lowest speed value was 32 for the motors. 
## Materials:  
Redboard, Ultrasonic sensor, two motors, motor driver 

## Methods:  
1.	The first step of the lab is to build the first circuit, which uses the ultrasonic sensor. A picture of the schematic and physical build is shown below this step to help you construct the circuit. 

![image](https://github.com/user-attachments/assets/daaf04d3-d23e-4787-89eb-941eb6eaa387)

 
Figure 1: This figure shows the schematic connections needed to build the first circuit that uses the ultrasonic sensor. The ultrasonic sensor is the object on the left-hand side of the circuit board and is a 4 pin connection. 


 
![image](https://github.com/user-attachments/assets/f8e7abb1-550f-46eb-b8b6-ff8ff78f316a)


Figure 2: Figure 2 shows our physical build for the circuit one that involves the ultrasonic sensor.  The Redboard is connected to the computer through the white USBC cord that can be seen in Figure 2. 


2.	The next step is to code the program that will use the ultrasonic sensor to read the distance from the ultrasonic sensor to an object (in our case, a box of tissues) and then send this read value over serial communications. The provided code was sourced from the Arduino website and will be shown below. 


 
![image](https://github.com/user-attachments/assets/a0b38db2-0eef-4283-8007-18e99355a532)


Figure 3: Figure 3 shows the provided source code we were given from the first circuit that was used to read the distance from a sensor. This source code creates two constant variables, and two variables that store real numbers (duration, distance). In the setup, it initializes the connections and a serial communication. Lastly, the void loop sends a high signal and low signal to the connected pin 9 and then reads the distance from an object and prints this value out for the user to see. 


Code citation: Isaac100. "HC-SR04 Example Sketch." Arduino Project Hub, https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380. Accessed 12 March 2025.


3.	After composing the code for the ultrasonic sensor reading, we had to manually test the code. We did this by placing a ruler along the table, starting at the ultrasonic sensor and placing an object a known distance away, to see the reading value from the sensor and code. The hardest portion of this step was being able to make sure the code was as precise as possible and troubleshooting the set-up of the ruler. A picture below shows the testing method for the ultrasonic sensor. 


![image](https://github.com/user-attachments/assets/00d4f392-7ccd-4884-a0b8-494febfc780a)

 
Figure 4: Figure 4 shows the physical setup of the testing method for the code we composed. 


4.	The first step of the second portion of the lab was to build a circuit that added onto the original circuit built in Figure 1 and Figure 2. You must move the ultrasonic sensor connections to pins 6 and 7 compared to 9 and 10 in the first circuit. The schematic is shown below for the added-on portion of the build that is the second circuit. Also, a physical build is shown. 
 
![image](https://github.com/user-attachments/assets/91718aec-10db-482c-9d3e-81b33aa837a5)


Figure 5: Shows the schematic for the building of the second circuit. Note: The switch that is connected in pins F25-F27 does not need to be added, nor do the connections to ground and pin 7 for the switch. 



![image](https://github.com/user-attachments/assets/c2648f1b-ec35-4c97-8e7d-be1d6accc2e4)


 
Figure 6: Figure 6 shows the physical build for the second circuit that involves both the two motors, the motor driver, and the ultrasonic sensor. Note: there is no switch in the build that is shown in the schematic. 


5.	The next step in this lab is to write the code that will control the movements of the motors. This involved composing a code in Arduino to run through the connection to the breadboard that would move two motors at various speeds and different directions. The four directions were: right, left, forward, and reverse and the speeds were: low, medium, and high. The chosen direction and speed were based on a user input on the code. The provided code for the running of the motors is shown below and was found on the Arduino website. There are multiple figures due to the lengthy code. 

 
 
![image](https://github.com/user-attachments/assets/1bf12dcf-8efb-4d42-9576-692a06c4d4f2)
![image](https://github.com/user-attachments/assets/fb20a45f-a62d-4424-977b-a41163b77dde)
![image](https://github.com/user-attachments/assets/adc9147e-4bb6-4aad-af37-d9f42245e73e)
![image](https://github.com/user-attachments/assets/0b33415e-da93-479c-8896-69c33afb7550)
![image](https://github.com/user-attachments/assets/3413d8b8-7c3c-40d8-98a8-4fe7fa64e24a)



 
 
Figures 7-11: The five photos above are the provided code to run the motors, they are just the simple movement code and are not built for running the motors at a specified speed value (Low, Medium, High). That is where we composed the code to make the motors move at a given speed. 

The are many different variables initialized in the beginning and even two strings gathered. The void setup creates the connections as outputs, begins the serial communication and asks the user for a specified direction and speed value. The loop then finds the values the user input and runs the motor at a certain speed and direction. 


Code citation: SparkFun Electronics. (n.d.). SparkFun Inventor’s Kit Circuit 5B - Remote Control Robot [Computer code]. SparkFun Electronics. https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot. Accessed 12 March 2025. 


6.	After downloading this provided code to the Arduino, we need to code for the movements of the motors at different directions and different speeds. To do this, we created an ask for a user input on their direction and speed that is desired, and then wrote code that would carry these desired functions out, using if-else statements. The code written by our group will be in the results. 
7.	After the code has been created, you must test the code with different speeds and direction to make sure the motors are moving correctly. Our goal is to try to mimic the movement of a robot. 
8.	Lastly, you will need to add code that will stop the motors if the distance from the ultrasonic sensor to the object is less than 10 cm. This was completed by our group using if statements and will be shown in the results section. 
9.	The last step is to provide proof of your working circuit to the instructor. 
Results:  
For the first circuit, since the instructor was provided proof of the circuit working, we did not take any videos. We also were not able to take screen captures of the code running as we forgot, and the provided code was the code that was used to read the distance from the ultrasonic sensor. 
For the second circuit, the full circuit code will be shown below along with the described changes to the code. 
 
 
![image](https://github.com/user-attachments/assets/c1211299-d3fa-41ac-a28f-b574c91454c4)
![image](https://github.com/user-attachments/assets/ba5e9efd-e7ba-4402-a128-f0c8dde6f407)
![image](https://github.com/user-attachments/assets/444df3ea-b7e0-4a35-b686-2d82c3ec72b2)
![image](https://github.com/user-attachments/assets/f29e76b3-a40b-4cff-a3c4-0693c16b37fa)
![image](https://github.com/user-attachments/assets/227a5cd1-4ec6-4d17-8dcf-acb5e6b77b1f)
![image](https://github.com/user-attachments/assets/21eab110-9b7d-49ce-87fb-180ecd34cfe3)
![image](https://github.com/user-attachments/assets/c2e0efd0-bf0b-4db8-8e40-3735fc0ce96f)
![image](https://github.com/user-attachments/assets/1990f518-8759-409e-b8e3-b2109b0300bb)

 
 
 
 
 
 
Figures 12-19: This string of Figures show the overall code that ran the motors at different speeds along with different directions. The portion of code that we added ourselves includes the code that checks the distance from the ultrasonic sensor to the object, and turns off the motors if the distance is less than 10 cm. This code snippet is shown below. 

![image](https://github.com/user-attachments/assets/1c2cb130-a046-497f-a44a-6bbaeffa2594)

 
Figure 20: This snippet shows the code added to turn off the motors if the distance sensed by the sensor is less than 10 cm. 
We also added codes in each of the sections for direction: f, b, r, l that were a group of if statements that set the motor speed to a certain speed number based on the input from the user of low, medium, or high speed. I will include these snippets below. 
 
![image](https://github.com/user-attachments/assets/2a8885da-f2e2-4654-8fe1-2f291ecb070d)


Figure 21: Figure 21 shows the code snippet added to run the motors at a certain speed value based on user input if the chosen direction was forward (‘f’).

![image](https://github.com/user-attachments/assets/1a1d9a5c-eac1-4844-a0c5-2c9690481d81)

 
Figure 22: Figure 22 shows the code snippet for running the motor backwards (‘b’) at a set value of speed based on the user input of low, medium, or high. 

![image](https://github.com/user-attachments/assets/62dbe4ec-de74-4c92-b800-4ed72e7fed81)

 
Figure 23: Figure 23 shows the code snippet for running the motor right (‘r’) at a set value of speed based on the user input of low, medium, or high. 

 
![image](https://github.com/user-attachments/assets/f7453c9f-0d27-490e-9aa8-32e7c8648948)


Figure 24: Figure 24 shows the code snippet for running the motor left (‘l’) at a set value of speed based on the user input of low, medium, or high. 

Also, the resolution of the ultrasonic sensor is in the hundredths place value and our sensor was precise, only being off by around 1-2mm.  


## Discussion: 
Question: What is the minimum speed number for the motors to move forward?
-	Trying to find the lowest possible value consisted of us changing the “low” speed to the smallest possible value we could which happened to be around 32. When inputting the regular command “f low”, The motor would have almost no movement, and any lower the motors would stop entirely which lead us to find our minimum for motor movement was 32.
## Conclusion:  
In this lab, we successfully integrated an ultrasonic sensor with a motor control to read revised code to turn off the motors when 10cm is detected. Using the ultrasonic sensor, we measured object distances and programmed the motors to turn at certain speeds, directions, and previously mentioned turn off at a specific distance.
Additionally, we gained more knowledge on H-bridge motor drivers to control the direction and speed of the motors, gaining experience with pulse-width modulation (PWM) for motor control. Through testing different speed levels and movement commands, we identified the minimum speed required for motor operation. Overall, this lap deepened our understanding of sensor-based mobility and motor control. It also taught us how precise sensors can be and how useful they can become in the real world.


