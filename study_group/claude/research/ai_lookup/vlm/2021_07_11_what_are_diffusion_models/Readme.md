![img.png](img.png)

https://lilianweng.github.io/posts/2021-07-11-diffusion-models

# VAE란 무엇일까? 

이미지는 픽셀로 이뤄져있으니까 512x512 RGB 이미지라면 픽셀 값이 총 512 x 512 x 3개 필요하다. 

이 픽셀공간에서 diffusion을 수행하면 계산량이 커지니까, 이미지를 더 작은 표현인 latent로 압축해서 걔에대해 diffusion을 진행한다. 

![img_1.png](img_1.png)

786,432-> 16,384 로 압축해서 diffusion 수행 


# Autoencoder란? 
encoder function g(), decoder function f()

bottleneck layer에서는 z, reconstructed 된 x는 x' . x'과 x 사이 에러가 적으면되겠지? 

https://lilianweng.github.io/posts/2018-08-12-vae/ diffusion 알려면 vae는 필수 

![img_2.png](img_2.png)
Autoencoder 모양새 

- 일반적인 Autoencoder: 입력을 압축했다가 복원하도록 학습하는 신경망
  - dimension reduction 처럼, compress하면 embedding vector처럼 쓸 수 있다.
  - decoder 통하면 data를 압축된형식에서 원래의 형태로 꺼낼 수 있다. 좋은 intermediate representation은 latent variable을 보관하고, decompression도 잘된다.

## Dropout Autoencoder 

![img_3.png](img_3.png)

학습 데이터보다 network parameter가 많으면 안되겠지. overfitting될 수 있다.
- denoising autoencoder 해서 noise를 추가했을 때에도 f는 원래 input을 복원할 수 있게 한다. 
- 다만, denoising하는게 뭐냐에 따라서 그거에 튜닝될 수 있다. 그래서 random하게 dropout (일부 pixel 0만들기) 진행 


## Sparse Autoencoder 

sparse constraint를 hidden unit activation에 줘서 overfitting을 막는다. 

일부러 적은 개수의 unit만 activated되게 함 (sparse constraint) - loss function에 penalty를 추가하는 방식 

k-sparse autoencoder로 이어져서, bottleneck layer에서 top k highest activation으로만 동작하도록 한다. 그럼 각각이 갖는 filter의 의미가 정확해진다. 

![img_4.png](img_4.png)

## Contractive Autoencoder 

learned representation이 작은 벡터 도메인에 한정되도록, 더 여러 bit를 쓰는 representation일수록 loss function을 높인다. 

## Variational Autoencoder 
fixed vector 대신에 distribution으로 매핑하고 싶은거다. 

<details> 

![img_5.png](img_5.png)

distribution으로 매핑했을때 latent encoding vector z는 이 distribution에 의해 설명되도록 하는 것이다. 

 distribution을 구성하는 theta를 안다고 했을 때, 실제 data point x와 똑같아보이는 샘플을 만들려면,  

![img_6.png](img_6.png)

즉, distribution에서 하나 꺼냈을 때 실제와 가장 유사한 z를 만들어내는 theta가 있도록 최적화를 시키는것이다. 


- VAE (Variational Autoencoder): 잠재 표현을 확률 분포로 모델링하고, 그 분포에서 샘플링할 수 있도록 학습하는 신경 모델 
 
VAE encoder는 잠재 표현식을 평균과 분산에 관련된 값을 예측하는 방식으로 출력되게 학습된다. 

</details>

### VAE detail 

𝑝𝜃 를 학습시켜두는건 무슨 뜻을 의미할까? 

𝑝𝜃(x | z) 는 잠재변수 z가주어졌을 때 데이터 x가 어떤 확률분포를 나타내는지 나타내는 모델이다. 

즉, 어떤 z를 주던, 데이터 x에 대한 확률분포를 만들도록 theta를 학습하게 한 것이다. 

![img_8.png](img_8.png)

