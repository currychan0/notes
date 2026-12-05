---
publish: true
created: 2024-04-14T03:56:56.000Z
modified: 2026-12-05T14:37:09.976Z
tags:
  - 종속변수
  - 독립변수
---


---


![[Capture/Pasted image 20240414125752.png]]


![[Capture/Pasted image 20240414125934.png]]







---
## 🌐References


https://drhongdatanote.tistory.com/14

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



