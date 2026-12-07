# +humba (Folder `/tambah/`) — Content Creation Standalone App: Context & Architecture Dossier

> [!IMPORTANT]
> **LATEST ARCHITECTURE (Confirmed — 3 Dec 2026):**
> **`+humba`** (`/tambah/index.html`) is a standalone creator PWA in the same ecosystem as **2List** (`/index.html`), completely severed from 2List's TV production codebase.
> **`+humba` has RETIRED the traditional top-header + bottom-tab-bar layout** in favor of a single **Liquid Glass Apple Watch Hexagonal Honeycomb Canvas** mapped onto an invisible **3:1 Spherical Dome**.

---

## 1. Core Terminology: What Are "Bubbles"?

In **`+humba`**, every menu item and tool is a circular Liquid Glass button called a **Bubble** (`84×84px` equal base size), arranged on an **exact hexagonal honeycomb lattice** that glides infinitely (360° wrap) across an invisible **3:1 spherical dome**:

1. **`Visible Bubbles` (Center / Front Zone):**
   - Crisp, refractive Liquid Glass spheres (`backdrop-filter: blur(22px) saturate(190%)`, bright top specular rim, clear icon & label).
   - Whichever bubble glides into dead center dynamically enlarges (~`1.22×`) and gently nudges/ricochets its 6 immediate hex neighbors outward.
2. **`Edge Bubbles` (Outer Horizon Zone):**
   - Intentionally distinct look & feel: softer, translucent frosted glass silhouettes (`opacity: 0.16–0.60`, subtle depth blur, labels hidden) so the eye stays calm on the center while signaling 360° spatial depth.
3. **Tap Anywhere & Expand-to-Dominate Transition:**
   - Every bubble (center or edge) is immediately tappable. Tapping a bubble launches a smooth radial expansion from that bubble's live coordinates until it dominates the screen and reveals its workspace (collapsing back into the bubble on `✕`).
4. **Ever-Changing Bubbles & Official Status Board (Confirmed vs Testing):**
   - **Confirmed:**
     - **`+` (Add)** *(pinned — blooms **3 hovering Liquid Glass Radial Sub-Bubbles** supporting Tap or Slide-to-Select: **🎤 Voice** via Gemini Audio, **📷 Photo** via zero-storage Gemini Vision + `+humbaprint`, and **⌨️ Text** opening the Floating Center Liquid Glass Popup with no auto-keyboard & `visualViewport` keyboard-safe alignment)*
     - **`Settings`** *(pinned — Spaces switcher, Bubble Manager, API key, JSON backup)*
     - **`+humbaprint`** *(Voice DNA — zero-storage past video/audio study + public/inspo handles)*
     - **`Instagram`, `Facebook`, `YouTube`, `TikTok`, `Threads`** *(Direct App Launchers — quick pop straight into external social media app, NOT internal pages)*
     - **`Reset`** *(Smooth sphere rotation back to **Titik Nol `0, 0`**, anchored on the ONE designated **Main `+` Bubble**)*
   - **Testing (Under one-by-one review before moving to Confirmed):**
     - **`Vault`** *(renamed from `Ideas`; items inside remain `ideas`; minimal `Vault` header, `All | Ready` filter, swipe-right Read icon when T3 script exists, swipe-left Delete icon)*, **`Quick VO`**, **`Shoot`** *(no Conti Sheet)*, **`Plan`**, **`Radar`**, **`Notes`** *(freeform brainstorm scratchpad with 1-tap `→ Turn into Idea`)*, **`Copywriting`** *(for finished or client-supplied videos — brief or 0%-storage clip study → ready-to-post copy & hashtags)*.

---

## 2. +humbaprint, T1→T3 & 30-Day Calendar Architecture (LIVE in `/tambah/index.html`)

The following architecture decisions are now implemented live in `/tambah/index.html`:

1. **`+humbaprint` Three-Tab Powerhouse Architecture (Top Liquid Glass Toggle: `DNA` | `Pool` | `Content Setting` + bottom `Save +humbaprint`):**
   - **Tab 1 — `DNA` (Always Active, even in `Custom` mode):**
     - **Generic:** Master Toggle (`Personal` | `Company` — auto-POV: Personal = *I/Saya*, Company = *We/Kami* + Position):
       - *Personal:* 3D Flip Stacked **Persona Deck** (`Affiliate`, `UGC`, `Creator`, `Agent`, `Educator`; locked specs `Cards: L2(68px, s0.83, 8°) L3(58px, s0.66, 11°) Y:7px`, `Icons: L2(-60,-7, s2.45, -12°, op0.40) · L3(-22,5, s3.10, -5°, op0.10)`, no back borderline, no front watermark). Layer 1 face-front uses the 5×7 grid (`A1:B2` icon, `D1:E1` Persona name, `D2:E2` definition, `A3:E5` stats, `C7` centered Equip button) visible ONLY when facing front; Layer 2 & 3 back icon visible ONLY when facing back. Each card maps **9 hidden sub-stats (`3×3`) → 3 shown bars (`Story`, `Value`, `Sell`)** as the foundation for future Module Learning; supports multi-equip. If >1 Persona is equipped, `Vault → 2. Setup` surfaces a conditional sliding toggle for those equipped Personas only (plus auto-pick `Affiliate`/`UGC` when `Review` is checked).
       - *Company:* *Brand Name*, *Position* `Owner | Staff`, *Business Location (optional — if physical)*, *USP / Edge*.
       - Both: *Identity & Niche*, *Product / Services*.
     - **`Advance` (collapsible drawer):**
       - **`Target`** (interactive 60fps HTML5 Canvas **Dotted Globe** uniting Reach, Age & Gender — zero typing): `Local` (auto-detects user's country via timezone, zoomed-in) vs `Global` (full rotating dotted Earth), `Age (18–80)` IN/OUT slider dynamically lighting up more/fewer dots on the map, and `Gender` color visualization (`All` = Purple, `Women` = Rose-Red, `Men` = Electric Blue).
       - *Guardrails (Do Not Say)*, *Inspo* (Social Media platform dropdown + handle) and *Upload* (0 KB clip study). User's own account (`ownPlatform` + `ownHandle`) lives in **`Settings`** and is still studied automatically by `+humbaprint` AI.
   - **Tab 2 — `Pool` (Standalone Flavor Bubble Box):** Interactive Liquid Glass flavor bubbles (presets like *Warm, Casual, Storytelling, Gen Z, Affiliate* + custom user-added words like *emas*, *langkawi*, etc.) that AI uses for tone & flavor.
   - **Tab 3 — `Content Setting` (Used automatically on `+humbaprint` default; overridden cleanly when user picks `Custom` in T2):** Global free-text *Language (optional, blank = auto)*, sliding toggles for *Selling Style* (`Value / Story | Soft-Sell | Direct Sell`), *Hook Vibe* (`Auto | Problem | Curiosity | Story`), *Default Duration* (`15s | 30s | 60s | 90s+`), **`Review Placement`** (4 visual `IN`/`OUT` Y-axis graph radio cards: `Direct`, `Beginning`, `Middle`, `End`), *Weekly Posting Rhythm*, and *Default CTA*. *(Note: `Style` + smart `On Camera` `Full Script | Bullet Points` format live directly in `Vault → 2. Setup` T2.)*
2. **Refined `Vault` Flow (Keep Scripts Inside `Vault` — NO Separate `Scripts` Bubble):**
   - **Minimal `Vault` List:** Clean `Vault` title only (no eyebrow/count/Add button), `All | Ready` filter (no `Sparks`), and **swipeable idea cards** (swipe right → icon-only Read/Teleprompter button active only once T3 script exists; swipe left → icon-only Delete button).
   - **Invisible Tier Evolution (`T1 → T2a → T2b → T3`):**
     - **T1 (Keyword):** Quick capture from `+` (`Voice / Photo / Text`) with an optional **`Review`** checkbox for paid-review / product-placement content.
     - **T2a (`1. Story`):** `Keyword`, `Title`, `Story Dump` (with 🎤 Gemini Audio mic), and two bottom buttons (`Delete` | `Next`).
     - **T2b (`2. Setup`):** Liquid Glass **sliding segmented toggles** (tap or slide left/right, zero emojis) for `Content DNA` (`+humbaprint | Custom`), `Target Duration` (`15s | 30s | 60s | 90s+`), and `Style` (`Visual + Text | Voiceovers | On Camera`). If marked `Review` in `+`, automatically applies `+humbaprint`'s `Review Placement` (or lets user override with the 4-graph selector in `Custom` mode).
     - **T3 (`3. Script`):** Full script/VO, Read Mode, Shotlist (synced to `Shoot`), Caption & Hashtags.
3. **30-Day AI Content Calendar (Boards-Inspired, Powered by `+humbaprint`):**
   - Upgrade **`Plan`** into a monthly calendar view with a 1-tap **`✨ Fill Calendar`** button that populates target posting dates (based on the user's weekly rhythm in `+humbaprint`) with concise 1-sentence niche-specific idea angles (each day is a T1 seed that opens straight into T2a→T2b→T3, with a per-day `↻` swap button).

---

## 3. Language, AI & Non-Linear Workflow Spec

- **Global English UI + Adaptive-Language AI Output:** All UI labels are clean English for worldwide users; Gemini AI automatically detects and writes scripts in the user's own language/dialect (Malay, Manglish, English, Indonesian, etc.) from their **`+humbaprint`**.
- **Non-Linear Capture (`+` Bubble):** Supports 3 entry paths — **New Idea** (text or real **Gemini Audio** mic capture), **Raw Clips** (already filmed, needs story flow before editing), and **VO Only** (already edited video, generates timed voiceover by duration).
- **Invisible Idea Evolution (T1 → T2 → T3):** Ideas start as lightweight sparks (no rigid T1/T2/T3 labels shown; only subtle maturity dots `●○○` → `●●●`) and expand modularly inside one Idea Workspace.
- **Soft-Sell Paid Review Toggle:** Hidden when OFF; when ON, lets creators specify Product Name + natural placement (`Start` / `Middle` / `End`).
- **`+humbaprint` (Zero-Storage Video DNA + Public Profiles):**
  - Users can upload a past short video/audio clip (under 20 MB); Gemini Multimodal transcribes and extracts their Voice DNA, then immediately discards the media file (**0 KB stored**).
  - Also supports public `@handle` & Inspo creator study via Google Search Grounding.
  - Strictly isolated per **Space** (`thumba:space:*`) so tone never bleeds across projects or into 2List.

---

## 3. Safety Boundaries

1. **NEVER** mix `+humba` / Content Creation code back into `/index.html` (`2List`).
2. Whenever editing `/tambah/index.html`, always bump `CACHE_NAME` in `/tambah/sw.js`.
3. Whenever editing `/index.html` (`2List`), always bump `CACHE_NAME` in `/sw.js`.


---

## Official Visual Preset: `TYPE A (+humba)` (Persona Deck & Frameless `+humbaprint`)
- **Master Atomizer Artifact (Keep)**: `persona_master_atomizer_v3.html`
- **Card Base Size**: `182×244px` (`border-radius: 21px`, `+20%` larger, adaptive `fit = Math.min(1.12, Math.max(0.88, stageW / 365))`)
- **Cards Geometry**: `L2(58px, s0.90, 13°)` · `L3(55px, s0.66, 18°)` · `Y: 7px` (scaled proportionally by `182/152 * fit`)
- **Back Icons (Solid `opacity: 1`, Brightness & Vibrance tuned — no opacity fade)**:
  - `L2`: `(-46, -2, s2.25, -17°, bri98%, vib76%)`
  - `L3`: `(-21, -65, s2.95, 0°, bri31%, vib34%)`
- **Optical Liquid Glass (`edgeMode="duplicate"` single-pass out-of-focus magnifying lens + Safari/iOS Canvas parity)**:
  - `L1`: `K=2.25, Blur=6.4px, RGB=14.0px, Bevel=23%, Tint=42%, Spec=11%, Wob=100%, Col=0%, Shd=ON`
  - `L2`: `K=3.05, Blur=16.0px, RGB=7.0px, Bevel=33%, Tint=0%, Spec=5%, Wob=100%, Col=1%, Shd=ON`
  - `L3`: `K=2.75, Blur=2.6px, RGB=4.8px, Bevel=33%, Tint=10%, Spec=0%, Wob=100%, Col=0%, Shd=ON`
- **Layout Direction**: Frameless `+humbaprint` (no boxed `.card` wrappers), bottom floating tab bar (`DNA | Pool | Content Setting`), full screen-width deck (`overflow-x: clip; overflow-y: visible; height: 316px`), description removed on front card (title vertically centered beside icon).