그래서 auto encoder랑 달리 

1. 입력 데이터 xi를 넣으면 
2. 인코더가 q𝜃(z | xi) 확률 분포를 만들어낸다음에 
3. 분포를 통해서 나올법한 (xi에 해당할 확률이 높은) zi값을 샘플링하고 
4. 𝑝𝜃(x | zi) 샘플링된 zi로부터 데이터 분포를 예측하면 
5. 이 분포의 평균또는 샘플을 통해 x'i , 즉 xi에 대한 복원값 x'i를 만들 수 있다. 

즉, 2(인코더),4(디코더)를 둘다 학습시킨다는거지. 

근데 실제로 zi를 샘플링해서 쓰는 방식은 아니고, 

![img_9.png](img_9.png)

Q. 왜 정규분포 써요 ? 

A 정규분포를 사용하는 이유는 평균과 분산값만 갖고있어도 되고 distribution 전체값을 보존하지 않아도되니까. 

Q. zi를 여러개 샘플링하지 않고 하나만 샘플링해서 디코더에 넘기는 이유? 

A. 입력 이미지 하나를 복원하고 싶은거면 디코더에 z하나 넣어서, 그 분포의 평균하나로 복원이미지 하나 만들면된다. 

다만 입력 이미지 후보로 보이는 전체를 복원하고 싶은거면 여러번 샘플링내서, 모든 가능한 복원이미지를 모두 만들어도 되긴한다. (이중에 선택하고 싶다면)

### VAE로 새로운 데이터를 생성하려면 어떻게할까? 

입력데이터 xi 가 없는 상황이라면 어떻게 새로운 이미지를 만들 수 있을까? 

prior p(z)는 z들이 존재할 수 있는 분포라서, 우리가 미리 정해놓게 된다.

x가 encoder를 통해 변환되었을 때 존재할 수 있는 잠재벡터가 z인데, 이게 128차원이라면 128차원 안에서 어떤 확률분포를 가져야한다. 근데 보통 p(z)를 정규분포로 간주하고 시작함

그래서, prior p(z)에서 zi를 하나 샘플하고, 그거를 decoder에 태워서 P(x|zi)를 얻어내고, xi를 샘플이나 평균해서 만들어내면 그것이 새로운 이미지다. 

우리는 이렇게 나온 xi가 실제 데이터랑 비슷한 데이터가 나왔으면 좋겠다 p(x)랑 동일했으면 좋겠다.  


![img_10.png](img_10.png)


즉슨, 원래는 이미지 생성쪽만 해보려고 했는데, 최적화 해야할 때 P(x|z) 가 결국 필요하게 된다. P(x|z)를 알아내는게 너무 어려우니까 

결국 P(x|z)까지 같이 학습한 auto encoder 형태가 되어야한다는게 그것 

# REFERENCE

### prior, likelihood, posterior  
https://www.youtube.com/watch?v=-SYuE9YMpbs

Q. 85% 확률로 양성인지 음성인지 병을 진단하는 테스트킷에서, 내가 양성이 나왔을때 내가 실제로 그 병을 가지고 있을 확률은? 

A. 실제로 0.339% 확률이다. 3.39%가 아니라 0.339% 확률이다. 왜? 

given some evidence에서 어떻게 belief를 update할지에 대한 공식이 Bayes' Rule. 

![img_7.png](img_7.png)



prior: P(H) : The initial belief (before we get the evidence)   

likelihood: P(E|H) : How well belief explains evidence 

posterior:P(H|E) : The updated belief

Evidence: P(E) : The probability of the evidence  (to keep everything scale stable - 이걸로 나눠버리는 이유)


posterior = (likelihood * initial belief)/ evidence



### VAE Reparametrization Trick 

