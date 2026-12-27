# DDPM

https://arxiv.org/abs/2006.11239


VQ-VAE 와 VQ-GAN은 이미지를 어떻게 효율적인 Latent Representation으로 압축할 것인지를 설명함 

지금까지는, 임의의 전체구조 벡터나 GAN을 통해 이미지 생성해보려고 했음  

DDPM은 Denoising Diffusion(확산) Probabilistic Models 
- 노이즈를 조금씩 추가(확산)하는 과정을 학습하고
- 노이즈를 조금씩 제거하면서 이미지를 생성한다. 

VQ-VAE 계열과는 이미지 생성 방식 자체가 다르다. 

1. forward process: 원본이미지에 노이즈를 점진적으로 추가한다 - pure Noise가 될 때까지 (T번의 과정진행)
2. reverse process: 노이즈가 추가된 이미지에서 노이즈를 점진적으로 제거한다 - original image가 될 때까지 

![img.png](img.png)

모델은 단순히 노이즈를 제거하는 필터가 아니라, 노이즈를 제거하는 방법을 학습해서, 처음 보는 랜덤 노이즈에서도 새로운 이미지를 만들어낼 수 있다.

## 노이즈 추가는 어떻게 해? (Forward process)

![img_1.png](img_1.png)

DDPM의 중요한 수학적 특징이 있는데,

매번 이전단계부터 계산하지 않아도, 임의의 시점 t에 해당하는 노이즈 이미지를 바로 구할 수 있다. 

![img_2.png](img_2.png)

### forward pass의 세부정리 

왜 조건부확률이 q(xt | xt-1) 1step 전의 이미지가 주어졌을 때 다음이미지가 어떤 확률로 나타나는가일까?

이전 이미지에 랜덤 노이즈를 추가하니까, 다음 이미지가 하나로 결정된다고 보기 어렵다. 수식으로 표현할 때는 어떻게 나타낼수가없다. 

그리고 Markov Chain을 가정하기 때문에 다음 단계가 바로 직전 단계의 이미지에만 의존한다는 가정을한다. 

과거의 모든 이미지를 다시 참조할 필요가 없는 구조로 만들 수 있게. 

### Gaussian Distribution이 뭐저렇게 복잡하냐? 

뭐 정규분포(평균, 분산-또는 공분산 행렬) 으로 분포를 나타내려는거는 뻔한데 

Gaussian Distribution은 원래 이런 관례가 있다. 
![img_4.png](img_4.png)

즉, xt 에 대해서 가우시안 분포를 나타낸거고, 여기서 샘플을 하나 뽑아서 forward process를 실행하게 된다 .

![img_5.png](img_5.png)

노이즈에는 왜 표준편차만큼을 곱할까? 노이즈를 2배로 만들려고 하면, 분산은 4배가 된다. 그것처럼 우리는 우리가 원하는 노이즈의 분산을 만드려고 (이 이미지도 가우시안노이즈가 분산만큼 끼기를 바란다.)

분산을 굳이 기준으로 하는건, 노이즈가 얼마나 누적되는지 수학적으로 계산하기 편해져서 그렇다 

특히 독립적인 Gaussian Noise를 여러 번 더할 때는 분산이 더해진다는 성질을 활용할 수 있어.

![img_6.png](img_6.png)

저거때문에 임의의 시점 t에서 노이즈가 t번만큼 낀 이미지를 추측할 수 있게 되어서 그렇다. 


## 이미지를 어떻게 생성하지? (Reverse process)

Pθ(xt-1 | xt) 이 확률분포를 신경망이 학습한다. 

시간단계는 모델 생성할때 몇단계나 거칠지를 선택하는것으로 보인다. 

U-Net 구조의 신경망을 사용한다. 


![img_3.png](img_3.png)

U-Net은 현재 노이즈가 섞인 이미지 xt와 현재 시간단계 t를 입력받아서, 해당 이미지에 포함된 노이즈를 예측한다. 

Loss함수가 원래 추가한 노이즈 - 모델이 예측한 노이즈  Eø(xt, t) 의 차이로 쓰여진다. 


