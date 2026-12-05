---
publish: true
created: 2024-04-14T03:27:18.000Z
modified: 2026-12-05T14:37:10.018Z
tags:
  - 제약조건
  - 개체무결성
  - 참조무결성
  - 도메인무결성
---


---
## 제약조건(constraint)이란 데이터의 무결성을 지키기 위해, 데이터를 입력받을 때 실행되는 검사 규칙을 의미한다.




> Oracle SQL Developer에서 주로 쓰이는 제약조건의 종류와 그 특성을 요약하면 다음과 같다.
![[Capture/Pasted image 20240414122815.png]]



---
## 🌐References


https://velog.io/@luna001631/DB-%EC%A0%9C%EC%95%BD%EC%A1%B0%EA%B1%B4constraints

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



