---
publish: true
created: 2024-03-29T01:09:20.000Z
modified: 2026-12-05T14:37:09.956Z
tags:
  - 데이터시각화
  - 웨버의법칙
---


---


> 인간이 변호}하는 자극을 인식할 때, 인식할 수 있는 최소한의 변화는 절대적인 변화량이 아닌 최초의 자극에 대한 상대적인 변화량으로 결정된다는 법칙


>오른쪽 그래프가 그 자체로 오류는 없을지 모르나, 인간은 막대의 길이의 절대적인 차이보다는 상대적인 차이를 우선적으로 인식하기 때문에, 데이터에 대해 <mark style="background: #D2B3FFA6;">잘못된 인상</mark>을 주게 된다.
>![[Capture/K-20240329-101037993.webp]]


---
## 🌐References

https://ko.wikipedia.org/wiki/%EB%B2%A0%EB%B2%84-%ED%8E%98%ED%9E%88%EB%84%88%EC%9D%98_%EB%B2%95%EC%B9%99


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



