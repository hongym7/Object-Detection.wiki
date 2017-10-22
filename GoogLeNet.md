- Inception Module  

![Inception Module](https://i.imgur.com/Uu3VHvU.png)

보통 다른 모델은 7x7 등 하나의 Convolution 필터로 진행을 하는데 여기서는 이런 식으로 작은 Conv 레이어 여러 개를 한 층에서 구성하는 형태를 취한다.  
1x1 Conv?  
이제는 흔한 Conv라 다들 알 수도 있는 내용이지만 그래도 간단히 정리해둔다. Conv 연산은 보통 3차원 데이터를 사용하는데 여기에 batch_size를 추가하여 4차원 데이터로 표기한다. (ex) : [B,W,H,C][B,W,H,C]  
보통 Conv 연산을 통해 WW, HH의 크기는 줄이고 CC는 늘리는 형태를 취하게 되는데, WW, HH는 Max-Pooling 을 통해 줄인다.
CC는 Conv Filter 에서 지정할 수 있다. 보통의 Conv는 CC를 늘리는 방향으로 진행된다. 이 때 1x1 연산은 Conv 연산에 사용하는 필터를 1x1 로 하고 CC는 늘리는 것이 아니라 크기를 줄이는 역할을 수행하도록 한다. 이렇게 하면 C 단위로 fully-conntected 연산을 하여 차원을 줄이는 효과(압축)를 얻을 수 있다. 이게 NIN. (Network in Network)  
(b) 는 개선 모델  
사실 5x5 연산도 부담이다. 그래서 이 앞에 1x1 Conv 를 붙여 C를 좀 줄여놓고 연산을 처리한다. 이로 인해 계산량이 많이 줄어든다. 
Max-Pooling 의 경우 1x1 이 뒤에 있는 이유  
출력 CC의 크기를 맞추기 위해 사용. Max-Pooling 은 CC 크기 조절이 불가능하다.  
결론  
Conv 연산을 좀 더 작은 형태의 Conv 연산 조합으로 쪼갤 수 있다. 이렇게 하면 정확도는 올리고, 컴퓨팅 작업량은 줄일 수 있다.

![보조 softmax](https://i.imgur.com/viY3IOv.png)  
노란색 의 영역은 softmax 영역으로 망 전체에 총 3 개가 있다. 실제 마지막 Layer 가 진짜배기 softmax 레이어이고 나머지 2개는 보조 softmax 레이어이다. 이는 망이 깊어질 때 발생하는 vanishing 문제를 해결하고자 중간 층에서도 Backprop을 수행하여 weight 갱신을 시도하는 것이다. 이렇게하면 당연히 아래 쪽 weight도 좀 더 쉽게 weight가 갱신될 것이다. 물론 가장 중요한 softmax 레이어는 마지막 레이어에 연결된 것이므로 보조 레이어는 학습시에 비율을 반영하여 Loss 함수에 반영한다. 전체 Loss 값에 0.3 비율로 포함된다고 한다  


- FC 사용하지 않음  
- 