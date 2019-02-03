# Introduction:

Now a days we see many beaches getting polluted . Beaches are filled with organic wastes and plastic component ,As a engineer we have to find a machine which can clean the beach. Machine should  be able to clean different types of wastes. It should be resistant to wet sand in the beach, We have to make a machine which goes a little deeper into sand and filters out the waste by collecting it. Nowadays there are many types of machines which cleans almost all types of wastes ,even from large plastic materials to small sticks.

# EXISTING SOLUTIONS F0R OUR GIVEN NEED STATEMENT

SURF  RAKE Beach Cleaning Bot : 
http://www.hbarber.com/Cleaners/SurfRake/HowItWorks.html

Individually replaceable stainless tines mounted on a belt-covered bar flight conveyor then rake debris from the sand towards the adjustable moldboard deflector plate, removing surface sand submerged debris with ease. The elevation portion of the conveyor, which transports the refuse to the hopper, while  residual sand falls through the perforations in the conveyor. The S-belt is a perforated NRB Rubber belt with nylon layers that is practically wear-resistant and contains of mounted stainless steel tines. When the tines capture debris onto the beach cleaner’s conveyor, the perforation allows residual sand to fall back onto the beach, allowing  the beach  cleaner to only remove debris. Weight  of bot is about 3800Ibs,widthis 7 feet, Tiers= 36*13.5*15 high floatation design.

