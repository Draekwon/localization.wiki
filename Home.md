# MATRIX localization for autonomous model cars

This project implements the [MATRIX-Localization](http://page.mi.fu-berlin.de/rojas/2003/matrix.pdf) for autonomous model cars.

This is accomplished in 3 Parts:
- [creating a potential field of a given map](https://github.com/Draekwon/localization/wiki/Creating-the-potential-field)
- [getting a bird-view image of the area around the car](https://github.com/Draekwon/localization/wiki/Getting-a-bird-view-image)
- [applying the image to the potential field to get a torque and movement vector to move the car position and orientation in the appropriate directions](https://github.com/Draekwon/localization/wiki/MATRIX-application)

## Short Instructions using the simulator

0. build the package
   - ``` cd localization/catkin_ws_user ```
   - ``` catkin build ```
1. start the simulator with the correct map and camera orientation/position
   - ``` roslaunch seat_car_gazebo sim.launch ```
2. undistort the camera image using the _fisheye_camera_matrix_ package
   - ``` source [localization/catkin_ws_user/]devel/setup.bash ```
   - ``` roslaunch fisheye_camera_matrix undistorted_image_publisher.launch ```
3. start the MATRIX localization
   - ``` source [localization/catkin_ws_user/]devel/setup.bash ```
   - ``` rosrun local_localization local_localization_cameraOverlay ```