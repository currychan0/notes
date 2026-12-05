---
publish: true
created: 2024-04-06T12:39:08.000Z
modified: 2026-12-05T14:37:09.987Z
tags:
  - 머신러닝
  - 베이즈정리
  - 가우시안
  - 가우스
  - 정규분포
  - 확률분포
---


---

# 정규분포(가우시안분포)
**정규분포(Normal Distribution)**
**가우시안분포(Gaussian Distribution )**
## $N\left(x \mid \mu, \sigma^{2}\right)=\frac{1}{\sqrt{2 \pi \sigma^{2}}} \mathrm{e}^{-\frac{(x-\mu)^{2}}{2 \sigma^{2}}}$

주어진 수식은 정규 분포의 확률 밀도 함수를 나타냅니다.

이 함수에서:
- $N(x \mid \mu, \sigma^{2})$는 평균이 $\mu$이고 표준편차가 $\sigma$인 정규 분포에서 확률 변수 $x$가 특정 값일 확률을 나타냅니다.
- $\mu$는 정규 분포의 평균을 나타냅니다. 이는 데이터의 중심이 어디에 있는지를 나타냅니다.
- $\sigma^{2}$는 정규 분포의 분산을 나타냅니다. 이는 데이터가 평균으로부터 얼마나 퍼져 있는지를 나타내는 값입니다. $\sigma$는 표준편차로, 분산의 제곱근입니다.
- $x$는 확률 변수를 나타냅니다. 확률 변수가 특정 값 $x$일 때의 확률을 계산합니다.
- $e$는 자연로그의 밑인 오일러 상수를 나타냅니다.

정규 분포의 확률 밀도 함수는 데이터의 분포를 나타내는데 사용됩니다. 평균 주변에서 뾰족한 종 모양의 분포를 가지며, 표준편차가 작을수록 분포가 좁아지게 됩니다.

![[Capture/K-20240406-221605766.webp]]

가우시안 분포를 보는 이유

데이터에는 필연적으로 노이즈가 존재함

노이즈가 가오시안 분포를 다룬다고 했을때 가장 좋은 데이터 w를 찾는지

```
import numpy as np

import matplotlib.pyplot as plt

  

# 정규 분포의 확률 밀도 함수 정의

def gaussian(x, mu, sigma):

    return np.exp(-((x - mu) ** 2) / (2 * sigma ** 2)) / (np.sqrt(2 * np.pi) * sigma)

  

# 적분 구간 설정

x = np.linspace(-5, 5, 1000)

mu = 0

sigma = 1

  

# 정규 분포의 확률 밀도 함수 계산

pdf = gaussian(x, mu, sigma)

  

# 정규 분포의 확률 밀도 함수 시각화

plt.plot(x, pdf, label='Normal Distribution')

plt.fill_between(x, pdf, color='skyblue', alpha=0.3)

plt.xlabel('x')

plt.ylabel('Probability Density')

plt.title('Normal Distribution')

plt.legend()

plt.grid(True)

  

# 적분 구간 표시

plt.axvline(x=-3, color='red', linestyle='--')

plt.axvline(x=3, color='red', linestyle='--')

  

plt.show()
```
![[Capture/Pasted image 20240406223727.png]]
정규 분포의 확률 밀도 함수를 그래프로 표현합니다. 그리고 적분 구간을 표시하여 적분 구간을 넘어가는 부분을 시각적으로 나타냅니다. 적분 구간을 제외한 부분의 면적이 1이 되는 것을 확인할 수 있습니다.

---

## $\int_{-\infty}^{\infty} N\left(x \mid \mu, \sigma^{2}\right) d x=1$

주어진 수식은 **정규 분포의 확률 밀도 함수를 모든 가능한 값의 범위에 대해 적분한 결과가 1이 되는 것**을 나타냅니다.

여기서,
- $N(x \mid \mu, \sigma^{2})$는 평균이 $\mu$이고 표준편차가 $\sigma$인 정규 분포에서 확률 변수 $x$가 특정 값일 확률을 나타내는 확률 밀도 함수입니다.
- $dx$는 적분 변수를 나타냅니다.

이 적분은 정규 분포의 확률 밀도 함수를 모든 가능한 $x$ 값에 대해 적분하여 그 결과가 1이 되는 것을 나타냅니다. 즉, 정규 분포의 확률 밀도 함수를 모든 가능한 값에 대해 적분하면 확률의 총합이 1이 되는 것을 의미합니다. 이는 확률 밀도 함수가 확률을 정확하게 나타내고 있음을 보여줍니다. 따라서 정규 분포의 확률 밀도 함수는 확률 분포를 적절하게 모델링하는 데 사용됩니다.

