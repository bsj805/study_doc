# 1. VQ GAN

## VQ VAE의 복습 
Encoder : latent expression z 를 만든다 

latent expression z와 가장 가까운 codebook 벡터를(정수형 벡터) 고른다. e1 등 

vq-vae의 loss는 
- Reconstruction Loss
  - 원본 이미지랑 복원 이미지의 차이 
- Codebook Loss 
  - codebook에 있는 벡터가 학습되도록 고정  
- Commitment Loss 
  - commitment loss는 encoder가 codebook 벡터와 유사하게 학습 (codebook 벡터 고정)

## VQ VAE2
여기서는 latent expression을 codebook으로 연결하되, 

top prior (전체적인 이미지 구조를 표현) latent vector

bottom prior (세부적인 이미지 구조 표현) latent vector

나중에는 이 vector를 concat해서 decoder에 input으로 넣는다. 


근데 더 중요한 것은 

Q. 이미지를 어떻게 만들어낼 것인가?

쓸모있는 latent vector 가 있어야지 그게 그럴듯한 이미지로 나올텐데.

p(zt,zb)=p(zt)p(zb∣zt)

z top , z bottom을 고를 때 zt가 있는채로 나올만한 zb를 고른다면, 기존에 정보를 codebook하나에서만을 이용해서 이미지를 고르는것보다 

전체 구조를 확정짓고 세부사항을 결정하니까 더 그럴듯한 이미지가 많이 나오더라. 

![img_3.png](img_3.png)


## VQ GAN

VQ GAN에서는 Reconstruction Loss (원본 이미지랑, 생성된 이미지의 차이) 에 GAN의 Discrimminator을 추가했다는 것. 

예를 들어 원본 이미지가 다음과 같다고 하자.

원본: 사람의 얼굴

복원: 사람의 얼굴이지만 눈, 머리카락, 피부 질감이 흐릿함

픽셀 단위 오차를 줄이는 것만으로는 실제 이미지처럼 자연스러운 질감을 만드는 데 한계가 있어.

![img.png](img.png)

VQ GAN에서는 

![img_1.png](img_1.png)

이런 손실함수를 쓴다. 이때 VQ-VAE의 reconstruction Loss 대신 Perceptual Loss를 쓴다. 

원본 이미지랑 생성된 이미지의 차이를 분석할 때 pixel 차이를 분석하는게 아니라, 사전 학습된 CNN feature 추출함수를 이용해서 이미지의 특징이 얼마나 차이나는지를 보는 것. 

게다가 GAN LOSS

### GAN

Discrimminator D는 원본 이미지를 1로 판별, 복원 이미지를 0으로 판별하도록 학습됨 

그래서 LOSS 함수에 Discrimminator D를 넣고 하면 ,

![img_2.png](img_2.png)

이런식으로, 실제랑 얼마나 다른지를 매번 판별하게된다. 점점 실제랑 같아지도록 제작 

물론 GAN 자체가 한번은 Decoder 학습시키고 한번은 Discrimminator학습시키고 해서 점점 실제와 비슷한 이미지를 만들도록하고, Discrimminator는 점점 잘 판별하게 된다. 

최적의 Discrimminator은 두 분포가 일치해서 진짜랑가짜를 구별할수없는 분포가 된다. 

근데 현대 LLM의 주류 학습방식은 GAN은 아님 ELECTRA가 이런거였는데 토큰의 진위여부판별 

VQ GAN은 MLP는 아니고 이런데서 쓰는건 CNN 

## VQ-GAN은 다시 뭐냐 

VQ-VAE처럼 압축을 한다음, 그 결과이미지를 다시 discrimminator 통해서 진짜에 가까운 이미지 생성 

근데 stable diffusion은 

1. VAE Encoder가 이미지를 압축한다.
2. 압축된 Latent에 Noise를 추가한다.
3. U-Net이 Noise를 예측하고 제거하는 방법을 학습한다.
4. VAE Decoder가 최종 Latent를 이미지로 복원한다.

| 순서  | 주제  | 공부 깊이 |
| --- | --- | --- |
| 1   | VQ-VAE-2 | Top/Bottom latent 이해 |
| 2   | DDPM | Forward/Reverse Process, Noise Prediction |
| 3   | Latent Diffusion | Pixel Space와 Latent Space의 차이 |
| 4   | Stable Diffusion | VAE + U-Net + CLIP Text Encoder |
| 5   | SD의 학습 수식 | Noise Prediction Loss, Classifier-Free Guidance |


