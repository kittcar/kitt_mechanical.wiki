Components:
* 1x Motor Driver
* 2x 5v Regulators
* 1x RPi Prototyping Board
* 1x MCU
* 1x Ruckus
[[/images/balor_stock-min.png]]
[[/images/balor_components-min.png]]
***

## Take out and disconnect the battery
Flip the car over and take out the screw
[[/images/balor_battery-min.png]]
Disconnect and remove the battery
[[/images/balor_battery2-min.png]]

## Remove the servo
Disconnect the servo
[[/images/balor_servo-min.png]]
[[/images/balor_servo2-min.png]]
Remove it 
[[/images/balor_servo3-min.png]]

## Check your parts!
These regulators needed tuning. Rotate them counter-clockwise 20+ times until the voltage drops
[[/images/balor_regulator-min.png]]
When they are all at 5v, use some HOT GLUE to keep it in place
[[/images/balor_regulator2-min.png]]

## Connect the RPi and the Teensy
Put the Teensy on the breadboard or PCB and wire the 5v and ground out from the Pi to the Teensy
<insert pics here>
Wire another 5v and ground out from the RPi to the terminal strips on the bread board
<insert pic here>

## Connect the motor driver
Remove the two headers from the motor driver as shown below:
<insert pic here>
Connect the motor driver to the Teensy with the following connections:
<insert pic and more detail on pins here>

## Connect the regulators
Connect the Vin and Ground of the regulator to the terminal strips

## Boot up the RPi!