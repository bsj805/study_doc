## Latent Diffusion Model - Stable Diffusion의 핵심 원리 

요약:

DDPM: 이미지 픽셀 공간에서 노이즈 제거하며 이미지 생성

Latent Diffusion: 이미지를 압축한 잠재 공간(Latent Space)에서 노이즈를 제거하며 이미지를 생성 

즉, 노이즈 첨가 대상도 이미지 -> latent vector , 노이즈 제거 대상도 이미지 -> latent vector .

latent vector를 decoder를 통해 실제 이미지로 만드는것도 맨 마지막 단계 한번만. 


## DDPM의 문제점 

데이터가 너무 커서 학습이 어렵다. 

512 x 512 크기의 RGB 이미지면 786,432 픽셀. 여기 전체에 노이즈를 더하고 다시 decoding하기까지 많은 컴퓨팅파워가 필요 

사람이 이해할 때도 픽셀단위로 안 보고 feature단위로 본다. 이미지를 압축한 공간에서 diffusion을 수행해보자.가 아이디어. 


## 방법론 

원본이미지를 latent representation (z)로 만들어서, z에 대해서 Gaussian Diffusion 원리로 노이즈를 표준편차만큼 계속 추가하고

![img.png](img.png)


U-Net은 time을 sinusoidal positional embedding으로 받고, zt를 받아서 노이즈 시그마를 예측하도록 학습한다.

![img_1.png](img_1.png)

그래서 원본이미지가 다시 나오게 노이즈 예측과정을 학습시키고, VAE Decoder도 학습하게 하면 어떤 노이즈던 실제 이미지로 만들 수 있다. 

그러면 어떤 랜덤한 벡터던 latent representation의 dimension을 맞춰서 넣으면 우리가 학습시킨 이미지들처럼 이미지가 생성되겠네! 

근데 아직 한가지가 불가능함. 어떤 노이즈가 강아지 이미지가 될지 고양이 이미지가 될지 우리가 어떻게 구별하냐? 

## Stable Diffusion

즉, text로 넣은 입력이 + text의 semantic 의미가 latent representation z 에 추가된채로 노이즈가 추가되고, 그 상태에서 노이즈가 예측되고, 

결과적으로 노이즈가 제거될 때 U-NET이 노이즈 estimation할 때 해당 feature을 감안해서 노이즈 예측을 한다. (text의 semantic은 attention 구조를 통해서 가해지고)   

![img_2.png](img_2.png)


![img_3.png](img_3.png)


Latent representation(z)의 feature가 query vector로 쓰이고, text embedding이 key와 value가된다. 

즉, text embedding이 재료가되어서 z에 추가되는거다. 즉슨, feature은 text의 어떤부분을 쓸지를 결정하고, 그만큼이 h에 추가된다. 

h의 base는 이미지를 바탕으로만든 feature vector인 latent representation (z)이고, z위에 text의 임베딩만큼이 계속 더해지는 셈




## 총정리 

VAE 라는 오토인코더는 원래 이미지를 넣어서 이미지의 노이즈를 제거한다거나 하는 구조를 학습하는 모델이었음. 

### VAE (Variational AutoEncoder)

이미지 a에 대해 latent representation을 만들고 해당 latent representation을 복원하는 방식 

1. encode(a) -> latent vector z 
2. latent vector z -> decode(z) = a' 

autoencoder는 노이즈나 제거하는 수준이었음.

다만 VAE에 들어서면서, 단순히 해당 a의 feature vector를 생성하는게 아니라, 이미지 a에대해서 존재할 수 있는 확률분포를 학습하는 모델을 제작하게 됨

