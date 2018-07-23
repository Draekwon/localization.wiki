The class _CCameraOverlay_ applies the MATRIX-algorithm to an undistorted image using the odometry.

## The odometry callback
This callback only saves the current odometry in a class variable for later use.

## The Image callback
Here, the MATRIX-algorithm is applied.

For the MATRIX-algorithm we need the difference of yaw and position. That is simply the difference between the old odometry and the current one. Which are both saved in class variables.

Next we need to properly map the current undistorted image to the map. For this, the image needs to be scaled so that 1px on the image is 1cm, which is the same scale the map has. 
### Scaling
To get the appropriate scaling factor, I looked at the distance between two white lines in the undistorted image and compared that to the distance on the map-image:
[[/images/scaled.png]]

The _CameraOverlay_ class requires the scale factor: map_px/cam_px in its constructor:
```cpp
CCameraOverlay oImgTest(67.0 / 144.0);
```
### Image preparation
The camera image needs to be prepared to be effectively used by us.
First it is resized by the scale factor we provided above:
```cpp
cv::resize(oCameraImg, oScaledImage, cv::Size(), m_fScaleFactor, m_fScaleFactor);
```
Then the car is overwritten with an empty rectangle:
```cpp
cv::Mat emptyMat = cv::Mat::zeros(CAR_SIZE.height, CAR_SIZE.width, CV_8UC3);
emptyMat.copyTo(oCameraImg(oModelCarRect));
```
Next, the image is converted to the HSV color space and thresholding is applied to filter out unwanted artifacts:
```cpp
cvtColor(oCameraImg, oHsvImg, CV_BGR2HSV);
cv::inRange(oHsvImg, cv::Scalar(0, 0, 50), cv::Scalar(255, 100, 255), oRangedImg);
```
And lastly the image is flipped and rotated to match the map:
```cpp
// flip by y axis
cv::flip(oRangedImg, oFlippedImg, 1);
// rotate by 90 degrees
cv::rotate(oFlippedImg, oRangedImg, cv::ROTATE_90_COUNTERCLOCKWISE);
```

### Image transformation
Afterwards we can create a transformation matrix that moves every image point to the appropriate position on the map. The `GetTransformationMatrix`-method delivers this:
```cpp
// turn the image points around the image center
cv::Point2f oRotationCenter(nCamWidth / 2.0, nCamHeight / 2.0);
cv::Mat oRotMat = getRotationMatrix2D(oRotationCenter, fYaw, 1.0);
// add a translation to the matrix
oRotMat.at<double>(0,2) += nMapWidth / 2 + oCenter.x - nCamWidth/2.0;
oRotMat.at<double>(1,2) += nMapHeight / 2 + oCenter.y - nCamHeight/2.0;
```
### Applying the MATRIX-Algorithm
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
![](/images/overlay_sample.png)
