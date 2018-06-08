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
- 해상도(Grid size)를 줄이는 방법은 pooling을 하거나 convolution 수행중 stride 값을 2 이상으로 주는것이다.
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

비전 네트워트(ex. CNN)의 일반적으로 물체 인식 후 구별하는 곳에 사용된다. Multibox[4]가 그 예시이다. 여기서는 하나의 물체를 담고있는 작은 패치 사이즈의 이미지를 인식하는 것이 사용된다. 이 테스크는 물체가 있는 패치의 중앙점을 찾기 위해 사용된다. 여기서의 도전점은 작은 사이즈의 저해상도 이미지를 올바르게 인식하는 것이다. 

일반적으로 고해상도 인풋을 사용하는 것이 좋은 성능을 냅니다. 그러나 첫번째 레이어의 해상도를 늘리는 것의 효과과 전체 모델의 계산 효과를 비교하여야 합니다. 우리가 모델의 변경 없이 첫레이어의 해상도만 변경이 가능하다면 계산적으로 어려운 테스크를 줄일 수 있을 것입니다. 간단하고 효과적인 방법은 맨 처음 두레이어를 변경하는 것입니다.(STEM Layer)

이에 따라 아래 세가지 실험을 하였습니다.
1. 299 x 299 이미지, stride 2, 첫번째 레이어 후 maxpool
2. 151 x 151 이미지, stride 1, 첫번째 레이어 후 maxpool
3. 79 x 79 이미지, stride 1, 풀링 없음.

위 세가지 실험은 서로 거의 같은 계산 비용이 들어간다. 세번째 네트워크가 아주 조금 비용이 싸다. ImageNet ILSCRC 2012를 사용하여 학습시켰다. 저해상도 네트워크가 트레이닝에 더 오랜시간이 걸렸으나, 최종 결과는 고해상도 네트워크와 비슷했다. 

| Receptive Field Size | Top-1 Accuracy (single frame) |
| :---: | :---: |
| 79 x 79 | 75.2% |
| 151 x 151 | 76.4% |
| 299 x 299 | 76.6% |  

> Table 2. Comparison of recognition performance when the size of
the receptive field varies, but the computational cost is constant.


### 10. Experimental Results and Comparisons
@신은섭

표3은 우리가 제안한 모델의 실험 결과를 나타냅니다.
각 Inception-v2는 위 줄에서 실행한 모델에서 추가된 변화를 제목으로 써놓았습니다. 
Label Smoothing은 Section7에서 설명하였습니다.
Factorized 7 x 7은 첫 7 x 7 레이어의 펙토라이징을 3 x 3으로 변환 한 것입니다.
BN-auxiliary는 auxiliary classifier에서 Convolution에서 뿐만 아니라 Fully Connected Layer에도 BN을 적용한 것입니다.

| Network | Top-1<br>Error | Top-5<br>Error | Cost<br>Bn Ops |
| --- | --- | --- | --- |
| GoogLeNet[20] | 29% | 9.2% | 1.5 |
| BN-GoogLeNet | 26.8% | - | **1.5** |
| BN-Inception | 25.2% | 7.8% | 2.0 |
| Inception-v2 | 23.4% | - | 3.8 |
| Inception-v2<br>RMSProp | 23.1% | 6.3% | 3.8 | 
| Inception-v2<br>Label Smoothing | 22.8% | 6.1% | 3.8 | 
| Inception-v2<br>Factorized 7 x 7 | 21.6% | 5.8% | 4.8 |
| Inception-v2<br>BN-auxiliary | **21.2%** | **5.6%** | 4.8 | 

> Table 3. Single crop experimental results comparing the cumulative effects on the various contributing factors. We compare our numbers with the best published single-crop inference for Ioffe at al [7]. For the “Inception-v2” lines, the changes are cumulative and each subsequent line includes the new change in addition to
the previous ones. The last line is referring to all the changes is what we refer to as “Inception-v3” below. Unfortunately, He etal [6] reports the only 10-crop evaluation results, but not single crop results, which is reported in the Table 4 below.

