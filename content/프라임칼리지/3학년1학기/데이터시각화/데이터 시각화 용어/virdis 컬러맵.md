---
publish: true
created: 2024-04-03T12:56:11.000Z
modified: 2026-12-05T14:37:09.957Z
tags:
  - 데이터시각화
  - ggplot
---


---
# virdis 컬러맵

- ggplot2에 내장된 컬러맵
- 색의 차이가 균일하게 인식되고 색맹, 색약도 쉽게 구분
- A,B,C,D,E 옵션이있음
- 디폴트 : D

e + scale_color_viridis_c() 
e + scale_color_viridis_c(option="A")
e + scale_color_viridis_c(option="E")

![[Capture/K-20240403-215822502.webp]]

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



