# Overview
We initially envisioned an app that improves the resolution of images using Super Resolution.
However, the process of driving deep learning on mobile was quite challenging. This page describes the tasks we have done to drive deep learning.

***
> **1. Deep Learning - Resize and Recover**
The first model we selected was a method of improving degradation by reducing the image of the dataset to 1/2 size and learning the resize Low Resolution and the existing Image (High Resolution) as a set. I thought that this method would have a great advantage in driving the mobile environment because the width and height of the channels did not increase because Pixel Shuffle and Convolution Transpose were not included during deep learning.
In conclusion, however, we have not seen any significant improvement in the quality of the image and our model has been abandoned without even attempting to port it to mobile.

***
>**2. Deep Learning - SR GAN with Normalization**
The next selected model was the Super Resolution GAN. It was a structure that obtained twice the size by applying the Pixel Shuffler only once.
I got a not bad result in a PC environment, and I learned while porting it to a mobile environment and developing it.
Pytorch Mobile does not provide a function to convert the Tensor output as a model forward result to a Bitmap.
> > *  Eventually, we had to create a function to reconstruct the Tensor into a Float array and a Float array into a Bitmap. The process was not easy, but the function was created by extracting the RGBA values ​​and putting them into a ByteBuffer, and then constructing a Bitmap.

However, the output was disastrous. The image was damaged in some places. As a result of analysis, it was found that a problem occurred during the normalization process, and the need for improvement was felt.

***
>**3. Deep Learning - SR GAN without Normalization**
![Model Design](https://user-images.githubusercontent.com/30641096/83402338-86d29a80-a441-11ea-871b-8a960d7f2070.jpg)
> We eliminated the normalization of the deep learning pre-processing process and performed learning. In addition, since the performance was not bad when the Pixel Shuffler was applied once, I tried to apply a model to increase the size up to 4 times.
As a result, the best results so far have been obtained. The following are the test results obtained in the PC environment (images not included in the train set).

![Result](https://user-images.githubusercontent.com/2025813/83396817-859c7000-a437-11ea-9daa-48446aeb335a.png)

We immediately ported this model to a mobile environment, and decided this model as the final version.

***
# GAN model
In this part, we will explain the deep learning model we have constructed in more detail.
***
**Appendix) Tensorflow lite**
> When the results of deep learning weren't going well, we thought it might be because Pytorch Mobile is still a Demo version.
I knew that Tensorflow was used a lot when implementing deep learning in a commercial environment, not for research purposes, so I thought that using Tensorflow lite might give better results.
However, Tensorflow lite also did not provide the function to convert the output to an image, but rather, it showed a way to intensively support some functions such as Classification and Object Detection, and chose to improve Pytorch.