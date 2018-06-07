# Week 1
- 모두의 딥러닝 강의 Linear Regression 까지
- 자습해도 모르겠던 딥러닝, 머리속에 인스톨 시켜드립니다. - 하용호 강의 설명 https://www.slideshare.net/yongho/ss-79607172
- VS Code, Anaconda, Python 환경설정

# Week 2
- Naver AI hackaton 신청
- git 사용법 숙지
- python 문법 학습
- Markdown code 문법 학습
- Neural Network 분석및 이해

# Week 3
- One Hot Encoding : 확률이 제일 높은 하나를 1로 만들고 나머지를 0을 취함 
- Local Optima and Global Optima : Local Optima는 cost함수 중에서 전체 범위가 아닌 한정된 범위 안에서 cost가 가장 작은 것 / Global Optima는 cost함수의 전체 범위에서 cost가 가장 작은 것.

# Week 4
- DNN 예제의 여러 부분들을 바꿔보며 학습이 되지 않는 경우 찾기
![실패작들](https://postfiles.pstatic.net/MjAxODAzMzFfMTY0/MDAxNTIyNDg5NDc4MjUz.2ST8cSRIZsxnuQhbfqQzGj9i_um2vq1UwHRpiQ2oL3og.qOPG1_6RNt1yqdMRr9_r17COO58LpALOZ5pA60-p1s8g.PNG.nogadahalf12/stddev%EB%A5%BC_100%EB%B0%B0_%EC%A4%84%EC%9D%B4%EA%B8%B0_-_%EB%B3%B5%EC%82%AC%EB%B3%B8.png?type=w773)

# Week 5
- W2 = tf.Variable(tf.random_normal([256, 256], stddev=0.01)) 에서
random_normal : 정규분포
stddev는 표준편차. 작을수록 작게 벌어진다

- keep_prob 의 정확한 의미는 무엇인가요?
drop out에서 keep_prob확률로 해당 노드를 끄겠다는 값이다

- batch_size = 100
total_batch = int(mnist.train.num_examples / batch_size)
batch는 일괄로 가져올 데이터 갯수를 말한다.
즉 batch_size = 100 은 100개만큼 데이터를 가져오겠다는거다.

- gradient descent 함수의 문제점은... 옵티마이저가 w를 업데이트 하는 방식이 모든 데이터를 본 다음에 가장 최적의 길로 업데이트한다.
문제는 느리다 그래서 스톡캐스틱 그라디언트는 몇개만 뽑아서 몇개만 보고 움직인다.
배치는 전체중에 100개씩 보고 업데이트 시키게 짜는거다. 그래서 미니 배치를 쓴다는거다.

- 토탈배치는 전체 데이터셋을 배치사이즈로 나눈거다

- strmaxlen : 문자열의 길이가 기준보다 짧으면 0으로 패딩을 넣고 길면 짜른다.

- 문자를 임베딩?
임베딩 시킨다는건... 단어를 n개의 벡터차원에 뿌린다. 상관성이 가까운 단어들은 가까이 모인다.
 char_embedding = tf.get_variable('char_embedding', [character_size, config.embedding])을 지나면 2차원으로 임베딩된다

- l2_conv = tf.layers.conv2d(embedded, 256, [2, config.embedding], activation=tf.nn.relu)
    print("l2", l2_conv.shape)
    l2_pool = tf.layers.max_pooling2d(l2_conv, [character_size-2+1, 1], strides=(1,1))
    print("l2 pool", l2_pool.shape)
단어를 2개씩 보고 특징을 추출한다.

- dense : NLP 기본 DNN

# Week7
- cat vs dog in kaggle 모델 만들기
![테스트](https://postfiles.pstatic.net/MjAxODA1MTFfMTE2/MDAxNTI1OTcwMjUwNjA2.XvbjGywKyhckfrfI2MlS69AJNNZJHaKSn8SDLt586fUg.M2N6T_R9f76gBGHrkpApmZlat0-rMkNlxOdwFG2429Ag.JPEG.nogadahalf12/%ED%85%8C%EC%8A%A4%ED%8A%B8.jpg?type=w773)

# Week7
- cat vs dog in kaggle 모델 수정 및 학습시키기
- 학습중
![training  progress](https://postfiles.pstatic.net/MjAxODA1MTRfMjkx/MDAxNTI2MjI0NDg4OTUy.QWslDRutqsoBOLjZ3tCf7YSGMDptTGczfokjni5KdTAg.uccSEkjTMywbGghlJq2xZ6z7rvqNuWdDhifgpPyuADIg.PNG.nogadahalf12/100%ED%94%84%EB%A1%9C2.png?type=w773)
- 학습 결과
![training result](https://postfiles.pstatic.net/MjAxODA1MTRfMjE2/MDAxNTI2MjI0NTAwNDk4.KN-H1yomMXFi-LMkOx3pEJ2Q-Nso9iKgYlLPQicD7gEg.A5LbGr3Bx_EbTPVWxJiSlw2aZnTyg_Tgc3R98MsZNP4g.PNG.nogadahalf12/%EA%B2%B0%EA%B3%BC.png?type=w773)
- << 고찰 >>
- Max Step = 10000 인데 6100번쯤 돌리니까 컴터가 꺼져버렸다.
- 지금의 컴터는 돌리는데 시간이 너무 오래 걸린다. 좀 더 빨리 돌릴 수 있는 모델을 찾아봐야 겠다.

- 10000번 돌리니까 좀 낫다
![10000training](https://postfiles.pstatic.net/MjAxODA1MThfMTA4/MDAxNTI2NTc5MjcwMjgw.GCc3c5uaDrwI81wzIX2--nJWxJAat_2Y6pUqXCCHKakg.liQuZXB_TcamFz4E2jJz6Yd_LVZSmG43sNnLjLYrO8Ug.PNG.nogadahalf12/%ED%8A%B8%EB%A0%88%EC%9D%B4%EB%8B%9D_%EA%B2%B0%EA%B3%BC.png?type=w773)


# week8

![loss graph](https://postfiles.pstatic.net/MjAxODA1MjVfMTc5/MDAxNTI3MTc5ODEzNzIy.FppjhjmBuOqeEcvflKpSjXVaGnGDF-PnRUAJB_dLcM0g.rZPrXdiKfAp3Te--r-j5gI0axcUgiOHVLk5FwERLn3gg.PNG.nogadahalf12/%EB%A1%9C%EC%8A%A4%EA%B7%B8%EB%9E%98%ED%94%84.png?type=w773)
- loss graph다


![accuracy graph](https://postfiles.pstatic.net/MjAxODA1MjVfMTYg/MDAxNTI3MTc5ODEzNDQ5.nl5QmGmSiv40dAsIUpzrTwQYIep2oxpY1-ZmDoM7hugg.11I04a7m3x8NlIBIs058m-lv0B9lOKlFkD6CWtfQ7_8g.PNG.nogadahalf12/%EC%96%B4%ED%81%90%EB%A0%88%EC%8B%9C%EA%B7%B8%EB%9E%98%ED%94%84.png?type=w773)
- accuracy graph다

# week9

![vgg16 build](https://postfiles.pstatic.net/MjAxODA1MzFfMjg2/MDAxNTI3NzcyNzI1OTIw.O2ZcFQeeTRlmL5TEI6S7gvkhYXIyvYHj9mty3cnbDlEg.TI5cYW7FpaCyeSPLJ6yCKckspV2tD46Sv7VsYNIMoo4g.PNG.nogadahalf12/vgg16.png?type=w773)
- VGG16을 구현해 보았다

![loss is not decrease well](https://postfiles.pstatic.net/MjAxODA1MzFfMjQy/MDAxNTI3NzcyOTE2NTQ0.HFfT1fBpkCdLMlJ7NjwOzRTsZMjiF2WCW1pR3nzzPnUg.rLcBh1DNOa0LkIZSBn6bvkbL19gVh9C3_aHbzffp4Qwg.PNG.nogadahalf12/vgg16_loss.png?type=w773)
- learning rate를0.00001로 했더니 loss가 잘 줄어들지 않았다.

- 이전에 구현했던 CNN보다 학습속도도 느리고 학습률도 별로 좋지 않았다 (?)
- 컴퓨터 사양에 맞춰 학습을 충분히 돌릴 수 있을만큼 이미지 사이즈를 줄였더니 (220*220 -> 128*128) 학습이 너무 안되는것 같다.


# week10
- inceptionV2, google net의 구조 이해
- 이미지 학습시 연산량과 feature 면에서 모두 효율적으로 해상도를 줄일 수 있는 방법 이해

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