| Network | Corps<br>Evaluated | Top-5<br>Error |Top-1<br>Error | 
| --- | --- | --- | --- |
| GoogLeNet[20] | 10 | - | 9.15% |
| GoogLeNet[20] | 144 | - | 7.89% |
| VGG[18] | - | 24.4% | 6.8% |
| BN-Inception [7] | 144 | 22% | 5.82% |
|PReLU [6] | 10 | 24.27% | 7.38% |
| PReLU [6] | - | 21.59% | 5.71% |
| Inception-v3 | 12 | 19.47% | 4.48%|
| Inception-v3 | 144 | **18.77%** | **4.2%** |

모든 검증은 ILSVRC-2012의 48238 non-blacklisted를 사용하였다. ([16]) 

> Table 4. Single-model, multi-crop experimental results comparing the cumulative effects on the various contributing factors. We compare our numbers with the best published single-model inference
results on the ILSVRC 2012 classification benchmark.

| Network Models | Evaluated | Crops<br>Evaluated | Top-1<br>Error | Top-5<br>Error | 
| --- | --- | --- | --- | --- |
| VGGNet [18] | 2 | - | 23.7% | 6.8% |
| GoogLeNet [20] | 7 | 144 | - | 6.67% |
| PReLU [6] | - | - | - | 4.94% |
| BN-Inception [7] | 6 | 144 | 20.1% | 4.9% |
| Inception-v3 | 4 | 144 | 17.2% | 3.58%∗ |

> Table 5. Ensemble evaluation results comparing multi-model, multi-crop reported results. Our numbers are compared with the best published ensemble inference results on the ILSVRC 2012 classification benchmark. ∗All results, but the top-5 ensemble result reported are on the validation set. The ensemble yielded 3.46% top-5 error on the validation set 

### 11. Conclusions
@신은섭

Convolution Networks 를 scale up하기 위한 몇가지 방법과 Inception Model을 제시하였다.
이 방법을 사용하면 높은 퍼모먼스와 낮은 계산 비용과 간단하면서, 일체화된 아키텍쳐을 구현할 수 있다.
Inception-v3의 top-1 error은 21.2%, top-5 error은 5.6% 가나와 **single crop**부문에서 state-of-art한 성능을 내었다.
신경망 내부의 Convolution의 공격적인 차원 감소 통해 고품질을 유지하면서 상대적으로 낮은 계산 비용을 내기 위한 연구를 진행하였다.

