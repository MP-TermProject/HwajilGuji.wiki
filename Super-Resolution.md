# Overview
우리는 초창기 Super Resolution을 이용해 이미지의 해상도를 개선시켜주는 앱을 구상하였다.
하지만, 모바일에서 딥러닝을 구동하는 과정은 꽤나 험난했다. 본 페이지에서는 우리가 딥러닝 구동을 위해 수행한 작업들을 설명한다.

***
> **1. Deep Learning - Resize and Recover**
우리가 처음 선택한 모델은 dataset의 이미지를 1/2 사이즈로 줄였다 resize한 Low Resolution와 기존 이미지(High Resolution)을 set로 학습 시키는 열화 개선 방법이었다. 이 방식은 딥러닝 수행 중 Pixel Shuffle, Convolution Transpose가 포함되지 않아 Channel들의 Width와 Height가 커지지 않음으로 모바일 환경 구동에서 큰 이점을 가질 것이라고 생각했다.
하지만 결론적으로, 이미지의 품질이 큰 개선을 보지 못했고 모바일에 이식 시도조차 되지 못한 채 본 모델은 폐기되고 말았다.

***
>**2. Deep Learning - SR GAN with Normalization**
다음으로 선택한 모델은 Super Resolution GAN이었다. Pixel Shuffler를 1회만 적용하여 2배 사이즈를 획득하는 구조였다.
PC 환경에서 나쁘지 않은 결과를 획득했고, 모바일 환경에 이식하여 개발을 수행하던 와중 알게되었다.
Pytorch Mobile은 모델의 forward 결과로 출력되는 Tensor를 Bitmap으로 변환시켜주는 기능을 제공하지 않는다는 것을.
> > *   결국 우리는 Tensor를 Float 배열로, Float 배열을 Bitmap으로 재구성하는 함수를 만들어야 했다. 과정은 쉽지 않았지만 RGBA값을 추출하여 ByteBuffer에 넣어준 후 Bitmap을 구성하는 방식으로 함수를 만들어냈다.

하지만 출력된 결과물은 처참했다. 이미지는 군데군데 손상되어 있었다. 분석한 결과 Normalization과정에서 문제가 발생했음을 발견했고, 개선의 필요성을 느꼈다.

***
>**3. Deep Learning - SR GAN without Normalization**
![Model Design](https://user-images.githubusercontent.com/30641096/83402338-86d29a80-a441-11ea-871b-8a960d7f2070.jpg)
> 우리는 Deep Learning 전처리 과정의 Normalization을 제거하고 Learning을 수행해 보았다. 또한, Pixel Shuffler를 1회 적용하였을 때 퍼포먼스가  나쁘지 않았기에 도전적으로 size를 4배까지 키우는 모델을 적용해 보았다.
결과적으로 지금까지 가장 좋은 결과를 얻을 수 있었다. 다음은 PC환경에서 얻었던 테스트 결과이다.(train set에 포함되지 않았던 이미지이다.)

![Result](https://user-images.githubusercontent.com/2025813/83396817-859c7000-a437-11ea-9daa-48446aeb335a.png)

우리는 곧바로 본 모델을 모바일 환경에 이식해 보았고, 본 모델을 최종본으로 결정하였다.

***
# GAN model
본 파트에서는 우리가 구성한 딥러닝 모델을 조금 더 상세하게 설명할 것이다.
***
**Appendix) Tensorflow lite**
> 딥러닝에 의한 결과가 잘 나오지 않고 있을 때, 우리는 Pytorch Mobile이 아직 Demo 버전이기 때문일 수도 있다고 생각했다.
연구 목적이 아닌 상업적 환경에서 딥러닝을 구현할 때 Tensorflow를 많이 이용한다고 알고 있었기에 Tensorflow lite를 이용하면 더 좋은 결과를 얻을 수 있지 않을까 생각하기도 했다.
하지만 Tensorflow lite역시 output을 이미지로 변환시켜주는 기능은 제공하지 않았고, 오히려 Classification, Object Detection 등 일부 기능을 집중적으로 지원하는 모습을 보고 Pytorch를 개선하는 방향을 택했다.