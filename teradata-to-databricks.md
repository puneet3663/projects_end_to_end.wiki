PARTITION and ZORDER
---

<img width="283" alt="image" src="https://github.com/user-attachments/assets/c071c780-bf77-4c08-a5c7-549df1a31dd9" />




Schema conversion
---
<img width="551" alt="image" src="https://github.com/user-attachments/assets/6ef14522-9b40-4ec8-8db5-41f65b4b131a" />

one time data movement to Redshift
---
<img width="520" alt="image" src="https://github.com/user-attachments/assets/8a863334-856f-4bf2-a1fc-6922e4334e29" />


<img width="510" alt="image" src="https://github.com/user-attachments/assets/95e11d5b-6f88-456e-a4d2-7d543c6abdbc" />

---

<img width="509" alt="image" src="https://github.com/user-attachments/assets/97707575-16cc-405d-bbf3-826069efd546" />

**Primary Index (PI) in TD is used primarily for data distribution**

**Secondary Index (SI) is used to improve query performance when queries frequently filter or join**


Primary Index -------------> Partition by
---
PI distributes data on AMPs. 
Partition by distributes data on nodes

Seconday Index ------------> Delta caching and Materialized view
---
<img width="293" alt="image" src="https://github.com/user-attachments/assets/5eadc7a5-dde0-4db2-82f5-d9a6ccb5c438" />

Join Index ----------> Broadcast Joins & Materialized view
---
<img width="385" alt="image" src="https://github.com/user-attachments/assets/f547a354-110a-47d9-9ec8-c95a0923d696" />

---
<img width="433" alt="image" src="https://github.com/user-attachments/assets/14d8e253-ecb5-4f27-90f0-5c689950715f" />

✅ Teradata Indexes ≠ Databricks Indexes → Use partitioning, bucketing, caching.
✅ Primary Index → Partitioning + Z-Ordering <br>
✅ Secondary Index → Bloom Filters + Materialized Views <br>
✅ Join Index → Delta Cache + Broadcast Joins <br>
✅ Hash Index → Bucketing <br>
✅ PPI → Delta Partitioning <br>

<img width="533" alt="image" src="https://github.com/user-attachments/assets/eee37812-b50a-4cae-81c8-02e1f4b5741e" />
<img width="496" alt="image" src="https://github.com/user-attachments/assets/b5eae40d-a85e-434e-9fdc-fa208b7d95fb" />

<img width="632" alt="image" src="https://github.com/user-attachments/assets/1b2b66ec-271f-4719-9af5-535fbbe94d5e" />


