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
     - **`Ideas`**, **`Quick VO`**, **`Shoot`** *(no Conti Sheet)*, **`Plan`**, **`Radar`**, **`Notes`** *(freeform brainstorm scratchpad with 1-tap `→ Turn into Idea`)*.

---

## 2. Language, AI & Non-Linear Workflow Spec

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
