---
publish: true
created: 2024-04-13T14:10:47.000Z
modified: 2026-12-05T14:37:09.994Z
tags:
  - 라그랑주승수법
  - 나블라
  - 다변수함수
  - 제약조건
  - 최적화문제
  - 라그랑지안
---


---
## 라그랑주 승수법은 제약이 있는 최적화 문제를 푸는 방법

---

라그랑주 승수법은 [[제약 조건이 있는 다변수 함수]]의 [[최적화 문제(Optimization Probelm)]]를 제약 조건이 없는 형태로 바꾸어 푸는 방법입니다. 



왜 그렇게 하냐면 일반적으로 제약 조건을 포함하는 형태로 직접 방정식을 구하려면 매우 번거롭기 때문입니다.

---

 L= [[목적 함수(Objective Function)]]+λ([[제약조건(constraint)]])

---

https://youtu.be/lmD9p6J_-TA?si=7fkon34M-sBH9-sn

Understanding Lagrange Multipliers Visually
https://youtu.be/5A39Ht9Wcu0?si=Ix4v8btIZ9WD7s-V


---


제약조건을 전제하고 식의 최댓값이나 최솟값을 구할 때는 라그랑주 승수법을 가장 많이 사용합니다.

우리가 특정 식의 최댓값이나 최솟값을 찾으려면 미분한 함수가 0이 되는 지점(stationary point)를 찾는데, 
그 성질을 이용합니다. 좀 더 formal하게 보자면, 연속미분가능함수 f, g가 주어졌을 때 g=0을 제약 조건으로 f의 최댓값이나 최솟값을 찾으려면 $\nabla f(x)=\lambda \nabla g(x), g(x)=0$ 을 풉니다. ([[나블라∇(Nabla Operator)]])

라그랑지안 함수 $\mathcal{L}(x, \lambda)=f(x)-\lambda g(x)$  를 이용하면 식을 다루기가 쉽습니다.


우리가 이 관점에서 정규화항이 포함된 오차 함수를 관찰하면 다음 제약 조건하에서 제곱합오차를 최
소화하는 것임을 알 수 있습니다.

## $\sum_{j=1}^{M}\left|w_{j}\right|^{q} \leq \eta$



라그랑지안으로 쓰면 다음과 같습니다.

## $\mathcal{L}(w, \lambda)=\frac{1}{2} \sum_{n=1}^{N}\left\{t_{n}-\mathbf{w}^{T} \phi\left(\mathbf{x}_{n}\right)\right\}^{2}+\frac{\lambda}{2}\left(\sum_{j=1}^{M}\left|w_{j}\right|^{q}-\eta\right)$

제약조건을 q값에 따라 그래프로 그려보면 다음과 같습니다.

![[Capture/K-20240413-231517401.webp]]
왼쪽부터 차례로 q가 1⁄2, 1, 2일때 입니다.
이 제약조건하에서 제곱합오차가 최소인 지점을 고르면 다음과 같은 w를 가지게 됩니다.

![[Capture/K-20240413-231604203.webp]]

위에서 그래프가 만나는 지점(w*)이 아래 라그랑주 승수법의 개념을 설명하는 그림에서 두 함수가 서로 접하는 부분입니다.

![[Capture/K-20240413-231657012.webp]]
q=1인 경우는 w들이 sparse한 값을 가짐을 그림을 통해 관찰할 수 있습니다. (w가 다차원임을 잊지 마세요. 
다차원을 구성하는 하나하나의 좌표들이 모두 값을 가지기보다 어떤것은 값을 가지고 어떤것은 0이 된다는 뜻입니다. 그림에서 w* 의 좌표에 주목하세요)








---
## 🌐References


https://velog.io/@nochesita/%EC%B5%9C%EC%A0%81%ED%99%94%EC%9D%B4%EB%A1%A0-%EB%9D%BC%EA%B7%B8%EB%9E%91%EC%A3%BC-%EC%8A%B9%EC%88%98%EB%B2%95-Lagrange-Multiplier-Method

라그랑주 승수법 (Lagrange Multiplier Method)
https://untitledtblog.tistory.com/96

https://velog.io/@nochesita/%EC%B5%9C%EC%A0%81%ED%99%94%EC%9D%B4%EB%A1%A0-%EB%9D%BC%EA%B7%B8%EB%9E%91%EC%A3%BC-%EC%8A%B9%EC%88%98%EB%B2%95-Lagrange-Multiplier-Method

라그랑지함수 쉽게 이해하기
https://economia.tistory.com/2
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



