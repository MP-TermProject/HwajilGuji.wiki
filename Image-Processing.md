# Image Processing
This page covers various image processing included in the 'HwajilGuji project.

***

## **Overview**
'HwajilGuji' supports various image processing functions. Decorate your images with free manipulation.
![image](https://user-images.githubusercontent.com/32592754/86132318-aed91a80-bb21-11ea-9257-f48b95e5160f.png)

## **Active View**

![image](https://user-images.githubusercontent.com/32592754/86132436-d6c87e00-bb21-11ea-8ed1-681d419a9477.png)

Active View is a centralized Custom View that made 'HwajilGuji' a 'Active' Application.
This view basically allows you to load an image from the Gallery and paste it to the base image.
And by providing the function to edit these sub images, it composes the image desired by the user.

* **Image Paste**
Active View can load another image from the gallery and display it on the screen. This is the application of the function of Frame Layout,
Up to 10 objects can be displayed on the screen.

* **Image Move**
Active View can move the 'Sub Image' to the desired location.
This is because the position can be adjusted by adjusting the X and Y coordinates of the View. The image is drawn using the Canvas at a fixed location.

* **Image Rotate**
Active View can rotate the image to the desired angle. Stores the location when the touch is performed,
and according to the movement Set the angle of rotation by calculating the vector value. Also, by setting the size of the view to the diagonal length of the image, it prevented the image from being cut off when rotated.

* **Image Scale**
Active View can enlarge the image up to twice the size.
In this process, ScaleGestureDetector is used, and the center of rotation and image truncation are prevented by expanding the layout Param itself rather than canvas.

* **Image Alpha(Yet)**
You can adjust the transparency of the image inside the Active View.  manipulate the canvas, manipulate the image itself,  manipulate the view, etc.
We will try different directions and choose a method that does not compromise existing functionality.

* **Image Crop(Yet)**
Active View can crop an image in a square shape. If you want to use a small part of an image in a gallery as a Sub Image, you may face resolution problems. To solve this problem, we will provide Super Resolution Solution and Image Crop function to improve the resolution of the desired part.

***

## **Some View**
![image](https://user-images.githubusercontent.com/32592754/86132592-0e372a80-bb22-11ea-80b3-52d6ad529607.png)
![image](https://user-images.githubusercontent.com/32592754/86132698-36268e00-bb22-11ea-888f-18177cc9b4ff.png)

* **Free Crop** SomeView is a custom view that supports the ability to crop images freely.
With the use of SomeView, 'HwajilGuji' can provide in-depth image editing beyond rotation and Rect Crop.
This Custom View saves the location touched by the user in the form of Point and draws the Path.
Then, the user creates a polygon by connecting the point where the user touched up and the point that touched down.
Finally, by leaving only the pixels of the Bitmap inside the polygon, SomeView can provide a free crop function.

## **RectCrop View**

**![rectCrop](https://user-images.githubusercontent.com/30641096/83941442-3df65980-a826-11ea-94c3-bf21b0e72cd5.png)

* **RectCrop View는 이미지의 원하는 부분을 원본 손상 없이 Crop하는 기능을 지원합니다.
--업데이트 예정--
