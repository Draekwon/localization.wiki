## Real Car

for the real car one should probably use the [monocular undistortion here.](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration)

Afterwards, the car should publish a proper image by itself.
^This needs to be tested yet.

The following links may yield better results:

https://docs.opencv.org/3.3.1/dd/d12/tutorial_omnidir_calib_main.html

based on this paper:

http://www.robots.ox.ac.uk/~cmei/articles/single_viewpoint_calib_mei_07.pdf

## Simulator

I used the [instructions here](https://github.com/AutoModelCar/seat_car_simulator) to get the simulator set up. The most important bit is the map used, where the bottom right is (0,0), the x-axis is "up" and the y axis is "left":
[[/images/original_coordinates.png]]

Once this is set up correctly, we need to do a couple more things to get this working correctly.

First, we turn the top-camera around by 180° so that it views the floor instead of the ceiling. Also, we need the camera to be able to actually see something. For this the camera should just be raised above the car.
For this, look for the file "_catkin_ws/src/seat_car_simulator/seat_car_description/urdf/include/sensors.xacro_".
In this file, look for the "top camera" entry. Here we need to change the "joint_camera_board_to_top_camera" entry like this:
```xml
  <joint name="joint_camera_board_to_top_camera" type="fixed" >
    [...]
    <origin xyz="0.019 0 0.405" rpy="0 ${PI/2} ${PI}"/>
  </joint>
```
The first change is to move the origin to about 41cm above the car (0.0405 -> 0.405). The second change turns the camera top to bottom (-${PI/2} -> ${PI/2}).

Now we need the undistorted camera image. For this I used the _fisheye_camera_matrix_ package included in this project. That package originates from [this project.](https://github.com/AutoModelCar/catkin_ws_user/tree/master/src) It basically lets the user decide when a single image is undistorted enough to be usable, saves the corresponding configuration and uses that configuration afterwards to undistort camera-images in real-time.

### The fisheye_camera_matrix package
To use the package you need to start the manual calibration by executing the _calibrate_offline_manual.launch_ file. This requires an image named _(200,200,0).jpg_ at _[catkin workspace]/../captures_ which will be the basis of the configuration file that will be created. The image name can be customized in the launchfile or by providing the _img_ argument. The image path can only be customized in the source code which obviously requires a rebuild of the package. Now you can move the provided sliders until the image looks as you want it to. On key press this configuration is saved to a default location/filename: _[catkin workspace]/src/test.calib_. The config file name, of course, can also be adjusted by either editing the launchfile or by providing the _calib_ argument on launch. 

Of course, instead of doing all of this you can also just use the config file I created: [CONFIG](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/fisheye_camera_matrix/config/default.calib)

For actually getting an undistorted image two nodes need to be running: First the _camera_matrix_publisher_ and next the _undistorted_image_publisher_. I included the _camera_matrix_publisher_ in the launchfile _undistorted_image_publisher.launch_ so that only this one needs to be launched.
The _camera_matrix_publisher_ requires the previously created config-file, so be sure to either edit the launchfile or provide the proper _calib_ argument on launch.

### Result
The result should look something like this:

[[/images/undistorted.png]]
