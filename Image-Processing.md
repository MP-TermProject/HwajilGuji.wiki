# Image Processing
본 페이지에서는 'HwajilGuji'프로젝트에 포함된 다양한 이미지 처리를 다룹니다.

***

## **Overview**
'HwajilGuji'에서는 다양한 이미지 처리 기능을 지원합니다. 자유로운 조작을 통해 이미지를 꾸며보세요.

## **Active View**
![PPTPage](https://user-images.githubusercontent.com/30641096/83396612-348c7c00-a437-11ea-9609-09315904884d.png)

 Active View는 'HwajilGuji'가 'Active'한 Application으로 변할 수 있게 만들어 준 중심격의 Custom View입니다.
이 View는 기본적으로 Gallery에서 이미지를 불러와 Base Image에 Paste할 수 있게 만들어줍니다.
그리고 이 Sub Image들을 편집할 수 있는 기능을 제공함으로 사용자가 원하는 Image를 구성해줍니다.

* **Image Paste**
Active View 는 갤러리에서 다른 이미지를 불러와 화면에 띄워줄 수 있다. 이는 Frame Layout의 기능을 응용한 것이며,
최대 10개 까지의 Object가 화면에 표시될 수 있다. 

* **Image Move**
Active View는 이미지를 'Sub Image'를 원하는 위치로 이동시킬 수 있다.
View의 X, Y 좌표를 조정해 위치를 조정할 수 있음을 이용한 것이다. 이미지는 정해진 위치에서 Canvas를 이용하여 그려진다.

* **Image Rotate**
Active View는 이미지를 원하는 각도로 회전시킬 수 있다. 터치를 수행했을 때 위치를 저장하고, 이동에 따라
벡터값을 계산하여 회전하는 각도를 설정해준다. 또한, View의 크기를 이미지 대각선 길이로 설정함으로 회전 시 이미지가 잘리는 현상을 방지했다.

* **Image Scale**
Active View는 이미지를 2배크기까지 확대시킬 수 있다. 
이 과정에서 ScaleGestureDetector가 이용되며, canvas가 아닌 layout Param 자체를 확대하는 방법으로 Rotation의 중심이동, 이미지 잘림 현상을 막았다.

* **Image Alpha(Yet)**
Active View 내부 이미지의 투명도를 조절할 수 있다. Canvas를 조작하는 방법, 이미지 자체를 조작하는 방법, View를 조작하는 방법 등
다양한 방향을 시도해보고, 기존의 기능성을 해치지 않는 방식을 선택할 것이다.

* **Image Crop(Yet)**
Active View는 이미지를 사각형 모양으로 Crop할 수 있다. 갤러리의 이미지의 작은 파트를 Sub Image로 이용하려면 해상도 문제에 직면할 수도 있다. 이 문제를 해소하기 위해 우리는 Super Resolution Solution을 제공하고, 원하는 Part의 해상도를 개선해주기 위해 Image Crop 기능을 제공할 것이다.

***

## **Some View**

![CropFree](https://user-images.githubusercontent.com/30641096/83396734-656cb100-a437-11ea-90e1-98ee0e578025.png)

* **Free Crop** SomeView는 이미지를 자유형으로 Crop하는 기능을 지원하는 Custom View이다. 
SomeView의 이용으로 'HwajilGuji'는 회전, Rect Crop이상의 심도있는 이미지 편집을 제공해줄 수 있다.
이 Custom View는 사용자가 터치한 위치를 Point형태로 저장하고 Path를 그려준다.
그리고, 사용자가 Touch up을 한 point와 Touch down을 한 point를 이어 다각형을 만들어준다.
최종적으로 다각형 내부에 있는 Bitmap의 픽셀만 남김으로 SomeView는 Free Crop기능을 제공해줄 수 있다.