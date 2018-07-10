The class _CCameraOverlay_ applies the MATRIX-algorithm to an undistorted image using the odometry.

### The odometry callback
This callback only saves the current odometry in a class variable for later use.

### The Image callback
Here, the MATRIX-algorithm is applied.

For the MATRIX-algorithm we need the difference of yaw and position. That is simply the difference between the old odometry and the current one. Which are both saved in class variables.

Next we need to properly map the current undistorted image to the map. For this, the image needs to be scaled so that 1px on the image is 1cm, which is the same scale the map has. Afterwards we can create a transformation matrix that moves every image point to the appropriate position on the map. The `GetTransformationMatrix`-method delivers this:
```cpp
// turn the image points around the image center
cv::Point2f oRotationCenter(nCamWidth / 2.0, nCamHeight / 2.0);
cv::Mat oRotMat = getRotationMatrix2D(oRotationCenter, fYaw, 1.0);
// add a translation to the matrix
oRotMat.at<double>(0,2) += nMapWidth / 2 + oCenter.x - nCamWidth/2.0;
oRotMat.at<double>(1,2) += nMapHeight / 2 + oCenter.y - nCamHeight/2.0;
```
The next step is to simply get all the corresponding vectors from the beforehand created vector field. While doing this we can get the torque as well.
```cpp
oValueMat = oTransMat * oValueMat;
cv::Point oVectorFieldCoordinate = cv::Point2d(oValueMat) / VECTOR_FIELD_DISTANCE;
oForceVector += m_oForceMap.at<cv::Point2d>(oVectorFieldCoordinate.y, oVectorFieldCoordinate.x);
cv::Point2d distanceVec = cv::Point2d(oValueMat.at<double>(0) - oCenter.x, oValueMat.at<double>(1) - oCenter.y);
oTorque += distanceVec.cross(m_oForceMap.at<cv::Point2d>(oVectorFieldCoordinate.y, oVectorFieldCoordinate.x));
```
The force vector and the torque are applied with a fixed value:
```cpp
if (oTorque > 0)
	// + 1/3 degree
	fDifferentialYaw += 1.0 / 3 / 180.0 * M_PI;
else
	// - 1/3 degree
	fDifferentialYaw -= 1.0 / 3 / 180.0 * M_PI;
// normalize force vector to 1cm
oForceVector /= GetVectorLength(oForceVector);
oForceVector *= 0.01;
// add the force vector to the odometry-position
oPosition.x += std::isinf(oForceVector.x) || std::isnan(oForceVector.x) ? 0 : oForceVector.x;
oPosition.y += std::isinf(oForceVector.y) || std::isnan(oForceVector.y) ? 0 : oForceVector.y;
```

The result is published as odometry.

### The (optional) Overlay Publisher
Optionally one can also publish an overlay where the current assumed position and the camera image is overlayed on the map. This can be enabled or disabled only in the constructor:
```cpp
CCameraOverlay(double fScaleFactor, bool bPublishOverlay = true)
```
The result looks like this:
![](https://github.com/Draekwon/localization/blob/master/catkin_ws_user/src/local_localization/images/overlay_sample.png)