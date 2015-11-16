![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/analogWrite.png)

![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/analogPin.png)

**Snap! tab location**: Sensing tab.

This command block configures a pin for PWM output.

Enter the pin number and PWM value in the range of 0-255. If a value larger than 255 is provided,it is allowed to wrap.

The drop down list on the left side allows you to select if data change reports are enabled or disabled. The default is enabled. 

For analog pins, unlike digital pins, enable/disable is specific to the designated pin and not a group of pins.

###Debugging Values
| Debugger Value | Explanation |
|  -------------- |  ------------ |
| 0 | No Error |
| 2-1 | The pin number specified is not an integer value |
| 2-2 | The pin number specified is not a valid analog pin number |
