---
publish: true
created: 2024-04-06T13:45:37.000Z
modified: 2026-12-05T14:37:09.992Z
---


---
# ChatGPT

우선 likelihood(우도)는 주어진 데이터가 어떤 모델에서 생성되었을 가능성을 나타내는 개념입니다. Likelihood는 모델의 파라미터에 따라 데이터가 생성될 확률을 측정합니다. 다시 말해, 주어진 데이터가 주어진 모델에서 나타날 가능성이 얼마나 되는지를 평가합니다.

예를 들어, 회귀 문제에서는 주어진 데이터에 대해 모델이 출력하는 값이 실제 관측값과 얼마나 일치하는지를 나타내는 likelihood를 계산할 수 있습니다. 이 때, 모델의 파라미터(가중치와 편향)를 조정하여 likelihood를 최대화하는 것이 모델 학습의 목표입니다. 

또 다른 예로, 분류 문제에서는 주어진 데이터가 각 클래스에 속할 확률을 예측하는 모델을 고려할 수 있습니다. 이때, likelihood는 모델이 각 클래스를 얼마나 잘 설명하는지를 나타냅니다.

likelihood는 보통 다음과 같이 수학적으로 표현됩니다:
$L(\theta \mid x) = P(x \mid \theta)$
여기서:
- $L(\theta \mid x)$는 주어진 데이터 $x$가 주어진 모델 파라미터 $\theta$에서 생성될 likelihood를 나타냅니다.
- $P(x \mid \theta)$는 주어진 모델 파라미터 $\theta$에서 데이터 $x$가 발생할 확률을 나타냅니다.

주어진 데이터 $x$가 고정되어 있을 때, likelihood를 최대화하는 파라미터 $\theta$를 찾는 것은 매우 일반적인 추정 방법 중 하나입니다. 이것은 최대 우도 추정(Maximum Likelihood Estimation, MLE)으로 알려져 있으며, 통계학 및 기계 학습에서 널리 사용됩니다.

![[Capture/Pasted image 20240413224220.jpg]]
- **확률 (Probability)**: 주어진 사건이 발생할 가능성을 나타내는 숫자입니다. 확률은 일반적으로 0부터 1까지의 범위에 있으며, 0은 사건이 절대로 발생하지 않을 것이고, 1은 사건이 반드시 발생할 것이라는 것을 의미합니다. 예를 들어, 동전을 던졌을 때 앞면이 나올 확률은 0.5입니다.
    
- **우도 (Likelihood)**: 주어진 모수(모집단의 특성을 나타내는 파라미터) 값에서 주어진 데이터가 관측될 확률을 나타냅니다. 우도는 주어진 데이터가 특정한 모수 값을 가질 때 얼마나 '가능성이 높은지'를 나타내는 척도입니다. 보통 우도는 확률로 표현되지만, 모수를 변수로 간주하고 데이터를 고정시키는 관점에서 확률과는 다릅니다.


---
## 🌐References

Likelihood 와 Probability
https://xoft.tistory.com/30

가능도함수
https://velog.io/@hellojun12/Likelihood%EA%B0%80%EB%8A%A5%EB%8F%84%ED%95%A8%EC%88%98

위키 가능도
https://ko.wikipedia.org/wiki/%EA%B0%80%EB%8A%A5%EB%8F%84


---

```dataview

table without ID file.link AS BackLinks

FROM [[]]

WHERE file != this.file

SORT file.created ASC

```
```dataview

TABLE without ID file.link AS OutLinks

FROM outgoing([[]])

SORT file.created ASC

```



