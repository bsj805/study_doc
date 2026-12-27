# qwen4

## AS_IS

![img_1.png](img_1.png)

attention은 context가 길어질수록, Q랑 K의 상호작용 비용이 커진다. O(N^2) 이 된다. 시퀀스 길이가 N개라면 N개끼리 곱하니까. 

## Gated DeltaNet

![img.png](img.png)

과거 토큰 전체를 매번 다시 참조하는 대신 고정된 크기의 메모리 상태를 갱신하는 방식을 취하자고 한다. 

Gated: 과거 정보를 얼마나 유지하고 얼마나 잊을지 조절하는 게이트가 있음 

Delta: 새로운 정보와 기존 메모리 사이의 차이를 이용해 메모리를 업데이트하는 방식 


### 기존의 self-attention 방식

Token1 Token2 Token3 

현재 Token3 을 계산중이라면, 지금까지의 모든 토큰의 key와 현재 Query를 비교한다. 

Q3K1 Q3K2 Q3K3 를 다 계산해서 각각의 비율만큼 

softmax(Q3K1)*V1  softmax(Q3K2)*V2 softmax(Q3K3)*V3 를 더해서 residual에 더한다. 

H_t+1 = H_t + W_O * (softmax(Q3K1)*V1 + softmax(Q3K2)*V2 + softmax(Q3K3)*V3) 

여기서 W_O 는 projection network. 

과거 토큰의 K, V 값들을 다 가지고 있어야 새로운 토큰 들어올때마다 Q랑 연산할 수 있다. 

### DeltaNet 에서 바꾼 방식 

과거의 모든 K,V를 보관하고 필요할 때마다 찾아볼 필요 없이, DeltaNet은 과거의 K,V 정보를 하나의 Memory Matrix에 누적해서 기록한다. 

단순히 누적하는게 아니라, 이미 기록된 정보랑 새로 기록하려는 정보의 차이를 계산해서 수정한다는것. (Delta Rule)

뭔소릴까? 

Memory Matrix(S_t)를 정의한다. 이건 가로가 key 벡터, 세로가 value 벡터수이다. 

association matrix처럼 key랑 value 사이의 연관관계를 기억하게 한다. (key벡터와 value벡터 사이의 관계를 저장)


Step 1. 현재 Key로 기존 memory를 조회한다 

지금까지 쌓여온 메모리에 key벡터를 곱하면 해당 key 벡터에 대해서 갖고있는 value벡터의 예측값이 나온다.

v'_t = S_t-1*k_t

즉, S_t에다가는 이 key벡터가 갖는 의미를 저장하게 해놓고, 이 key는 어떤 정보를 갖고 있다를 계산한다. 

Step 2. 새로운 Value와 기존 예측값의 차이를 계산

현재 토큰이 전달하려는 새로운 Value는 v_t 이다. v'_t는 메모리에서 캐온 예측값.  `v'_t - v_t`가 크면 메모리를 수정하자는거지. 

Step 3. Memory 수정 

만약 메모리 바꿔야하면 S_t = S_t-1 + k_t*`v'_t - v_t` 

현재 key 벡터의 방향을 delta 만큼만 바꿔서 메모리를 업데이트하면, v'_t가 v_t에 가깝게 수정된다. 

이게 delta Net이다 

### Gated가 붙은 Gated DeltaNet은? 

Memory에 새로 정보를 기록하다보면, 오래된 정보가 계속 남아있을 수 있다. 

- A가 최초엔 개발자였다. 
- 나중에A가 의사로 직업을 바꿨다. 
- 이전 정보가 계속 남아있으면 문제다. 

전체 메모리를 효율적으로 잊게 하는것도 필요하다. 의사에서 개발자로 휙 한번에 안바뀔테니까. 

Forget Gate: 기존 Memory를 얼마나 유지할 지 결정한다. 
Delta Update: 현재 Key에 해당하는 정보를 얼마나 수정할지 결정한다. 

![img_2.png](img_2.png)

delta update는 우리가 본거고, 이전 memory를 얼마나 남길지를 결정하는게 forget gate 


### 그러면 현재 토큰의 출력은 어떻게 계산되나? 

memory를 업데이트 하는데 사용한 key랑 별개로 query가 있다. 

O_t= S_t * Q_t

즉, query 벡터로 메모리를 조회하면, 기존의 residual에 더할 `(softmax(Q3K1)*V1 + softmax(Q3K2)*V2 + softmax(Q3K3)*V3)` 이 값에 해당하는 value가 나온다. 

