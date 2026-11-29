---
title: "[LLM 실습] 토큰 하나가 문장이 되기까지 — NumPy로 GPT-2를 구현하며 확인한 것들"
date: 2026-11-30 01:20:00 +0900
categories: [tech]
tags: [LLM, GPT-2, NumPy, Transformer, 나이츠프론티어]
image: /assets/img/gpt2-numpy/attention-map.png
math: true
---

> **"I love" 다음에 " AI"가 나오기까지, 모델 안에서는 어떤 계산이 일어날까?**

## 0. 들어가며: RAS Lab에서 배운 개념을 코드로 연결하기
RAS Lab에서 BPE, 임베딩, Self-Attention을 차례로 공부하면서 각각의 개념은 접할 수 있었다. 그런데 막상 문장 하나가 어떤 계산을 거쳐 다음 토큰 확률로 바뀌는지 처음부터 끝까지 연결해 보려고 하니 잘 그려지지 않았다.

그래서 이번 실습에서는 GPT-2 small의 공개 가중치를 가져와, 임베딩 lookup부터 12층 Transformer와 최종 어휘 점수까지 NumPy로 직접 구현해 보았다. PyTorch는 가중치 로드와 독립 검증에만 사용했고, 순전파와 샘플링은 모두 직접 작성한 NumPy 코드로 계산했다.

이 글에서는 토큰화부터 logits 검증, 샘플링 방식 비교, 구조 요소를 하나씩 제거한 실험, 다음 토큰 손실과 선호 학습 손실 계산까지 차례로 정리해 보았다.

### 0-1. 먼저, GPT-2가 하는 일을 한 문장으로 정리하면

GPT-2는 지금까지의 토큰을 입력받아 바로 다음에 등장할 토큰의 점수를 계산한다. 예를 들어 `I love` 뒤에 ` AI`가 선택되면, 다음에는 `I love AI` 전체를 입력으로 삼는다. 한 번에 답변 전체를 만드는 것이 아니라 이 과정을 반복한다. 이를 자기회귀 생성(autoregressive generation)이라고 한다.

```text
문장 → Tokenizer → 정수 ID → Token + Position Embedding
    → Transformer Block × 12 → Final LayerNorm → LM Head
    → Logits → Softmax / Sampling → 다음 토큰 → 다시 입력
```

이번에 사용한 GPT-2 Small의 어휘는 50,257개, 임베딩 차원은 768, 헤드는 12개, 최대 문맥 길이는 1,024다. 여기서 가중치를 새롭게 학습하는 것과 학습된 가중치로 계산하는 것은 다른 문제다. 이번 미션은 후자, 즉 추론의 계산 과정을 재구현하는 데 집중했다.

## 1. 글자 수와 토큰 수는 다르다

### 1-1. 토큰은 단어가 아니다

```python
text = "I love AI"
tokens = tokenizer.encode(text)
print(tokens)
# [40, 1842, 9552]
```

40이라는 숫자에 I의 의미가 담겨 있는 것은 아니다. 사전에서 해당 토큰을 찾기 위한 번호다. 영어에서는 공백이 다음 단어에 포함되기도 하고, 한글은 UTF-8 바이트 조각으로 나뉘기도 한다.

동일 의미의 예문 세 쌍에서 한국어/영어 토큰 수 비율은 6.20, 4.33, 3.50였다. GPT-2의 byte-level BPE는 UTF-8 바이트에서 출발하므로 한글 한 글자가 여러 토큰에 걸칠 수 있다. 이 수치는 이 예문과 이 어휘에서의 관찰이다. 한국어 자체의 필연적 속성이나 모든 토크나이저의 법칙으로 일반화하지 않는다.

| language | text | characters | UTF8_bytes | tokens |
| --- | --- | --- | --- | --- |
| English | I love artificial intelligence. | 31 | 31 | 5 |
| Korean | 나는 인공지능을 좋아한다. | 14 | 36 | 31 |
| English | Cybersecurity is important. | 27 | 27 | 6 |
| Korean | 사이버보안은 중요하다. | 12 | 32 | 26 |
| English | Today is a good day. | 20 | 20 | 6 |
| Korean | 오늘은 좋은 날이다. | 11 | 27 | 21 |

### 1-2. BPE를 직접 구현해 보기

BPE(Byte Pair Encoding)는 자주 등장하는 이웃 기호를 하나로 합치는 방식이다. 학습할 때는 빈도가 높은 쌍부터 병합 규칙을 만들고, 실제 인코딩에서는 이미 정해진 규칙의 순위를 사용한다. 예를 들어 실습에서는 `e`와 `s`가 14번 등장하여 `es`로 합쳐지고, 다음에는 `es`와 `t`가 `est`가 되었다. 이 과정이 반복되면서 `lowest` 전체도 하나의 토큰이 될 수 있었다.

