https://www.anthropic.com/research/tools-for-a-golden-library
# 개요 

수학자 한분이 formal mathematics를 audit, test, build할 수 있는 toolkit을 만들었다. 

https://github.com/formal-math-library/quantum-topology/tree/main

quantum topology의 가장 중요한 부분을 커버할 수 있다. 기존 Lean으로 표시할 수 없었던 부분들까지. 

수학자들도 개발자들처럼 직장이 없어질 위기에 처했는데 어떻게 대처하고 있을까? 

## shared body of definitions, theorems, and proofs
 
자연어를 mathematical proof를 Lean 같은 programming language로 변환하는 과정이 Formalization이다. 

Formalization이 잘못될 수 있는 방향성만 제대로 잡아준다면, 부적절하게 증명되는 걸 바로잡고, 이 분야를 진보시킬 수 있을것이라 생각한다. 

지난 9월 페르마의 마지막 정리를 Claude가 했다고 했고, 3개월 뒤 Claude에서 일하는 수학자는 리만 가설에 대한 Lean proof를 내놓았다. 

이 사례들은 Claude는 정말 어려운 정리의 formal proof를 만들고 있다는걸 보여준다.

양쪽 이론들 같은 경우는 아주 초보적인 단어들의 집합으로 증명되긴 했지만, 해당 증명에 필요한 '정의'들이 define되는데 AI가 기여하고 있지는 않다. 

FLT나 RH를 증명하는데 필요했던 정의들은 MathLib에 이미 정의가되어 있었고, 거기 사용된 어떤 지식은 2023년에 MathLib에 추가되어있었다. 

반면, cobordism hypothesis 같은건 15,661줄의 Lean code를 통해서만 정의될 수 있었고 (증명에 필요한 줄수가 아니다. 정의되는데만도 15,661줄이 필요하다)

>결국 이 저자가 요청하는건, 어떤 최종 증명까지 닿는데에 필요한 공식들, 정리들, 이론들이 정리되었어야 했지않나 하는 것 같다. 


```
def FermatLastTheoremWith (R : Type*) [Semiring R] (n : ℕ) : Prop :=
  ∀ a b c : R, a ≠ 0 → b ≠ 0 → c ≠ 0 → a ^ n + b ^ n ≠ c ^ n

def FermatLastTheoremFor (n : ℕ) : Prop := FermatLastTheoremWith ℕ n

def FermatLastTheorem : Prop := ∀ n ≥ 3, FermatLastTheoremFor n

```

위처럼 FLT는 간단한 공식들로만도 문제가 정의된다. 반면 cobordism_hypothesis는 첫 10줄만 봐도 복잡하다. 

```
theorem cobordism_hypothesis_framed (n : ℕ)
    (C : SegalGamma ⥤ NUpleSimplicialSpace.{0} n) (hC : IsSymmetricMonoidalComplete C) :
    (1 ≤ n →
      IsEssentiallyConstant (symmMonoidalFun (PBordFrGamma n n) C) ∧
        ∃ φ : (symmMonoidalFun (PBordFrGamma n n) C).core ⟶ (fullyDualizableCore C hC : SSet.{0}),
          φ ≫ (fullyDualizableCore C hC).ι = PBordFrGamma.evalPoint n C ∧
            IsWeakEquivalence φ) ∧
    (HasDuals C →
      IsEssentiallyConstant (symmMonoidalFun (PBordFrGamma n n) C) ∧
      IsWeakEquivalence (PBordFrGamma.evalPoint n C))

```

현대수학의 많은 mathematical definitions가 Mathlib에 존재하지 않아서 이렇다. 그래서 Anthropic과 golden library를 만드는데 집중했다.  
- 정의들을 만들고 
- 이론들을 만들고 
- proof들을 만들었다. 

자신의 분야인 quantum topology부터 만들어나갔다. 아직 Lean코드도 이에 대해서 나오지 않았다. 

현재 library는 421개의 눈여겨볼만한 지점들을 가지고있다. 385개의 주요 이론들을 증명하는 1819개의 이론들을 증명하는 24,957개의 정의들이 77m줄의 Lean코드를 만들었다. 

