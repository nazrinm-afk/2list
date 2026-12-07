# 2List — Liquid Glass Tab Bar: Context & Handover Dossier

Dokumen ini dicipta khas sebagai **jambatan memori (Context Bridge)** untuk menyambung pembangunan Tab Bar di dalam perbualan baru tanpa kehilangan sebarang data atau konteks perbincangan terdahulu.

---

## 1. Matlamat & Visi Reka Bentuk
- **Objektif**: Mengadaptasi tema **Liquid Glass iOS** untuk bottom tab navigation 2List (Mobile PWA & Web).
- **Rujukan Utama**:
  - `unionst/union-tab-view` (SwiftUI Liquid Glass tab bar).
  - iOS YouTube app liquid glass floating bar.
  - Apple Human Interface Guidelines: Translucent, airy, fluid momentum, unobtrusive.

---

## 2. Keputusan Reka Bentuk Utama (Disahkan Pengguna)

### A. Seni Bina 2 Pill (Tiada Pill Ketiga/Tengah)
- **Hanya 2 Pill Dibenarkan**:
  1. **Whole Pill**: Badan utama keseluruhan tab bar (kapsul kaca terapung / outer container).
  2. **Active Sliding Pill (`.nav-active-pill`)**: Kapsul penunjuk aktif yang meluncur secara fizikal di bawah ikon yang ditekan.
- **Pill Kedua / Cincin Tengah Dibuang**: Lapisan cincin dalaman (*perimeter distortion rim* / inner border inset 4-5px) yang sebelum ini kelihatan seperti pill statik di tengah telah **dibuang sepenuhnya**.

### B. Border Seamless
- **Tiada garisan sempadan (borderless)**: Menggunakan `border: none!important;`.
- Permukaan kaca berpadu secara *seamless* dengan latar belakang melalui *backdrop blur* 22px, sedikit *saturate (190%)*, dan bayang ambien lembut (`box-shadow: 0 14px 34px rgba(0,0,0,0.26), 0 2px 8px rgba(0,0,0,0.12)`). Tiada garisan keras (*stroke*) di sekelilingnya.

### C. Tingkah Laku Skrol
- **Kekal Di Posisi (Always Visible)**: Fungsi *auto-hide* semasa skrol telah **dibuang** buat masa ini — tab bar kekal di kedudukannya sepanjang masa semasa pengguna menatal halaman.

---

## 3. Kod Teknikal Dalam Fail Projek

### Fail Utama: `index.html`
- **CSS Tab Bar**: Baris ~70–145 (dalam `@media (max-width: 760px)`):
  - `.sidebar nav`: Badan tab bar terapung.
  - `.nav-active-pill`: Kapsul penunjuk aktif yang meluncur.
  - `.nav-link`: Butang ikon tab dengan label ringkas.
- **HTML Nav Render**: Baris ~1475 di dalam `function header()`.
  - Senarai tab: `['conti', 'Conti']`, `['script', 'Script']`, `['home', 'Home']`, `['log', 'Item']`, `['overview', 'Episode']`.
- **Logik Skrol**: Baris ~3520–3575 (`window.addEventListener('scroll')` dan element scroll capture).
- **Logik Pertukaran Tab**: `function doAction('nav', b)` di baris ~2524.

### Fail Service Worker: `sw.js` & `tambah/sw.js`
- Cache terkini `2List`: `2list-pwa-v20261207-01` (`/sw.js`) — commit rasmi muktamad **`62bafca`**.
- Cache terkini `+humba`: rujuk `/tambah/sw.js` (sebarang pemanggilan semula Liquid Glass pada `+humba` WAJIB mengikut format & konsep tepat **TAB BAR MENU TYPE A** di bawah).

### Artifak Berkaitan
- **Atomization Deck**: `tabbar_atomization_deck.html` (Simulator 3D interaktif 6 atom & tuning sandbox).

---

## 4. STANDARD RASMI MUKTAMAD: TAB BAR MENU TYPE A (Commit `62bafca`)
> **PERATURAN EKOSISTEM (WAJIB PATUH)**: Setiap kali pengguna menyebut **"Liquid Glass"** — sama ada dalam `2List`, `+humba`, atau mana-mana semakan semula — **WAJIB guna spesifikasi & konsep tepat di bawah yang telah dilaraskan sendiri bersama pengguna**. **JANGAN** sekali-kali mengguna semula konsep/resepi Liquid Glass luar yang lapuk.

### Whole Pill Final (Type A — Borderless)
- `K=2.00 | RGB=2.5px | Bevel=42% | Blur=0.8px | Tint=35% | Rim=7% | Shadow=ON`
- Pantulan terbalik di pinggir border + serakan RGB khusus pada zon terbalik sahaja; micro-blur `0.8px`; tengah kekal jelas & normal; saiz keseluruhan Whole Pill **tidak berubah** semasa Active Pill meluncur.
- Kedudukan bawah: `max(calc(env(safe-area-inset-bottom,0px) - 14px), 6px)`.

### Active Pill Final (Two-State Morphing Droplet + Concave Minifying Lens)
- `AP_K=1.00 | AP_RGB=1.5px | AP_Bevel=26% | AP_Blur=1.4px | AP_Tint=0% | AP_Rim=11% | Stretch=48% | CrispOnLand=ON`
- **Fizik Spring & Regangan (Muktamad `62bafca`)**:
  - `stiffness`: `dragging ? 290 : 240`
  - `damping`: `dragging ? 20 : 22.5` (mendarat kemas & natural tanpa goyangan meleret)
  - `velStretch`: `Math.min(0.50, speed * 0.032 * (stretchFactor / 0.20))` (anjal & seimbang menampung damping baharu)
  - `lensMix` settle: `isMoving ? 18 : 16` (`Math.abs(target - xPos) > 0.05 || Math.abs(vx) > 0.40`)
- **Interaksi & Warna**:
  - **Two-State Morph**: Berehat kemas di dalam Whole Pill; melimpah keluar menjadi titisan kanta kaca semasa ditekan/diseret (`z-index: 5`).
  - **Kanta Pengecil (*Concave Minifying Lens*, 1.22x radial pull)**: Hanya bahagian Whole Pill & ikon yang bertindih di bawah Active Pill kelihatan mengecil/mencubit ke dalam semasa meluncur.
  - **Crisp Icon On Land (`z-index: 6`)**: Semua ikon kekal **putih bersih** semasa meluncur/memilih; warna aksen (Emas `#f4cc57` untuk `2List`, warna aksen app untuk `+humba`) hanya muncul sebaik sahaja menu dipilih & mendarat.

---

## 6. Arahan Untuk Perbualan Baru
Apabila memulakan perbualan baru, berikan arahan ini:
> *"Saya ingin sambung kerja reka bentuk tab bar 2List. Sila baca `TAB_BAR_CONTEXT.md` dahulu untuk fahami semua keputusan reka bentuk sebelum ini."*
