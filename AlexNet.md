- ILSVRC Winner ('12) - 최초의 CNN 네트워크 적용  
- Input Size : 227x227x3  
- 최초의 ReLU 사용  

- Details of Learning  

SGD를 사용하고 mini-batch 사이즈는 128  
모멘텀은 0.9, weight decay(L2)는 0.0005 (weight decay를 사용하니 트레이닝 에러가 줄었다고 한다.)  
weight 초기화는 zero-mean gaussian * 0.01  
dropout 확률은 0.5
learning rate는 0.01, validation error의 성능향상이 멈추면 10배 감소시킨다.  
7개의 CNN을 앙상블하여 18.2% -> 15.4%로 향상시켰다.  
Reducing Overfitting  
Overfitting을 해결하기 위해 강력한 data augmentation과 dropout 기법을 사용하였다.