이 프로젝트를 하면서, 나는 수학이 필요로 하는것은, 라이브러리가 아니라, 그 라이브러리를 만들어낼 툴이고, 신뢰를 줄 수 있는 audit record가 필요하다고 느껴졌다.

## 왜 그냥 LLM보고 자연어로 proof 안 만들게 하는지? 

이 수학자는, AI가 자연어로 증명을 써내려가다가 어디서 실수하는지를 확인해왔다. 

1. 현재 LLM들은 widen citations 하기 쉽다. 
  - 그들은 목표에 달성하려고 사실을 다르게 cite하는경우가 생긴다. 
    - e.g. 증명에 필요한 key step이라면서 가져온 정보가 해당 논문에 존재하지 않고
    - e.g. 적용될 수 없는 영역에 잘 알려진 이론을 적용해보려고한다. 
2. 증명을 깊이 하던중, 멍청하고 크리티컬한 에러를 만들고, 그 위에서 엄청나게 많은 추론을 하기 시작한다. 에러가 밝혀지기 전까지는 사실인것처럼 보인다. 
3. unproven statements를 fact처럼 말해서, 중요한 증명상 공백을 만들어낸다.

그래서 LLM은 자연어로 증명을 써내려가는데는 뛰어나지 못하다. 

## 그럼 LLM보고 Lean Proof를 만들라고 하는건? 

Lean proof는 Lean kernel에 의해서 증명되니까, 이걸로 증명된 수학은 올바르다. 

그러나 우리는 definitions에 주의를 기울여야 한다. (그리고 그것을 쓰는 이론들에도 주의를 기울여야한다.)

e.g. LLM이 어떤 자연어로 된 statement를 제공받고, Lean코드로 바꿔서 prove하려고하는 상황을 생각해보자.

아마 그렇게 못할것이다. LLM은 최초 주어진 가설을 강화하거나(영역을 좁히거나) 결론을 약화시켜서 entire proof가 쉬워지게 진행할것이다. 

따라서 우리가 의도한 proof는 해내지 못하게 된다. 시험문제를 연필로 써놓고 학생들이 지울수있게하는거나 다름없다. 

AI-generated libraries 6개를 random spot check했더니 (Open AI, AxiomMath, DeepMind, MathInc, community projects 2개) 13,605개의 샘플중 1%에 critical 또는 major error 가 생겨났다. 


![img.png](img.png)

# 그래서 제작한 toolkit

- Cataloger: mathematics literature를 crawl하며 example과 fact를 주워서, test용으로 쓴다. 그래서 kernel-backed test로 다시 쓴다. Lean의 definition에 접근하지못한다. 
- Author: mathematics를 Lean으로 쓴다. definition, theorem statement, proof를 Lean 코드로 쓴다.
    - theorem statement나 첨부된 definition의 수정은 금지되어있어서 가설과 결론을 서로 끌어당기는 pressure를 막는다. 
- Referee: 각 definition과 theorem statement가 source와 동일하게 만들어졌는지 판별한다. 
- Auditor: failed tests나, undetected error나, technical Lean error (kernel를 원하는대로 twist하는)를 찾는다. 

# Challenge of Scale 

이제 toolkit을 자동으로 돌려서 작업하면서, 내가 병목이라는걸 알았다. 나는 어마무시한 양의 질문들을 받고있었다.

심지어는 내가 거의 잘 아는 토픽이지만, 생각을 깊이해야하는 질문들이 많이들어왔다. 

처음엔 그냥 너가 추천하는건 뭐냐고 묻다가, decision card들로 보이게 했다. (enough context가 있는간결한 질문 + 4개의 옵션중 recommend 가 붙은게 있는)

99%의 질문에 추천대로 하라는걸 누른다고 3주동안 인지하게 되었고, 내가 어차피 틀리더라도, 곧 찾아지게 될거라서 상관없다는 결론을 내렸다. 

