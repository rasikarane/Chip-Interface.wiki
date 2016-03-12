The code that is uses for the project is given below:

    #include "Ultrasonic.h"

    Ultrasonic ultrasonic (6,7);

    const int ledgreen = 13;
    const int ledyellow = 12;
    const int ledred = 11;
    long microsec = 0;
    float distanceCM = 0;

    int notes[] = {300, 600};

    void setup () {
    Serial.begin(9600); 

    pinMode(ledgreen,OUTPUT); 
    pinMode(ledyellow,OUTPUT); 
    pinMode(ledred,OUTPUT); 
    }

    void loop () {
    microsec = ultrasonic.timing(); 
    distanceCM = ultrasonic.convert(microsec, Ultrasonic::CM); 

    ledDistance();

    Serial.print(distanceCM);
    Serial.println(" cm");
    delay(100);

    }

    void ledDistance() {

    digitalWrite(ledgreen,LOW);
    digitalWrite(ledyellow,LOW);
    digitalWrite(ledred,LOW);

    if (distanceCM > 50) {
    digitalWrite(ledgreen,HIGH);
    noTone (3);
    }

    if (distanceCM <=50 and distanceCM >= 20) {
    digitalWrite(ledyellow,HIGH);
    tone (3,notes[0]);
    }

    if (distanceCM < 20) {
    digitalWrite(ledred,HIGH);
    tone (3,notes[1]);
    }
 
    }


To make this code work, I used a library file and a supplementary file. The library file is used to synchronize and connect the HC-SR04 Ultrasonic sensor with the Arduino. The supplementary file contains the conversion formulae to convert the return time to distance measured in centimeter or inches by writing on the Trigger Input pin and reading the Echo Output pin of the sensor module. The codes are linked below:

Library: [ObjDet.h](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/ObjDet.h)    
Supplementary: [ObjDet.cpp](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/ObjDet.cpp)

The two files linked above are the files that I edited from reference code that I used. I had to make these changes in order to make these files work for my project for object detection whereas the original library was designed to find standard deviation. The original code are linked below:
Original Library: [Ultrasonic.h](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/Ultrasonic.h)    
Original Supplementary: [Ultrasonic.cpp](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/Ultrasonic.cpp)    

Other codes that I referred are attached below:    
[Ultrasonic Demo](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/UltrasonicDemo.pde)    
[Ultrasonic Standard Deviation](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/UltrasonicStdDev.pde)    
[Obstacle Sensor](http://www.buildcircuit.com/obstacle-sensor-using-arduino-and-hcsr04/)    
[Distance detection with Buzzer](http://www.instructables.com/id/Arduino-Distance-Detector-with-a-Buzzer-and-LEDs/?ALLSTEPS)     