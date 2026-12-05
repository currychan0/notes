---
publish: true
created: 2024-04-06T09:43:18.000Z
modified: 2026-12-05T14:37:09.968Z
---


---

## $\begin{array}{c} \tilde{E}(w)=\frac{1}{2} \sum_{n=1}^{N}\left\{y\left(x_{n}, w\right)-t_{n}\right\}^{2}+ ~frac~~{\lambda}{2}\|w\|^{2} \\ \|w\|^{2}=w_{0}^{2}+w_{1}^{2}+w_{2}^{2}+\cdots+w_{M}^{2} \end{array}$

이 식은 Ridge Regression의 비용 함수(cost function)를 나타냅니다. Ridge Regression은 선형 회귀(Linear Regression) 모델에 [[정규화(Regularization)|L2 정규화]]를 적용한 것입니다. 이를 통해 모델의 복잡도를 제어하고, 과적합(Overfitting)을 방지하는 데 사용됩니다.

여기서 각 항목의 의미는 다음과 같습니다:

### - $\tilde{E}(w)$: Ridge Regression의 비용 함수로, 오차의 제곱합과 정규화 항의 합으로 이루어집니다.
### - $\frac{1}{2} \sum_{n=1}^{N}\left\{y\left(x_{n}, w\right)-t_{n}\right\}^{2}$: 오차의 제곱합(Sum of Squared Errors, SSE)을 나타냅니다. 이 부분은 일반적인 선형 회귀에서 사용되는 비용 함수로, 예측값과 실제값 사이의 차이를 제곱하여 더한 값입니다.
### $\frac{\lambda}{2}\|w\|^{2}$ : L2 정규화 항으로, 가중치(w)의 제곱합에 대한 패널티를 부과합니다. 여기서  $\lambda$ 는 정규화의 강도를 조절하는 매개변수입니다. 이 값이 클수록 정규화 강도가 높아지며, 가중치의 크기를 제한하게 됩니다.
### $\|w\|^{2}$ : 가중치의 제곱합을 나타냅니다. 이는 가중치(w)의 크기를 나타내며, 이를 제곱하여 합산한 값입니다.

따라서 이 비용 함수를 최소화하는 것은 오차를 최소화하면서 가중치의 크기를 작게 유지하여 모델을 단순화하고, 과적합을 방지하는 것을 목표로 합니다.


---
## 🌐References

https://velog.io/@citizenyves/Ridge-Regression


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



