To create the potential field(s), first the scale and orientation must be clear.
Here I used the orientation of the map the simulator uses:
![](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/local_localization/images/Lab_map_600x400.png)

This way, the x and y coordinates are in the same direction as those of the odometry of the simulator.
The scale is: 1px = 1cm, so to get values in meters, as the odometry uses, we need to divide by 100.

## How to use the ForceMapGenerator class
1. set the _VECTOR_FIELD_DISTANCE_ var in utility.h
   - This defines the resolution at which the vector field should be created. The value is the distance between each vector in px/cm. As the vector field will span double the size of the actual image, this means the vector fields will be _image_size * 2 / VECTOR_FIELD_DISTANCE_ big. 
2. call the constructor with the image you want to convert to a vector field
   - Make sure the scale of the image is **1px=1cm**
3. call the createVectorFields method. This will take a long time, depending on the image size and the _VECTOR_FIELD_RESOLUTION_
4. view the vector fields that were created by using the DrawDistanceMap and DrawForceMap methods
5. save the vector fields to respective files

## How it works
The distance vector field is obviously just a distance vector to the nearest line for every entry in the vector field.
The force vector field is a bit more complicated than that and the reason why the algorithm takes as long as it does. For this I basically implemented the algorithm described in the paper on page 5:

- First I detect line segments using  the [OpenCV-LineSegmentDetector](https://docs.opencv.org/3.4/db/d73/classcv_1_1LineSegmentDetector.html). 
- Then I iterate over the image and over every line segment
- next I iterate over every line segment again to get the correct divisor term
- now we can add the result of the calculation (reminder: paper p.5) to a weight-array.

This above algorithm takes the longest because it contains 4 for-loops that iterate over a lot of points.
To get the correct vectors and the lengths needed for this algorithm I used a OpenCV-LineIterator in the method _GetShortestVectorToLine_.

- next I iterate again over the image and every line segment
- this time we multiply the distance vector by the correct weight and add the result to the force vector field
- we also save the distance vector to the distance vector field
When all iterations are through, both the force vector field and the distance vector field are generated and ready to be viewed or saved.

### Results

Distance vector field

![distance vector field](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/local_localization/images/DistanceMap.png)

force vector field

![force vector field](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/local_localization/images/ForceMap.png)