[![BPE 핵심 코드](/assets/img/gpt2-numpy/bpe-code.png)](/assets/img/gpt2-numpy/bpe-code.png)

*그림 1. BPE 핵심 코드*

반복 단어 데이터로 BPE 병합 순서를 직접 학습했다. 이어 GPT-2의 공개 병합 순위와 정규식에 직접 만든 병합 알고리즘을 적용하자 10개 입력에서 tiktoken과 토큰 ID가 완전히 일치했다. 한 토큰의 바이트가 온전한 글자가 아닐 수 있으므로 전체 바이트를 합쳐 디코딩해야 한다. [tiktoken 원본](https://github.com/openai/tiktoken)을 참고했다.

## 2. ID에서 문맥을 반영한 벡터로
### 2-1. 임베딩: ID가 벡터가 되는 순간

예를 들어 40번 토큰이 들어오면 임베딩 행렬의 40번째 인덱스에 있는 768개 값을 꺼낸다. 하지만 같은 토큰이라도 문장 안 위치가 다를 수 있다. 그래서 GPT-2는 학습된 위치 벡터를 더한다. 입력 토큰 8개라면 두 행렬 모두 `(8,768)`이고, 더한 결과 역시 `(8,768)`이다.

[![임베딩 함수](/assets/img/gpt2-numpy/embedding-code.png)](/assets/img/gpt2-numpy/embedding-code.png)

*그림 2. 임베딩 함수*

토큰 표 (50257,768)의 행을 선택하고 학습된 위치 표 (1024,768)의 행을 더하면 입력은 (T,768)이 된다. ID의 숫자가 크다고 의미가 크다는 뜻은 아니다. 

### 2-2. Self-Attention: 다른 토큰을 얼마나 참고할까?

Q는 지금 위치가 찾는 정보, K는 각 위치의 검색 표지, V는 전달할 내용이라고 생각하면 된다. 세 벡터는 같은 입력에 서로 다른 학습된 행렬을 곱해 만든다. Q와 K의 내적을 계산하고 softmax로 정규화하면 어떤 위치를 얼마나 참고할지 정할 수 있다.

$$A=\operatorname{softmax}(QK^T/\sqrt{d_k}+M),\quad O=AV$$

여기서 mask M은 미래 위치에 음의 무한대를 더한다. softmax 뒤 그 위치의 확률은 0이다. 768차원을 12개 헤드로 나누므로 헤드당 차원은 64이고, 스케일링 분모는 8이다.

[![Self-Attention 핵심 코드](/assets/img/gpt2-numpy/attention-code.png)](/assets/img/gpt2-numpy/attention-code.png)

*그림 3. Self-Attention 핵심 코드*

각 블록에서 Q/K/V를 만들고 12개 헤드 (12,T,64)로 나눈다. Q와 K의 내적은 (12,T,T), softmax 확률에 V를 곱한 결과는 (12,T,64)다. 헤드를 합치고 출력 투영해 다시 (T,768)을 얻는다.

[![실제 GPT-2 첫 번째 층의 어텐션 맵](/assets/img/gpt2-numpy/attention-map.png)](/assets/img/gpt2-numpy/attention-map.png)

*그림 4. 실제 GPT-2 첫 번째 층의 어텐션 맵*

가로축은 참고하는 토큰(Key), 세로축은 현재 토큰(Query)이다. 같은 문장이라도 헤드마다 분포가 다르다. 밝은 부분은 높은 가중치, 어두운 부분은 낮은 가중치를 나타낸다.

실제 어텐션 맵에서 오른쪽 위 삼각형의 미래 확률은 0이었다. 각 행의 합은 부동소수점 오차 안에서 1이다. 

### 2-3. Transformer Block을 조립하기

Attention이 토큰 사이 정보를 섞는다면 FFN은 각 위치의 벡터를 독립적으로 변환한다. LayerNorm은 토큰별 평균과 분산을 이용해 값의 스케일을 정리한다. 잔차 연결은 계산한 결과를 원래 입력에 더해 기존 표현이 전달될 경로를 남긴다. GPT-2의 Pre-LN 구조는 다음과 같다.

$$U=X+Attention(LN_1(X))$$

$$X'=U+FFN(LN_2(U))$$

[![GPT-2 전체 순전파 함수](/assets/img/gpt2-numpy/forward-code.png)](/assets/img/gpt2-numpy/forward-code.png)

*그림 5. GPT-2 전체 순전파 함수*

Pre-LayerNorm과 잔차 연결, 768→3072→768 FFN을 조립하고 12층 뒤 마지막 LayerNorm과 임베딩 표의 전치를 곱하면 (T,50257) logits가 나온다. 위치 t의 출력은 t+1 토큰을 예측한다. 밝은 attention 위치만으로 문법 이해나 인과적 설명을 증명하지는 않는다. [원본 GPT-2 구현](https://github.com/openai/gpt-2/blob/master/src/model.py), [Attention 논문](https://arxiv.org/abs/1706.03762)을 바탕으로 구조를 확인했다.

## 3. 그럴듯한 문장보다 먼저 logits 검증

Logits는 확률이 아니라 어휘별 원점수다. 입력이 8개라면 `(8,50257)`개의 점수가 나온다. 단순히 생성 문장이 비슷하다고 구현이 맞았다고 할 수 없으므로 모든 위치와 어휘의 점수를 비교했다. 예를 들어 `argmax`는 가장 높은 점수의 인덱스를 의미하고, 최대 절대오차는 전체 차이 중 가장 큰 값이다.

[![Hugging Face 검증 핵심 코드](/assets/img/gpt2-numpy/validation-code.png)](/assets/img/gpt2-numpy/validation-code.png)

*그림 6. Hugging Face 검증 핵심 코드*

모델은 openai-community/gpt2, revision은 607a30d783dfa663caf39e06633721c8d4cfcd7e이다. CPU, float32, eval, eager attention, 동일 토큰 ID와 위치를 사용했다. 네 입력의 모든 위치와 모든 어휘를 비교한 최대 절대오차는 **0.0001220703125**였다. 각 위치의 argmax도 모두 일치했다. 마지막 미래 토큰만 바꿨을 때 이전 logits 최대 변화는 0였다.

| text | T | max_abs | mean_abs | RMSE | argmax_match |
| --- | --- | --- | --- | --- | --- |
| Hello, world! | 4 | 0.00012207 | 3.83157e-05 | 4.2032e-05 | 1 |
| The capital of France is | 5 | 0.000106812 | 2.50084e-05 | 2.96555e-05 | 1 |
| I love AI and I love security. | 8 | 0.00012207 | 2.17907e-05 | 2.65224e-05 | 1 |
| 사이버보안은 중요하다. | 26 | 0.000114441 | 1.48755e-05 | 1.91202e-05 | 1 |

미리 정한 최대오차 0.001 기준을 통과했다. 이것은 이 짧은 입력 묶음의 수치 검증이며 모든 길이와 실행 환경에 대한 증명은 아니다. 부동소수점 행렬 연산의 순서 때문에 작은 차이가 생길 수 있다. [공개 모델 카드](https://huggingface.co/openai-community/gpt2)와 모델 revision, 라이브러리 버전을 함께 기록했다.

## 4. 같은 모델도 선택 규칙에 따라 다른 문장을 만든다
프롬프트는 “Cybersecurity is important because”, 최대 새 토큰 수는 16, seed는 42와 43이다. 아래는 첫 단계 logits를 고정해 선택 규칙만 바꾼 실제 결과다. entropy 단위는 nat이다.

| method | entropy_nats | nonzero_candidates | largest_probability |
| --- | --- | --- | --- |
| Greedy | -0 | 1 | 1 |
| Temperature 0.1 | 4.59851e-08 | 50257 | 1 |
| Temperature 1.0 | 3.4795 | 50257 | 0.450793 |
| Temperature 2.0 | 9.35501 | 50257 | 0.0175871 |
| Top-k 40 | 2.06459 | 40 | 0.549777 |
| Top-p 0.9 | 2.59518 | 170 | 0.500786 |

[![Sampling 구현](/assets/img/gpt2-numpy/sampling-code.png)](/assets/img/gpt2-numpy/sampling-code.png)

*그림 7. Sampling 구현*

[![저장된 샘플링 비교 그래프](/assets/img/gpt2-numpy/sampling-plot.png)](/assets/img/gpt2-numpy/sampling-plot.png)

*그림 8. 저장된 샘플링 비교 그래프*

Temperature는 logits를 T로 나눠 분포를 조절한다. 수식으로는 $$p_i=\exp(z_i/T)/\sum_j\exp(z_j/T)$$이다. 작은 T는 점수 차이를 키우고, 큰 T는 차이를 줄인다. Entropy는 확률이 얼마나 여러 후보에 퍼져 있는지 나타내는 지표이며 품질 점수와는 다르다. 0.1에서는 특정 후보에 집중했고 2.0에서는 넓게 퍼졌다. Top-k는 고정 개수를 남기고 Top-p는 누적확률 기준으로 후보 수를 바꾼다. 누적합이 기준을 처음 넘기는 토큰까지 포함했다. [Nucleus Sampling 논문](https://arxiv.org/abs/1904.09751)의 아이디어를 구현했다. seed 42의 실제 생성 결과는 다음과 같다.

**Greedy**

>  it allows us to protect our users from cyberattacks.
> 
> The NSA has

**Temperature 0.1**

>  it allows us to protect our users from cyberattacks. We can't just rely

**Temperature 1.0**

>  its costs continue to grow exponentially as governments and insurance companies systematically argue over our common

**Temperature 2.0**

>  Schne x plethora phenomena all hiber"... culturally pop eligible Women Sty carn wielding Semival

**Top-k 40**

>  we know our digital life depends on people to keep us secure. So we could

**Top-p 0.9**

>  all new encryption technologies (remember Z509) will only prove you've done your

원래 T=1 모델의 생성 토큰 NLL, 선택 분포 entropy, distinct-2도 함께 기록했다. 낮은 NLL은 모델이 예상하기 쉬운 토큰이었다는 뜻이며 사실성·유용성·보안성 점수가 아니다. 이후 문장은 생성 토큰과 문맥이 달라지므로 같은 첫 문맥의 비교와 구분해야 한다. 조건당 2개의 짧은 표본으로 특정 샘플링 방법이 항상 좋다고 결론 낼 수 없다.

## 5. 스케일링, 마스크, 잔차를 하나씩 제거했다
가중치와 세 입력을 고정하고 한 번에 하나만 바꿨다. NLL은 전체 정답 토큰으로 가중 평균했다. 미래 질량은 attention이 미래 위치에 둔 확률의 평균이다.

| variant | tokens | token_NLL | PPL | attention_entropy | future_mass | prefix_logit_change |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | 20 | 4.28642 | 72.7059 | 0.617488 | 0 | 0 |
| No sqrt(d_k) | 20 | 5.03819 | 154.191 | 0.0547051 | 0 | 0 |
| No causal mask | 20 | 2.80493 | 16.5259 | 1.30242 | 0.27621 | 28.9501 |
| No residual | 20 | 11.8695 | 142840 | 1.15181 | 0 | 0 |

[![구조 요소 제거 실험 그래프](/assets/img/gpt2-numpy/ablation-plot.png)](/assets/img/gpt2-numpy/ablation-plot.png)

*그림 9. 구조 요소 제거 실험 그래프*

### 5-1. 왜 제곱근으로 나눌까?

Q와 K의 성분이 독립적이고 분산이 1이라고 가정하면 내적의 분산은 차원 수에 비례한다. 차원이 커지면 점수 차이가 커져 softmax가 일부 후보에 지나치게 몰릴 수 있다. 스케일링은 이를 완화하기 위한 장치다.

스케일링 제거 시 첫 층 entropy는 0.881795에서 0.143340로 바뀌었다. 같은 첫 층 Q/K 내적을 sqrt(64)로 나누는지 비교한 결과다. 이후 층은 입력도 바뀌므로 전체 평균을 단순한 온도 변화로만 해석할 수 없다.

### 5-2. 정답을 미리 볼 수 있다면?

`The cat sat`에서 `sat`을 예측하는 위치는 `The cat`까지만 봐야 한다. 미래 토큰에 대한 접근이 허용되면 테스트 정답을 미리 읽는 것과 비슷해진다. 보안에서 정보 접근 범위를 설정하는 것과 연결해 생각해 볼 수 있지만, causal mask 자체를 실제 애플리케이션의 보안 경계라고 볼 수는 없다.

mask 제거의 미래 질량은 0.276210, 미래 토큰 변경에 따른 과거 logits 최대 변화는 28.950096였다. 이 조건의 teacher-forcing 손실은 미래 정답을 참고하는 누출된 값이다. 낮아져도 언어모델 성능 향상으로 해석할 수 없다.

### 5-3. 잔차 연결을 제거하면?

`x + f(x)`에서 x를 제거하면 매 층은 변환된 결과만 다음 층으로 전달한다. 기존 가중치는 잔차 경로가 있는 구조로 학습되었으므로 경로를 갑자기 끊으면 정상 동작이 크게 달라질 수 있다.

두 잔차 덧셈을 모두 제거하자 NLL은 11.869480로 baseline 대비 +7.583057 변했다. 이미 학습된 모델의 정보 전달 경로를 바꾼 추론 실험이며, 잔차 없는 모델의 재학습 결과나 역전파 안정성 측정이 아니다.

## 6. 다음 토큰 손실에서 선호 학습으로
### 6-1. 다음 토큰 예측 손실

정답 토큰의 예측 확률이 0.8이면 손실은 약 0.223, 0.01이면 약 4.605다. 확률이 높을수록 손실이 낮다. 여러 위치의 음의 로그 확률(NLL)을 평균하면 다음 토큰 CE를 계산할 수 있다.

[![다음 토큰 손실 계산 코드](/assets/img/gpt2-numpy/loss-code.png)](/assets/img/gpt2-numpy/loss-code.png)

*그림 10. 다음 토큰 손실 계산 코드*

“The capital of France is Paris.”의 평균 CE는 3.79828011 nat, PPL은 44.624370였다. HF loss와의 절대 차이는 1.01241687e-05였다. 사전학습은 대량 텍스트의 다음 토큰 정답을, SFT는 질문과 모범 답변을 사용한다. 질문은 문맥으로만 두고 답변 “ 4.”에만 손실을 계산한 SFT 형태 CE는 3.81647660였다. 이는 base 모델에 답변 마스크를 적용한 계산이며 SFT 훈련 결과가 아니다.

### 6-2. RLHF — 정답 문장뿐 아니라 선호를 반영하기

대표적인 RLHF는 사람의 답변 선호로 보상모델을 학습하고 KL 벌점으로 기준 정책과의 거리를 제한하며 보상을 최적화한다. 이 실습의 명시적인 한 단계 보상 함수 예에서는 E[r]=0.05089839, KL=0.05678891, J=0.04521950를 정확히 합산했다. 실제 사람 평가나 보상모델/PPO 훈련은 하지 않았다. [RLHF 논문](https://arxiv.org/abs/2203.02155)의 흐름을 수식과 연결한 예시다.

### 6-3. DPO — 선호하는 응답과 그렇지 않은 응답 비교

DPO는 chosen/rejected 응답 로그확률을 고정 기준 정책과 비교한다. 같은 policy/reference에서는 loss=0.69314718, 즉 log(2)가 나온다. 선호 토큰 logit에 +2를 더한 **통제된 교육용 정책**에서는 margin=0.20038525, loss=0.59796546였다. 이 변화는 가중치를 학습한 결과가 아니다. [DPO 논문](https://arxiv.org/abs/2305.18290)의 손실을 직접 계산한 것이다.

### 학습 방식의 차이 정리

| 방식 | 사용하는 데이터 | 최적화 목표 |
|---|---|---|
| Pre-training | 일반 텍스트 | 다음 토큰 예측 |
| SFT | 질문과 모범 답변 | 답변 토큰 예측 |
| RLHF | 인간 선호 및 보상 | 보상 최대화와 기준 정책 KL 제약 |
| DPO | 선호/비선호 응답 쌍 | 기준 정책 대비 선호 응답의 상대 확률 증가 |

이 방법들은 일반적으로 모델의 파라미터를 업데이트하지만 이번 실습에서는 손실만 계산했다. 생성 시 temperature를 변경하는 것은 파라미터를 업데이트하지 않는다는 점에서도 구분된다.

## 7. 마무리: 한계와 다음 질문
문자열→토큰→벡터→문맥 표현→어휘 점수→선택이라는 경로를 연결했다. 모델은 영어 사전학습 GPT-2이며 채팅용 SFT 모델이 아니다. 입력과 생성 표본이 적으므로 한국어 능력이나 일반 LLM 성능으로 확대해석하지 않는다. CE나 선호 손실이 낮다고 진실성과 안전성이 보장되는 것도 아니다. 다음 확장 과제는 NumPy KV cache, 더 많은 문장 평가, 학습/검증 데이터를 분리한 소규모 실제 미세조정이다.


## 8. 참고 자료 및 실습 환경

- [실습 Colab](https://colab.research.google.com/drive/1IUPJPFg54Zkf20GZprjWA0rTyb7imPyF?usp=sharing)
- NumPy 2.4.6 / tiktoken 0.14.0 / torch 2.14.1+cpu / transformers 5.22.1 / matplotlib 3.10.0 (노트북 저장 출력 기준)
- 본문 이미지는 저장된 실험 그래프 및 원본 코드 일부를 재구성한 이미지다. 브라우저 캡처는 아니다.
