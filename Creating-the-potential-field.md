To create the potential field(s), first the scale and orientation must be clear.
Here I used the orientation of the map the simulator uses:
![](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/local_localization/images/Lab_map_600x400.png)

This way, the x and y coordinates are in the same direction as those of the odometry of the simulator.
The scale is: 1px = 1cm, so to get values in meters, as the odometry uses, we need to divide by 100.

## How to use the ForceMapGenerator class
1. set the VECTOR_FIELD_DISTANCE var in utility.h
   - This defines the resolution at which the vector field should be created. The value is the distance between each vector in px/cm. As the vector field will span double the size of the actual image, this means the vector fields will be image_size * 2 / VECTOR_FIELD_DISTANCE big. 
2. call the constructor with the image you want to convert to a vector field
   - Make SURE the scale of the image is **1px=1cm**
3. call the createVectorFields method. This will take a long time, depending on the image size and the VECTOR_FIELD_RESOLUTION
4. view the vector fields that were created by using the DrawDistanceMap and DrawForceMap methods
5. save the vector fields to respective files
