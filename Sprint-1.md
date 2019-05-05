# Sprint 1
subsystem Name : Movement Of Bot
## Fabrication Plan : 
             The base of the system is made up of aluminum composite material chassie .Then four motor clamps were used to fix the two DC motors and two dummy shafts for two dummy wheels.These DC motors and dummy  shafts are fixed by using M3, M4 of 10 mm length.Then the DC motors are connected to the relay of four channel which is placed on chassie and it is insulated properly by acrylic sheet and then finally these are connected to the ardunio using male to female connector  and also single stand wire.

### Program
int in1=11,in2=12,in3=6,in4=7;
char bval;




void setup() {
  pinMode(in1,OUTPUT);
pinMode(in2,OUTPUT);
pinMode(in3,OUTPUT);
pinMode(in4,OUTPUT);
Serial.begin(9600);
  // put your setup code here, to run once:

}

void loop() {

   if(Serial.available())
{ 
  bval=Serial.read();
  Serial.println(bval); 

  if(bval=='0')
  {
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  digitalWrite(11,HIGH);
    
  }
 
if(bval=='1')
  {
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(10,HIGH);
  digitalWrite(11,LOW);
    
  }

  if(bval=='2')
  {
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(10,LOW);
  digitalWrite(11,LOW);
    
  }

if(bval=='3')
  {
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(10,LOW);
  digitalWrite(11,HIGH);
    
  }
# Sprint 1(movement of bot)



}
  // put your main code here, to run repeatedly:

}


        