### Reference
[1] M. Abadi, A. Agarwal, P. Barham, E. Brevdo, Z. Chen, C. Citro, G. S. Corrado, A. Davis, J. Dean, M. Devin, S. Ghemawat, I. Goodfellow, A. Harp, G. Irving, M. Isard, Y. Jia, R. Jozefowicz, L. Kaiser, M. Kudlur, J. Levenberg, D. Mane,´ R. Monga, S. Moore, D. Murray, C. Olah, M. Schuster, J. Shlens, B. Steiner, I. Sutskever, K. Talwar, P. Tucker, V. Vanhoucke, V. Vasudevan, F. Viegas, O. Vinyals, P. War- ´ den, M. Wattenberg, M. Wicke, Y. Yu, and X. Zheng. TensorFlow: Large-scale machine learning on heterogeneous systems, 2015. Software available from tensorflow.org.<br>
[2] W. Chen, J. T. Wilson, S. Tyree, K. Q. Weinberger, and Y. Chen. Compressing neural networks with the hashing
trick. In Proceedings of The 32nd International Conference on Machine Learning, 2015.<br>
[3] C. Dong, C. C. Loy, K. He, and X. Tang. Learning a deep convolutional network for image super-resolution. In Computer Vision–ECCV 2014, pages 184–199. Springer, 2014.<br>
[4] D. Erhan, C. Szegedy, A. Toshev, and D. Anguelov. Scalable object detection using deep neural networks. In Computer Vision and Pattern Recognition (CVPR), 2014 IEEE Conference on, pages 2155–2162. IEEE, 2014.<br>
[5] R. Girshick, J. Donahue, T. Darrell, and J. Malik. Rich feature hierarchies for accurate object detection and semantic segmentation. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2014.<br>
[6] K. He, X. Zhang, S. Ren, and J. Sun. Delving deep into rectifiers: Surpassing human-level performance on imagenet classification. arXiv preprint arXiv:1502.01852, 2015.<br>
[7] S. Ioffe and C. Szegedy. Batch normalization: Accelerating deep network training by reducing internal covariate shift. In Proceedings of The 32nd International Conference on Machine Learning, pages 448–456, 2015.<br>
[8] A. Karpathy, G. Toderici, S. Shetty, T. Leung, R. Sukthankar, and L. Fei-Fei. Large-scale video classification with convolutional neural networks. In Computer Vision and Pattern
Recognition (CVPR), 2014 IEEE Conference on, pages 1725–1732. IEEE, 2014.<br>
[9] A. Krizhevsky, I. Sutskever, and G. E. Hinton. Imagenet classification with deep convolutional neural networks. In Advances in neural information processing systems, pages 1097–1105, 2012.<br>
[10] A. Lavin. Fast algorithms for convolutional neural networks. arXiv preprint arXiv:1509.09308, 2015.<br>
[11] C.-Y. Lee, S. Xie, P. Gallagher, Z. Zhang, and Z. Tu. Deeplysupervised nets. arXiv preprint arXiv:1409.5185, 2014.<br>
[12] J. Long, E. Shelhamer, and T. Darrell. Fully convolutional networks for semantic segmentation. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pages 3431–3440, 2015.<br>
[13] Y. Movshovitz-Attias, Q. Yu, M. C. Stumpe, V. Shet, S. Arnoud, and L. Yatziv. Ontological supervision for fine grained classification of street view storefronts. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pages 1693–1702, 2015.<br>
[14] R. Pascanu, T. Mikolov, and Y. Bengio. On the difficulty of training recurrent neural networks. arXiv preprint arXiv:1211.5063, 2012.<br>
[15] D. C. Psichogios and L. H. Ungar. Svd-net: an algorithm that automatically selects network structure. IEEE transactions on neural networks/a publication of the IEEE Neural Networks Council, 5(3):513–515, 1993.<br>
[16] O. Russakovsky, J. Deng, H. Su, J. Krause, S. Satheesh, S. Ma, Z. Huang, A. Karpathy, A. Khosla, M. Bernstein, et al. Imagenet large scale visual recognition challenge. 2014.<br>
[17] F. Schroff, D. Kalenichenko, and J. Philbin. Facenet: A unified embedding for face recognition and clustering. arXiv preprint arXiv:1503.03832, 2015.<br>
[18] K. Simonyan and A. Zisserman. Very deep convolutional networks for large-scale image recognition. arXiv preprint arXiv:1409.1556, 2014.<br>
[19] I. Sutskever, J. Martens, G. Dahl, and G. Hinton. On the importance of initialization and momentum in deep learning. In Proceedings of the 30th International Conference on Machine Learning (ICML-13), volume 28, pages 1139–1147.JMLR Workshop and Conference Proceedings, May 2013.<br>
[20] C. Szegedy, W. Liu, Y. Jia, P. Sermanet, S. Reed, D. Anguelov, D. Erhan, V. Vanhoucke, and A. Rabinovich.
Going deeper with convolutions. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pages 1–9, 2015.<br>
[21] T. Tieleman and G. Hinton. Divide the gradient by a running average of its recent magnitude. COURSERA: Neural Networks for Machine Learning, 4, 2012. Accessed: 2015-11-05.<br>
[22] A. Toshev and C. Szegedy. Deeppose: Human pose estimation via deep neural networks. In Computer Vision and Pattern Recognition (CVPR), 2014 IEEE Conference on, pages 1653–1660. IEEE, 2014.<br>
[23] N. Wang and D.-Y. Yeung. Learning a deep compact image representation for visual tracking. In Advances in Neural Information Processing Systems, pages 809–817, 2013.<br>