---
publish: true
created: 2025-02-25T09:00:54.000Z
modified: 2026-12-05T14:37:10.082Z
---


---


[[레시피]]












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



