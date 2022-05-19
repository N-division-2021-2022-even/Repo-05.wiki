#   GATHERING INFORMATION
##   **SMART DUSTBIN**
      
### Need statement 
Stationary tools:- Smart dustbin 
   
### WHAT IS SMART DUSTBIN ?
Smart Dustbin as its name represents it works smartly or we can say that it is an automatic dustbin. it works like when you will come in front of this dustbin it will open automatically with the help of a servo motor. so there is some sensor work to detect the object in front of the dustbin.

smart Dustbin is a very good project from the Arduino board. it works likewise smart things. we can say that, It is a decent gadget to make your home clean and attractive. due to practically all offspring of home consistently make it grimy and spread trash to a great extent by paper, rappers and numerous different things.

kids have fun with this dustbin they play with the dustbin and in the play of them they clean your home as well because every time they use the smart Dustin and it attract the kids. they generally will be utilized to through all trash and waste into this smart dustbin.

![image](https://user-images.githubusercontent.com/105188966/169264652-24f2b5f2-46f0-44b0-a8b6-64381e322361.png)
                  
### FUNCTION:
This smart bin sense the person or object using ultrasonic sensor which send the message to servo motor using arduino. When the person comes closer to smart dustbin then the dustbin cap will automatically open for your waste and after some time it will automatically close.

![image](https://user-images.githubusercontent.com/105010596/168459413-044e98e7-282a-4d7a-bb90-8ea505e963d6.png)

### ELECTRICAL COMPONENTS :-
1. Arduino 

![image](https://user-images.githubusercontent.com/105188966/169270842-8a8284a6-70a6-4962-8b66-13b7f2b2fe2c.png)

Arduino Uno is an open-source microcontroller board based on the processor ATmega328P. It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a USB connection, a power jack, an ICSP header and a reset button. It contains everything needed to support the microcontroller. Just plug it into a computer with a USB cable or power it with an adapter to get started. You can experiment with your Arduino without worrying too much about it. In the event of a worst case scenario, you could buy a new one as the Uno is very economical

2. HC-SR04 Ultrasonic Sensor Module  

![image](https://user-images.githubusercontent.com/105188966/169270997-20950738-972d-43b1-a1d8-4f1f26304895.png)

HC-SR04 is an ultrasonic distance sensor used for measuring the distance at which an object is located. The principle used by this sensor is called SONAR. It is perfect for small robotics projects such as obstacle avoiding robot, distance measuring device etc. It has two parts, one emits the ultrasound sonar to measure the distance to an object. The other part is the receiver which listens for the echo. As soon as the ultrasound hits the object it bounces back and is detected by the receiver. The time taken for the wave to come back decides the distance of the object being measured.

3. TowerPro SG90 Servo Motor  

![image](https://user-images.githubusercontent.com/105188966/169271134-697dfda0-812a-4818-920a-d402c4b37a0d.png)

The micro servo 9G is a light, good quality and very fast servo motor. This servo is designed to work with most radio control systems. It is perfect for small robotics projects. The SG90 mini servo with accessories is perfect for remote-controlled helicopters, planes, cars, boat,s and trucks.

4. Connecting Wires

![image](https://user-images.githubusercontent.com/105188966/169271715-76440ca0-dede-4090-a3f5-fe93cc747bc5.png)

5. 5V Power Supply

![image](https://user-images.githubusercontent.com/105188966/169271959-4a8bf21e-f467-4bbd-9fff-2e8c961da43a.png)
  
6. A small dustbin with hinged lid  

![image](https://user-images.githubusercontent.com/105188966/169272175-8e4deccc-22ac-4fa3-b5b0-b12806ff96b5.png)

7. Miscellaneous (glue, plastic tube, etc.) 

![image](https://user-images.githubusercontent.com/105188966/169272265-35f5041d-96a7-46f3-859a-c61c9756511f.png)

### PROCEDURE
1. SERVO MOTOR CONNECTION SETUP: 
Now,  let  me  take  you  through  the  actual  setup and  build  process  of  the  Smart  Dustbin  using Arduino. First,  I will start with the mechanism to open the lid. As you might have already guessed, I  have  used  a  Servo  Motor  for  this  purpose.  In order to  open the  lid,  I have  fixed a small plastic tube  (like  an  empty refill  of  a  ball-point  pen) to the servo horn (a single ended horn) using instant glue.  For  this  mechanism  to be  able  to open  the lid of the dustbin, it must be placed near the lid. In  this  the  actual  setup  of  dustbin  design  and build the system by using  Arduino.  Starting with the mechanism  of  opening the lid  of dustbin, for this purpose Servo  motor has been used.To  open the lid,  I have  attached a  small plastic  tube  (like an  empty  refill  of  a  ball-point  pen)  to  the  servo horn (a single ended horn) using instant glue. 

![image](https://user-images.githubusercontent.com/105188966/169265328-12961dee-d08b-4612-8fc8-6ad455390dd2.png)

2. WIRING  UP  THE  COMPONENTS:  
The  final step in the build process is to make the necessary connections  using  long  connecting  wires  as  per the  circuit  diagram  and  securing  these  wires  so that  they  don’t  hang  around.  All  the wires  from both  the  components  i.e.  Ultrasonic  Sensor  and Servo Motor  are  connected  to  respective  pins  of Arduino. This finishes up the build process of the Smart  Dustbin.InArduino  Code  has  been submitted,  and  with  all  hardware  and  software connection  in  Dustbin.  We  will  run  our  dustbin, wait its working or not. 

![image](https://user-images.githubusercontent.com/105188966/169269681-d0141102-95fa-4e38-ade3-94582545d28e.png)

### CIRCUIT INFORMATION AND WORKING :-

The circuit diagram of smart dustbin  is shown  in given  below.Arduino  Uno  board  consist ATmega328  P  microcontroller,  it  is  important component  of  UNO  board.  In  this  other components  are  present  like  a  power  supply, ultrasonic module and servo motor etc. The ultrasonic  sensor  echo pin  and trigger pin  is connected  to  pin  digital  pin  D7  and  D8.  The +Vcc  pin  is  connected  to  +5V  supply  and  GND pin  is  connected  to  ground  pin  of  arduino  Uno board. The control  (PWM) pin  of  servo motor  is connected  to  digital  pin  D9  of  arduino.  Hence, servo motor is used to open the cap of dustbin. For this  project and  components used,  the preset level  of  distance  between  dustbin  and  hand  is fixed to 40 cm. Ultrasonic Sensor: This sensor is used in to locate the  distance  between  the  smart  dustbin  and hand/object come near to it. The principle behind finding distance of obstacle is sonar wave. It only detects  obstacle  when  Trigger  pin  receive  high pulse for  the period  more  than  10  us. When  this sensor verifies  the presence  of  hand  (obstacle)  it starts to send eight cycles of ultrasonic burst at 40 KHz  and  then  it  waits  for  reflected  ultrasonic signal. Ultrasonic sensor  module has two drums. One of the  drums  is  used  for  transmitting  the  pulse  of ultrasonic and the second drums are for receiving the ultrasonic signal. When ultrasonic detect/sense object, the echo pin of module is set high. Waiting period of reflected pulse  is  completely  dependent  upon  the  location of obstacle. When the echo signal is obtained, we can calculate the distance by using the formula Distance (in cm) = (duration/2) / 29.1 Initially,  the  cap  of  dustbin  is  switched  back  to zero-degree position  (Close) by  the servo  motor. The  controller  keeps  on  monitoring  the  signal receive from ultrasonic  module. When ultrasonic module detects an obstacle, the controller check if it crosses  a  threshold distance  value set  for  open the cap of dustbin.  As  soon  as  that  happens,  the  controller  triggers the  servo  motor  when  then  open  the  cap  for limited line  (as  set in code part). 

 For  this system prototype set time is given for 2 second. Here in this project also used an ON/OFF switch, in  order  to  activate  and  de-activated  the  smart dustbin whenever require as per situation. A pull-up resistor of 10K is connected in series of switch as shown in  circuit  diagram in order to  solve the de-bouncing problem. We  can  also  use  Arduino  NANO  instead  of Arduinouno. Do  not have  to change  source code because the board use identical pin for controlling servo motor, switch and ultrasonic sensor. The  simplest  part  of  the  project  smart  dustbin using arduino is software part because it is clean, simple  and  easy  to  understand.  The  program check the distance had also used “Servo.h” inbuilt library function for servo operation. It can assume any  value  of  motor  rotation  using “myServo.write(angle)” function but here we had only use two state of position (1) zero degree and (2) 180.


![image](https://user-images.githubusercontent.com/105010596/168459526-466d87c1-5d1c-448f-9367-25818fc5e3c0.png)

### WORKING :- 
After  wiring  and  attaching  all  the  devices  and setting up to  the Smart  Dustbin,  now observe  all the  important  setup  whether  they  are  well connected or something missed.  After  connection  set  up  now  next  step  is  to submit/upload code in Arduino and supply power to the circuit.  When  system  is  powered  ON,  Arduino  keeps monitoring  for  any  things  that  come  near  the sensor at give range. When  Ultrasonic  sensor  detect  any  object  for example  like  hand  or  others,  here  Arduino calculates its  distance and  if it  less  than a  certain predefines  value  than  servo  motor  get  activate first and with the  support  of the  extended arm of the lid. Lid  will  open  for  a  given  time  than  it  will automatically close.
 
### ADVANTAGES :- 
Following  are  the  advantages  of  using  Smart dustbin:
* A reduction  in  the  number  of  waste collections  needed  by  up  to  80%, resulting in less manpower, emissions, fuel use and traffic congestion.  * A reduction  in  the  number  of  waste bins needed.
* Maintain  environment hygiene  (i.e.  no overflowing  of  waste  and  less unpleasant odor ).
* It  will  help  in  bringing  evolution  by technology in term of cleanliness.

![image](https://user-images.githubusercontent.com/105188966/169271215-ce93fbfc-a56a-4fa6-8d3a-42f121635c45.png)

### CONCLUSION :-  
Here we  are  going  to  make  an  evolution  changes toward  cleanliness.  The  combination  of intelligent  waste  monitoring  and  trash compaction  technologies,  smart  dustbins  are better  and  shoulders  above  traditional garbage  dustbin.  It  is  equipped  with  smart devices  like  sensor  Arduinoetc.Lid  of  the dustbin  will  automatically  open  when  an object  comes  near  to  the  dustbin  and  after certain time period it will close the lid. For  social  it  will  help  toward  health  and hygiene,  for  business  for  we  try  to  make  it affordable  to many  as  many  possible. So  that normal people to rich  people can take  benefit from  it.  Believe  this  will  bring  something changes  in  term  of  cleanliness  as  well technology.So our next work will be adding one more sensor which will sense whether our dustbin is full or not. And  there  will  be a display will be added so that user can notify that dustbin is full or no.
