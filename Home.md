It would always a problem to drive motors for Arduino beginners. If you DIY your mobile platform, you will 2 DC motors at least, and control their speed& direction of rotaton, because you will want your platform forward, turn back, turn left or right. Besides, motors always needs large current, so, you will need some modules to help you control the large current, with microtrller sucha Arduino.

So, what you need in such application is a motor driver board. Elecrow has prepard such a Shield board for you. It is Arduino compatible, you can just plug it onto your Arduino or Crowduino to start your mobile application. Actually, We had release the Motor Shield one years ago, but today, i will introduce you the Motor$ Stepper Shield, which is the upgrade version of the previous Motor Shield.

![1](https://www.elecrow.com/wiki/images/thumb/9/90/Motor%26_Stepper_shield1.png/500px-Motor%26_Stepper_shield1.png)

![2](https://www.elecrow.com/wiki/images/thumb/5/57/Motor%26_Stepper_shield2.jpg/500px-Motor%26_Stepper_shield2.jpg)

As the same as the Motor Shield, this Motor& Stepper shield can be used to drive 2 DC motors or a 4-wire stepper, the max driver can be upto 2A. Contrast to the motor shield, the new generation Motor& Stepper Shield has the follow advantage:

Stackable Design: The Motor& Stepper Shield uses the L298P and lower heatsink, to make the Motor& Stepper Shield stackable.

Smaller Current Resistance:. The Motor& Stepper Shield uses smaller current resistance, which is 0.5 ohm, 5W. It can support 3A current at max, which meets the shield’s specifications.

Switch to power on/off: The switch helps to power on/off the Motor& Stepper Shield, which make it more convenient in using, especially in your building& debugging.

Control Selector Removed: To avoid any confusion, especially for beginner, the control selector removed, need 3 Arduino Pins to control each motor.

More Reliable layouts: To ensure the L298P works in best status, the PCB layout meets the max current 2A requirments.

More LED Indicators: There are 8 LEDs to indicate the Power, RST, Speed, Directions, to help user get the detailed information of working status.

Features

The logic control voltage: 4.5~5.5V

Motor Supply Voltage: 6~ 15V

Measurement for driver current

Drive part of the operating current Io: 2A

Maximum power dissipation: 25W (T = 75 degree Celsius)

Operating temperature: -25 degree Celsius ~ +130 degree Celsius

Drive Type: Dual high-power H-bridge driver

Specification

Item	Min	Typical	Max	Unit

Operating Voltage	4.5	5.0	5.5	VDC

Drive Voltage	6	12	15	V

Output Current	/	/	2	A

Interface Function

![4](https://www.elecrow.com/wiki/images/thumb/9/9a/Motor%26_Stepper_Shield.jpg/800px-Motor%26_Stepper_Shield.jpg)

Motor Supply Voltage: ------> External Power supply for the Motor Shield, Could be 6~22V depending on the motor you used 

Power Indicator: ------> LED indicator for the external power supply.

H-Bridge Driver: ------> 8 High-power MOSFET to build H-Bridge.

Motor_1&2 Connector: ------> Connect your motors here, the H-Bridge motor shield can drive 2 motors simultaneously, of 

course it can also drive a 4-wire stepper.

Motor Control Pins: ------> Arduino pins used to control the motor direction&speed as belows:

Usage

Pin Routing

Plug the motor shield onto Arduino or Crowduino, the motor shield pins connects Arduino pins as below:

Motor	Pin Name	Arduino pin	Description

Motor_1	IN1	D8	D8=0,D11=1 -> clockwise;

D8=1,D11=0 -> anticlockwise;

IN2	D11

ENA	D9	Motor_1 speed control, duty can be 0%~100%

Motor_2	IN3	D12	D12=0,D13=1 -> clockwise;

D12=1,D13=0 -> anticlockwise;

IN4	D13

ENB	D10	Motor_2 speed control, duty can be 0%~100%

Heatsink

There is a heatsink in the pack, if your drive current larger than 1A, you can adhere the heatsink on to the dirver IC L298P easily with the 3M glue at the bottom.


![3](https://www.elecrow.com/wiki/images/thumb/b/be/Motor%26Stepper_Shield_heatsink.jpg/400px-Motor%26Stepper_Shield_heatsink.jpg)

Control 2DC motors
With this Motor&Stepper Shield, you can control 2 DC motors simultaneously. 6 Arduino pins are needed to control the 2 DC motors. D8/D9/D11 are for motor_1 controlling, and D10/D12/D13 are for the motor_2 controlling.

![5](https://www.elecrow.com/wiki/images/thumb/b/bb/Motor%26Stepper_Shield_DC_Connection.jpg/400px-Motor%26Stepper_Shield_DC_Connection.jpg)

In this mode, 3 pins will be need to control each motor. 2 for rotate derection, and 1 for speed controlling.

const int pinI1=8;//I1
const int pinI2=11;//I2
const int speedpinA=9;//EA(PWM)to control the motor_1 speed
const int pinI3=12;//I3
const int pinI4=13;//I4
const int speedpinB=10;//EB(PWM]) to control the motor_2 speed
void setup()
{
    for(int i=0;i<20;i++)
    pinMode(i,OUTPUT); //set to output
}
void loop()
{
    Test_Load_Left();
    delay(3000);
    clean_Output();
    delay(1000);
Test_Load_Right();
    delay(3000);
}
/*Set the motor1 clockwise and motor2 anticlockwise, with speed 150*/
void Test_Load_Left()
{
  analogWrite(speedpinA,150);
  analogWrite(speedpinB,150);
  digitalWrite(pinI4,HIGH);
  digitalWrite(pinI3,LOW);
  digitalWrite(pinI2,HIGH);
  digitalWrite(pinI1,LOW);
}
/*Set the motor1 clockwise and motor2 anticlockwise, with speed 100 */
void Test_Load_Right()
{
  analogWrite(speedpinA,100);
  analogWrite(speedpinB,100);
  digitalWrite(pinI1,HIGH);
  digitalWrite(pinI2,LOW);
  digitalWrite(pinI3,HIGH);
  digitalWrite(pinI4,LOW);
  }

/*Stop the motors */
void clean_Output()
{
  digitalWrite(speedpinA,LOW);// full PWM 255
  digitalWrite(speedpinB,LOW);
}

Stepper Control


Connect a 4-wire stepper motor shield refer to [http://www.elecrow.com/wiki/index.php?title=ULN2003_Stepper_Motor_Driver](1) 

There is a lib ： Stepper.h in Arduino IDE, users can use this library to control 4-wire stepper as below program:

#include <Stepper.h>
const int stepsPerRevolution = 200;  // change this to fit the number of steps per revolution
                                    // for your motor
// initialize the stepper library on pins 8 through 13:
Stepper myStepper(stepsPerRevolution, 8,11,12,13);            
void setup() {
 // set the speed at 60 rpm:
 myStepper.setSpeed(60);
 // initialize the serial port:
 Serial.begin(9600);
 pinMode(9,OUTPUT);
 pinMode(10,OUTPUT);
 digitalWrite(9,HIGH);
 digitalWrite(10,HIGH);
}
void loop() {
 // step one revolution  in one direction:
  Serial.println("clockwise");
 myStepper.step(stepsPerRevolution);
 delay(500);
  // step one revolution in the other direction:
 Serial.println("counterclockwise");
 myStepper.step(-stepsPerRevolution);
 delay(500); 
}

The connected stepper would ratate with a changing direction for this program.

Drive Current Measurement

When using the shield to drive motors, sometimes you will want to get the actual drive current, for example, if the DC motors get locked by something, the drive current will get very large, maybe destroy the platform and DC motors. There are 2 current sample resistor on the motor shield, with resistance 0.5 ohm, with these resistor you can easily get the driver curernt.

void setup() {                
  // initialize the direction control pins as an output.
  pinMode(8, OUTPUT);    
  pinMode(11, OUTPUT); 
  pinMode(12, OUTPUT); 
  pinMode(13, OUTPUT);  
  // initialize the speed control pins as an output.
  pinMode(9, OUTPUT);     
  pinMode(10, OUTPUT);  
   
  Serial.begin(9600); //initilize the serial port;
}

void loop() {
  
    // Define the motor_1 direction;
    digitalWrite(8, HIGH);   
    digitalWrite(11, LOW); 
   //  Define the motor_1 speed;
    //analogWrite(9,100);
    digitalWrite(9, HIGH); 
    
    // Define the motor_1 direction;    
    digitalWrite(12, HIGH); 
    digitalWrite(13, LOW); 
    //  Define the motor_1 speed;
    //analogWrite(10,150);
    digitalWrite(10, HIGH); 
    
    delay(1000); //wait for one second;
    //Detect the drive current;
    
    int sensor1= analogRead(A4);
    int sensor2= analogRead(A5);
    float motor1_current=(float)sensor1/1024*5/0.5;
    float motor2_current=(float)sensor2/1024*5/0.5;
    Serial.print("Drive current of motor_1 is: ");
    Serial.println(motor1_current);
    Serial.print("Drive current of motor_2 is: ");
    Serial.println(motor2_current);
    delay(4000);               // wait for 4 seconds
}


![5](https://www.elecrow.com/wiki/images/thumb/2/22/Motor%26Stepper_Shield_Current_sample1.jpg/400px-Motor%26Stepper_Shield_Current_sample1.jpg)

![6](https://www.elecrow.com/wiki/images/thumb/e/e4/Motor%26Stepper_Shield_Current_sample2.jpg/400px-Motor%26Stepper_Shield_Current_sample2.jpg)

In this program,Arduino get the voltage on Resistors for each channel. And then convert the voltage to current with Ohm's law. The Drive Current measurement would be useful in applications such as tire locking monitoring.
As you see, the Arduino measured current with the sample resistor is very close to the multimeter measured current.