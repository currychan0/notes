---
publish: true
created: 2024-03-27T13:30:55.000Z
modified: 2026-12-05T14:37:09.951Z
---


****

![[Capture/Pasted image 20240327223214.png]]
![[Capture/Pasted image 20240327223241.png]]


---
## 🌐References

https://bioinformaticsandme.tistory.com/245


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



