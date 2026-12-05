---
publish: true
created: 2024-04-06T09:37:19.000Z
modified: 2026-12-05T14:37:10.016Z
---


---
- 클러스터링(Clustering)이란 샘플 내의 대상들을 일정하게 분류하는 비지도학습 과제를 말한다. 가령 아래와 같은 2차원 변수 공간에 샘플들이 분포하고 있을 때, 샘플들을 각각의 집단으로 묶어내는 작업이다.

![[Capture/Pasted image 20240406183750.png]]

![[Capture/Pasted image 20240313223811.png]]

Clustering is a machine learning technique used to group data points into clusters based on their similarities or distances. The goal is to organize data into meaningful groups where data points in the same cluster are more similar to each other than to those in other clusters.

**Examples:**

- **K-Means Clustering**: Divides data into a fixed number of clusters by minimizing the distance to the cluster centroid.
- **Hierarchical Clustering**: Creates a tree-like structure of clusters based on the similarity between data points.
- **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**: Groups data points based on density and identifies noise points that don't belong to any cluster.

---
## 🌐References

https://seungbeomdo.tistory.com/35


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



