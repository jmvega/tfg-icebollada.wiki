# First week
After a talk with the people that is working with the mice about the project, development of some concrete topics.

* PiCamera: There are some problems with the videos that are recording in the laboratory.
    * Not visible timelines in VLC: Obtain the video in .avi format instead of .h264 with the piCamera using Opencv, and observe that in this format the time is visible in VLC. In any case, 
    to be sure that this problem is solved, write in the video the time that the video is running.
![2022-03-09-100832_1920x1080_scrot](https://user-images.githubusercontent.com/49677607/157410178-c5dcfcd7-1891-407c-97f3-60e2111127a5.png)
    * There was a problem with some jumps and streaks in the videos, but apparently this problem doesn't appear with the execution from the piCamera.
    * Weight of the video: The weight obtained for a 1 hour video is 430MB
    * Compression of the video: The compression requires aroun 10 seconds for a 1 hour video.
    * Tried the mice detector done in February with the video the laboratory provided me. The dataset is too little to detect the different mice in these conditions.
![](https://user-images.githubusercontent.com/49677607/157486818-b4340b94-1214-4652-9d6d-15e2543a7f2a.mp4)


* Look for a sensor to measure the ammonia: MQ-135. This value is very important to be taken int account in the laboratory, so will be implemented in the project.

* Find a tool for the user interface: Node-Red.
    * [Installation](nodered.org/docs/getting-started/raspberrypi) on the raspberry pi.
    * Learn how it works. [This video](https://www.youtube.com/watch?v=TlPOQHjNqwk) has been very useful.
    * Try it with AM2315 sensor. 
    * As you can see in the next video, is working in a room with high humidity, that is reduced when the sensor is moved to the window.
![here](https://user-images.githubusercontent.com/49677607/157417944-80bf9e20-ced6-4ea7-b3c1-f1c88ddff10d.mp4
)
    * Also thanks to Node-Red, we can see the results in the phone:
<p align="center">
<img src="https://user-images.githubusercontent.com/49677607/157238536-e69774d4-eecd-4f24-b558-a01a45957b84.PNG" width="280" height="600">
</p>
