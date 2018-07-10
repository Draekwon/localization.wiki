## Real Car

for the real car one should probably use the [monocular undistortion here.](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration)

Afterwards, the car should publish a proper image by itself.
^This needs to be tested yet.

## Simulator

I used the [instructions here](https://github.com/AutoModelCar/seat_car_simulator) to get the simulator set up. The most important bit is the map used, where the bottom right is (0,0), the x-axis is "up" and the y axis is "left":
![](https://github.com/AutoModelCar/seat_car_simulator/blob/master/road_description/urdf/roads/dae/png/Lab_map_600x400.png)

Once this is set up correctly, we need to do a couple more things to get this working correctly.

First, we turn the top-camera around by 180° so that it views the floor. Also, we need the camera to be able to actually see something. For this the camera should just be raised above the car.
For this, look for the file "_catkin_ws/src/seat_car_simulator/seat_car_description/urdf/include/sensors.xacro_".
In this file, look for the "top camera" entry. Here we need to change the "joint_camera_board_to_top_camera" entry like this:
```xml
  <joint name="joint_camera_board_to_top_camera" type="fixed" >
    [...]
    <origin xyz="0.019 0 0.405" rpy="0 ${PI/2} ${PI}"/>
  </joint>
```
The first change is to move the origin to about 41cm above the car (0.0405 -> 0.405). The second change turns the camera top to bottom (-${PI/2} -> ${PI/2}). 

Now we need the undistorted camera image. For this I used the _fisheye_camera_matrix_ package included in this project.

This package gets rid of any distortion and creating a bird's eye perspective in one go by manually selecting parameters on a slider. You could do that yourself by executing the _calibrate_offline_manual.launch_ file or just by using [the one I created](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/fisheye_camera_matrix/config/default.calib) and included in this project.

Next 2 Nodes need to be started: First the _camera_matrix_publisher_ and next the _undistorted_image_publisher_. I included the _camera_matrix_publisher_ in the launchfile _undistorted_image_publisher.launch_ so that only this one needs to be launched.

### Result
The result should look something like this:

![](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/local_localization/images/image.png)