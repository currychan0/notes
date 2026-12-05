---
publish: true
created: 2024-04-13T13:59:02.000Z
modified: 2026-12-05T14:37:10.009Z
---


---

제곱합오류함수를 선형회귀모델을 사용해서 다시 적어보면 다음과 같고,

## $\left.E_{D}(w)=\frac{1}{2} \sum_{n=1}^{N}\left\{t_{n}-w_{0}-\sum_{j=1}^{M-1} w_{j} \phi_{j}\left(x_{n}\right)\right\}\right\}^{2}$

w를 구하기 위해, w에 대해 손실함수를 미분한 식을 0으로 둡니다. 그래야 손실함수를 최소화하는 w값
을 구할 수 있습니다. 아래 식의 전개를 보세요. (E_D의 1⁄2은 계산의 편의를 위해 곱한 상수입니다. 우리
의 관심은 E_D를 최대화하는 w값이므로 E에 상수를 곱해도 w값은 변하지 않습니다.)

## $\left.\frac{d}{d w_{0}}\left[\frac{1}{2} \sum_{n=1}^{N}\left\{t_{n}-w_{0}-\sum_{j=1}^{M-1} w_{j} \phi_{j}\left(x_{n}\right)\right\}\right\}^{2}\right]=0$
## $\sum_{n=1}^{N}\left(t_{n}-w_{0}-\sum_{j=1}^{M-1} w_{j} \phi_{j}\left(x_{n}\right)\right)(-1)=0$
## $\sum_{n=1}^{N} t_{n}-\sum_{n=1}^{N} w_{0}-\sum_{n=1}^{N} \sum_{j=1}^{M-1} w_{j} \phi_{j}\left(x_{n}\right)=0$
## $\sum_{n=1}^{N} t_{n}-N w_{0}-\sum_{j=1}^{M-1} \sum_{n=1}^{N} w_{j} \phi_{j}\left(x_{n}\right)=0$
## $w_{0}=\frac{1}{N} \sum_{n=1}^{N} t_{n}-\sum_{j=1}^{M-1} \frac{1}{N} w_{j} \sum_{n=1}^{N} \phi_{j}\left(x_{n}\right)=\bar{t}-\sum_{j=1}^{M-1} w_{j} \overline{\phi_{j}}$

마지막줄은 w_0를 다른 항들로 나타낸 것입니다. 즉, ‘편향(w_0)이 훈련집합의 타겟변수들 평균(t̅)과 기
저함숫값 평균의 가중합 차이를 보상한다’는 것을 알려줍니다.




---
## 🌐References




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



