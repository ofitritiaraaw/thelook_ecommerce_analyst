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

---
### Mengenal Pelanggan dan Pesanan
Tim CRM ingin melihat pelanggan yang melakukan pemesanan. Gabungkan tabel users dan orders untuk menampilkan ID pesanan, status pesanan, tanggal pesanan dibuat, serta nama depan dan nama belakang pelanggan.

```
SELECT
  o.order_id,
  o.status,
  o.created_at,
  u.first_name,
  u.last_name,
  CONCAT(u.first_name, ' ', u.last_name) as full_name
FROM bigquery-public-data.thelook_ecommerce.orders as o
  INNER JOIN bigquery-public-data.thelook_ecommerce.users as u
  ON o.user_id = u.id
```

**output**
- terdapat 124,656 pelanggan yang melakukan pemesanan

---
### Analisis Penjualan per Kategori
Manajer bisnis ingin mengetahui kategori produk dengan nilai penjualan terbesar. Gabungkan tabel order_items dan products, lalu hitung total nilai penjualan berdasarkan kategori. Tampilkan kategori dan total penjualan, kemudian urutkan dari nilai terbesar. Gunakan order_items.sale_price sebagai nilai transaksi per item.

```
SELECT
  p.category,
  SUM(oi.sale_price) AS total_penjualan,
  COUNT(order_id) AS total_order
FROM bigquery-public-data.thelook_ecommerce.order_items as oi
  INNER JOIN bigquery-public-data.thelook_ecommerce.products as p
  ON oi.product_id = p.id
GROUP BY p.category
ORDER BY total_penjualan DESC
```

**output**
- Kategori produk Outerwear & Coats memiliki nilai penjualan terbesar, yaitu 130,0981.95
