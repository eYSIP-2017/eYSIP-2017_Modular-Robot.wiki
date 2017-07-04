For this part, we have to follow Alberto's original [instructions](https://hackaday.io/project/9976/instructions) and here are some tips/improvements we learned and implemented while building the modules: 

* For modifying the servos, we used 2.2k ohm resistors at both the potentiometer ends as shown in this [video](https://www.youtube.com/watch?v=ymW0Lwmw14Y). Also, we soldered thin 30 gauge wires inside the servo and brought it out to add resistors.
![modified servos](https://s19.postimg.org/gtj0prlb7/IMG_20170626_102122.jpg)
Directly adding the resistors inside was possible but involved a lot of hassle to fit it all back in the tiny case, so this was easier for us. After adding resistors, angles from 180 to 0 are between 140\~130 to 22\~28(vary slightly from motor to motor)

* Upon screwing the servo to the hinge face, you will have to file the tip of the screw which comes out.
  ![filed screw](https://s19.postimg.org/bj9gkqboj/IMG_20170627_122626.jpg)

* For step 5, centring the hinge w.r.t the servo motors, once the servo worm is in a perfect position, it is helpful to use a hot soldering iron to just melt a tiny amount of servo worm with and into the hinge part so that it does not move when you screw the worm in.

* We used the thin 30 gauge insulated wires used for the servo modification again for wiring the HC-05 and nRF24 modules. It's thin and fits and bends easily inside the tightly packed modules. 
![bluetooth rf24 wiring](https://s19.postimg.org/55oyv7w6b/IMG_20170626_102236.jpg)
![internal wiring](https://s19.postimg.org/j0inzy17n/IMG_20170627_185540.jpg)
Use soldered connections or proper connectors everywhere, do not use breadboard jumpers! They are notorious for causing issues. Also, all the servo Vcc and GND pins were put together using perf board.

* The power switch wasn't soldered directly but connected using a pair of male and female header pins. This enables the bot to be easily disassembled.
![switch arrangement](https://s19.postimg.org/3t2ofl9cz/IMG_20170627_192406.jpg)

* For charging of the batteries externally, we brought out the battery terminals externally at the female part using double rowed female headers
![external charging header](https://s19.postimg.org/srfzpwzoj/IMG_20170626_140107.jpg)
This is the internal circuitry:<br>
![bat charging circuit](https://s19.postimg.org/dugpge17n/IMG_20170703_151226.jpg)

### Adding Sensors

![sensor pic1](https://s19.postimg.org/y44u41nkz/IMG_20170626_135923.jpg)

![sensor pic2](https://s19.postimg.org/utl2hwn1f/IMG_20170619_214208.jpg)

![sensor wiring](https://s19.postimg.org/4u7iigfqb/IMG_20170626_135906.jpg)

A sensor was added to the female base face. Just cut a rectangular notch about the size of the sensor and hot glue it in place. Send the Vcc, GND, SDA and SCL wires through the hinge to the other side and solder it to the Arduino Nano.

This is the final schematic:
![final schematic](https://s19.postimg.org/9cx8qmvmr/Modular_Schematic_bb.jpg)