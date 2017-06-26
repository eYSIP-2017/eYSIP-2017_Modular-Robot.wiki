For this part, we have to follow Alberto's original [instructions](https://hackaday.io/project/9976/instructions) and here are some tips/improvements we learned and implemented while building the modules: 

* For modifying the servos, we used 2.2k ohm resistors at both the potentiometer ends as shown in this [video](https://www.youtube.com/watch?v=ymW0Lwmw14Y). Also, we soldered thin 30 gauge wires inside the servo and brought it out to add resistors. Directly adding the resistors inside was possible but involved a lot of hassle to fit it all back in the tiny case, so this was easier for us. After adding resistors, angles from 180 to 0 are between 140\~130 to 22\~28(vary slightly from motor to motor)

<insert image>

* For step 5, centering the hinge w.r.t the servo motors, once the servo worm is in a perfect position, it is helpful to use a hot soldering iron to just melt a tiny amount of servo worm with and into the hinge part so that it does not move when you screw the worm in.

* We used the thin 30 gauge insulated wires used for the servo modification again for wiring the HC-05 and nRF24 modules. It's thin and fits and bends easily inside the tightly packed modules. Use proper soldered connections or proper connectors everywhere, do not use breadboard jumpers! They are notorious for causing issues.

* 

### Adding Sensors

**This page is under construction**