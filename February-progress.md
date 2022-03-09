# Second week
Implementation of sensors

* BME680 BREAKOUT: This sensor is a sensor to measure the air quality, temperature, pressure and humidity.
    * Starting: Read the [documentation of the sensor](https://shop.pimoroni.com/products/bme680-breakout) and installed the [libraries needed](https://github.com/pimoroni/bme680-python).
    * Problem: i2c connections. When executing i2cdetect -y 1, the table appeared empty.
    * Solution: After installing the [requirements](https://learn.pimoroni.com/article/getting-started-with-bme680-breakout) and doing a [research](https://raspberrypi.stackexchange.com/questions/112112/i2c-interface-not-detected) the problem has been solved.
    * Next steps: After being able to obtain the measurements, some additions:
        * Save values in csv: While the sensor is saving information, save it in a cvs file that rewrites everytime it starts from zero.
        * Plot a graphic: While the sensor is executing, sows 4 graphics in real time to better see the values through the time.

* CCS811: This sensor is to measure the air quality. 
    * Starting: Reading the [documentation of the sensor](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ccs811-air-quality-sensor.pdf) and installed the [libraries needed](https://www.howtoraspberry.com/2022/02/how-to-use-the-ccs811-gas-sensor-on-raspberry-pi/) and [these requirements](https://www.howtoraspberry.com/2022/02/example-python3-script-for-adafruit-mpl115a2/).
    * Problem: Again, found the i2c problem. 
    * Explanation: Found that this sensor is [not compatible with raspberry pi](https://learn.adafruit.com/adafruit-ccs811-air-quality-sensor) anymore.


# Third week

* PiCamera: [Installation](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera) and test of the camera.
    * Object recognition: Information found for the object detection. For embebeed systems as raspberry, TensorFlow Lite is a good option. Installation following [this video](https://www.youtube.com/watch?v=mNjXEybFn98).
    * Mice dataset: Default dataset of TensoFlow Lite hasn't got any dataset to recognize mice.
    Since I haven't found any mice dataset so far to try with the PiCamera and TensorFlow Lite, I have collected 60 pictures of mice and labeled them as mouse with [labelImg](https://pypi.org/project/labelImg/) following [this video](https://www.youtube.com/watch?v=-ZyFYniGUsw), training a model for object detection using my own data of mice.
    The dataset has been trained with different models. Selection of the best model to do the detection based on [this video](https://www.youtube.com/watch?v=twtBcfonSyE).
In the next video you can see the fastest model (less accurate) with 3 sample images.
![](https://user-images.githubusercontent.com/49677607/157486225-c680bcaf-e2ad-4fad-99cc-250a9ce491a5.mp4)
In this one the mice detection is done with a model a bit more accurate. You can see that the values are higher, but it requires that the fps are lower.
![](https://user-images.githubusercontent.com/49677607/157484999-20d9628b-ce0c-47be-bfb7-4d1b31a72220.mp4)

* AMG8833: This is a thermal camera sensor.
    * Starting: Read the [documentation of the sensor](https://learn.adafruit.com/adafruit-amg8833-8x8-thermal-camera-sensor/raspberry-pi-thermal-camera) and installed the [libraries needed](https://howchoo.com/pi/using-a-thermal-camera-with-a-raspberry-pi).
    * Next step: Execution of the code given as example to see how it works.

* DS18B20: This is a waterproof sensor to measure the temperature.
    * Starting: Read the [documentation of the sensor](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/) and configuring the system.
    * Next step: Execution of the [code](https://github.com/israel-dryer/Raspberry-Pi-Sensors/blob/master/ds18b20_single.py) given as example to see how it works.

* AM2315: This sensor is to measure the humidity and temperature.
    * Starting: Read the [documentation of the sensor](https://learn.adafruit.com/am2315-encased-i2c-temperature-humidity-sensor/python-circuitpython), installed the libraries and conected to the raspberry.
    * Next step: Execution of the code given as example to see how it works.

* Seek thermal camera: As it name says, is a thermal camara, used commonly in devices as smartphones.
    * Starting: Connection and installation of some [examples](https://pypi.org/project/seekcamera-python/).
    * Problem: [Problem](https://github.com/seekthermal/seekcamera-python/issues/14) with libseekcamera.so library, can't be found. 
    * Solution: Solution found [here](https://developer.thermal.com/support/solutions/articles/48001181458-seek-thermal-sdk-v4-1).


# Fourth week

* Seek thermal camera: [Installation](https://pypi.org/project/seekcamera-python/) of the necessary requirements.
    * Problem: The installation doesn't provide the library libseekcamera.so, necessary for the use of it. Found the same problem [here](https://github.com/seekthermal/seekcamera-python/issues/14).
    * Solution: Solution found [here](https://developer.thermal.com/support/solutions/articles/48001181458-seek-thermal-sdk-v4-1), being able to download the library. It's necessary to sign up and receive the acceptation of the webpage (it can take a while).
    * Execution: Try to run the samples got on the installation but a problem with opencv appears. Solution found [here](https://www.programmersought.com/article/57453207651).

* Water level sensor: This sensor is used to measure the level of water.
    * Problem: Try to make it work, since is an analog sensor and the raspberry only works with digital pins. Tried with only digital reads, but the value doesn't change in any moment.

* CCS811
    * Try to solve the problem found the second week by [stretching the clock on i2c](https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/i2c-clock-stretching), but the problems persists.