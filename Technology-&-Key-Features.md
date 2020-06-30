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
Active View는 'HwajilGuji'가 'Active'한 Application으로 변할 수 있게 만들어 준 중심격의 Custom View입니다.
이 View는 기본적으로 Gallery에서 이미지를 불러와 Base Image에 Paste할 수 있게 만들어줍니다.
그리고 이 Sub Image들을 편집할 수 있는 기능을 Active View에서 제공함으로 사용자가 원하는 Image를 구성할 수 있도록 해줍니다.

아래는 사용 가능한 각 기능들과 그 기능들을 구현하기 위한 기술 목록입니다.

*  College, Crop - _View, Canvas_
*  Size Control - _ScaleGestureDetector_
*  Lotation - _View, Canvas_
*  Erase - _Canvas_
*  Transparency Control - _Canvas-Trasparent_
*  Object SuperResolution - _Also same our SuperResolution_