### $\int_{-\infty}^{\infty}$ 
무한대 범위에서의 적분을 나타냅니다. 즉, −∞에서부터 ∞까지 모든 가능한 값의 범위에서 적분한다는 것을 의미합니다. 이것은 정규 분포의 확률 밀도 함수를 모든 가능한 x 값에 대해 적분한다는 것을 나타냅니다. 따라서 이 적분은 정규 분포의 확률 밀도 함수를 전체 실수 집합에 대해 적분하여 그 결과가 1이 되는 것을 의미합니다


```
import numpy as np

import matplotlib.pyplot as plt

  

# 정규 분포의 확률 밀도 함수 정의

def gaussian(x, mu, sigma):

    return np.exp(-((x - mu) ** 2) / (2 * sigma ** 2)) / (np.sqrt(2 * np.pi) * sigma)

  

# 적분 구간 설정

x = np.linspace(-5, 5, 1000)

mu = 0

sigma = 1

  

# 정규 분포의 확률 밀도 함수 계산

pdf = gaussian(x, mu, sigma)

  

# 정규 분포의 확률 밀도 함수 시각화

plt.plot(x, pdf, label='Normal Distribution')

plt.fill_between(x, pdf, color='skyblue', alpha=0.3)

plt.xlabel('x')

plt.ylabel('Probability Density')

plt.title('Normal Distribution')

plt.legend()

plt.grid(True)

  

# 적분 영역 표시

plt.text(-4, 0.05, r'$\int_{-\infty}^{\infty} N(x | \mu, \sigma^2) dx = 1$', fontsize=12, color='red', bbox=dict(facecolor='none', edgecolor='red', boxstyle='round,pad=0.5'))

  

plt.show()
```
![[Capture/Pasted image 20240406224018.png]]
위와 동일


---
### $\left(\int_{-\infty}^{\infty} \mathrm{e}^{-x^{2}} \mathrm{~d} x\right)^{2}=\int_{-\infty}^{\infty} \mathrm{e}^{-x^{2}} \mathrm{~d} x \int_{-\infty}^{\infty} \mathrm{e}^{-y^{2}} \mathrm{~d} y=\int_{-\infty}^{\infty} \int_{-\infty}^{\infty} \mathrm{e}^{-\left(x^{2}+y^{2}\right)} \mathrm{d} x \mathrm{~d} y$

이 코드는 2차원 공간에서 정규 분포의 확률 밀도 함수를 시각화합니다. 이를 통해 적분의 제곱이 두 번의 적분과 같음을 이해할 수 있습니다.
```
import numpy as np

import matplotlib.pyplot as plt

  

# 정규 분포의 확률 밀도 함수 정의

def gaussian(x, y):

    return np.exp(- (x ** 2 + y ** 2))

  

# x와 y 축 범위 설정

x = np.linspace(-3, 3, 100)

y = np.linspace(-3, 3, 100)

X, Y = np.meshgrid(x, y)

  

# 정규 분포의 확률 밀도 함수 계산

Z = gaussian(X, Y)

  

# 그래프 그리기

fig = plt.figure(figsize=(12, 6))

  

# 3차원 그래프

ax1 = fig.add_subplot(121, projection='3d')

ax1.plot_surface(X, Y, Z, cmap='viridis')

ax1.set_title('2D Gaussian Distribution')

  

# 적분의 제곱

ax2 = fig.add_subplot(122)

ax2.imshow(Z, cmap='viridis', extent=[-3, 3, -3, 3], origin='lower')

ax2.set_title('2D Gaussian Distribution (Integrated)')

  

plt.show()
```

![[Capture/Pasted image 20240406223450.png]]
왼쪽 그림은 2차원 공간에서의 정규 분포의 확률 밀도 함수를 나타내고, 오른쪽 그림은 해당 함수를 x와 y 축에 따라 적분한 결과를 보여줍니다. 이를 통해 적분의 제곱이 두 번의 적분과 같음을 직관적으로 이해할 수 있습니다.



---
## 🌐References

가우시안 분포
https://recipesds.tistory.com/entry/%EA%B0%80%EC%9A%B0%EC%8B%9C%EC%95%88Gaussian-%EC%A0%95%EA%B7%9C%EB%B6%84%ED%8F%ACNormal-Distribution-%EB%84%88%EB%9E%80-%EB%B6%84%ED%8F%AC-%EC%A0%95%EB%A7%90

정규분포(나무위키)
https://namu.wiki/w/%EC%A0%95%EA%B7%9C%EB%B6%84%ED%8F%AC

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



