---
publish: true
created: 2024-04-06T14:13:59.000Z
modified: 2026-12-05T14:37:09.991Z
---


---
## 알려진 다른 관련 데이터 값을 사용하여 알 수 없는 데이터의 값을 예측하는 데이터 분석 기법

### ChatGPT
선형 회귀(Linear Regression)는 종속 변수와 한 개 이상의 독립 변수 간의 선형 관계를 모델링하는 회귀 분석 기법입니다. 선형 회귀는 데이터의 분포를 가장 잘 설명하는 선형 함수를 찾아내는 것이 목표입니다.

선형 회귀 모델은 다음과 같은 형태를 가집니다:
$y = w_0 + w_1 x_1 + w_2 x_2 + \ldots + w_n x_n$
여기서:
- \( y \)는 종속 변수(예측하고자 하는 값)입니다.
- \( x_1, x_2, \ldots, x_n \)은 독립 변수(입력 특성)입니다.
- \( w_0, w_1, \ldots, w_n \)은 각 독립 변수의 가중치(계수)입니다.
- \( w_0 \)는 편향(bias)이라고도 불리며, 모든 독립 변수가 0일 때의 종속 변수의 예측값을 나타냅니다.

선형 회귀 모델은 주어진 입력 변수에 대해 종속 변수의 값을 예측하거나 설명하는 데 사용됩니다. 이 때, 모델의 가중치와 편향은 주어진 데이터에 가장 적합한 선형 함수를 찾기 위해 학습됩니다. 학습된 모델은 새로운 입력 데이터에 대해 종속 변수의 값을 예측하는 데 사용될 수 있습니다.

선형 회귀는 기계 학습 및 통계 분야에서 널리 사용되며, 데이터 분석, 예측, 트레이딩 전략 개발 등 다양한 응용 분야에서 활용됩니다.

```
import numpy as np
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

# 임의의 데이터 생성
np.random.seed(0)
X = 2 * np.random.rand(100, 1)
y = 4 + 3 * X + np.random.randn(100, 1)

# 선형 회귀 모델 학습
model = LinearRegression()
model.fit(X, y)

# 회귀선의 기울기와 절편 출력
print("기울기:", model.coef_[0][0])
print("절편:", model.intercept_[0])

# 데이터와 회귀선 그래프로 표현
plt.scatter(X, y, color='blue', label='Data')
plt.plot(X, model.predict(X), color='red', label='Linear Regression')
plt.xlabel('X')
plt.ylabel('y')
plt.title('Linear Regression')
plt.legend()
plt.grid(True)
plt.show()

```
![[Capture/Pasted image 20240406231455.png]]
이 코드를 실행하면 데이터 포인트들과 회귀선이 함께 그려진 그래프가 나타납니다. 회귀선은 주어진 데이터를 가장 잘 설명하는 선형 모델을 나타냅니다.
###

---
<선형회귀>
선형회귀는 입력이 주어졌을 때 그에 해당하는 [[타겟변수(target variable)|타겟변수]]를 예측하는 것을 말합니다. 

예를들어 다차원 입력이 주어졌을 때, 목표로 하는 타겟 스칼라 변수 하나를 예측해내는 함수 y를 추정해 내는 것입니다. 

이때 함수 y는 어떤 형태라도 가능하지만, 특별히 선형함수만으로 제한을 두고 살펴보도록 하겠습니다.

선형회귀모델은 그래서 회귀함수를 다음과 같이 나타낼 수 있습니다.

## $y(\mathbf{x}, \mathbf{w})=w_{0}+w_{1} x_{1}+\cdots+w_{D} x_{D}$
## $y(\mathbf{x}, \mathbf{w})=w_{o}+\sum_{J=1}^{M-1} w_{j} \phi_{j}(\mathbf{x})$ 
## $y(\mathbf{x}, \mathbf{w})=\sum_{J=0}^{M-1} w_{j} \phi_{j}(\mathbf{x})=\mathbf{w}^{T} \boldsymbol{\phi}(\mathbf{x})$

