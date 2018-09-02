For the real car I tried two approaches:
- an omnidirectional camera, similar to the one used in the simulator
- and the forward camera

## Getting rid of the clutter
Before getting into how the two approaches work, the clutter in the images can and should be removed. For this I converted the camera image into YUV color space and applied the ```inRange``` OpenCV-function. This removes clutter and ignores reflections on the street map.

[[/images/forward_unedited.png]]

As you can see, the street is very visible and free of clutter. The drawers in the back will be removed by the perspective transformation, so they don't matter.

## The omnidirectional camera
To calibrate an omnidirectional camera a special algorithm is necessary. Luckily OpenCV already provides such an algorithm: https://docs.opencv.org/3.3.1/dd/d12/tutorial_omnidir_calib_main.html

This algorithm is mainly based on [this paper](http://www.robots.ox.ac.uk/~cmei/articles/single_viewpoint_calib_mei_07.pdf) by Christopher Mei and Patrick Rives. 
For this algorithm, either a chessboard or a point pattern is required. Just like in the standard calibration of OpenCV. A nice thing this calibration-method provides is a perspective-transformation, just as I need for a "birds-eye view". So I implemented a live calibration which saves the calibration results to a file and also the undistortion which reads the contents of that file to undistort a ros topic.
As omnidirectional camera I used a mirror from Sony and one of our standard 2MP top-cameras: [image]

[images!]

The results only have a very limited field of view and the aforementioned mirror is quite expensive, which is why I didn't further pursue this method of recognizing the road.

## The forward camera
Here I used the standard forward-facing camera installed to our autonomous model cars. Calibration can be accomplished using this: http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration

Now we only need to do the perspective transform. For this one should measure 4 points in front of the car, recognize them on the image for their pixel-coordinates and set the coordinates these points should have. These point-pairs are put into the OpenCV-function ```getPerspectiveTransform``` which returns a transformation matrix. This matrix along with the image is then put into the next OpenCV-function: ```warpPerspective```.

The result is the following:

This image:

[[/images/forward_unedited_dotted.png]]

transforms to this one:

[[/images/forward_perspective_dotted.svg]]
