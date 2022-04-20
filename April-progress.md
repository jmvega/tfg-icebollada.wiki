# First week
* Creation the model of sensors with fritzing and write the use of all of them.
* Join all the sensors that work with I2C connection by connecting as in previous scheme, since they have different addresses. It can be seen that now I2C recognises two sensors.
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/161975400-0dc02674-51c3-4f21-b621-830d744ae500.png" width="500" height="200">
</p>

* Try if all the sensors together work properly.
    * Problems: 
        * The sensors that work with I2C (AMG8833, BME680 and AM2315) didn't appear in the I2C scan. 
        After some reboots, modifications on configuration files and some time, AMG8833 and BME680 have been detected. Don't really now where the problem is.
        * AM2315 doesn't appear. Found the same problem [in this forum](https://forums.adafruit.com/viewtopic.php?f=19&t=178326) but the solution with the exception doesn't work.
        If is connected to 5V, sometimes works, but sometimes I2C keeps not detecting.
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/161975429-c57277ad-09fa-4b95-a894-04cc3eb94ad5.png" width="500" height="200">
</p>

# Second week
* Keep trying to solve the problem with the videos recorded. Tried different cameras and different devices, but the problem appears in all the records.
* Trying to change the range values of the water level sensor to a percentaje, but the sensor is not precise enough. 
    * Also observed that after some time measuring water, it starts to rust.
* Starting to write the paper.
* Create a view of the connections using [fritzing](https://fritzing.org).
* Convert the codes of each sensor to classes.
* Create a diagram of the classes with UMLET.
https://www.teachmemicro.com/mq-135-air-quality-sensor-tutorial/
https://forum.arduino.cc/t/mq135-nh3-right-value-of-ppm/485354/4
https://circuitdigest.com/microcontroller-projects/interfacing-mq135-gas-sensor-with-arduino-to-measure-co2-levels-in-ppm

