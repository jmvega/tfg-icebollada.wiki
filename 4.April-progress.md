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
* Get a first diagram of the classes of the sensor with UMLet.
![1-UMLet](https://user-images.githubusercontent.com/49677607/165578445-6e72cb35-d4df-411d-a0bb-57096add2778.jpeg)

# Third/Fourth week
* Try to approximate the behavior of the water level sensor to an equation to better get the values. As can be observed is u = 5.7*e^(0.0183x)
![equation_waterlev](https://user-images.githubusercontent.com/49677607/165579561-af95e17e-22b9-4de0-a415-8dad4dbf09c9.png)
    * Observed that is valid for some reads, but not for all.
* Improve the UMLet diagram.
![2-UMLet](https://user-images.githubusercontent.com/49677607/165997640-040ac8e1-ebfa-4188-adf2-372bcc0c03cb.jpeg)

* Convert all the python files created into classes following the UMLet diagram.
    * Add one thread for each sensor to have a main file working for each sensor and save all the information in a csv file.
* Integrate all the sensors in Node-Red.
    * Adding a button to start/stop the system. Also added a led in the board that is on or off depending on the state of the system.
    * Using a exec node to execute the main file.
    * Using multiple node functions (one per sensor) to process the output given by the exec node to obtain the value of the sensor that has to be processed.
    * Adding different widgets to let the user understand easily the state of each sensor.
* Since the problem of the water level sensor persists, added in Node-Red a calibration button to calculate the ranges each time basing on the maximum level of water value.
* BME680: Added a function to calculate the air quality, after a preheat of 50 readings, based on the gas resistence and the humidity of the environment. The air quality is measured in %. 

https://www.youtube.com/watch?v=R-hkzqjRMwM
