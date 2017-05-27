## 1. Sharp IR 2Y0A21 
Interfacing the Sharp IR 2Y0A21 with the Arduino is very simple! The pins from the module are as follows:
![Sharp IR pinout](https://1.bp.blogspot.com/-8-FKOn83ECI/WF68iwu1sXI/AAAAAAAAAN4/OKCRHx7IeDk2Fj8CtFoL3i-ir1SaOhb6ACLcB/s1600/SharpIR_Pinout.jpg)

Connections:
Vo  <---> Arduino Analog Pin (A0)
Vcc <---> 5V
GND <---> GND
The Vo pin from the sensor gives analog values between roughly 0.4V to 2.6V for distances ranging 80cm to 10cm (Voltage decreases as distance increases). So by reading these analog values from Vo pin, we can directly relate it to the distance!

This library [here](https://github.com/guillaume-rico/SharpIR) by guillaume-rico makes the job even simpler for us. Get his library and check out his example code.

## 2. Servo Motor SG90 and LiPos.
To make a standalone system we'll be powering the Arduino using 2 single cell(1s) Lipos in series as the Arduino Nano Specs recommend 7-12V for the Vin pin.
The servo motor SG90 is a tiny 9g servo. So it doesn't draw much current(as compared to larger servos) and can be directly supplied from the Arduino 5V pin. Ideally, you would use a separate 5V power supply for the servos but here we source it from the Arduino.

# <Under Construction>