## FAQ

Q. 왜 가우시안노이즈의 분산만큼만 (엄밀히는 표준편차) 노이즈를 섞는걸까?

일반적인 선형보간을 생각해보면 이런식일거다. xt = ax + (1-a)e

근데 이렇게됐을 때, 확률 변수 X에 상수 C를 곱하면 표준편차는 C배, 분산은 C^2 배가되기 때문이다.

그러면 분산이 1이라고 할때 a^2 + (1-a)^2 만큼 분산이 늘어나버린다. 

즉, 이미지 전체를 스케일링 할 때 표준편차만큼만 스케일링이 되어야 표준편차만큼의 분산이 더해진다.

실제로 forward process를 보면, 

```python
x = torch.randn(1,3, 64,64) # 정규분포 랜덤. 픽셀값들이 평균 0, 표준편차1, 채널3, 64x64 해상도 

b = torch.tensor(0.02) # 이번 스텝에 적용할 노이즈 분산값 세팅 (x는 0.98만큼, 노이즈는 0.02만큼 추가될예정)

# 각 픽셀마다 독립적으로 표준정규분포 N(0,1)에서 노이즈를 샘플링한다.  - 이 아래 두부분이 reparametrization trick. 	(u+sigma*epsilon) - 평균 u는 0, 표준편차가1이라 epsilon만 남아서 곱해진다.
epsilon = torch.randn_like(x) # 일단 x 이미지에서 영향을 받을 픽셀부터 고른다. 
noise_scaled = torch.sqrt(b) * epsilon # 각 픽셀에 대해서 분산만큼 스케일링되도록 하고 

x_t = torch.sqrt(1-b) * x + noise_scaled  

```

이 x_t 가 표준편차가 대략 0.02가 된다.  (0.02)만큼 일부픽셀 약화시키고, 0.02의 분산으로 해당 픽셀에 영향을 줬다. 

#### U-Net은 뭐에요? 
DDPM에서 노이즈를 예측하는 신경망으로 U-Net을 쓰는 이유?

Autoencoder를 쓰지 그랬어??

일단 DDPM에서 forward process는 수학적으로 정의된 과정이라 학습될게 없음. 다 확정적임. 다만 Reverse process에서 노이즈를 어떻게 제거하는지 알아야 해서 신경망 학습이 필요하다. 

Encoder(Downsampling), Bottleneck (convolution- feature map처리 ), Decoder(Upsampling) 이런 구조로 진행이되는데, Encoder에서 만들어진 feature map을 같은 해상도에 해당하는 Decoder쪽으로 전달하는 skip connection이 중요

1. Downsampling (이미지 가로 세로 크기 줄여가며) 하며 이게 강아지인지 자동차인지 거시적인 문맥파악 
2. Upsampling : 압축된 특징을 다시 원래 이미지 크기로 키워가며 픽셀 단위의 노이즈를 복원한다. 
3. Skip-Connection : 이게 중요하다. 일반 Autoencoder는 압축했다가 복원하면 고주파 디테일이 뭉개진다. 그러나 U-NET은 

Encoder 각 층에서 추출한 고해상도 feature map을 Decoder의 같은 해상도 계층으로 다리를 놔서 그대로 복사해 넘겨준다. (concat해서 decoding하는데 사용)

그래서 전체적인 문맥과 픽셀 단위의 정밀한 노이즈 위치를 맞춘다. (Encoder에서 다음 레벨로 이미지 압축하는 과정에서 세밀한 공간정보를 상실한채로 Decoder로 전달하기 때문)

Decoder쪽에서는 이걸 concat해서 다시 확장(upsampling)할때의 정보로 사용한다



![img_7.png](img_7.png)

사진을 보면, Encoder 각 레이어별로 Convolution을 거치는데, 이들을 거치면서 이미지의 feature map들을 추출하게 된다.  

초기 레이어: 선, 모서리, 색상 등의 저수준 특징

중간 레이어: 형태, 질감, 부분적인 구조

깊은 레이어: 물체의 형태와 전반적인 문맥

이런식으로. 



