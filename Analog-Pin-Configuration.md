![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/analogPin.png)

**Snap! tab location**: Sensing tab.

This command block configures an analog input pin (pins marked with an Arduino'A' designator).

Enter the pin number without the letter 'A', for example to enter pin A5, just enter 5.

The drop down list on the left side allows you to select if data change reports are enabled or disabled. The default is enabled. 

For analog pins, unlike digital pins, enable/disable is specific to the designated pin and not a group of pins.

###Debugging Values
| Debugger Value | Explanation |
|  -------------- |  ------------ |
| 0 | No Error |
| 2-1 | The pin number specified is not an integer value |
| 2-2 | The pin number specified is not a valid analog pin number |