그래서 decision card를 계속 만들게는 하되, 스스로 옵션을 고르게 했다. 내가 하는것보다 recommended가 붙지 않은 옵션들을 선택하는 횟수가 늘어났다. 

더 중요하게는, 나는 드디어 더 중요한 부분들을 생각해볼 수 있게되었다. 

### The bitter lesson 
www.incompleteideas.net/IncIdeas/BitterLesson.html
- 무어의 법칙떄문에 단위 연산당 비용이 기하급수적으로 줄어든다. 인간의 지식을 활용하려고 하더라도, 결국 연산의 활용이 중요해진다. 
- 인간 지식 기반의 접근법은 방법론을 복잡하게 만들어 연산을 활용하는 범용적인 방법의 이점을 누리기 어렵게된다. 

BitterLesson은 인간의 이해나 prompting을 사용하려고 하기보다는 연산을 구축하는데 인간의 지식을 쓰고, 나머지는 연산으로 해결하자고 하는 이론이다. 

체스도 brute force가 이겼고, 컴퓨터 바둑도 비슷하게 대규모 탐색방법으로 이겨냈다. 

음성인식또한, 인간의 지식으로 음성을 묶어내고 하려고 했지만, 은닉 마르코프 모델로 통계기법으로 인간 지식 기반 방법을 이겼다. 심지어 딥러닝이 부상해서 이를 이겨내게 되었다. 

컴퓨터 비전도 비슷하다. SIFT 특징(edge detection방법론중하나) 같은것처럼 윤곽선, 일반화 원통이 중요해보였지만 딥러닝으로 훨씬 더 나은 성능을 낸다. 

쓰라린 교훈은 다음과 같은 역사적 관찰에 기반한다. 
1) AI 연구자들은 종종 에이전트에 지식을 내장하려 했다. 
2) 이는 단기적으로는 항상 도움이 되고 연구자에게 개인적인 만족감을 준다. 하지만 
3) 장기적으로는 성능이 정체되고 심지어 더 이상의 발전을 저해한다. 그리고 
4) 획기적인 진전은 결국 탐색과 학습을 통해 연산을 확장하는 반대 접근법에서 나온다. 궁극적인 성공은 선호하던 인간 중심적 접근법을 이기고 얻은 것이기에 씁쓸함이 묻어 있으며, 종종 완전히 소화되지 못한다.

쓰라린 교훈에서 배워야 할 첫 번째는 범용적인 방법, 즉 사용 가능한 연산량이 매우 커지더라도 증가된 연산량에 따라 계속 확장되는 방법의 위대한 힘이다. 이러한 방식으로 무한히 확장되는 것처럼 보이는 두 가지 방법은 바로 탐색과 학습이다.
쓰라린 교훈에서 배워야 할 두 번째 일반적인 요점은, 마음의 실제 내용이 엄청나고 도저히 단순화할 수 없을 정도로 복잡하다는 것이다. 우리는 공간, 객체, 다중 에이전트, 대칭성 같은 마음의 내용을 생각하는 단순한 방법을 찾으려는 시도를 멈춰야 한다.

우리의 발견을 내장하는 것은 발견 과정이 어떻게 이루어질 수 있는지 파악하는 것을 더욱 어렵게 만들 뿐이다.

## 다시본론으로 돌아와서, 그래서 어떻게 했어야 했을까? 

I came up against my own version of the bitter lesson: the idea that carefully hand-built rules ultimately lose out to general methods plus large amounts of computing power

Anthropic의 연구자에게 가서 상담을 하니까, 
- 논리적 계층(Yes No) 붙이던걸 모두 점수화하고, 여러 gate를 둬서 특정 게이트에서라도 넘기지 못했다면, 그냥 NO인걸로 치라는 조언을 해줬다. 

그럴듯해보였는데, 25%의 시도에서 계속해서 정의가 바뀌는데 reward가 생기는것이 반복되었다. 방법론은 좋은데, 우리에게 적용하려면 약간다르게 했어야했다. 우리는 그의 함수들을 고쳐서 definition을 수정하는 cross-channel을 없애버리도록했다. 이제 빠르게 결과를 만들어내기 시작했다. 