#### U-NET에 timestamp를 어떻게 알려주고, 왜 알려주지? 

DDPM에서는 노이즈를 제거할 때 timestep에 따라서 이미지의 상태가 달라진다. 

t= 900 이라면 이미지가 거의 순수한 노이즈인 상태고 

t= 500이면 노이즈가 상당히 남아 있는 상태 

t = 100이면 이미지 윤곽이 어느 정도 드러난 상태고 

t = 0이면 최종 이미지에 가까운 상태 

U-NET입장에서는 입력 이미지 x가 얼마만큼의 노이즈가 껴있는지 모르니 시간정보를 제공해야한다. 

이때 쓰이는 기법이 Sinusoidal Positional Embedding 

##### Sinusoidal Positional Embedding 

단순 숫자 t 하나를 여러 차원의 벡터로 바꿔야 한다. timestep이 500이라면, 하나의 고정 t값으로 이걸 고차원 벡터로 만들기 

![img_8.png](img_8.png)

Q. 왜 근데 sin 과 cos의 조합으로 이뤄진 벡터일까? 

![img_9.png](img_9.png)

다양한 주파수의 패턴을 가진 벡터가 만들어진다. 


#### U-NET학습방식 


1. 원본 이미지 x0을 준비한다
2. 임의의 timestep t를 선택한다
3. 해당 시점에 맞게 gaussian noise를 섞는다. 루트(1-분산)*xt-1 + (u+표준편차*시그마)
4. U-Net에 sinusoidal Positional Embedding 한다음에 각 step에 time변수 t가 추가되도록하고 (mlp를 통해 기존 이미지랑 호환되는 차원의 임베딩으로 만들고, convolve해서 시간정보를 각 채널별로 더한다)
5. U-Net이 예측한 노이즈랑 실제 노이즈를 비교한다. 

#### Reverse Process : 어떻게 노이즈를 제거하나? 

오케이 노이즈까지는 예측했어. epsilon_theta(xt, t)  t시점에 xt에 어떤 노이즈가 추가되는지를 알아냈다.

다만, epsilon_theta는 어떤 확률분포라, reverse process도 결정론적인 복원이 아니라, 확률분포에서 샘플링하게 된다.

![img_10.png](img_10.png)

보면, 평균(t에서의 원래이미지, t) = 스케일보정(t에서의 원래이미지 - 스케일보정*분산*노이즈예측값(t시점))

이렇게된다. 근데 재밌는 부분은 위에서 평균을 구했는데 x

x_t-1 = 평균_theta(x_t,t) + 시그마t*z  (z는 가우시안 노이즈)

왜 또 랜덤확률변수 구하는거마냥 하고있는가?

```
@torch.no_grad()
def reverse_step(model, x_t, t, alpha, alpha_bar, beta):
    # 1. U-Net이 현재 이미지의 노이즈를 예측
    predicted_noise = model(x_t, t)

    # 2. Reverse Process의 평균 계산
    mean = (
        x_t - beta[t] / torch.sqrt(1 - alpha_bar[t])
        * predicted_noise
    ) / torch.sqrt(alpha[t])

    # 3. 새로운 Gaussian Noise 샘플링
    if t > 0:
        z = torch.randn_like(x_t)
        x_prev = mean + torch.sqrt(beta[t]) * z
    else:
        x_prev = mean

    return x_prev
```

reverse noise라고 하는데, reverse noise라는건 다음 단계의 샘플링에 확률성을 부여하기 위한 새로운 노이즈래 

Q. reverse noise를 추가하다보면, 우리가 원래 이미지랑 같은 이미지를 갖게 될수 있나?  x 가지고 학습시켜도 최종 결과물이 x가아닐수가있나?

A. 그래서 실제로 달라진다. DDIM은 Denoising Diffusion Implicit models인데, Reverse Noise를 추가하지 않는 방식으로, 결정론적으로 구성할 수 있는데, 

DDPM은 어차피 정확한 역변환을 하기보다는 새로운 이미지를 순수 노이즈에서 생성하는것을 하고 싶은것이니까. 