```
1. 입력 데이터 xi를 넣으면 
2. 인코더가 q𝜃(z | xi) 확률 분포를 만들어낸다음에 
3. 분포를 통해서 나올법한 (xi에 해당할 확률이 높은) zi값을 샘플링하고 
4. 𝑝𝜃(x | zi) 샘플링된 zi로부터 데이터 분포를 예측하면 
5. 이 분포의 평균또는 샘플을 통해 x'i , 즉 xi에 대한 복원값 x'i를 만들 수 있다. 

```

근데 x가 주어졌을때 z의 확률분포를 구하는 q(z|x) 에서 z를 샘플링 하는 이 3번째 과정은 backpropagate 할 수 없다. 

random variable z 대신에, 표준정규분포 N(0,1) 에서 샘플링한다음에 변환을 하는 `z=μ+σϵ` 방식으로 하면 미분가능해진다. 

표준정규분포 자체가 평균은 그대로 0이고, 분산이 1인데, 

상수를 곱하면 분산이 상수제곱배가되고 평균은 그대로 

평균을 더하면 평균이 그거만큼 움직이고 분산은 그대로 


### Beta-VAE

잠재벡터 z가 하나의 generative factor에만 sensitive 하고, 다른 factor에는 relatively invariant하다면, 이 잠재표현식은 잘 분리되어있다고 할 수 있다.

아주해석이 쉬워질것. 잘 분리된건 각 dimension에 피부, 머리색, 머리길이, 표정 , 안경쓰고있는지 같은걸 잘 저장해놓을테니까. 

이런 disentangled latent factor를 알아내기 위해 B-VAE 가 나왔다. 

z의 representation capacity를 줄여서 , disentangled 된 form이 제일 좋은 representation이 되게 할 수 있다.

#### 일반 VAE의 경우:

```
잠재변수	학습된 특징
(z_1)	머리카락 색상 + 길이
(z_2)	안경 + 얼굴 각도
(z_3)	피부색 + 조명
(z_4)	표정 + 입 모양
(z_5)	머리카락 길이 + 얼굴 각도
```

하나의 특징이 여러 잠재변수에 걸쳐 표현되면 entangled representation 

#### beta VAE의 경우 

```
잠재변수	학습된 특징
(z_1)	머리카락 색상
(z_2)	머리카락 길이
(z_3)	안경 착용 여부
(z_4)	표정
(z_5)	피부색
```

![img_11.png](img_11.png)

일반적 목적함수는 `복원시 분포 - prior과의 학습된 인코더분포 차이`

Beta-VAE는 Beta라는 가중치를 추가해서, `복원시 분포 - ß (prior과의 학습된 인코더분포 차이)` 를 loss 함수로 써서, 

이번에 학습된 애랑 prior과의 차이가 크다면 그게 손실이 크도록 하는데, 

아무튼 복원 성능만 중요하다면 ß를 작게쓰게 하고, ß를 크게 하면 두 분포가 더 동일하기를 바라게 해서, 각 잠재변수에 저장할 수 있는 정보가 제한되게 한다. 

Q. 뭔소리일까? KL 다이버전스를 줄이는게 왜 각 변수를 독립적으로 만들까? 

prior 자체가 정규분포로 세팅되어있다면, 각 차원이 서로 독립인 표준정규분포라면, prior과 비슷해지는게 실제로 각 차원이 독립인 성질을 가지는것과 유사해지는 것. 

#### VQ VAE의 경우 
Vector Quantised-Variational AutoEncoder 인데 이것은 인코더를 통해 원래 이미지를 latent vector z로 만들 때, 

codebook이라는 '정수로 이뤄진' 여러 후보 vector 값으로 매핑시키게 된다.  

![img_12.png](img_12.png)

원본 이미지는 CNN을 통해 임의의 feature 벡터들의 모음으로 변하는데, 

각 feature 벡터들이 codebook에 있는 벡터와 가장 유사한 벡터로 매핑된다. 

만약 코드북에 (0.8, 0.3) 이런 벡터가 있으면 이 두 이미지 패치는 모두 0.8 , 0.3 으로 매핑된채로 decoder에게 넘어가게 된다. 

