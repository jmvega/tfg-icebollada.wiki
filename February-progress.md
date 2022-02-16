# First week
Implementation of sensors

* BME680 BREAKOUT: This sensor is a sensor to measure the air quality, temperature, pressure and humidity.
    * Starting: Read the [documentation of the sensor](https://shop.pimoroni.com/products/bme680-breakout) and installed the [libraries needed](https://github.com/pimoroni/bme680-pythonFisrt).
    * Problem: i2c connections. When executing i2cdetect -y 1, the table appeared empty.
    * Solution: After installing the [requirements](https://learn.pimoroni.com/article/getting-started-with-bme680-breakout) and doing a [research](https://raspberrypi.stackexchange.com/questions/112112/i2c-interface-not-detected) the problem has been solved.
    * Next steps: After being able to obtain the measurements, some additions:
        * Save values in csv: While the sensor is saving information, save it in a cvs file that rewrites everytime it starts from zero.
        * Plot a graphic: While the sensor is executing, sows 4 graphics in real time to better see the values through the time.

* CCS811: This sensor is to measure the air quality. 
    * Starting: Reading the [documentation of the sensor](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ccs811-air-quality-sensor.pdf) and installed the [libraries needed](https://www.howtoraspberry.com/2022/02/how-to-use-the-ccs811-gas-sensor-on-raspberry-pi/) [and]https://www.howtoraspberry.com/2022/02/example-python3-script-for-adafruit-mpl115a2/).
    * Problem: Again, found the i2c problem. 
    * Explanation: Found that this sensor is not [compatible with raspberry pi](https://learn.adafruit.com/adafruit-ccs811-air-quality-sensor) anymore 