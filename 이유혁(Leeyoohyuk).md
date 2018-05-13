# Week 1
- 모두의 딥러닝 강의 Linear Regression 까지
- 자습해도 모르겠던 딥러닝, 머리속에 인스톨 시켜드립니다. - 하용호 강의 설명 https://www.slideshare.net/yongho/ss-79607172
- VS Code, Anaconda, Python 환경설정

# Week 2
- Wiki 작성을 위한 Markdown 학습
- Linear Regression 코드 분석
- 질의응답

# Week 3

## 용어 정리  
__로컬 옵티마__: 특정 지역(혹은 세트) 내에서 가장 최적의 솔루션을 찾는 것이다.
__글로벌 옵티마__: 로컬과 반대로 전체 영역에서 가장 최적의 솔루션을 찾는 것

__one-hot 인코딩__: 몇가지 분류 가능 데이터 : 범주형 변수, 머신러닝 에서
각 변수의 범주형 변수가 해당하는 칸에 1을 그렇지 않은것에 0을
대입하는 방법 ex)orm카드 생각하면 됨

__옵티마이저__: 자동 최적화를 실행하는 프로그램, 컴파일시 동작
구간 내에서 가장 최적의 값을 찾는데 쓰인다

(loss function = cost function)

- Git 개념 학습 위한 레슨 https://www.codecademy.com/learn/learn-git 완료 및
Git및 Github의 정의와 이용법 강의

- ![](https://user-images.githubusercontent.com/37439276/38093560-4f0b58e8-33a6-11e8-8dc1-6d71f0382174.png)

- DNN 기초 학습

# Week 4

- MNIST 직접 컴파일 후, 여러 값들을 조정해 cost와 정확도를 측정하여 각 값의 기능에 관해 학습

- ![](https://user-images.githubusercontent.com/37439276/38435909-20118cf6-3a0e-11e8-9d12-61e4aaac6d85.PNG)
성공한 케이스 - 정확도 약 97~8%이다.
- ![](https://user-images.githubusercontent.com/37439276/38435911-2067402e-3a0e-11e8-8dd6-b24be69ed230.PNG)
가중치 부분 256 -> 128 변경
![](https://user-images.githubusercontent.com/37439276/38435912-20912290-3a0e-11e8-8891-8b868d644316.PNG)

- ![](https://user-images.githubusercontent.com/37439276/38435914-20cd858c-3a0e-11e8-90a0-132ac92d822a.PNG) epoch를 10번에서 3번으로 줄여보았다 결과는 ![](https://user-images.githubusercontent.com/37439276/38435915-20f7aec0-3a0e-11e8-81d9-0bb15695c411.PNG)

- ![](https://user-images.githubusercontent.com/37439276/38435922-21a3ef00-3a0e-11e8-9fc1-55b829b32d35.PNG) 표준 편차를 0.01 에서 0.5로 늘려보았다. 결과는 ![](https://user-images.githubusercontent.com/37439276/38435923-21d48f7a-3a0e-11e8-8492-9525f730f52a.PNG)

위의 세가지 변화를 주었을 때는 정확도 하락이 크지 않았다. 하지만 다음과 같이 learning rate를 0.01에서 0.5로 바꾸었을 때를 보면

![](https://user-images.githubusercontent.com/37439276/38435920-217aea92-3a0e-11e8-973f-4b17173048d2.PNG)
![](https://user-images.githubusercontent.com/37439276/38435919-21521ba8-3a0e-11e8-918e-6093824bcb0c.PNG)

위와 같이 cost 값이 증가하고 정확도가 크게 떨어졌다. learning rate가 다른 값들에 비해 중요하다고 말 할 수는 없지만 영향은
입증되었다. 그리고 이 결과 이미지에서는 ![](https://user-images.githubusercontent.com/37439276/38435918-21210978-3a0e-11e8-88ea-e921d1f2ba15.PNG) 이런 그림이 나타났다.

- __용어:__ batch_size : batch size는 stochastic Gradient Descent에서 데이터를 읽어 올 때
한 번에 읽어올 데이터의 갯수를 설정해주는 것이다. 결과적으로 모든 데이터를 얻어오는 것은 같지만
이 사이즈에 따라 단위 계산 시간이 달라지며 총 계산시간에서도 차이가 날 수 있다.

# Week 6 ~ 7
- CNN Tutorial 본인의 Cat vs Dogs 만들어보기
다음의 코드를 변경하여 정확도가 97% 이상이 나오도록 한다.

![](https://github.com/Leeyoohyuk/2018-1-DeepLearning-Study/blob/master/%EC%BA%A1%EC%B2%98.PNG?raw=true)
