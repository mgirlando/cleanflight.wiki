The Lidar lite PWN output does not work with a trigger input but an enable input. Thats why I tried to let it always enable (to ground). I was a bit scared that the interrup should run all the time but the looptime does not seem to be changed. The default speed is 250Hz but the PWM output is between 200Hz (0m) to 25Hz (40m)

Of course, the distance convertion is not good but it works pretty well. The soft reads 3m when it is 8.8m but it is OK for relative hold.
The full range is not reached because of the clamping at 3m.

So here is the wiring :

![Lidar Lite PWM wiring](https://cloud.githubusercontent.com/assets/7744477/9387669/f7d5abce-4761-11e5-9c74-4e05e399c1d2.png)