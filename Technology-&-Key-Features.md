Technology & Key Features

# 1. Super Resolution
<img src="https://user-images.githubusercontent.com/2025813/83396817-859c7000-a437-11ea-9daa-48446aeb335a.png" width="70%" height="70%" title="SR1" alt="sr1"></img>

<img src="https://user-images.githubusercontent.com/2025813/83396821-86cd9d00-a437-11ea-8293-13c5db350fa0.png" width="70%" height="70%" title="SR2" alt="sr2"></img>
*** 

# 2. Camera Action
![cameraAction](https://user-images.githubusercontent.com/32592754/86134520-b1893f00-bb24-11ea-989b-4a602f454bf7.png)

Permissions have been set for AndroidManifest to use the camera.
In early implementations, when the camera was loaded with simple Intent, the image resolution was significantly reduced.
So we chose to create a temporary file when we took pictures with our camera and receive images using Uri.
This approach does not actually create an image in the repository, but only when you finish editing and save it at the end.

# 3. Gallery Action
![galleryAction](https://user-images.githubusercontent.com/32592754/86134525-b2ba6c00-bb24-11ea-9980-8885e1b283c1.png)

Launch the Load Image button to recall images in the storage on your smartphone. For this purpose, I set the permissions on AndroidMainfest just like the camera.

---
# 4. Image Processing
## Active View
Active View is a centralized Custom View that allows 'HwajilGuji' to turn into an 'active' application.
By default, this View makes images from Gallery available for paste in Base Image.
Active View also provides the ability to edit these Sub Images, allowing users to configure the desired images.

Below is a list of each available function and technologies to implement them.

*  College, Crop - _View, Canvas_
*  Size Control - _ScaleGestureDetector_
*  Lotation - _View, Canvas_
*  Erase - _Canvas_
*  Transparency Control - _Canvas-Trasparent_
*  Object SuperResolution - _Also same our SuperResolution_
