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

* **Image Transparent**
Active View can adjust the internal image transparency. This was implemented using Canvas' Transparent function.


***

## **Some View**
![image](https://user-images.githubusercontent.com/32592754/86132592-0e372a80-bb22-11ea-80b3-52d6ad529607.png)


* **Free Crop** SomeView is a custom view that supports the ability to crop images freely.
With the use of SomeView, 'HwajilGuji' can provide in-depth image editing beyond rotation and Rect Crop.
This Custom View saves the location touched by the user in the form of Point and draws the Path.
Then, the user creates a polygon by connecting the point where the user touched up and the point that touched down.
Finally, by leaving only the pixels of the Bitmap inside the polygon, SomeView can provide a free crop function.

## **RectCrop View**

![image](https://user-images.githubusercontent.com/32592754/86132953-9f0e0600-bb22-11ea-94fb-06ac5713c394.png)

* **Rect Crop** RectCrop View is a custom view that allows you to cut images into squares that you want.