![](https://user-images.githubusercontent.com/46948940/52179462-e9416980-2800-11e9-84c2-510f031bf957.png)

  Solarino Beach Cleaning bot

 https://www.robotshop.com/en/dronyx-solarino-sand-beach-robotic-cleaner.html







This is a particular combination between the powerful XBOT tracked mobile robot and rear arm; it is the first eco-friendly, remote-controller beach cleaning machine able to move both on wet and dry sandy terrain  and to remove rubbish and other foreign matter. Totally electrically driven, powered by full isolated GEL batteries and also by solar energy, silent, accuracy and robust, solarino beach cleaner provides a comfortable and a low environmental solution for beach cleaning.it is designed using both stainless steel and aluminium. The vibrating mechanical sifter is silent, robust and precise and working parameters are totally configurable by using remote transmitter and also two electric motors powered fully isolated AGM batteries.

![](https://user-images.githubusercontent.com/46948940/52179570-3b36bf00-2802-11e9-9482-be9dd174fb23.png)

 RF Controlled Beach Cleaning Robot 


https://nevonprojects.com/rf-controlled-beach-cleaner-robotic-vehicle/amp/


The task of cleaning garbage  from the places like beach is handled by RF controlled beach cleaning  bot. system consists of 4-wheel drive vehicle chassis equipped with cleaning mechanism and a dirt bag for garbage collection.Two high performance, high efficiency electrical motor drives the vehicle chassis and one electrical motor drives the cleaning mechanism. Chain and sprocket based system transmits the power from the electrical motors to the wheels. The system is driven by a microcontroller powered circuitry PCB. Another PCB consists of directional push buttons used to transmit directional commands through rf. The receiver circuit receives these commands and the microprocessor processes these commands to drive the motors as well as the lifter mechanism motor accordingly. The lifter mechanism consists of a chain sprocket arrangement to drive the garbage lifter.Cleaning mechanism of this beach cleaner robot is also equipped with a wire mesh, which separates the beach sand from the garbage.

![](https://user-images.githubusercontent.com/46948940/52179692-640b8400-2803-11e9-8fec-f3e387cca90d.png)


 Autonomous beach cleaning robot “Hirottaro”




https://ieeexplore.ieee.org/document/7558676



Large beach cleaning machines have been widely used for cleaning beaches before the beginning of the tourist season.Resulting in most of the refuse collection being
performed by volunteer groups, or the beach b eing otherwise left unattended. To address this problem, small beach cleaning robots have been developed. However, most of these robots are remote controlled and require a human operator.  Here we came to know the development of an autonomous beach cleaning robot named “Hirottaro,” which is suitable for use on crowded beach .The robot is designed to be capable of collecting refuse from populated beaches. The refuse collection mechanism was based on the action of cleaning floors with a broom and dustpan.We also developed an autonomous navigation system on beach. The navigation system calculated the position of the robot using a scanning range finder and poles. This sensing system allowed the robot to move autonomously around the area delimited by the poles.The length, width, and weight of the robot are 1350 mm, 600mm, and 220 kgf, respectively. The robot can work for about one hour by using a lead-acid battery

Refuse Collection Mechanism
The refuse collection mechanism was designed to work steadily on uneven terrain using a brush. When a floor is cleaned by a human using a broom and dustpan, items are swept toward the dustpan by pressing the broom against the floor. The broom must be returned to its initial position without scattering refuse around the dustpan. A rotating driving lever moved the brush back and forth through a four-link mechanism. While the driving lever was not touching the up-down lever, around point A, the brush was kept in contact with the sandy surface by its own weight. In contrast, when the driving lever depressed the up-down lever, around point B, the brush was raised. The tip of the brush thus traced the path driven by the rotation of the motor.

The Concept of the Autonomous Navigation System
The robot moved forward and turned repeatedly around a rectangular work area. The main movement was described by a long straight path between the sides of the area. After the straight path had been determined, it was divided into sections by subgoals. The collection mechanism cleaned the section between the two subgoals on each straight path. When each subgoal was completed, the robot stopped temporarily and transferred the collected refuse to the collection box placed at the rear of the robot. Thus, the control followed an intermittent pattern.
A mobile robot driven by open loop control cannot precisely follow a planned path when moving across uneven terrain such as a beach. This issue is mostly addressed using the odometric dead reckoning method; however, this method is only suitable for short distances because errors tend to accumulate over longer distances. By using closed loop control, “Hirottaro” was able to track its own location at each subgoal on the straight path and then correct its path when moving to the next subgoal. This allowed the robot to trace the planned path without any accumulation of error.

![](https://user-images.githubusercontent.com/46948940/52179878-9322f500-2805-11e9-9e6d-e48c4380b54a.png)


Garbage Collection Robot on the Beach using Wireless Communications 


http://ipcbee.com/vol66/019-IEEA2014-A044.pdf


This article presents the garbage collection robot on the beach using wireless communications. The robot is built on the caterpillar wheels, sizes 52x74x17 cm and the power is supplied from 12V 30Ah battery which is connected to 40W solar cells. The user can control a robot via a program developed from Visual Basic 2005 application based on Window XP. The commands from user are sent via bluetooth to PIC18F4550 for processing. In addition, it is also equipped with an IP camera with added pan/tilt capabilities which relays feedback information to the human operator via Ad-hoc system. The results of robot performances were found that the robot can move with an average speed of 0.5 meters per second on the sand via wireless communication and collect the big garbage with side 12.5 x 49 cm, for example, glass bottles, and plastic, etc. From the experimental results, it can clearly indicate that the proposed robot is superior to handle tasking conveniently, control capability, and operate environmentally friendly.
 Keywords: robot, wireless communications, Ad-hoc network, garbage collecting robot, solar energy, PIC18F4550
Power consumption :
The primary source of power for the robot is the sealed lead acid battery (12V 30Ah). The voltage regulator (LM7805) is used to reduce the 12 Vdc from battery to 5 Vdc for supplying the microcontroller and IP wireless camera. Optoisolator is used to pass the signal from the microcontroller to drive the gate of the RFP50N that is used to drive the motor at 12Vdc. Forty watts of solar cell is used to charge the battery.

Structural configuration :The structure of the robot is made of aluminums sizes 52x74x17 centimeters. The shovel of the robot width is 49 centimeters and the trash box in the robot sizes 35x36x40 centimeters.





Wireless communication module  :   Bluetooth device class-2 USB dongles with a range of 10m and maximum output power as 25mW/4dBm is used to communicate between microcontroller and computer. Bluestrick on the robot is a Bluetooth Serial Port Profile device for wireless serial data communications via the Bluetooth radio system. It is a low cost, compact and easy to use this module. It can connect to the microcontroller via RS232 serial port.


Module|specification|
------|-------------|
Power supply|12 V|
Power consumptions|5V|
Microcontroller|PIC18F4550|
Programming language|C language|
Display|LCD|
Wheel control|DC motor|
Camera|IL wireless camera|




![](https://user-images.githubusercontent.com/46948940/52180154-a3889f00-2808-11e9-90f6-3be29771261b.png)




Automatic Garbage Collector :   


https://www.researchgate.net/publication/325722275_IJSRST1737173_Designing_and_Modeling_of_Automatic_Garbage_Collector







This research aims to design and make AGATOR (Automatic Garbage Collector), a rotor robot model as automatic garbage collector to counter accumulation of garbage in homes and offices. The method of implementation is design and construction. This method includes the identification of needs, analysis of the components required specifically, hardware and software engineering, developing, and testing. The test results obtain data by specification of AGATOR include MC 8051 and Bluetooth module with 5 V voltage and IC Driver with 12 V voltage Support devices of the robot are mechanical robot, robot control system, sensor system. Maximum load drives the garbage receptacle until 5 kg.





