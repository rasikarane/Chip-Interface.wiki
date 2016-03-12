The working of the project in sequential order is given below:

* On powering on, the HC-SR04 chip emits directional 8 bursts of ultrasonic wave pulse at 40KHz frequency when triggered and starts the inbuilt timer. As this is above the human hearing range, it cannot be heard by humans.    
* In presence of object, these pulses bounce back. The receiver detects these pulses, stops the timer and calculated the return time.    
![](https://raw.githubusercontent.com/rasikarane/Chip-Interface/master/HCSR04Tech.jpg)

* The microcontroller gets this return time from pin 7 and calculates the distance by formula:    
Distance = (Return Time / 2)*(velocity of sound in air)    
* It then converts the distance to desired unit i.e. centimeters or inches using the instructions in library.    
* Next, it analyses the distance to output the results as specified in the code. The project is programmed to output specific range of distance on different color LEDs.    
* Specifically, the green LED is on if the distance is more than 50cm, the yellow LED turns on if the distance is between 20cm and 50cm and buzzer output a low pitch tone, the red LED turns on and buzzer output is high pitch tone if the distance is less tun 20cm.    

The following is the demo link for the project:

[Object Detection using HC-SR04 Ultrasonic Sensor](https://www.youtube.com/watch?v=iVTQ2qvhrl0)


**Value Added**

There are two value added elements that I integrated to the reference examples. First is that I edited the library file and supplementary file for detecting objects and give the required data for it. The original code titled Ultrasonic.h and ultrasonic.cpp  and my code titled ObjDet.h and ObjDet.cpp can be found on the code page. Secondly, I added buzzer and programmed it to output two tones which will work as warning tone and danger tone in my final project.