---
publish: true
created: 2024-04-13T14:04:43.000Z
modified: 2026-12-05T14:37:09.990Z
---


---
regularization term을 말함. normalization(정규화)와 혼동하기 쉽기 때문에 원서 그대로 표현하는 것이 좋다. 많은 수의 매개변수를 가진 모델들의 과적합문제를 어느정도 조절하기 위해 매개변수의 크기 자체를 penalty로 주는 항을 오차함수에 추가한다. 이 때 추가된 항을 regularization term이라고 한다.

---


이제 오차함수에 정규화항을 포함해보겠습니다. 정규화항은 overfitting을 막는 대표적인 방법으로서, 오
차함수에 최적화된 회귀함수가 지나치게 오차함수에 적합되어 학습데이터에 대해서는 예측력이 매우 뛰
어나지만, 실제 데이터가 들어왔을 때 예측력이 형편없이 떨어지는 현상을 막습니다. 오차함수가 정의
되면 이론적으로 (모델의 표현력이 충분하기만 하다면) 오차를 0으로 만들수 있기 때문에 그렇게 되는
것을 막습니다. 이것은 어떻게 보면 ‘오차함수’ 자체가 가지는 한계라고 볼수도 있습니다. 오차함수가
실제로 완벽한 척도라면 오차 0이 나왔을 때 최고의 예측력을 가져야 하지만, 우리의 오차함수도 결국
우리가 디자인한 척도일 뿐이라 그렇게 될 수는 없습니다.
정규화항으로는 계수(w)의 제곱합을 많이 사용합니다.

## $E_{D}(\mathbf{w})+\lambda E_{W}(\mathbf{w})$
## $E_{w}(\mathbf{w})=\frac{1}{2} \mathbf{w}^{T} \mathbf{w}$
## $\frac{1}{2} \sum_{n=1}^{N}\left\{t_{n}-\mathbf{w}^{T} \phi\left(\mathbf{x}_{n}\right)\right\}^{2}+\frac{\lambda}{2} \mathbf{w}^{T} \mathbf{w}$

여기서 람다는 정규화항의 계수로서 그때그때 실험적으로 결과를 보고 조절합니다. 정답은 없고 우리
가 얻고자 하는 모델의 특성을 이를 통해 정해줄 수 있습니다. q=1일때는 lasso라는 이름이 있습니다.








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



