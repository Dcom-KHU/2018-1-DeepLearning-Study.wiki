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

- ![]()

- batch_size : batch size는 stochastic Gradient Descent에서 데이터를 읽어 올 때
한 번에 읽어올 데이터의 갯수를 설정해주는 것이다. 결과적으로 모든 데이터를 얻어오는 것은 같지만
이 사이즈에 따라 단위 계산 시간이 달라지며 총 계산시간에서도 차이가 날 수 있다.
