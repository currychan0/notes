---
publish: true
created: 2024-04-14T03:58:33.000Z
modified: 2026-12-05T14:37:10.001Z
tags:
  - 독립변수
  - 종속변수
---


---


![[Capture/Pasted image 20240414125752.png]]


![[Capture/Pasted image 20240414125913.jpg]]
![[Capture/Pasted image 20240414125934.png]]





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



