# First week
After a talk with the people that is working with the mice about the project, development of some concrete topics.

* PiCamera: There are some problems with the videos that are recording in the laboratory.
    * Not visible timelines in VLC: Obtain the video in .avi format instead of .h264 with the piCamera using OpenCV, and observe that in this format the time is visible in VLC. In any case, to be sure that this problem is solved, write in the video the time that the video is running.
![2022-03-09-100832_1920x1080_scrot](https://user-images.githubusercontent.com/49677607/157410178-c5dcfcd7-1891-407c-97f3-60e2111127a5.png)
    * Problem: The times in VLC and in the video wrote in blue doesn't match after some time.
    * There was a problem with some jumps and streaks in the videos, but apparently this problem doesn't appear with the execution from the piCamera.
    * Weight of the video: The weight obtained for a 1 hour video is 430MB
    * Video compression: The compression requires around 10 seconds for a 1 hour video.
    * Tried the mice detector done in February with the video the laboratory provided me. The dataset is too little to detect the different mice in these conditions.
    [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/mice_detector.jpeg)](https://youtu.be/7_xzQP4739Q "Mice detector")

![](https://user-images.githubusercontent.com/49677607/157486818-b4340b94-1214-4652-9d6d-15e2543a7f2a.mp4)


* Look for a sensor to measure the ammonia: MQ-135. This value is very important to be taken int account in the laboratory, so will be implemented in the project.

* Find a tool for the user interface: Node-Red.
    * [Installation](https://nodered.org/docs/getting-started/raspberrypi) on the raspberry pi.
    * Learn how it works. [This video](https://www.youtube.com/watch?v=TlPOQHjNqwk) has been very useful.
    * Try it with AM2315 sensor. 
    * As you can see in the next video, is working in a room with high humidity, that is reduced when the sensor is moved to the window.
    [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/AM2315.jpeg)](https://youtu.be/fAsG9yDdaLg "AM2315 nodered")

    
![here](https://user-images.githubusercontent.com/49677607/157417944-80bf9e20-ced6-4ea7-b3c1-f1c88ddff10d.mp4
)
    * Also thanks to Node-Red, we can see the results in the phone:
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/157238536-e69774d4-eecd-4f24-b558-a01a45957b84.PNG" width="280" height="600">
</p>

# Second week

* Water level sensor: Try with a pause of 1 seconds at the beginning of the code to see if works having a bit of time before starts to measure, but still not working.

* Added in Node-Red a switch to enable the flow or to stop it. Also added nodes to let save the values measured by the sensor in a CSV in the Desktop. Found helpful documentation [here](https://stackoverflow.com/questions/40089644/node-red-output-a-message-to-csv).
Here is how the final scheme looks like.
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/158590257-df0eedbd-1e5c-4b22-ab7c-f8f24d3c493b.png" width="700" height="200">
</p>

* PiCamera: Try to solve the problem with the timelines in the video, by changing the time writing in the screen to the global time, but the error still persists.

* AMG8833 on Node-Red: Try to show the image on node-red. Based on [this](https://www.youtube.com/watch?v=o97A5IZ9Piw) video, and using also the code downloaded when we first tried the sensor, convert the 8x8 lectures of the sensor to a 32x32 map:
    1. Exec node:
        1. Create a list with the 64 values read by the camera, and map them using map_value function.
        2. Use griddata function to perform the interpolation with the cubic method to obtain a double list of 32x32 values.
    2. Render image:
        1. Node red works with JavaScript. In this function, we define the minimum and maximum temperatures among the values of the current read of sensor.
        2. Calculate the color of the box depending of the temperature in a range between indigo and red.
        3. In HTML, write the disposition of the boxes to make a map of 32x32.
    3. Template: To be able to be seen in the user interface (dashboard).
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/158590374-52a10e09-3da2-4f9b-a4f5-104b1b40cfaf.png" width="600" height="150">
</p>
You can see here a video of how it works, where a hand with 2 fingers can be recognized:

[![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/v1.jpeg)](https://youtu.be/zJK2UYGipvw "Version1 AMG8833")

<p align="center">
  <img src="https://user-images.githubusercontent.com/49677607/158590493-49d19cb0-579e-4413-8006-b60f015178c3.mp4" alt="animated" />
</p>

* AMG8833 on Node-Red - New version: After try to join all the cells in the previous one to look more realistic but without success, try to capture the images of the sensor and show them in the user interface.
    1. Exec node: Print the list of measures read by the camera, 8x8.
    2. Normalise data: Parse the values in JSON and obtain the maximum and minimum values of the current measure.
    3. Colorise: Assign a color depending of the temperature of the pixel.
    4. To be able to show it in the user interface, the image has to be converted to base64.
    5. Image: Define the dimensions the image will have on the UI.
    6. Template: To be able to be seen in the user interface (dashboard).
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/158590640-4da97210-ffe5-4eba-8350-b29d900f01ab.png" width="800" height="150">
</p>

You can see here a video of how it works, where a hand with 1, 2 and 3 fingers can be recognized way better than in the first version:
    [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/v2.jpeg)](https://www.youtube.com/shorts/zJK2UYGipvw "Version2 AMG8833")

<p align="center">
  <img src="https://user-images.githubusercontent.com/49677607/158590800-154f56ee-9e84-4dc6-ba05-3eb467574847.mp4" alt="animated" />
</p>

The changes are based on these references: [Reference 1](https://flows.nodered.org/node/node-red-contrib-image-output), [reference 2](https://discourse.nodered.org/t/displaying-an-image-in-dashboard-from-a-url/27912/5) and [reference 3](https://discourse.nodered.org/t/how-to-generate-an-image-from-the-8x8-raw-heat-map-data-of-an-amg8833-thermal-sensor/31604).


# Third week

* Keep trying to solve the problem of the speed in the videos. Found [this](https://picamera.readthedocs.io/en/release-1.13/faq.html) information and change the code according to it, but no improvements obtained. Also tried with different configurations:
    * Video formats: .avi, .mp4, .h264...
    * With and without OpenCV
    * Changing the framerate (found [here](https://raspberrypi.stackexchange.com/questions/88185/wrong-timing-in-picamera-video-capture))

* Added security to Node-Red platform: Added a username and a password that will be useful and necessary for the privacy. Useful [video](https://www.youtube.com/watch?v=2W5FCicAhbg) and [documentation](https://nodered.org/docs/user-guide/runtime/securing-node-red#http-node-security)
   [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/login.jpeg)](https://youtu.be/kPOPXRbsQmw "Login")

<p align="center">
  <img src="https://user-images.githubusercontent.com/49677607/160899025-f9473821-65c7-4907-9551-0426710d97aa.mp4" alt="animated" />
</p>

It also ask for the login in other devices:
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/160899238-4ecbc769-414b-4d2c-8e5a-c6fd8fa0a8ff.PNG" width="280" height="600">
</p>

* Water level sensor: After try all possible options to make it work with digital reads, bought a MCP3008 Analog to Digital converter to make it work as it should. 
    * Try the [code](https://kookye.com/2017/06/01/design-a-water-level-detector-through-a-raspberry-pi-board-and-water-level-sensor/). The result is that finally the sensor is given different values depending on the level of the water.

* MCP3008: The analog to digital converter requires some [changes](https://denicz.info/2020/11/07/how-to-read-out-analog-signals-sensors-potentiometers-etc-with-raspberry-spi-and-mcp3008/) to work properly. The code found in that link will be useful for the development of the water sensor level code.
    * Connect the ADC to the raspberry following [this steps](https://www.techcoil.com/blog/how-to-use-mcp3008-i-p-chip-to-help-your-raspberry-pi-read-digital-data-from-analog-sensors/). Connect also the water level sensor to pin 0.
    * Implementation on Node-Red: After many attempts to try to get the percentage of the level of water I have realized (said by other users as well) that this sensor is not precise enough. 
    What I have decided to do is set up some ranges of low, low-medium, low-high and high water by testing many times to get the appropriate ranges with the values provided by the ADC.
    I have got a more appropriate [widget on node-red](https://flows.nodered.org/node/node-red-contrib-ui-level).
    Here is a video of how the sensor is working:
    [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/waterlevel.jpeg)](https://youtu.be/bWP4ifBTRz0 "Water level")

<p align="center">
  <img src="https://user-images.githubusercontent.com/49677607/159488507-2224cf3e-7d39-4b22-b1d4-8dd6ca5a3ae1.mp4" alt="animated" />
</p>

* MQ-135: Sensor to measure the ammonia among other different gases. 
    * Connection of the sensor with the ADC and read the [documentation](https://www.olimex.com/Products/Components/Sensors/Gas/SNS-MQ135/resources/SNS-MQ135.pdf)
    * Preheat the sensor: The sensor has been measuring normal conditions during 26 hours.
    

# Fourth week

* Keep trying to find a solution for the duration of the videos. 
After some tries, I have found that, for example, the duration of a record of 60 seconds turns into a video of 68.8, with a framerate of 25. The total number of frames should be (60 * 25 = 1500) 1500 frames but after count them are 1721 (68.8 * 25).
So the problem is that the camera is creating more frames that it should, but not found a solution to this problem yet.
I have also tried the same code in a computer but the problem is there as well.

* Water level sensor: Try to turn the sensor measure from ranges into a percentage, but the measure is not precise and the maximum value variates depending on the moment of measure.

* Seek camera in node-red: Integration of the thermal seek camera in the user interface of node-red, with a web server using flask.
    * [Flask installation](https://towardsdatascience.com/python-webserver-with-flask-and-raspberry-pi-398423cc6f5d)
    * To show the image on the server: [This video](https://www.youtube.com/watch?v=-4v4A550K3w) has been useful to understand how flask works and to have a first contact to it.
    To be able to show the image, I have mix the code that made it work in local and the simple base code of flask.
    * To add buttons to activate and deactivate the camera: [This video](https://www.youtube.com/watch?v=0meTbQQaosU) has been useful to develop this feature.
    * Show it in the user interface with the template node.
    [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/seekcam.jpeg)](https://youtu.be/R2IlAWEXJ6I "Seek camera")
    
<p align="center">
  <img src="https://user-images.githubusercontent.com/49677607/160900434-98346039-4ed7-4051-94bf-008ff2641723.mp4" alt="animated" />
</p>

* Pi cam in node-red: Integration of the pi camera in node-red with a web server using flask.
    * First contact with [multiple buttons](https://predictivehacks.com/?all-tips=how-to-add-action-buttons-in-flask).
    * Create a server to reproduce the image recorded by the piCam and added a button to start/stop the recording of video.[This example](https://towardsdatascience.com/camera-app-with-flask-and-opencv-bd147f6c0eec) has been used and modified to obtain the server as we wanted.
    * Show it in the user interface with the template node.
    [![IMAGE ALT TEXT](https://github.com/jmvega/tfg-icebollada/blob/main/media/picam.jpeg)](https://youtu.be/rqnxl_RQk-U "Picamera")
    
<p align="center">
  <img src="https://user-images.githubusercontent.com/49677607/160899342-555ead6b-4677-4e0c-87ab-32057d257c23.mp4" alt="animated" />
</p>