```

z_1=(0.81,0.32)

z_2=(0.82,0.31)

```

##### Q. 응? 그러면 0.01만큼 정보가 손실되지않나? 쟤네 두개를 같게 보는게 맞아요? 

A. ㅇㅇ 미세한 수치 차이 무시하고 대표적인 표현으로 통일하는거. 

그리고 만약 codebook에 0~8192 개의 벡터가 있으면, 

그중 (0.8, 0.3) 은 500번째 벡터라고 해보자. 그러면 decoder에 넘길 때 (0.8, 0.3) 이라는 정보를 넘길 필요가 없이 500 하나만 넘기면된다. 

실제로는 벡터 차원이 512차원 막 이러니까, 512차원을 1차원으로 바꾸는 데이터 효율을 얻을 수 있다! (decoder가 해당 벡터 정보 필요하면 500번째 codebook 참조)


##### Q. 그럼 그라디언트 전파가 안되잖아요? 

![img_14.png](img_14.png)

latent vector z를 찾을 때 codebook에서 지금 encoder에서 나온 결과값 Z_e 랑 가장 차이가 적은 e_j를 찾아야 한다. 

argmin 이게 미분불가능해서 문제. 

A. 그라디언트 계산할 때랑 실제 결과값 낼 때랑 두개를 다르게 쓰자. 그라디언트 계산할 때에는 (0.81, 0.32)로 CNN에서 값을 그대로 넘긴 셈 치고, (코드북 변환 없이)

실제 결과값 낼 때 (loss 계산할 때에는) (0.8, 0.3) 쓴 걸로 하자. 

이게 stop gradient 

![img_15.png](img_15.png)


##### Q.codebook이 충분히 큰지 어떻게알아요? 미세한 사실들 다 놓치면 어떡할꺼야 

A. 실제로 Codebook Usage를 볼수있다. 실제 사용되는 항목의 비율을 확인하자 

##### Q. 아니 codebook 100번째가 항상 동일한 이미지 만들게 기여하게 되는거아닌가? 각 매핑되는 cookbook마다 만들어질 이미지가 정해져있으면 이 모델 표현력 작네 

![img_16.png](img_16.png)

Decoder는 이 token grid를 받아 이미지 전체를 복원한다 

![img_17.png](img_17.png)

# VQ-GAN 

VQ-VAE에는 한가지 문제가 있다. 이미지를 정확하게 복원하는 일이랑 자연스러운 이미지를 만드는건 다르다. 

![img_19.png](img_19.png)

얼굴을 복원한다고 하면, 눈동자가 흐릿하게 찍힌다거나, 머리카락이 중간에 비어있거나, 이런 자연스러움은 VQ-VAE로는 챙길 수 없다. (뭐야 VQVAE 품질 개구려) 

![img_18.png](img_18.png)

픽셀단위로 비교하기보다는 다시 feature를 받아내서, 그 feature가 일치하는지 확인 

## 주요 의의가 뭐냐?
고해상도 이미지 전체를 Transformer에 넣으면 토큰 수가 너무 많아질 수 있으니, VQ-GAN을 통해 이미지를 작은 토큰 배열로 압축하면,

몇번째 인덱스가 나와야할지 Transformer가 그 토큰 배열을 학습할 수 있다. 

#### 다른 VAE들 

VQ-VAE 
- 연속적인 잠재공간 대신 이산적인 코드북 사용하면 어떨지
- 이게 stable diffusion처럼 이미지 압축의 가장 base가되는 VAE이다. 


TD-VAE
- 시간에 따라 변하는 데이터의 잠재상태를 어떻게 모델링할지 
- 동영상이나 시계열 데이터는, 단순히 하나의 입력 x를 잠재변수 z로 표현하는데 집중하는게 아니라, 과거의 잠재상태를 바탕으로 미래의 잠재상태를 예측하는 구조를 학습하는것 
- 추후 Video VAE가 나왔음. 











