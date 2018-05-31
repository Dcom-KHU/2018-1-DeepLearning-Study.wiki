# Week 1
- 모두의 딥러닝 강의 Linear Regression 까지
- 자습해도 모르겠던 딥러닝, 머리속에 인스톨 시켜드립니다. - 하용호 강의 설명 https://www.slideshare.net/yongho/ss-79607172
- VS Code, Anaconda, Python 환경설정
# Week 2
- 질의 응답
- Markdown code 학습 및 실습
- Linear Regression 코드 분석
- tensorflow 제공 함수 설명
# Week 3
* 용어정리
  - Loss, Cost function의 정의와 쓰임 : Cost는 기대값과 Training Data들의 차이를 의미하며,  cost function은 이 cost 값을 반환하는 함수이다. 결과와 training data의 값의 차이를 알 수 있다.
  - Optimizer의 정의와 쓰임 : Cost가 가장 작은 값을 취하게 하도록 Data를 조작하여 Global Optima를 찾는 것. Training data에서 cost가 낮은 것을 찾게 해준다?
  - One Hot Encoding : 확률이 제일 높은 하나를 1로 만들고 나머지를 0을 취함
  - Local Optima and Global Optima : Local Optima는 cost함수 중에서 전체 범위가 아닌 한정된 범위 안에서 cost가 가장 작은 것 / Global Optima는 cost함수의 전체 범위에서 cost가 가장 작은 것.
* 질의 응답 : Regularization의 분산원리 
* Git과 Github 이해
* MNIST 코드 심층 분석  
# Week 4
* DNN mnist 정확도 98%
<img src="https://user-images.githubusercontent.com/30404630/38162638-da81a7c2-351f-11e8-8b58-d1afd965d84a.jpg" width="100%" height="100%">

* DNN mnist 실패한 케이스 또는 시도한 케이스 5개 이상


