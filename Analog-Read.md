![](https://github.com/MrYsLab/s2aio/blob/master/images/blocks/analogRead.png)

**Snap! tab location**: Sensing tab.

This reporter block will report the latest analog value for the selected pin. Its valud is normally "assigned" to a data block for use and read in a loop. A small delay is sometimes added to the loop to lessen the burden on the CPU.

![](https://github.com/MrYsLab/s2aio/blob/master/images/examples/analogRead.png)


###Debugging Values
| Debugger Value | Explanation |
|  -------------- |  ------------ |
| 0 | No Error |
| 9-1 | The pin number specified is not an integer value |
| 9-2 | The pin number specified is not a valid analog pin number |
| 9-3 | The pin is not configured for analog input operation |
| 7-4 | The position/angle specified must be an integer |
| 7-5 | The position/angle specfied must be between 0 and 180 |


