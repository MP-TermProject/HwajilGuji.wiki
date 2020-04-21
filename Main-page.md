## 1. Description

The main goal of the project is to create an app with Super Resolution.
First, after importing photos with poor image quality from the user's mobile device into the app environment, the app itself shows the improved image file through the deep learning model learned in advance, and allows the user to save these results.

## 2. Key features

1.Calibrate low-quality photos in high-definition through the application we made.

-I came up with this application because I wanted to change the stale pictures to high-definition more easily and easily.

-You have to scan, upload, change and download again to make this process cumbersome. 

-Apps with these technologies are rare, and the functions are poor, so the results are not good.

2.The ability to reset size may be added.

3.In addition to storing it in a terminal, the app itself can add features that can be shared on SNS.

4.In the camera function, the function can be added to immediately convert photos taken into high-definition by magnifying them as much as possible.

- As a virtualization technology, it's not just about photos, but it's about zooming in as much as possible from camera functions to high definition. 

5. The ability to change the black-and-white picture into color may be added.

- Adds the ability to colorize black-and-white photos using network models with new conversion technologies

## 3. Technology used

>GAN - https://arxiv.org/abs/1609.04802v5

- Deep learning will run a pre-learned neural network within a mobile environment to convert images to high resolution.

- Through deep learning, we will extract PT files containing pre-trained weights from pre-learned neural networks and transplant them into the Android environment. Modules will be used to enable these network models to work in Android environments.

>Pytorch - https://pytorch.org/

- Since the network model itself works through Python, we will use the pytorch android module to work in the java language environment within the android.

- Pytorch Android is a model that allows you to handle learned models made in Python environments.

>Pytorch Android - https://pytorch.org/mobile/android/

- We use this to use a pre-learned model within Android.

## 4. [Timeline](https://github.com/MP-TermProject/SuperResolution/wiki/Timeline)

## 5. Team Member

<pre><code>Kim, jeongmin
 - Made Deep Learning part
 - Github : https://github.com/kjm04175
 - E-mail : kjm04175@naver.com
</pre></code>
<pre><code>Lee, chaehyeon
 - Apply module on android
 - Manage Github
 - Github : https://github.com/chlee1001
 - E-mail : chlee1001@naver.com
</pre></code>
<pre><code>Jang, hwijun
 - APP structure design
 - Documentation (wiki, proposal, final report, presentation)
 - Github : https://github.com/201635848
 - E-mail : law9560@gmail.com
</pre></code>
<pre><code>Seo, dongik
 - UI programming
 - Github : https://github.com/DongIk97
 - E-mail : ikmin7373@naver.com
</pre></code>
