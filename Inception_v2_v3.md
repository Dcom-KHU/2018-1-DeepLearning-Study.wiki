# Inception V2/V3
## 개요
#### 원제
Rethinking the Inception Architecture for Computer Vision

#### 저자
Christian Szegedy, Vincent Vanhoucke, Sergey Ioffe, Jonathon Shlens (google Inc.) Zbigniew Wojna (University College London)

#### 요약
@이유혁

#### 출처
https://arxiv.org/pdf/1512.00567.pdf

## 본문
### 1. Introduction
@김유민

### 2. General Design Principles
@김유민

### 3. Factorizing Convolutions with Large Filter Size
#### 3-1.
#### 3-2.
@이유혁

### 4. Utility of Auxiliary Classifiers
@윤영빈
- 학습이 느리게 진행되거나 학습결과가 나빠지는것은 신경망이 깊어지면서 생길 수 있는 문제다.
- 신경망의 각 레이어의 끝에서 back-propagation을 통해 파라미터 값을 갱신하는데, 망이 깊어지면 이 값이 굉장히 작아져 파라미터의 값에 큰 변화가 없어지고 학습에 문제가 생긴다.
- 활성함수로 sigmoid를 사용할 때는 물론이고, Relu를 사용하는 경우에도 작은 값들이 계속 곱해지다보면 파라미터 값이 0으로 수렴하며 같은 문제를 일으킬 수 있다.
- 그래서 신경망 중간에 softmax와 같은 Auxiliary Classifier를 배치하고, 해당 레이어의 back-propagation 단계에서 Auxiliary Classifier와 해당 레이어의 결과값을 합쳐 정상적인 back-propagation을 수행하도록 한다.

![보조 증폭레이어](https://postfiles.pstatic.net/MjAxODA2MDdfMjc1/MDAxNTI4MzY4MDE3NzAw.bXqPQ9xctMAgmrL86GV3dzRaY-Bfk_CxJJdrUxYC22Ig.Dfs56nPaaZnIspfhv64bLpeWAbqWSuiciIiqNRRoDpcg.PNG.nogadahalf12/%EB%B0%B1%ED%94%84%EB%A1%9C%ED%8C%8C%EA%B2%8C%EC%9D%B4%EC%85%98.png?type=w773)
- 위 그래프에서 파란색은 Auxiliary Classifier가 없는 모델이고, 빨간색은 Auxiliary Classifier가 있는 모델이다.
- 결과적으로 파란색 모델은 파라미터 값이 0에 수렴하고 빨간색 모델은 Auxiliary Classifier를 통해 파라미터 값이 증가하고 있으며, 빨간색 모델이 학습을 더 안정적으로 하고 있다는 것을 보여준다.

### 5. Efficient Grid Size Reduction
@윤영빈
- 해상도(Grid size)를 줄이는 방법은 pooling을 하거나 convolution 수행중 stride 값을 2 이상으로 주는 것이다.
![해상도 줄이기1](https://postfiles.pstatic.net/MjAxODA2MDdfMTMx/MDAxNTI4MzY2NzY2ODc1.gJUjyB6VrvhvroBsY5WxK01r4jB5ipYugVzI5qa5TiMg.JXEylr3bqdqGOucLjtiqtwiTiWwBJEPvsWklkoC3PJMg.PNG.nogadahalf12/%ED%95%B4%EC%83%81%EB%8F%84%EC%A4%84%EC%9D%B4%EA%B8%B0.png?type=w773)
- 하지만 같은 수의 pooling이나 convolution을 수행해도 그 순서에 따라 그 효율이 달라진다.
- 예를 들어, 위 사진에서 왼쪽의 경우 (inception == convolution) 먼저 pooling을 통해 크기를 줄이고 그 다움convolution을 수행함으로써 연산량에서 이점을 가진다.
- 오른쪽의 경우는 순서를 반대로 하여 연산량은 왼쪽보다 많지만, convolution을 통해 이미지의 특징들을 더 많이 찾을 수 있다는 점에서 이점을 가진다.

![해상도 줄이기2](https://postfiles.pstatic.net/MjAxODA2MDdfMjkw/MDAxNTI4MzY2NzY2ODc3.KBAVdbGEYeRfeWDP15xQG1jTXr-PS0MaqkG3krS9vKQg.AkRhRBVxFWTML1oveo9XEK_AH4JLUWKMHS1PsNC7j7gg.PNG.nogadahalf12/%ED%95%B4%EC%83%81%EB%8F%84%EC%A4%84%EC%9D%B4%EA%B8%B02.png?type=w773)
- 위 사진에서, convolution layer의 각 끝단에는 stride를 2로 설정해 본래 이미지에서 커널 크기의 특징들을 찾아내면서 해상도를 줄였고, 오른쪽의 pooling을 통해서도 해상도를 줄였다. 그리고 Filter Concat부분에서 이들을 하나로 결합하며 연산과 특징을 추출하는 부분에서 모두 이점을 가지게 된다.


### 6. Inception-v2
@박진형

### 7. Model Regularization via Label Smoothing
@박진형

### 8. Training Methodology
@박진형

### 9. Performance on Lower Resolution Input
@신은섭

### 10. Experimental Results and Comparisons
@신은섭

### 11. Conclusions
@신은섭