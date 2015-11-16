![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/analogWrite.png)



**Snap! tab location**: Sensing tab.

This command block configures a pin for PWM output.

Enter the pin number and PWM value in the range of 0-255. 
 
###Debugging Values
| Debugger Value | Explanation |
|  -------------- |  ------------ |
| 0 | No Error |
| 4-1 | The pin number specified is not an integer value |
| 4-2 | The pin number specified is not a valid analog pin number |
| 4-3 | This pin does not support PWM |
| 4-4 | The PWM value must be an integer
| 4-5 | The PWM value must be in the range of 0-255