이걸 output projection해서 residual에 더한다. 

# 26.12.10

### 수학적으로 어떻게 어텐션과 유사할까? 

기존 어텐션 O = Q*K^T*V 이다. 

![img_3.png](img_3.png)

kv 캐싱 기법들을 보면, 이전까지의 Q * K^T를 memoization해서 들고있으려고 한 거였는데, 결합법칙을 쓰면, K^T * V 가 미리 계산해놓을 수 있다. 

기존에는 N*N 크기 (Q도 `N * d` 행렬, K도 `N * d` 행렬 - 여기서 d는 각토큰의 차원수) 행렬은 토큰이 늘어날수록 계속늘어날텐데, 

K^T*V는 `d*N * N*d_v`가 되어서, `dimension of token` * `dimension of value vector` 가 된다. 

즉, 고정 크기의 Memory Matrix에 메모리만 쌓으면서 attention 계산 matrix를 만들어둘 수 있는 것이다. 

![img_4.png](img_4.png)

지속적으로 각 key value가 어떻게 상호작용하는지 정보를 쌓아둬서, Q랑 곱했을 때, QK^TV 랑 동일한 결과값을 얻게한다. 

key방향에 대해서 value만큼 matrix에 추가하는것이니까, 특정 행렬부분만 활성화시키는 방식이 될거다. 다만 간섭이 있을수도 있다. (여러 key-value가 중첩됨)

그리고 각 레이어마다 W_Q 랑 W_K W_V가 다 다르다. 그렇기 때문에 레이어 하나마다 memory matrix를 가지고 있다.

긴 문맥을 처리해도 K/V를 전부 저장하는 부담을 줄일 수 있다. 

다만, 고정 크기인만큼, 토큰이 계속 들어오면 너무 오래된 토큰을 보존할 수는 없고, 최근에 들어오거나, 반복적으로 조회되는 대상의 메모리만 남는다. 

(해당 행렬부가 활성화 될테니까)

### 어떻게 cache를 유지할까? 

![img_5.png](img_5.png)

중요한 과거 토큰을 직접 참조할 수 있게 하기위해서, 4개 토큰씩 그룹화하고,  

(Qwen Sparse Attention) 중요도가 높은 최대 512개 그룹을 선택해서 attention 네트워크를 구성한다. 

이 sparse attention에 대해서 KV Cache가 없어지진 않는다. 


### outer product하면 무슨효과인데 원래? 

![img_6.png](img_6.png)

k랑 비슷한 벡터 q를 선택하면 기존에 저장한 v가 그대로 나온다. 

왜냐하면 query q가 key k랑 같은 방향이기 때문이다. 

![img_7.png](img_7.png)


(26.12.14)

#### 토큰이 들어오면 어떤 과정을 거치는가?
레이어 하나마다 memory matrix S가 있다.

이 matrix는 과거 토큰들의 Key-Value 관계를 저장하는 역할을 한다. 

토큰 하나가 q_t, k_t, v_t가 있으면, o_t= q_t*S_t 를 해서 과거까지 들어왔던 토큰들과 cross-attention 했을 때 얻어질 v를 얻는거다.

첫번째 토큰이 들어왔을 때 

1. Memory 조회
   2. o1 = q1, S0 = 0 
2. Delta 계산
   3. 현재 토큰의 실제 value v1과 memory가 예측한 value o1의 차이를 구한다
      4. v1-o1 이 delta 
5. memory 업데이트
   6. s1 = s0 + k1^T * delta
7. residual에 x'=x+o1 

두번째 토큰이 들어왔을 때 
1. Memory 조회
   2. o2 = q2*S1 
3. Delta 계산
   4. v2-o2가 delta 
5. Memory 업데이트
   6. S2 = S1 + K2^T*delta 
6. residual에 x'=x+o2

residual에 자기자신의 qkv 는 더하지않는데, cross attention이랑 약간 반영되는게 다르게 된다. 

### 근데 10번째 토큰의 delta 더할때 1번째 delta가 더해지는 memory matrix가 수정될텐데?

실제로, 동일한 행렬 위치에 영향을 줄 수 있다. 

다만, o1 = q1S1 

o2 = q2S2 

이런식으로 각 토큰의 출력은 그 시점의 메모리를 이용해서만 계산된다. 그러니 방해받을 이유가없다. 

