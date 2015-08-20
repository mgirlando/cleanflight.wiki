Wiring is the same as before ([Wiring](https://github.com/mgirlando/cleanflight/wiki/Lidar-Lite-connected-as-PWM-with-no-software-modifications))

The sofware needs to be ajusted for :
  * detection if HCSR04 or Lidar Lite
  * adjust scaling (10µs per centimeter)

Fisrt I was to develop a new driver 95% identical to HCSR04, to add a new feature, to modify sonar.c and so on. But the main difference is that Lidar can run in it own.

So during init, at the end, wait for 100ms (to be defined) and if a value is read then it's a Lidar.