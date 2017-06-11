## 1. Sharp IR 2Y0A21. 
Interfacing the Sharp IR 2Y0A21 with the Arduino is very simple! The pins from the module are as follows:

![Sharp IR pinout](https://1.bp.blogspot.com/-8-FKOn83ECI/WF68iwu1sXI/AAAAAAAAAN4/OKCRHx7IeDk2Fj8CtFoL3i-ir1SaOhb6ACLcB/s1600/SharpIR_Pinout.jpg)

Connections:
Vo  <---> Arduino Analog Pin (A0)
Vcc <---> 5V
GND <---> GND
The Vo pin from the sensor gives analog values between roughly 0.4V to 2.6V for distances ranging 80cm to 10cm (Voltage decreases as distance increases). So by reading these analog values from Vo pin, we can directly relate it to the distance!

This library [here](https://github.com/guillaume-rico/SharpIR) by guillaume-rico makes the job even simpler for us. Get his library and check out his example code.

## 2. Servo Motor SG90, MG90S and LiPos.
To make a standalone system we'll be powering the Arduino using 2 single cell(1s) Lipos in series as the Arduino Nano Specs recommend 7-12V for the Vin pin.

The servo motor SG90 is a tiny 9g servo. So it doesn't draw much current(as compared to larger servos) and can be directly supplied from the Arduino 5V pin. MG90S is also a micro servo but with metal gears instead of nylon gears as in the SG90. 
Ideally, you would use a separate 5V power supply for the servos but here we source it from the Arduino. So if you face some funky behaviour, switch to an external supply. Note the different color codes for servo cables:

![servo color codes](https://www.mysensors.org/uploads/57c421ad4d04abe84cd93e17/image/servoCables.png)

Connect a single servo to your Arduino pin D9, along with 5V and GND, and load up the Arduino example code under Servo>Sweep. That should test your servos.

## 3. Bluetooth Module HC-05.
There are lots of tutorials available online for this step and these may vary slightly based on the type of module you have. Firstly, try connecting a single HC05 to your Smartphone Bluetooth and use an app such as 'Bluetooth Terminal' on your phone to see if your module works as expected. Try different baud rates (Usually 9600 or 38400) on the HC05 side. Make sure you have 'Both NL & CR' selected while sending data from HC05.

After that, try pairing 2 HC05 modules with each other in Master-Slave configuration using AT commands. Tutorials for this are also widely available. 

If your module has a 'key' pin, connect it to 5V before powering on the module and then release the key pin. This should make your device go into AT mode.

If it has an 'EN' pin with a switch, press the switch and hold before powering the module and release to enter AT mode.

Once in AT mode, open your Serial Monitor and try sending 'AT'. You should get an 'OK' response. Try at different baud rates. If that didn't work, keep holding the button on your HC05 and send 'AT' while it is still pressed. This worked for our modules (We have to keep the button pressed while sending any AT command). 

Follow these steps: [Master_Config](https://github.com/eYSIP-2017/eYSIP-2017_Modular-Robot/blob/master/Basic%20Interfacing/Config_Bluetooth_Master.pdf) and [Slave_Config](https://github.com/eYSIP-2017/eYSIP-2017_Modular-Robot/blob/master/Basic%20Interfacing/Config_Bluetooth_Slave.pdf), to pair the modules.

<img src="https://github.com/eYSIP-2017/eYSIP-2017_Modular-Robot/blob/master/Basic%20Interfacing/Schematics/Config_Bluetooth_ATComm(Slave%20Config).jpg" width="500" height="300" />
<img src="https://github.com/eYSIP-2017/eYSIP-2017_Modular-Robot/blob/master/Basic%20Interfacing/Schematics/Config_Bluetooth_ATComm(Master%20Config).jpg" width="500" height="300" />

Once all the modules are tested, we tried out this small circuit which allowed us to control 2 servos via commands sent from our phone/computer Bluetooth and another servo is controlled using distance measured by the Sharp IR sensor:

![](https://github.com/eYSIP-2017/eYSIP-2017_Modular-Robot/blob/master/Basic%20Interfacing/Schematics/Task2_Servo-3_Nano_HC05.jpg)

Upload the code 'basic_test.ino' to try it out. For connecting your computer, open Bluetooth and search for devices. Pair up with the slave module. After this, you should have a COM port listed in your Device Manager for Bluetooth. Open up that in a Serial monitor and your PC should be connected automatically with the HC05.

## 6. VL53L0X Laser ToF Sensor.

## 5. NRF24L01 RF Module.


