---
publish: true
created: 2024-04-13T13:23:15.000Z
modified: 2026-12-05T14:37:09.995Z
---


---


제곱손실은 [[손실함수의 종류|손실 함수의 한 종류]]로, 평균 제곱 오차(Mean Squared Error, MSE)라고도 합니다. MSE는 모델이 예측한 값과 실제 정답값의 차를 제곱하여 모두 더한 후 평균을 내는 손실 함수입니다.

![[Capture/Pasted image 20240413222337.png]]
1. 각 성분에 대한 추정값과 정답 사이의 오차(차이)를 구한다.  
2. 오차를 제곱한다.  
3. 각 성분에 대한 오차를 모두 합한다.  
4. 합한 값을 전체 성분 값으로 나눈다.
![[Capture/Pasted image 20240413222351.png]]





---
## 🌐References

평균제곱오차(MSE) 손실 함수
https://velog.io/@joon10266/%ED%8F%89%EA%B7%A0%EC%A0%9C%EA%B3%B1%EC%98%A4%EC%B0%A8MSE-%EC%86%90%EC%8B%A4-%ED%95%A8%EC%88%98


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



