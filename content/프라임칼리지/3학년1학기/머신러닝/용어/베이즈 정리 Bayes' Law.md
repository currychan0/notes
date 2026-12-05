---
publish: true
created: 2024-04-06T09:50:09.000Z
modified: 2026-12-05T14:37:10.002Z
---


---

**사건 B가 발생함으로써(사건 B가 진실이라는 것을 알게 됨으로써, 즉 사건 B의 확률 P(B)=1이라는 것을 알게 됨으로써) 사건 A의 확률이 어떻게 변화하는지를 표현한 정리다**

---

## 베이즈 정리는 새로운 정보를 토대로 어떤 사건이 발생했다는 주장에 대한 신뢰도를 갱신해 나가는 방법이다.


## $p(Y \mid X)=\frac{p(X \mid Y) p(Y)}{p(X)}$

**베이즈정리**
왼쪽은 사후확률(posterior), 오른쪽의 분자는 [[우도(likelihood)]](우도)와 사전확률(prior), 
그리고 분 모는 evidence라고 합니다. 보통 증거(evidence)는 고정

우리가 데이터로 얻는건 evidence(증거)



주어진 식은 베이즈 정리(Bayes' theorem)를 나타냅니다. 베이즈 정리는 조건부 확률을 사용하여 어떤 사건의 발생 확률을 업데이트하는 방법을 제공합니다.

주어진 식에서:
- $p(Y \mid X$)는 X가 주어졌을 때 Y의 조건부 확률을 의미합니다. 즉, X가 발생한 경우 Y가 발생할 확률을 나타냅니다.
- \( $p(X \mid Y$) \)는 Y가 주어졌을 때 X의 조건부 확률을 의미합니다. 즉, Y가 발생한 경우 X가 발생할 확률을 나타냅니다.
- \( p(Y) \)는 Y의 사전 확률을 나타냅니다. 즉, X에 대한 어떤 정보 없이 Y가 발생할 확률입니다.
- \( p(X) \)는 X의 사전 확률을 나타냅니다. 즉, Y에 대한 어떤 정보 없이 X가 발생할 확률입니다.

이를 통해 우리는 X가 발생했을 때 Y의 확률을 계산할 수 있습니다. 즉, 우리가 알고 있는 사전 정보를 바탕으로, 새로운 정보인 X가 주어졌을 때 Y의 확률을 업데이트할 수 있습니다.

베이즈 정리는 많은 분야에서 활용되며, 특히 패턴 인식, 기계 학습, 의학 진단 등의 분야에서 중요한 역할을 합니다.


## $p(Y \mid X) \propto p(X \mid Y) p(Y)$

여기서 베이지안 정리의 강력함을 볼 수 있습니다. 사전확률을 사후확률로, 사후확률을 사전확률로 바꿀 수 있습니다.


---

## $p(w \mid D)=\frac{p(D \mid w) p(w)}{p(D)}$

다항함수에서 매개변수를 정할때 w를 정할 수 있음

왼쪽에 D 는 데이터
p(w)를 얻을 확률
p(D|w) 이 확률이 가장 커지면 우리가 원하는 걸 얻을 수 있다
w를 찾는게 포인트 (w는 미지수)

그것이 최대가능도 문제인 maximum likelihood 이다


## 최대가능도(maximum likelihood) : $p(D \mid w)$ 의 최대화

---
## 🌐References

https://junpyopark.github.io/bayes/

https://angeloyeo.github.io/2020/01/09/Bayes_rule.html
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