1. 이미지 a에대해서 p_theta(z|a) 를 생성하고 
2. p_theta(z|a) == 평균 µ 와 표준편차 σ를 이용해서 표현함 
3. 위 분포에서 샘플링함으로서 a 이미지에 대해 존재할 수 있는 z latent vector의 분포를 얻는데 이걸 다시 넣어서 p_theta(a'|z) 를 제작한다.
4. p_theta(a'|z) 가 존재할수있는 이미지의 집합이된다. 

다만 여기서 샘플링은 할수가 없고, reparametrization trick을 사용한다. 

z = µ + σ *ϵ 

임의로 노이즈를 뽑아서 이 분포에 대해서 더한값을 샘플링을 한 셈이라고 하는것. 이렇게 z를 뽑아서 Loss 계산 = L_reconstruction + βD_KL 

L_reconstruction: 얼마나 이미지의 픽셀이 유사한지 

encoder가 만든 분포 q(z|x)가 얼마나 표준정규분포 (우리가 세팅했던 z의 기대 분포)랑 다른지

이래서 z를 아무거나 정규분포에서 뽑아서 decoder q(a'|z)을 생성하면 학습된 이미지들에 대해서 결과가 나오게된다. 

#### 이게 중요한 이유 

VAE이전에는 p(z)를 모르니, 암만 encoder decoder학습시켜봤자 Encoder(x) -> z -> Decoder(z) = x' 만들때 z를 뭘로 넣어야 우리가 원하는 이미지 생성할 수 있는지 몰라. 

VAE는 그래서 이미지 x -> q(z|x) -> z -> q(x'|z) = x' 이라는 새로운 이미지 만들 때, 애초에 q(z|x)가 정규분포에 가까워지도록 학습시켜. D_KL(q(z|x) | p(z))

이제 이미지 생성을 하고 싶은데

우리가 앞의 인코딩 과정 `x -> q(z|x) -> z` 없이 이제 z를 뭘 넣으면 이미지를 얻어내야하는 상황이다. 

근데 우리가 기존에 z를 출력하는 q(z|x)를 정규분포에 가깝게 학습시켰기 때문에, z를 그냥 정규분포에서 아무거나 하나 가져와서, decoder에 넣으면 새로운 이미지를 얻을 수 있다. 

### VQ-VAE

VQ-VAE는 이제 이 컨셉을 사용하되, 너무 다양한 latent vector분포를 가지게 하기보다는, 고정된 수의 벡터값으로 feature를 한정짓게하려는 시도다. 

encoder는 latent vector를 출력하지만, 그 이후에 가장 가까운 codebook 벡터를 하나 골라서 decoder에 해당 codebook 벡터를 넣게된다. 

1. 이미지 a에대해서, latent feature map(8x8같이)에 대한 z를 각각 생성 Encoder(x) - 분포로 출력안함  
2. 샘플링된 z를 code_book 벡터중 가장 차이가 적은 벡터로 변환한다. (vector quantization)
3. decoder(z') codebook 벡터 z'에 대해서 이미지를 생성한다. 

Loss함수는 codebook 벡터학습할때는 pθ(z|a) 의 gradient학습이 고정되게 stop gradient하고, 

pθ(z|a) 의 gradient학습 되게할땐 codebook 벡터학습을 제한하고, backpropagation은 codebook벡터로 바꾸는게 stochastic하기 때문에, z를 그대로 넣는방식으로 학습하게 한다. 

Q. codebook 벡터를 사용하는것으로 제한하면, 나올 수 있는 이미지 수도 제한된 것이아니냐? 

A. 우선적으로 결과는 분포로 나오고, 또 이미지 a에 대해서 여러 패치로 나뉘어서 latent vector로 바뀌고, decoding할때는 해당 latent vector들을 다 이어붙여서 decoding하기 떄문에 

어떤 위치마다 codebook 벡터가 설정되어있고, 통짜이미지를 decoding할때에는 결국 codebook벡터를 여러개 조합해서 이미지를 만들어내야하기 때문에 괜찮다.


### DDPM

아예 latent-vector에서 이미지를 생성하는게 아니라, 

1. 이미지에 노이즈를 서서히 끼게 하고 (완전한 랜덤변수가 될 때까지) 
2. 해당 노이즈가 어떤 부분에 있는지 예측하는 모델을 만들어서, 
3. 노이즈를 1 timestep마다 조금씩 걷어내는 모델을 만들어서 
4. 어떤 랜덤변수를 넣던 이미지를 생성할 수 있게 하자는 이론이 나왔다.   

x_t = root(1-β)x_t-1 + root(β)*ε 

학습과정은 이렇다. 

1. timestep t에서 가우시안 노이즈가 얼마나 첨가되었을지 계산해서 이미지 xt를 만든다 
2. xt와 timestep t를 sinusoidal positional embedding해서 input으로 넣고(이건 모든 downsampling upsampling과정에 사용됨 ) U-NET을 태워서 노이즈 ε를 예측한다.
3. (encoder) U-NET은 각 downsampling과정마다, feature를 추출하는 CNN을 갖고, feature vector를 downsampling하는 모델을 갖는다. 
4. timestep t의 embedding은 각 feature추출될때마다 기존 벡터에서 projection되어 feature의 일부로 포함되게 한다. 
5. (decoder) 다시 upsampling과정에서는 upsampling된 feature vector와 기존 downsampling하기 전의 feature vector를 합쳐서 upsampling하게한다. 

U-Net이 출력하는건 노이즈 자체에 대한 예측값이다. 

학습할때에는 우리가 직접 노이즈를 추가했으니 실제로 추가한 노이즈를 알고있다. U-Net이 예측한 노이즈랑 실제 노이즈의 비교가 Loss function.

1. original image
2. gaussian noise 추가 xt 생성
3. U-Net에 xt, t 넣어서 t 시점에서 실제로 추가된 노이즈가 어떤지 예측해주는거다. 
4. U-Net의출력값은 노이즈 ε. 실제 우리가넣은 ε랑 얼마나 유사한지 Loss로 계산한다. 

generation은 

1. random noise xt를 생성 (t는 임의로 세팅. 1000) 
2. 그러면 U-Net으로 노이즈 예측해서 xt-1을 만들수있다.

![img_4.png](img_4.png)

끝에 term이 하나 더 있는이유는, 현재 xt 에 대응 가능한 xt-1 중 하나를 확률적으로 선택하기 위함. 

z = µ + σ *ϵ 이런과정인것. 


## stable diffusion (latent diffusion models)

1. 다만 DDPM의 문제점은 모든 pixel by pixel을 연산해야해서 연산량이 너무 많다는 것
2. 생성되는 이미지를 조절할 수 없다는 것. (우리는 우리 명령에 따라서 뭔가 만들어졌으면 좋겠는걸?)

이제 vq-vae에서 사용했던 codebook vector 개념으로 quantization을 한다. 

지금까지는 이미지 전체에 노이즈를 추가했는데, U-Net에 이미지 전체를 넣고 ,  

latent vector에 노이즈를 추가하고 U-Net에도 latent vector만 넣으면 어떨까? 

그리고 노이즈 예측할때도 텍스트를 timestep embedding처럼 모든 downsampling, upsampling공간에서 

cross attention으로 반영하게 하면 어떨까? 


![img_5.png](img_5.png)

1. text encoder를 통해 텍스트를 임베딩한다. 
2. U-Net에서 latent feature map에서 Q 벡터를 뽑고,text embedding에서 K,V 벡터를 뽑는다. 각 이미지가 텍스트임베딩의 어떤 토큰을 쓸지 학습하고, 
그 정보를 이미지 feature에 반영해서 feaure vector를 만든다. 

2022년 논문 High-Resolution Image Synthesis with Latent Diffusion Models

attention was all we needed. 

이러고 Decoding해서 실제로 이미지화 하는건 맨 마지막단계. latent의 모든 noise가 제거되었다고 판단될때이다.

## Classifier Free Gudiance

텍스트 프롬프트를 얼마나 강하게 반영할지 조절하는 기법이다 .

![img_6.png](img_6.png)

![img_7.png](img_7.png)

뭔가 이런식으로, 텍스트가 영향을 준 방향으로 더 guided 된다. 

![img_8.png](img_8.png)