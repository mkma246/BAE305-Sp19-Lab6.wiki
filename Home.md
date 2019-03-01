## Lab 6 - Simple Robot Sensing and Movement
***
### By Julia Parker, Mollye Malone & Nicholas Henry
### February 21, 2019
***
## Summary
The goal of this lab was to familiarize our team members with Arduino coding, actuators, as well as the circuit specifics of our RedBots. This was achieved by reestablishing the connections required to run our Redbot and determining the correct language of code so that our RedBot can use its light sensing capabilities to operate in several distinct ways. In Part 1 of this lab, we familiarized ourselves with the voltage output of different sensor readings. In Part 2 of this lab, we coded the RedBot to perform four functions: operate at three speeds, autonomously drive in a square, autonomously drive ten feet forward then reverse ten feet, and drive forward five feet then stop at a piece of black electrical tape horizontal to its path. Our team was successfully able to record all results and achieve functionality in all four parts of Part 2. 

## Materials
* Fully constructed RedBot
* Black electrical tape

## Assembly Procedures
### Part 1
1. Reconnect the wiring on the RedBot according to the diagram below: 


### Part 2
1. Place a line of black tape on the floor, and mark five and ten feet away from it. 

## Test Equipment
* Connection cable
* Flashlight
* Timer
* Arduino computer program
* Multimeter

## Test Procedures
### Part 1
1. After connections are established and RedBot is powered, test the sensors against exposure to ambient light, flashlight, and fully covered using the multimeter. Record results. 
2. Record voltage of sensors when over black electrical tape and white floor tiles. 
3. Create a program that will read these sensors and display both values in sperate columns in the serial monitor of Arduino. 
4. Modify the code so that an "X" appears when the sensor is over tape and an "O" if the sensor is over the tile. 

### Part 2
1. Modify the code you wrote in Part 1 to power the RedBot's motion forward at three different speeds. Call these speeds _slow, medium and fast_. 
2. Record the time it takes the RedBot to travel ten feet at each speed
3. Modify the code so that the RedBot drives in a square 
4. Modify the code so that the RedBot drives forward ten feet, then reverses back ten feet
5. Modify the code so that the RedBot travels forward five feet then stops when it meets a piece of black electrical tape.

