![Fast R CNN](https://i.imgur.com/qzi7drY.jpg)

　Fast R-CNN에서는 SPP-Net을 사용하다가 'bin의 갯수와 Model의 성능이 크게 상관없다'라는 경험적 데이터에 근거하여 하나의 bin만을 사용한 것이다. 이 방법으로 SPP-Net의 3단계 파이프라인에서 오는 학습단계의 성능(시간)문제를 해결할 수 있었으며, SPP-Net에서 Conv Net을 학습시키지 못했던 문제또한 개선하였다.(SVM->Softmax) 이 작다면 작을 수 있는 변화가 모델의 큰 변화를 주도한 셈이다. (SPP-Net에서 사용한 SPP를 single-level로 사용)

Feature Extraction  
Image 전체를 CNN을 통해서 처리 : Conv Feature map 생성  
Proposal 에서 생성된 영역을 feature map에 투영  
ROI Pooling Layer : 투영된 Feature map의 영역을 "fixed length feature" 로 변환하는 layer


"ROI Pooling" Layer  
Conv. Layer을 통해서 나오 Feature Map에서 ROI 영역을 Pooling 하여 (X,X)로 만든다.  
ex) 21x14 -> 3x2 max pooling with stride (3,2) -> Output 7x7  
ex) 35x42 -> 5x6 max pooling with stride (5,6) -> Output 7x7

1. Takes an input and a set of bounding boxes. ex) 1000, 2000 개
2. Generate convolutional feature maps.
3. For each bbox, get a fixed-length feature verctor form ROI pooling layer
4. Outputs have two information  
K+1 class labels  
Bounding box locations

문제점 : Test-time 중 Selective Search 시간이 오래 걸린다. 2초. 기존 R-CNN에서는 큰 비중이 아니었지만, 속도가 빨라진 현재 Fast R-CNN에서는 큰 비중을 차지한다. Selective Search 는 GPU가 아닌 CPU에서 돈다.


***