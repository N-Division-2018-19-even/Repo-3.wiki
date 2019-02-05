# GATHERING PERTINENT INFORMATION
 Gesture based robotics is slowly gaining it's momentum in Industrial appliances.A science museum is interested in showcasing this new trend.

Q. What all components & sub-components do you feel are needed for your project? List out each component with details you have found out (details can include working principle, constructions, interaction aspects).

Sl. No.|Components or Parts used|Mechanism/working Principle Identified|Links
-|-|-|-
1|ELECTRIC MOTOR(MECHANICAL)|A motor is a device which converts electrical energy into mechanical energy.Its working is based on Fleming's left hand rule.The principle of working of a DC motor is that "whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force"..![](https://4.bp.blogspot.com/-JGGYnzhazBs/VKYw5lsGlfI/AAAAAAAABCI/ebTZr0yJnhc/s1600/Direct_Current_Electrical_Motor_Model(_DC_Motor_)_50_degree_split_ring.gif)The above animation shows how a motor works. the field windings give rise to an electric field and when current is passed through armature windings,the motor shaft rotates.|https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html
2|GEARS(MECHANICAL)|Gears are devices used to transfer rotational mechanical energy from one device to another.They are circular discs with an evenly cut surface, causing "teeth" around them, which help increase friction and hence efficiency.the time period of rotation of gears can be controlled by changing the size of teeth and the disc.![](https://www.engineersedge.com/images/gear-nomenclature.png) In the above diagram,When the teeth of two gears interlock they are said to mesh|https://chestofbooks.com/crafts/metal/Applied-Science-Metal-Workers/335-The-Principle-Of-Gearing.htmlhttps://www.engineersedge.com/gear_formula.htm
3|GYROSCOPIC SENSOR|Gyroscopic sensor is a device which follows the principle that is the tendency of angular momentum to go where the torque is. When a body is in circular motion, it experiences both tangential velocity and acceleration, which are mutually perpendicular vectors.So the ody takes a path betwen these vectors, hence forming a circle. This analogy when taken in a 3d space, gives rise to the gyroscopic principle.|https://www.quora.com/What-is-the-principle-of-how-a-gyroscope-works
4|TRANSMITTER-RECIEVER CIRCUIT|It is a 2-circuited system for wireless transfer of signal. THe 2 circuits, namely the transmitter and the reciever circuit, function as they are called,i.e, the transmitter transmits or sends signals and the reciever recieves it.the block diagram is as follows-![](http://www.ho.com.hk/IMG00017.gif)|https://www.elprocus.com/making-of-fm-transmitter-circuit-working-application/

Q. What direct solutions are available for the need statements given for you? List all those solutions with images and brief description with proper citation.
## Accelerometer based Gesture Control Robot


Nowadays, robotics are becoming one of the most advanced in the field of technology. The applications of robotics mainly involve in automobiles, medical, construction, defense and also used as a fire fighting robot to help the people from the fire accident. But, controlling the robot with a remote or a switch is quite complicated. So, a new project is developed that is, an accelerometer based gesture control robot. The main goal of this project is to control the movement of the robot with hand gesture using accelerometer.

![](https://www.elprocus.com/wp-content/uploads/2015/10/Accelerometer-based-Gesture-Control-Robot.jpg)


This project includes transmitter section and receiver section. The required components to build this project are Ht12e, Ht12d, L293D, AT89S52, 7805, capacitor, crystal, PBT connector, single pole antenna, resistor, LED, accelerometer and battery.The accelerometer is an essential device in this project.
accelerometer or transmitter device depends upon the hand gesture. Through transmitter device, a command is received and it is processed with the help of At89S51 microcontroller. This microcontroller gives signal to the robot to move in the preferred direction. The basic working principle of this robot set of the data signals of transmitting device readings to the microcontroller fitted in the robot. The preprogrammed microcontroller runs according to the program, which make the robot work accordingly.

A gesture controlled robot using an accelerometer is one kind of robot which can be operated by the movement of hand by placing an accelerometer on it. This project is divided into two parts transmitter device and receiver device. Where a gesture device works as a transmitter device and a robot works as a receiver device.When a transmitting device (accelerometer) is placed on the hand, then it will send signals to the robot for the required operation.
The major components used in the transmitting section include an accelerometer, comparator, HT12E IC encoder and RF transmitter.

Q.	Observe in local market, online market, and various labs of the college and in and around your locality to find out relevant hints and ideas which can be helpful for your project. List out at least 5 such observations, for each observation give a brief description with images.

−	The gestures are used in mobile phones for a better user experience.
          There are two types of gestures in a phone- a screen touch gesture or a phone motion gesture.
for example, our phones stop ringing if we flip it. the in-call display goes off when the phone is kept near the user's ear.

![the phone gesture example.](http://2.bp.blogspot.com/-j_BPw3S7bLg/UpwrwnbxjEI/AAAAAAAAAHw/sAdkxqcaw5I/s1600/7.gif)


−	Gestures are also used in VR gaming platform.
Gaming has gone a long distance and the new generation of gaming, VR gaming, allows user to indulge into an environment and oplay the game by using body gestures.


![A person playing an immersive VR game.](https://regmedia.co.uk/2017/04/24/shutterstock_virtual_reality.jpg?x=1200&amp;y=794)−	 

−	Mousepad gestures is a common feature in laptops nowadays. Quick gestures like 3 finger swipe, pinch up, pinch down etc make the taskes of the user easier to perform.


![Examples for mousepad gestures](https://www.intowindows.com/wp-content/uploads/2012/10/Touchpad-Gestures.jpg)


−	TUI (Touchless User Interface) is a type of machine interaction where user inputs are through body gestures.
The presentations become more indulging when the slides are changed by a wave of the hand, rather then the press of a button. TUI helps the user to achieve this control over the system.


![](http://1.bp.blogspot.com/_loc3cV0kETU/TRe3t7EgApI/AAAAAAAAAl0/8bBx5MEhuKc/s1600/1293350331_elliptic-labs-2010-12-22-599.jpg)

## Gesture Controlled Wheelchair Using ATmega32

Wheelchairs are useful for people for whom walking is difficult or impossible due to some illness, injury or disability. There are different types of wheelchairs. Manual wheelchairs are pushed using their handles. Motorised wheelchairs, are driven by joystick.

Voice-controlled wheelchairs are the latest development. These can be driven just by giving voice commands. A more advanced and intelligent version of the wheelchair is controlled directly through human mind, such as the one used by renowned scientist Stephen Hawking.

In case a person is unable to move the wheelchair even with joystick or voice command, an alternative is gesture-controlled wheelchair. The wheelchair moves as per user’s finger gestures. The user has to simply bend his fingers to move the wheelchair.

Here we present the project to control a wheelchair through finger gestures. It uses flex sensors to record finger gestures. The gesture signals are fed to ATmega32 microcontroller, which processes the information to control four DC motors in order to move the wheelchair in any desired direction.

Flex sensors are widely used to convert finger gestures into equivalent electrical signals. These are actually variable resistors, whose resistance changes when these are bent in either direction. This change in resistance is converted into an equivalent voltage, which can be used for further processing. The author’s prototype including the sensor arrangement  is shown in Fig. 1. Flex sensor used by the author is shown in Fig. 2.

![Fig. 1: Author’s prototype including sensor arrangement attached to a hand glove](https://electronicsforu.com/wp-contents/uploads/2018/05/Authors-prototype-including-sensor-arrangement-attached-to-a-hand-glove-332x500.jpg)

Fig. 1: Author’s prototype including sensor arrangement attached to a hand glove

![ Fig. 2: Flex sensor](https://electronicsforu.com/wp-contents/uploads/2018/05/Flex-sensor.jpg)

Fig. 2: Flex sensor

### System block diagram

Block diagram for gesture control of a wheelchair is shown in Fig. 3. Major building blocks of the system are flex sensors, microcontroller ATmega32, motor driver L293D, DC motors, LCD display and LED indicators.

![Fig. 3: Block diagram for gesture control of a wheelchair](https://electronicsforu.com/wp-contents/uploads/2018/05/Block-diagram-for-gesture-control-of-a-wheelchair-675x420.jpg)

Fig. 3: Block diagram for gesture control of a wheelchair

###  Flex sensor

It converts finger gestures into analogue voltages, which are fed to the microcontroller.

### ATmega32 microcontroller

It performs the following tasks:

1. Takes flex sensor input from the internal analogue-to-digital controller (ADC) and checks whether it exceeds certain threshold limit when the sensor is bent

2. Rotates right and left motors in forward or reverse direction to move the wheelchair in the desired direction

3. Displays wheelchair movement on the LCD and also displays the direction of the wheelchair through LED indicators

### LCD

It displays messages about the wheelchair’s movement direction as well as other messages

### L293D driver

It provides sufficient voltage and current for DC motors to drive the wheelchair

### DC motors

The four DC motors move the wheelchair in all the four directions: forward, reverse, left and right. Two motors (front and rear) on one side, say left side, are connected in parallel. Similarly, the other two motors on the right side of the wheelchair are connected in parallel. So there are four motors for four wheels, with one motor for each wheel.

### LED indicators

These indicate the wheelchair’s direction of movement (forward, reverse, left or right).

### Circuit and working

Circuit diagram of the gesture-controlled wheelchair using ATmega32 is shown in Fig. 4. As mentioned earlier, it is built around four flex sensors (FS1 through FS4), an ATmega32 microcontroller (IC1), a 16×2 LCD (LCD1), an L293D motor driver (IC2), four 12V DC motors (M1 through M4) and a few other components.

![](https://electronicsforu.com/wp-contents/uploads/2018/05/Circuit-diagram-for-gesture-control-of-the-wheelchair-921x420.jpg)

Fig. 4: Circuit diagram for gesture control of the wheelchair

Flex sensors (FS1 through FS4) are configured in pull-up configuration with 10-kilo-ohm 
pull-up resistors. Flex sensor outputs are connected to ADC input pins 37 through 40 (PA3 to PA0) of IC1.

Port-D pins PD0 through PD7 of IC1 drive data pins D0 through D7 of LCD1. Control pins RS and EN of LCD1 are connected to port-C pins PC0 (pin 22) and PC1 (pin 23) of IC1, respectively. R/W pin is connected to ground to make LCD1 write always. A 1-kilo-ohm preset (VR1) is connected to VO pin of LCD1 to vary its contrast. Pin 15 of LCD1 is connected to +5V through 220-ohm resistor R10 and pin 16 to ground to turn on the back light of LCD1.

Port-B pins PB0 through PB3 (pins 1 through 4) of IC1 are connected to input pins of IC2. DC motors are connected to output pins of IC2.

Port-B pins PB4 through PB7 (pins 5 through 8) of IC1 drive the four LEDs through a 220-ohm current-limiting resistor each. AVCC (pin 30) and AREF (pin 32) of IC1 are given 5V to supply voltage and reference voltage for the internal ADC. A 10-kilo-ohm resistor (R5) is connected between Vcc and reset pin 9 (RST) of IC1. To make reset pin active-low, pushbutton switch S1 is connected between pin 9 and ground to apply active-low rese






 Q. Cost estimation for the existing solution.
- when estimated, the total cost comes to be upto Rs.3900.








