---
publish: true
created: 2024-03-29T02:27:27.000Z
modified: 2026-12-05T14:37:09.964Z
tags:
  - 데이터시각화
---


---

# ggplot2 의 필수요건 2가지
1. 데이터
ggplot() 함수 안에 데이터프레임 이름을 넣으면 된다

2. 매핑
	• 층(layer) : 원형과 채널을 지정. geom 함수로 표현
	• 스케일(scale)
	• 좌표(coord)
	• 분할(facet)
	• 테마(theme)

# 함수

 ggplot(데이터 셋 이름) + geom 함수 () +
	스케일 함수 +
	좌표 함수 +
	분할 함수 +
	테마 함수

## [[geom함수]]
# aes() 구문
0. ggplot() 함수 또는 geom 함수안에 넣는다.
1. aesthestic mapping 에 관한 정보
2. aes(x="가로축에 표시할 변수 이름", y="세로축에 표시할 변수 이름")
3. xy 생략 가능



---
[[층(Layer)]]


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



