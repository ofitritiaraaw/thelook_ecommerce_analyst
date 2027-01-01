# SQL Mini Project Analysis

## Analysis from thelook ecommerce
Analis mengenai produk yang ada pada thelook ecommerce

---

Nama : Ofitri Tiara <br>
Project : Thelook Ecommerce

---

### Analisis Produk
Tim Product ingin mengetahui karakteristik produk yang dijual. Tampilkan nama produk, kategori, department, merek, dan harga retail dari tabel products. Batasi hasil menjadi 20 produk pertama.

```
SELECT
  name,
  category,
  department,
  brand,
  retail_price
FROM bigquery-public-data.thelook_ecommerce.products
ORDER BY retail_price DESC
LIMIT 20
```

**output**

- produk dengan harga jual termahal adalah Alpha Industries Rip Stop Short, Darla, Woolrich Arctic Parka DF yang berasal dari department "Men"
---
### Identifikasi Produk Premium
Tim Marketing ingin menyiapkan kampanye untuk produk premium. Cari produk dengan retail_price di atas 100. Tampilkan nama produk, kategori, merek, dan harga retail, lalu urutkan dari harga tertinggi ke terendah.

```
SELECT
  name,
  category,
  brand,
  retail_price
FROM bigquery-public-data.thelook_ecommerce.products
WHERE retail_price >= 100
ORDER BY retail_price DESC
```

**output**
- Terdapat 4059 produk premium (harga produk di atas 100) dengan nama produk Darla dan Alpha Industries Rip Stop Short sebagai produk termahal.
- 

---
### Evaluasi Kategori Produk
Tim Product ingin mengetahui kategori dengan jumlah produk terbanyak. Hitung jumlah produk pada setiap kategori dari tabel products, lalu urutkan hasil dari jumlah produk terbesar.

```
SELECT
  category,
  COUNT(name) AS total_produk
FROM bigquery-public-data.thelook_ecommerce.products
GROUP BY category
ORDER BY total_produk DESC
```

**output**
- Kategori dengan jumlah produk terbanyak adalah "Intimates"