## Test Results
### Part 1
![](https://github.com/mkma246/BAE305-Sp19-Lab6/blob/master/Screen%20Shot%202019-02-28%20at%208.15.19%20PM.png?raw=true)

`void setup() {`
  `// initialize serial communications at 9600 bps:`
  `Serial.begin(9600);`
`}`

`void loop() {`
  `float leftSensorValue = analogRead(A0)/1024.0*5;`
  `float rightSensorValue = analogRead(A1)/1024.0*5;`
  
  `// print the results to the Serial Monitor:`
  `if (leftSensorValue > 4.5) {`
    `Serial.print("X ");`
    `Serial.print(leftSensorValue);`
    `Serial.print("V\t");}`
    `else {`
      `Serial.print("0 ");`
      `Serial.print(leftSensorValue);`
      `Serial.print("V\t");}`
  `if (rightSensorValue > 4.5){`
    `Serial.print("X ");`
    `Serial.print(rightSensorValue);`
    `Serial.println("V");}`
    `else {`
      `Serial.print("O ");`
      `Serial.print(rightSensorValue);`
      `Serial.println("V");}`

      `delay(1000); // delay in between ready `

### Part 2
![](https://github.com/mkma246/BAE305-Sp19-Lab6/blob/master/Screen%20Shot%202019-02-28%20at%208.15.26%20PM.png?raw=true)

**Initial Code**

`const int PWMA = 5;`
`const int AIN1 = 2;`
`const int AIN2 = 4;`
`const int STBY = 3;`
`const int PWMB = 6;`
`const int BIN2 = 8;`
`const int BIN1 = 7;`


`void setup() {`
    `Serial.begin (9600);`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 100);`
  `analogWrite (PWMB, 100);`
`}`
`void loop()`
`{`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 25);`
  `analogWrite (PWMB, 150);`
  `delay(750);`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 100);`
  `analogWrite (PWMB, 100);`
  `delay(3000);`
`}`

**Code for Square Driving**

`const int PWMA = 5;`
`const int AIN1 = 2;`
`const int AIN2 = 4;`
`const int STBY = 3;`
`const int PWMB = 6;`
`const int BIN2 = 8;`
`const int BIN1 = 7;`


`void setup() {`
    `Serial.begin (9600);`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 250);`
  `analogWrite (PWMB, 250);`
`}`
`void loop()`
`{`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 250);`
  `analogWrite (PWMB, 230);`
  `delay(7300);`
  `digitalWrite (AIN2, HIGH);`
  `digitalWrite (AIN1, LOW);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, LOW);`
  `digitalWrite (BIN2, HIGH);`
  `analogWrite (PWMA, 250);`
  `analogWrite (PWMB, 230);`
  `delay(7300);`
`}`

**Code for Forward-Backward Driving**

`const int PWMA = 5;`
`const int AIN1 = 2;`
`const int AIN2 = 4;`
`const int STBY = 3;`
`const int PWMB = 6;`
`const int BIN2 = 8;`
`const int BIN1 = 7;`


`void setup() {`
    `Serial.begin (9600);`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 175);`
  `analogWrite (PWMB, 150);`
`}`
`void loop() {`
  `float leftSensorValue = analogRead(A0)/1024.0*5;`
  `float rightSensorValue = analogRead(A1)/1024.0*5;`
  
  `if  (leftSensorValue > 4.5 or rightSensorValue > 4.5) {`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, LOW);`
  `digitalWrite (STBY, LOW);`
  `digitalWrite (BIN1, LOW);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 0);`
  `analogWrite (PWMB, 0);}`
  `else {`
     `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 175);`
  `analogWrite (PWMB, 150);`
  `}`
`}`

**Code for Forward-Stop Driving**

`const int PWMA = 5;`
`const int AIN1 = 2;`
`const int AIN2 = 4;`
`const int STBY = 3;`
`const int PWMB = 6;`
`const int BIN2 = 8;`
`const int BIN1 = 7;`


`void setup() {`
    `Serial.begin (9600);`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 175);`
  `analogWrite (PWMB, 150);`
`}`
`void loop() {`
  `float leftSensorValue = analogRead(A0)/1024.0*5;`
  `float rightSensorValue = analogRead(A1)/1024.0*5;`
  
  `if  (leftSensorValue > 4.5 or rightSensorValue > 4.5) {`
  `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, LOW);`
  `digitalWrite (STBY, LOW);`
  `digitalWrite (BIN1, LOW);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 0);`
  `analogWrite (PWMB, 0);}`
  `else {`
     `digitalWrite (AIN2, LOW);`
  `digitalWrite (AIN1, HIGH);`
  `digitalWrite (STBY, HIGH);`
  `digitalWrite (BIN1, HIGH);`
  `digitalWrite (BIN2, LOW);`
  `analogWrite (PWMA, 175);`
  `analogWrite (PWMB, 150);`
  `}`
`}`

## Discussion Questions
**What is your cutoff value to distinguish between tape and no tape?**
A sensor value of 4.5 is our distinguishable voltage, as evident by our recorded values from Part 1 below.

![](https://github.com/mkma246/BAE305-Sp19-Lab6/blob/master/Screen%20Shot%202019-02-21%20at%203.46.26%20PM.png?raw=true)

**What is the minimum output for the robot to move forward?**
For our robot, the minimum output for forward motion was about 75-80. Below that the robot would not move more than a few inches before stopping. 

## Problems
In some of our code, PWMA and PWMB are unequal values. Making these different not only assists in changing the direction of our RedBot, but we discovered it was necessary for forward motion, as our RedBot tended to pull slightly to the right. 