[<img src="https://user-images.githubusercontent.com/30404630/38162642-e12a8d32-351f-11e8-9e7e-aa971248af15.jpg" width="50%" height="50%">](https://user-images.githubusercontent.com/30404630/38162641-e05b0382-351f-11e8-853c-a4045155a394.jpg)[<img src="https://user-images.githubusercontent.com/30404630/38162642-e12a8d32-351f-11e8-9e7e-aa971248af15.jpg" width="50%" height="50%">](https://user-images.githubusercontent.com/30404630/38162642-e12a8d32-351f-11e8-9e7e-aa971248af15.jpg)
[<img src="https://user-images.githubusercontent.com/30404630/38162647-e8af5074-351f-11e8-8c9f-75c5c6947272.jpg" width="50%" height="50%">](https://user-images.githubusercontent.com/30404630/38162644-e30949b8-351f-11e8-8e40-f3e28e311e39.jpg)[<img src="https://user-images.githubusercontent.com/30404630/38162644-e30949b8-351f-11e8-8e40-f3e28e311e39.jpg" width="50%" height="50%">](https://user-images.githubusercontent.com/30404630/38162647-e8af5074-351f-11e8-8c9f-75c5c6947272.jpg)
[<img src="https://user-images.githubusercontent.com/30404630/38162648-ea6459a0-351f-11e8-9f2b-7e82c611f4cc.jpg" width="50%" height="50%">](https://user-images.githubusercontent.com/30404630/38162648-ea6459a0-351f-11e8-9f2b-7e82c611f4cc.jpg)
# Week 5
- git 실슴(local repository 생성, remote repository 연결, git 기초 문법 학습 등)
- 교통 공모전 아이디어 회의
- CNN 원리 및 모델 구조 학습
# Week 6
- cat_vs_dog CNN model 완성
- test set(개, 고양이 각각 2500장씩)으로 1000번 돌린 결과 정확도 약 정확도 94% 

[<img src="https://user-images.githubusercontent.com/30404630/40068071-ae2cac84-58a2-11e8-9888-595676598c32.png" width="70%" height="70%">](https://user-images.githubusercontent.com/30404630/40068071-ae2cac84-58a2-11e8-9888-595676598c32.png)

- 모델을 살짝 변경하니 갑자기 loss가 0.7에서 정체됨, 원인 분석 중
[<img src="https://user-images.githubusercontent.com/30404630/40068074-afd44cc2-58a2-11e8-9f89-9f50b0051ce7.jpg" width="70%" height="70%">](https://user-images.githubusercontent.com/30404630/40068074-afd44cc2-58a2-11e8-9f89-9f50b0051ce7.jpg)

# Week 7
- week7의 loss가 내려가지 않는 문제가 갑자기 나타나지 않음.
- week7에서 만든 모델에서 batch size를 32->64, fully connected layer 3->4, fully connected input size 512->768, convolution_layer 5->6, learning rate 0.0005->0.001로 변경
- test set(개, 고양이 각각 2500장씩)으로 1000번 돌린 결과 정확도 96.7%, 이전 보다 2% 정확도 상승
[<img src="https://user-images.githubusercontent.com/30404630/40068079-b1df55a2-58a2-11e8-8353-2953851e0432.png" width="80%" height="80%">](https://user-images.githubusercontent.com/30404630/40068079-b1df55a2-58a2-11e8-8353-2953851e0432.png)
- test set은 한 번만 돌려야 한다는 것을 깨달음.
- batch size 128, fully connected layer 4->5, fully connected input size 768->1024로 변경
- 30,000 step 진행한 train model에 test set을 한 번 돌린 결과 78~82%의 정확도가 나왔음
# Week 8
- VGG16 논문 분석
- GoogleNet, inception 모듈 분석
- TensorBoard 이용

[<img src="https://user-images.githubusercontent.com/30404630/40715241-e2666de8-643f-11e8-9c87-9fdf5f43aeea.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715241-e2666de8-643f-11e8-9c87-9fdf5f43aeea.png)
# Week 9
 - tf.layer로 vgg16 구현
   - activation 함수를 relu로 돌려보니까 loss가 0.69에서 더 이상 떨어지지 않음(batch 16, step 2만)
   - learning rate를 수정해보아도 결과는 변함없음(1e-5, 1e-4, 5e-4, 1e-3, 5e-3)
[<img src="https://user-images.githubusercontent.com/30404630/40715975-62b27120-6442-11e8-9d88-8432548e4fc1.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715975-62b27120-6442-11e8-9d88-8432548e4fc1.png)
   - activation 함수를 sgd momentum으로 변경하고 learning rate를 3e-3으로 변경
   - 결과가 비교적 잘 나옴, vgg가 아닌 week8에서 구현한 모델보다 loss가 많이 왔다갔다하는 것을 알 수 있음.
     - hyper paramete - step:20,000, batch_size:16, image_size:192*192, learning rate:3e-3, activation function:sgd momentum
[<img src="https://user-images.githubusercontent.com/30404630/40715918-2c1ea4f8-6442-11e8-8863-41bf2dabd3bd.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715918-2c1ea4f8-6442-11e8-8863-41bf2dabd3bd.png)
[<img src="https://user-images.githubusercontent.com/30404630/40715915-2ae4af06-6442-11e8-8f38-86c027e0ca89.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715915-2ae4af06-6442-11e8-8f38-86c027e0ca89.png)
   - evaluation 결과 - 20번 loss 평균 : 0.76, accuracy 평균 : 81.56% 아래 사진은 evaluation 결과 5개를 예시로  
[<img src="https://user-images.githubusercontent.com/30404630/40715941-3ccb0dbe-6442-11e8-8e86-cfd96744a45e.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715941-3ccb0dbe-6442-11e8-8e86-cfd96744a45e.png)
[<img src="https://user-images.githubusercontent.com/30404630/40715946-42654a82-6442-11e8-9bad-91ac00b68b25.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715946-42654a82-6442-11e8-9bad-91ac00b68b25.png)
[<img src="https://user-images.githubusercontent.com/30404630/40715947-428cd87c-6442-11e8-8880-bb1062bc2df5.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715947-428cd87c-6442-11e8-8880-bb1062bc2df5.png)
[<img src="https://user-images.githubusercontent.com/30404630/40715948-42b4d58e-6442-11e8-88b8-1670ad641144.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715948-42b4d58e-6442-11e8-88b8-1670ad641144.png)
[<img src="https://user-images.githubusercontent.com/30404630/40715943-40036210-6442-11e8-9b24-38ef5a73df81.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715943-40036210-6442-11e8-9b24-38ef5a73df81.png)  
     - train 만큼 결과가 좋지 못했음
     - 원인은 메모리 문제 때문에 vgg16의 논문과 달리 image size를 192x192, batch_size를 16으로 설정했기 때문이지 않나...하고(논문 image size : 224x224, batch size : 256)
   - image size 224*224, batch size 32로 변경, 4k step learning rate 5e-3, 8k step learning rate 1e-5로 train 후 10회 evaluation 평균 결과 : loss 0.49, accuracy : 88.75% (메모리 소모가 커서 컴퓨터가 자주 꺼짐)
[<img src="https://user-images.githubusercontent.com/30404630/40773459-ea9f8378-64fd-11e8-898a-4b1e5eecefb7.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40773459-ea9f8378-64fd-11e8-898a-4b1e5eecefb7.png)  

 - vgg16 tensorboard 나타내기  
[<img src="https://user-images.githubusercontent.com/30404630/40715923-2f59bbf8-6442-11e8-95ef-047aa61d0372.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715923-2f59bbf8-6442-11e8-95ef-047aa61d0372.png)  
    - train accuracy graph  
[<img src="https://user-images.githubusercontent.com/30404630/40715934-37118ca4-6442-11e8-842f-1c2040859403.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715934-37118ca4-6442-11e8-842f-1c2040859403.png)
    - train loss graph  
[<img src="https://user-images.githubusercontent.com/30404630/40715935-3818c5d6-6442-11e8-931c-c56fae48d337.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40715935-3818c5d6-6442-11e8-931c-c56fae48d337.png)
 - tensorboard image 나타내기  
[<img src="https://user-images.githubusercontent.com/30404630/40719235-e954ed2e-644d-11e8-8350-44fa12f85f37.png" width="60%" height="60%">](https://user-images.githubusercontent.com/30404630/40719235-e954ed2e-644d-11e8-8350-44fa12f85f37.png)