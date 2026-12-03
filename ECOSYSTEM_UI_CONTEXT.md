# 2List & +humba — Unified Ecosystem UI: Context Bridge

Dokumen ini berfungsi sebagai **Jambatan Memori (Context Bridge)** untuk penyelarasan **Unified Ecosystem UI** antara **2List** (`/index.html`) dan **`+humba`** (`/tambah/index.html`) dalam repo `ToList` (ala Adobe Creative Cloud).

---

## 1. Dua Aplikasi, Satu Bahasa Visual Liquid Glass

| Aplikasi | Laluan Fail | Navigasi | Warna Aksen Semasa |
| :--- | :--- | :--- | :--- |
| **2List** *(Produksi TV & Conti)* | `/index.html` + `/sw.js` | **5-Tab Floating iOS 26 Liquid Glass Tab Bar** (`d5db2c7`) | Emas `#f4cc57` |
| **`+humba`** *(Content Creator Standalone)* | `/tambah/index.html` + `/tambah/sw.js` + `/tambah/manifest.json` + `/tambah/icon.svg` | **Tiada Tab Bar!** Menggunakan **Liquid Glass Apple Watch Hexagonal Honeycomb Bubbles** pada kubah sfera 3:1 | Ice Sky Blue `#38bdf8` *(menggantikan oren `#ff6b4a` yang ditolak pengguna; sedia diperhalusi)* |

---

## 2. Definisi "Bubbles" Dalam `+humba` (Penting Untuk Semua Ejen UI!)

Apabila pengguna menyebut **`bubbles`** di dalam `+humba`, ia merujuk kepada **butang navigasi bulat Liquid Glass** (`84×84px`, saiz asas sama) yang tersusun rapi dalam **grid heksagon Apple Watch** pada kubah sfera tersembunyi (skala 3:1, pusingan tanpa henti 360°):
- **`Visible Bubbles` (Zon Tengah):** Kaca Liquid Glass penuh (specular rim, blur 22px, tajam, label jelas; *bubble* tepat di tengah membesar lembut ~`1.22×` dan menolak sedikit 6 jiran heksagonnya).
- **`Edge Bubbles` (Zon Ufuk / Pinggir):** Rupa kaca lut sinar lebih lembut, kabur halus, label disembunyikan supaya skrin kekal tenang.
- **Interaksi:** Mana-mana *bubble* (tengah atau pinggir) boleh ditekan → membesar mendominasi keseluruhan skrin untuk membuka halamannya, dan mengecut semula ke *bubble* asal bila ditutup (`✕`).
- **Ever-Changing:** Pengguna boleh tambah/sorok *bubbles* platform (`TikTok, Instagram, YouTube, Threads, Facebook`) dan alatan (`Ideas, Shoot, Quick VO, Plan, +humbaprint, Radar`) secara langsung di `Settings`.

---

## 3. Sempadan Keselamatan

- **JANGAN** masukkan semula tab bar tradisional ke dalam `+humba` (`/tambah/index.html`) kecuali diarahkan semula oleh pengguna.
- **JANGAN** ubah fizik Liquid Glass Tab Bar di dalam `/index.html` (`2List`) tanpa kebenaran.
- Sentiasa naik taraf `CACHE_NAME` dalam `/sw.js` (untuk 2List) atau `/tambah/sw.js` (untuk `+humba`) setiap kali mengemas kini kod.
