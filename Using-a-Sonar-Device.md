![](https://github.com/MrYsLab/s2aio/blob/master/images/examples/sonarWiring.png)

The diagram above shows how to wire an HC-SR04 Ultrasonic Ranging Sensor device for use with s2aio.

The trigger and echo pins are wired together and a single wire is connected to an Arduino digital input. The diagram above uses pin 12.

The pin is enabled using the Set Digital Pin Mo and is monitored using a Read Digital Pin block.
For information about the NewPing Arduino library, see section “3.2 Arduino Sketch”. 
After enabling a digital input pin for Sonar, you may monitor the sensor by using a Read Digital Pin block for that pin.