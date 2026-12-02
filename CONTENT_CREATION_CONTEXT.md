# +humba (Working Title: Tambah) — Content Creation Standalone App: Context & Strategy Dossier

> [!IMPORTANT]
> **PERUBAHAN STRATEGI TERKINI (Disahkan Pengguna — 3 Dis 2026):**
> Mod **Content Creation** telah **DIPISAHKAN SEPENUHNYA** daripada aplikasi utama **2List** (`index.html`) untuk mengelakkan perangkap *Super App* dan memastikan pengasingan gaya bahasa/memori AI yang bersih. Kedua-duanya kini dibangunkan sebagai **2 aplikasi PWA *standalone* dalam satu ekosistem yang sama (ala Adobe Creative Cloud)** di dalam repo GitHub yang sama (`ToList`).

---

## 1. Seni Bina Ekosistem (2 Aplikasi, 1 Repo)

| Aplikasi | Lokasi Fail & URL GitHub Pages | Fokus Utama | Warna Aksen Ekosistem | Penyimpanan |
| :--- | :--- | :--- | :--- | :--- |
| **2List** *(Tulis)* | `/index.html` (`.../2list/`) | Studio Produksi TV Profesional (*TV Magazine / ANGGUN S4, Conti Sheet, Talk Show, Documentary*) | Emas `#f4cc57` | `rs:project:*` & Google Sheets |
| **+humba** *(Tambah)* | `/tambah/index.html` (`.../2list/tambah/`) | Pembantu AI Content Creator Individu (rakyat marhaen, solopreneur, affiliate, ejen) | Electric Coral `#ff6b4a` | `thumba:project:*` (terasing per projek) |

---

## 2. Visi & Konsep Teras `+humba`

- **Nama & Identiti (Dalam Kajian Logo):** Working title **`+humba`** (gabungan *Tambah* + *Thumb* + simbol `+` menggantikan huruf `T`), mengekalkan bahasa reka bentuk ekosistem 2List (fon *Google Sans Flex*, tema gelap `#141416`, Liquid Glass floating bottom tab bar) tetapi dengan warna aksen berbeza (`#ff6b4a`).
- **Halaman Utama (`Home`) — Butang Bulat Besar `+` di Tengah:**
  - Direka untuk menangkap **idea kilat (*out-of-nowhere*)** dengan satu sentuhan ibu jari semasa pengguna sedang buat kerja lain, menggantikan Apple Notes.
- **Individu vs Syarikat:**
  - Versi semasa fokus 100% kepada **Individu / Solopreneur**. Fungsi **Syarikat / Agensi** akan diasingkan kemudian supaya aliran individu kekal ringan dan potensi *monetization* B2B lebih tinggi.
- **Enjin AI Berfakta & Memori Terasing (*Project-Scoped Memory*):**
  - **Google Search Grounding:** AI membuat kajian web sebenar untuk produk (cth: rutin Retinol) dan berita semasa (cth: isu Nvidia & strategi tambah emas) — bukan jawapan *surface level*.
  - **Memori Terasing Per Projek:** Setiap projek dalam `+humba` menyimpan `creator` persona, `aiMemory`, dan `contents` secara terasing supaya intonasi projek A tidak pernah bocor ke projek B (dan langsung tidak bersentuhan dengan projek TV Magazine di `2List`).
  - **3-Step Clean Onboarding:** 1 soalan setiap skrin (*Peranan → Gaya Bahasa → Gaya Video*).
  - **Mod Bacaan Skrin Penuh:** Menutup tab bar & header sepenuhnya, boleh skrol lancar, dan keluar melalui ikon `✕` sahaja.
  - **Tab `Shoot`:** *Shot Checklist* dengan *drag-and-drop* susun urutan klip (desktop & sentuhan telefon) + tab *Conti Sheet (`PRO`)* terkunci.

---

## 3. Sempadan Keselamatan

1. **JANGAN campurkan semula kod Content Creation ke dalam `/index.html` (2List).**
2. **JANGAN ubah fizik atau CSS Liquid Glass Tab Bar** di dalam `/index.html` (2List).
3. Apabila mengemas kini `/tambah/index.html`, sentiasa naik taraf `CACHE_NAME` di dalam `/tambah/sw.js`.
4. Apabila mengemas kini `/index.html` (2List), sentiasa naik taraf `CACHE_NAME` di dalam `/sw.js`.
