# 2List & +humba — Unified Ecosystem UI: Context Bridge

Dokumen ini berfungsi sebagai **Jambatan Memori (Context Bridge)** khusus untuk perbualan reka bentuk **Unified UI & Design System** bagi ekosistem 2 aplikasi dalam repo `ToList` (ala Adobe Creative Cloud).

---

## 1. Dua Aplikasi Dalam Satu Ekosistem

| Aplikasi | Laluan Fail | Warna Aksen Semasa | Status UI |
| :--- | :--- | :--- | :--- |
| **2List** *(Produksi TV & Conti)* | `/index.html` + `/sw.js` | Emas `#f4cc57` *(Kekal / Rujukan Utama)* | Mempunyai enjin penuh **iOS 26 Liquid Glass Tab Bar** (`d5db2c7`: Whole Pill refraction + morphing Active Pill droplet + spring wobble) |
| **+humba** *(Content Creator Standalone)* | `/tambah/index.html` + `/tambah/sw.js` + `/tambah/manifest.json` + `/tambah/icon.svg` | **Electric Violet** *(cth. `#a78bfa` — menggantikan oren `#ff6b4a`, akan ditala dalam chat `Theme`)* | Enjin penuh **iOS 26 Liquid Glass Tab Bar** telah di-*port* (`thumba-pwa-v20261203-03`: Whole Pill Type A + morphing Active Pill kanta pengecil + spring wobble + aksen `#a78bfa` pada tab terpilih) |

---

## 2. Pembahagian Aliran Kerja (2 Perbualan Berasingan)

Bagi mengelakkan konteks terlalu padat dan memastikan setiap bahagian dibangunkan dengan teliti, kerja UI ekosistem dibahagikan kepada **2 perbualan khusus**:

1. **Perbualan `Theme` (Keseluruhan Identiti & Reka Bentuk Aplikasi)**:
   - Fokus: Tipografi (`Google Sans Flex`), palet warna (**2List Emas `#f4cc57`** ↔ **`+humba` Electric Violet**), token permukaan (`--bg`, `--paper`, `--line`), struktur header atas, gaya kad, spacing, ikon, dan **koleksi *inspo screenshots*** daripada aplikasi lain untuk membentuk *look & feel* ekosistem ala Adobe.
   - **Tidak** menyentuh enjin dalaman Liquid Glass Tab Bar.
2. **Perbualan `Tab Bar` (Khusus Liquid Glass Tab Bar)**:
   - Fokus: Segala pembangunan, talaan optik/fizik, dan *porting* enjin penuh **Liquid Glass Tab Bar** (SVG/WebGL Whole Pill + morphing Active Pill + spring wobble + paras bawah) bagi kedua-dua `2List` (`/index.html`) dan `+humba` (`/tambah/index.html`).
   - Mengguna pakai warna aksen yang diputuskan dalam perbualan `Theme` (**Emas `#f4cc57`** untuk `2List`, **Electric Violet** untuk `+humba`).
   - Rujuk juga `TAB_BAR_CONTEXT.md` untuk sejarah & spesifikasi optik Liquid Glass Tab Bar.

---

## 3. Sempadan Keselamatan

- **JANGAN** campurkan semula logik Content Creation ke dalam `/index.html` (2List).
- Setiap kali mengemas kini `/index.html`, bump `CACHE_NAME` di `/sw.js`.
- Setiap kali mengemas kini `/tambah/index.html`, bump `CACHE_NAME` di `/tambah/sw.js`.
