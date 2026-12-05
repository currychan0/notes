---
publish: true
created: 2024-04-13T14:18:51.000Z
modified: 2026-12-05T14:37:09.999Z
tags:
  - 편향분산트레이드오프
---


---
## **학습 알고리즘의 기대 오차를 분석하는 한 가지 방법**

---
기대오류는 편향, 분산, 노이즈로 분해되는데, 유연한 모델은 낮은 편향값과 높은 분산값을 가지며, 엄격한 모델은 높은 편향값과 낮은 분산값을 가진다. 이 둘은 트레이드 오프 관계에 있다.

---

지금까지는 기저함수의 수와 형태를 고정하고 살펴 봤습니다. 기저함수를 너무 많이 하면 과적합, 너
무 적게 하면 과소적합의 문제가 있습니다. 그래서 보통, 기저함수를 많이 써서 모델의 표현력을 높이
고, 정규화항을 사용해서 과적합을 막는 방법을 사용합니다. (그때는 정규화항의 계수(lambda)를 정해
야 하는 문제가 발생합니다.)
모델복잡도에 관해서는 편향-분산 트레이드오프 관계를 살펴봄으로써 더 깊은 이해를 얻을 수 있습니
다. 우선 기대제곱오류는 다음과 같이 쓸 수 있습니다.

## $\mathbb{E}[L]=\iint\{y(\mathbf{x})-t\}^{2} p(\mathbf{x}, t) \mathrm{d} \mathbf{x} \mathrm{d} t$

적분 안의 항을 정리하면,

## $\{y(\mathbf{x})-t\}^{2}=\{y(\mathbf{x})-\mathbb{E}[t \mid \mathbf{x}]+\mathbb{E}[t \mid \mathbf{x}]-t\}^{2}$
## $\quad=\{y(\mathbf{x})-\mathbb{E}[t \mid \mathbf{x}]\}^{2}+2\{y(\mathbf{x})-\mathbb{E}[t \mid \mathbf{x}]\}\{\mathbb{E}[t \mid \mathbf{x}]-t\}+\{\mathbb{E}[t \mid \mathbf{x}]-t\}^{2}$
이 식을 t에 대해 적분하면 교차항이 사라지고 다음 손실함수를 얻습니다.

## $\mathbb{E}[L]=\int\{y(\mathbf{x})-\mathbb{E}[t \mid \mathbf{x}]\}^{2} p(\mathbf{x}) \mathrm{d} \mathbf{x}+\int\{\mathbb{E}[t \mid \mathbf{x}]-t\}^{2} p(\mathbf{x}) \mathrm{d} \mathbf{x}$

첫째항에서, y(x)가 기댓값, 즉 평균일때 손실함수가 최소가 됨을 볼 수 있습니다. 앞서 얻은 결론과 같습니다. 
두번째 항은 y와 상관이 없으므로 우리가 아무리 y를 잘 추정해내도 줄일 수 없습니다. 
데이터가 가지고 있는 내내적 변동성을 표현하는 것입니다. 
내재적 변동성의 원인은 어떤것이라도 가능하겠지만, 단순히 노이즈라고 생각하시면 됩니다. 
관측과정에서 생길수도 있고, 데이터 자체가 이미 가지고 있을수도 있지만 어차피 정복할 수 없는 오류이기 때문에 원인은 중요하지 않습니다.

무한히 많은 데이터포인트를 가진 데이터 D의 분포를 추정해내고자 할때, 
무한한 데이터를 모두 관찰 할 수는 없으므로 여러번 데이터집합을 추출해서 y를 추정하는 과정을 반복합니다. 
이때 제곱오류는 여러번 시행의 평균값으로 정의됩니다.




---
## 🌐References

고려대학교 앙상블 편향과 분산 강의
https://youtu.be/mZwszY3kQBg?si=fybrBzauV2FP6wmH

https://sungkee-book.tistory.com/6

https://ko.wikipedia.org/wiki/%ED%8E%B8%ED%96%A5-%EB%B6%84%EC%82%B0_%ED%8A%B8%EB%A0%88%EC%9D%B4%EB%93%9C%EC%98%A4%ED%94%84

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