맨 위부터 동일한 식을 다른 형태로 나타낸 것입니다. 마지막 식은 $\phi_{0}(x)$를 1로 정의하고 w_0(=bias) 까지 
∑에 포함시킨 형태입니다. $\phi$는 기저함수라고 하고 어떤 형태의 함수든 가능합니다.(하지만 보통 해석과 추정의 
난이도까지 고려하여 미분가능한 함수로 제한합니다. 

이 기저함수에 다항함수만을 사용하면 선형회귀가 됩니다. 물론, 이 기저함수로 [[비선형함수(non-linear function)]]도 가능하고, 그렇게 사용하면 선형회귀형식을 사용해서 비선형적인 복잡한 데이터도 회귀가 가능하게 됩니다. 예를들어 다음과 같은 
비선형함수도 기저함수로 가능합니다.

## $\phi_{j}(x)=\exp \left(-\frac{\left(x-\mu_{j}\right)^{2}}{2 s^{2}}\right)$
## $\phi_{j}(x)=\sigma\left(\frac{x-\mu_{j}}{s}\right)$
## $\sigma(x)=\frac{1}{1+e^{-x}}$

여기서 예로 든 함수 σ는 ‘시그모이드’라는 이름을 가진 자주 사용되는 함수입니다. x값에 대해 그래프
를 그려보면 다음과 같습니다. x가 음의 무한대로 가면 0으로, 양의 무한대로 가면 1로 수렴합니다.

![[Capture/Pasted image 20240413222103.png]]
그러면, 회귀함수로 선형함수를 사용하기로 하고 목표값을 최대한 정확하게 추정해 내기로 했을 때, 
‘얼마나 정확히 추정했느냐’의 척도가 필요합니다. 
그래야 여러가지 회귀모델중에 어떤 모델이 가장 훌륭한지(=정확한지) 알 수 있으니까요. 

원래 예측해내야 하는 값(정답)과 우리의 모델이 예측해내는 값과의 차이를 ‘손실’이라고 보통 부릅니다. 
그리고 손실로는 보통 [[평균제곱오차(MSE)|제곱손실]]을 사용합니다.

## $L(t, y(x))=\{y(x)-t\}^{2}$

여기서 y(x)가 우리의 모델, t가 목표값(target)입니다. 손실로 다른 형태도 물론 가능합니다.
제곱손실을 사용한다고 했을 때, 오차의 기댓값은 다음과 같습니다

## $E[L]=\iint\{y(x)-t\}^{2} p(x, t) d x d t$

오차를 최소화하는 y를 구해보겠습니다. 우선 위 함수를 y(x)에 대해 [[미분(derivative)|미분]]하고 [[극점(extreme point)|극점]]을 찾겠습니다. 
그 점이 오차의 [[기댓값(Expected value)|기댓값]]을 최소화하겠죠.

## $\frac{\delta E[L]}{\delta y(x)}=2 \int\{y(x)-t\} p(x, t) d t=0$
## $\int y(x) p(x, t) d t-\int t p(x, t) d t=0$
## $y(x) \int p(x, t) d t=\int t p(x, t) d t=E_{t}[t \mid x]$

좌변에서 p의 적분값은 1(확률이므로)이고 우측은 기댓값을 나타냅니다. 즉 평균을 뜻합니다.
따라서 ‘제곱오차함수의 손실을 최소화하려면 조건부평균값을 출력으로 주는 함수를 디자인하면 된다’ 는 뜻입니다.





이제 우리가 가질 수 있는 오차에 대해 분포를 가정해보겠습니다. 즉 다음을 가정합니다.
## $t=y(x, w)+\epsilon$
## $\epsilon \sim N\left(0, \beta^{-1}\right)$

가정에 따라, t값은 y(x,w)를 평균으로 하는 가우시안 분포를 따르게 됩니다.
따라서 어떤 특정 데이터가 관측될 확률은 다음과 같고,

## $p(t \mid x, w, \beta)=\mathrm{N}\left(\mathrm{t} \mid \mathrm{y}(\mathrm{x}, \mathrm{w}), \beta^{-1}\right), \quad \beta=\frac{1}{\sigma^{2}}$

여러개의 데이터를 관측하므로[[우도(likelihood)|가능도 함수]]는 다음과 같이 됩니다.(모든 가능도의 곱)

## $p(t \mid x, w, \beta)=\prod_{n=1}^{N} N\left(t_{n} \mid y\left(x_{n}, w\right), \beta^{-1}\right)$

[[우도(likelihood)|가능도함수]]의 최댓값을 구하기 위해 로그를 취합니다. 로그는 [[단조함수(monotonic function)|단조증가함수]]이므로 로그를 취해도 
최댓값을 가지는 x값이 변하지 않습니다.



## $\ln \prod_{n=1}^{N} N\left(t_{n} \mid y\left(x_{n}, w\right), \beta^{-1}\right)$
## $=-\frac{\beta}{2} \sum_{n=1}^{N}\left\{y\left(x_{n}, w\right)-t_{n}\right\}^{2}+\frac{N}{2} \ln \beta-\frac{N}{2} \ln (2 \pi)$

위 식에서 첫번째 항이 바로 제곱합 오차함수와 같음을 볼 수 있습니다. 두번째, 세번째 항은 상수값이 므로 최대값을 가지는 x위치와 무관합니다.
즉, 노이즈로 가우시안 분포를 가정했을 때, 제곱합오류함수를 사용하는 것이 가능도함수를 최대화하는 y함수를 추정해 내는데 적절함을 알 수 있습니다. y대신 기저함수를 나타내는 표현을 사용해서, 제곱합오차항을 미분한 것을 다시 쓰면 다음과 같고,

## $\beta \sum_{n=1}^{N}\left\{t_{n}-w^{T} \phi\left(x_{n}\right)\right\} \phi\left(x_{n}\right)^{T}=0$

여기서 w를 계산해내면 선형회귀를 완성한 것입니다.




---
선형회귀는 기저함수들의 선형결합함수를 통해 타겟변수를 예측하는 것이 목표이다.

---
## 🌐References

다변수 타겟스칼라함수 개요
https://www.youtube.com/watch?app=desktop&v=ZRhwi2dRCB0&ab_channel=unofamoncho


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



