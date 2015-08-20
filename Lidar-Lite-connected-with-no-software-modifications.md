## Lidar Lite is connected to FC without any software modification

The Lidar lite PWN output does not work with a trigger input but an enable input. Thats why I tried to let it always enable (to ground). I was a bit scared that the interrup should run all the time but the looptime does not seem to be changed.

Of course, the distance convertion is not good but it works pretty well. the soft read 3m when it 8.8 but it is OK.
The full range is not reached because of the clamping at 3m.

So here is the wiring :

![Lidar Lite PWM wiring](https://cloud.githubusercontent.com/assets/7744477/9387669/f7d5abce-4761-11e5-9c74-4e05e399c1d2.png)