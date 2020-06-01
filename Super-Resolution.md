# Overview
우리는 초창기 Super Resolution을 이용해 이미지의 해상도를 개선시켜주는 앱을 구상하였다.
하지만, 모바일에서 딥러닝을 구동하는 과정은 꽤나 험난했다. 본 페이지에서는 우리가 딥러닝 구동을 위해 수행한 작업들을 설명한다.

***
1. Deep Learning - Resize and Recover
우리가 처음 선택한 모델은 dataset의 이미지를 1/2 사이즈로 줄였다 resize한 Low Resolution와 기존 이미지(High Resolution)을 set로 학습 시키는 열화 개선 방법이었다. 이 방식은 딥러닝 수행 중 Pixel Shuffle, Convolution Transpose가 포함되지 않아 Channel들의 Width와 Height가 커지지 않음으로 모바일 환경 구동에서 큰 이점을 가질 것이라고 생각했다.
하지만 결론적으로, 이미지의 품질이 큰 개선을 보지 못했고 모바일에 이식 시도조차 되지 못한 채 본 모델은 폐기되고 말았다.

***
2. Deep Learning - SR GAN with Normalization


다음으로 선택한 모델은 Super Resolution GAN이었다. Pixel Shuffler를 1회만 적용하여 2배 사이즈를 획득하는 구조였다.
PC 환경에서 나쁘지 않은 결과를 획득했고, 모바일 환경에 이식하여 개발을 수행하던 와중 알게되었다.
Pytorch Mobile은 모델의 forward 결과로 출력되는 Tensor를 Bitmap으로 변환시켜주는 기능을 제공하지 않는다는 것을.
> *   결국 우리는 Tensor를 Float 배열로, Float 배열을 Bitmap으로 재구성하는 함수를 만들어야 했다. 과정은 쉽지 않았지만 RGBA값을 추출하여 ByteBuffer에 넣어준 후 Bitmap을 구성하는 방식으로 함수를 만들어냈다.

하지만 출력된 결과물은 처참했다. 이미지는 군데군데 손상되어 있었다. 분석한 결과 Normalization과정에서 문제가 발생했음을 발견했고, 개선의 필요성을 느꼈다.

***
3. Deep Learning - SR GAN without Normalization
우리는 Deep Learning 전처리 과정의 Normalization을 제거하고 Learning을 수행해 보았다. 또한, Pixel Shuffler를 