Q. 학습이 한번만 진행되는게 아니라, 여러번진행되면 두번째 epoch부터는 memory matrix가 학습된상태니까 o1 = q1S1 할때 이미 방해받은 상태가 아닌가? 

memory matrix S : 학습 파라미터가 아니라, 단순히 현재 입력 context의 정보를 저장하는 상태이다. 

w_Q, w_K, w_V 같은건 변할수있으나, memory matrix는 항상 초기 state에서 시작한다. 

Q. 그러면 세번째 토큰의 q3라면 원래 k1, k2, k3 랑 곱해서 q3k1v1 + q3k2v2 + q3k3v3 더한값이었는데 이제 단순히 q3S3 가 답이라는거네? 

A. 맞다 . 그래서 연산량도 줄어들었다. S3 자체가 k1v1 + k2v2 + k3v3 해놓은 상태니까, 각 상태값만 추가로 알면되어서 그렇다. 


![img_8.png](img_8.png)



## Gated Residual 

Gated DeltaNet으로 까먹기만 하는게아니라, residual도 4개를 둔다. 

x_t+1 = x_t + F(x_t)

(F는 cross attention)

그런데 이제, residual stream을 4개의 독립적인 residual stream으로 확장한다. 

![img_9.png](img_9.png)

기존에는 하나의 residual stream을 모든 레이어가 공유했지만, 각 레이어가 4개의 residual stream에 정보를 다르게 쌓이게 한다. 

- R1의 특정 차원은 강하게 읽음.
- R2의 특정 차원은 거의 무시함.
- R3의 다른 차원은 강하게 읽음.
- R4의 대부분은 현재 연산에서 적게 활용함.

0~2사이로 정보를 다르게 받아들이게 한다. 

모든 레이어가 동일한 residual stream을 업데이트하면, 초기 레이어에서 만든 정보가 수십개의 레이어를 거치면서 새 정보랑 섞여버린다.

그래서, R1에서 많이 읽어와야할 때 R1에서 많이 읽어올 수 있게 하기도 하고, R4에 많이 써야 할때 많이 쓸수있게. 

Qwen에서도 장거리 정보 경로로 발달하기도 했다고 함.

Q. 그러고보니 residual은 다음레이어 연산에는 영향안주고, 다음레이어 연산이 쓰이기만 하는곳아니었나? GR Read는뭐람

A. residual을 다음 레이어의 입력으로 사용한다. 토큰 하나마다 residual stream이 있었음. 이제 4개가 되는것. 

![img_10.png](img_10.png)

## Qwen Sparse Attention

Self-Attention에서 발생하는 계산량과 KV Cache메모리 사용량을 줄이기 위한 기술이다. 

5번째 토큰만되도 5번의 연산을 해야한다. context길어지면 100만번째 토큰은 100만번의 연산이 필요하다.
 
   | s1 | s2 | s3 | s4 | s5 |
   |---|---|---|---|---|
   | q5k1T | q5k2T | q5k3T | q5k4T | q5k5T |
 

QSA는 토큰을 4개씩 묶어서 block 단위의 중요도를 평가한다. 현재 쿼리가 어떤 block을 참조해야할지 결정한다. 

block1에 들어있는 토큰들의 key를 평균내면 block1을 대표하는 key가 생기는셈. 

현재 query랑 해당 key를 통해서 block의 중요도를 평가하고, Top-K 블럭만 선택해서, 최대 512개 블럭만 attention 연산에 쓰이게한다. 

attention 연산할때는 실제로 원래의 K와 V를 사용한다. 

그리고 디테일: 아직 4개가 채워지지 않은 블럭 == 최신블럭은 기본적으로 모두사용. 
 
### Cross Attention은 그러고보면 토큰 하나씩들어올때마다 병렬로 안될텐데? 

아니다 오히려 병렬 처리하기 좋은 연산이다.

학습할때는 어차피 통짜로 글자가 들어온다. 모든 토큰의 Q랑 K , V가 엑세스 가능하다.  

그래서 전체 attention matrix를 미리 계산한다음에 마스킹때문에 일부러 일부 연산은 0벡터가 되게 가려버린다. (-inf를 더해서)

그래서 모든 query의 연산을 GPU에 병렬로 전달할 수 있다. 

실제 추론할때는, W_k W_v 랑 각 토큰 임베딩을 곱하는걸 아끼려고 KV 캐시가 나왔다.






