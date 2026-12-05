---
publish: true
created: 2024-04-13T12:59:43.000Z
modified: 2026-12-05T14:37:09.981Z
---


---

## 기저 함수(basis function) 또는 바탕 함수란 **함수 공간의 기저인 함수**를 말한다. 모든 벡터 공간의 함수들을 기저 벡터의 선형결합으로 표시할 수 있듯이 모든 연속함수들은 기저 함수들의 선형결합으로 표시할 수 있다.

---
선형회귀에서 입력변수에 다음과 같은 고정 비선형 함수들의 선형결합을 사용할 수있다.
## $y(x, w)=w_{0}+\sum_{j=1}^{m-1} w_{j} \phi_{j}(x)$

이 때 $\phi_{j}(x)$를 기저함수(basis function)라고 한다.



---
기저함수는 비선형 함수들을 사용할 수 있어서, 선형결합을 통해서도 복잡한 형태를 표현하는 것이 가능하다. (아래에서 phi가 기저함수)
## $y(x, w)=\sum_{j=0}^{M-1} w_{j} \phi_{j}(x)=w^{T} \phi(x)$
---
기저함수는 비선형함수 일 수 있다.

---
## 🌐References

위키백과 기저함수
https://ko.wikipedia.org/wiki/%EA%B8%B0%EC%A0%80_%ED%95%A8%EC%88%98

Linear Basis Function Models
https://norman3.github.io/prml/docs/chapter03/1.html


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



