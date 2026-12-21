# Workspace Rules — 2List & +humba Ecosystem

## Official "Liquid Glass" Definition (Strict Override)

Whenever the user mentions **"Liquid Glass"** anywhere in this workspace (`2List`, `+humba`, or any future UI component/tab bar revision), **NEVER** use generic, external, or outdated Liquid Glass concepts/recipes.

**"Liquid Glass" in this ecosystem EXCLUSIVELY refers to our custom-tuned standard: `TAB BAR MENU TYPE A` (locked at commit `62bafca` in `/index.html`, documented in `TAB_BAR_CONTEXT.md`).**

### Locked Optical & Physics Spec (`TAB BAR MENU TYPE A`)
1. **Architecture**: Strictly **2 pills only** (`Whole Pill` + `Active Pill`), **borderless** (`border: none!important`), always visible (no scroll auto-hide).
2. **Whole Pill (Type A)**:
   - `K=2.00 | RGB=2.5px | Bevel=42% | Blur=0.8px | Tint=35% | Rim=7% | Shadow=ON`
   - Inverted edge reflection + chromatic RGB dispersion strictly in the inverted bevel zone; `0.8px` micro-blur; clear/unwarped center; overall Whole Pill size stays unaffected during interaction.
   - Dark surface tint `rgba(22,24,30,0.35)` (light backdrop `rgba(255,255,255,0.35)`).
   - Bottom position: `max(calc(env(safe-area-inset-bottom,0px) - 14px), 6px)`.
3. **Active Pill (Two-State Morphing Droplet + Concave Minifying Lens)**:
   - `AP_K=1.00 | AP_RGB=1.5px | AP_Bevel=26% | AP_Blur=1.4px | AP_Tint=0% | AP_Rim=11% | Stretch=48% | CrispOnLand=ON`
   - **Two-state morph**: Tucked inside Whole Pill at rest; overflows into a magnifying glass droplet (`z-index: 5`) on press/drag.
   - **Concave minifying lens (`kanta pengecil`, 1.22x radial pull)**: Only the overlapping portion of the Whole Pill and icons directly underneath the Active Pill visibly pinches/shrinks inward.
   - **Spring & liquid stretch physics**: `stiffness: dragging ? 290 : 240`, `damping: dragging ? 20 : 22.5`, `velStretch: Math.min(0.50, speed * 0.032 * (stretchFactor / 0.20))`, `lensMix` settle `18 / 16`.
   - **Icon color rule (`CrispOnLand`)**: Icons & labels stay **white** while gliding/selecting; the app's accent color (Gold `#f4cc57` in `2List`, active app accent in `+humba`) only pops on the crisp overlay (`z-index: 6`) once landed/selected.
4. **Cross-Platform Rendering**:
   - Chromium: SVG `feDisplacementMap` (`#whole-pill-type-a`, `#active-pill-glass-rgb`).
   - iOS Safari PWA: 60fps WebGL1 GLSL shaders (never rely on `backdrop-filter: url(#...)` on WebKit).
5. **Revisions**: Always start from the live implementation in `/index.html` (commit `62bafca`) and `TAB_BAR_CONTEXT.md` — never substitute outside Liquid Glass presets.


---

## Mandatory iOS Safari PWA & Optical Rendering Rules

### 1. Full DOM + Text Mirror for WebGL Tab Bar (`rebuildSafariMirror`)
- Whenever porting `TAB BAR MENU TYPE A` to any page or app in this workspace, the iOS Safari WebGL mirror texture **MUST paint all visible boxes, borders, primary button gradients, input values, AND all visible text lines (`TreeWalker` + `Range.getClientRects()`)**.
- Never paint only empty background rectangles — otherwise the glass pill looks dark/opaque instead of clear, refracting transparent glass while scrolling.
- Mount the tab bar as `position: absolute` inside the fixed full-screen overlay/app shell (never inside the scrolling body container) at `bottom: max(calc(env(safe-area-inset-bottom,0px) - 14px), 6px)`.

### 2. Full-Screen iPhone Standalone PWA Dimensions (Match `2List`)
- **NEVER** set `height: 100%`, `overflow: hidden`, or `height: var(--visual-height)` on `html`, `body`, `#app`, or `#sheet-backdrop` — on iOS `black-translucent` standalone PWAs this shrinks the viewport by ~59px and leaves a dead black bar at the bottom.
- Always use `min-height: 100%; min-height: 100dvh;` on `html, body`, and `height: 100dvh; min-height: 100vh;` on top-level full-screen shells (`#app`, `#sheet-backdrop`). Reserve `--visual-height` strictly for keyboard-aware `dialog` `max-height`.

### 3. Official `+humba` Card Glass Preset: `TYPE A (+humba)`
- **Reference Atomizer**: `persona_master_atomizer_v3.html` (preserve as core reference).
- **Optical Pipeline**: Single-pass out-of-focus magnifying lens (`feGaussianBlur edgeMode="duplicate"` -> RGB `feDisplacementMap` on Chromium; matching Rounded-Rect SDF Canvas/WebGL engine on iOS Safari PWA).
- **Never block live `backdrop-filter`**: Never put `transform-style: preserve-3d`, `isolation: isolate`, or an ancestor `.card` with `backdrop-filter` above Liquid Glass cards (Chromium disables/flattens nested `backdrop-filter: url(#...)`).
- **Locked `TYPE A (+humba)` Values (Base card `182×244px`, `r=21px`, frameless full-width stage `overflow-x: clip; overflow-y: visible`)**:
  - **Cards**: `L2(58px, s0.90, 13°)` · `L3(55px, s0.66, 18°)` · `Y: 7px`
  - **Back Icons (solid `opacity: 1`, Brightness & Vibrance tuned)**: `L2(-46, -2, s2.25, -17°, bri98%, vib76%)` · `L3(-21, -65, s2.95, 0°, bri31%, vib34%)`
  - **L1**: `K=2.25 | Blur=6.4px | RGB=14.0px | Bevel=23% | Tint=42% | Spec=11% | Wob=100% | Col=0% | Shd=ON`
  - **L2**: `K=3.05 | Blur=16.0px | RGB=7.0px | Bevel=33% | Tint=0% | Spec=5% | Wob=100% | Col=1% | Shd=ON`
  - **L3**: `K=2.75 | Blur=2.6px | RGB=4.8px | Bevel=33% | Tint=10% | Spec=0% | Wob=100% | Col=0% | Shd=ON`

### 4. Official `+humba` Slide 1 Selector Preset: `Onboard_Social_Media`
- **Reference Atomizer**: `slide1_glass_logos_sim.html` (preserve as core reference for `Onboard_Social_Media`).
- **Architecture**: Fixed center **Circular Liquid Glass Magnifying Lens** (`kanta pembesar`, single borderless round layer, dead-center `filterUnits="userSpaceOnUse"` with explicit pixel `width/height` on `<feImage>` so Chromium never shifts the magnified image to upper-left) + **fanned official one-piece Liquid Glass social media logos** (NO pill/track background, NO card rectangle, NO outline strokes) gliding underneath.
- **Official Solid Silhouettes Only**: Always use exact official solid brand silhouettes (`TikTok`, `Instagram`, `YouTube`, `Threads` Meta `@`-loop, `Facebook`) via single-quoted `url('data:image/svg+xml,...')` CSS masks (never double-quoted inside HTML `style="..."`).
- **Locked `Onboard_Social_Media` Values**:
  - **LENS**: `Mag=1.00x | K=1.70 | RGB=6.5px | Bevel=26% | Blur=0.4px | Tint=4% | Rim=10% | Spec=0%` (unwarped crystal-clear center with ZERO center RGB; inverted bevel + RGB dispersion strictly inside the 26% circular bevel ring; rendered via 60fps WebGL1 GPU shader on iOS Safari PWA).
  - **LOGO**: `Blur=0.0px | SideBlur=2.8px | K=0.95 | RGB=1.5px | Bevel=8% | Frost=100% | Rim=0% | Spec=0% | BevLit=1%`
  - **GEOM**: `Lens=136px | Icon=74px | Spread=94px | Tilt=13° | ArcY=7px`
- **Slide 1 Interaction**: Swipe/drag fanned logos under the center circular magnifying lens; tap the center lens to open the unified **Pop-Up** (`Your [Platform] ID` with `Skip →` collapsing to a `Your ID` pill button + `Are you creating as… Personal | Company` + auto-revealing `Continue →` that launches the Slide 1→2 borderless feathered `Courier New` DNA boot glide).

### 5. Official `+humba` Home Page Bubbles Preset: `Home_Page_Bubbles` (Unified-Plane Fluid SDF)
- **Reference Atomizers**: `homepage_master_atomizer.html` (Unified-Plane Smooth-Min SDF Liquid Glass), plus `homepage_bubbles_atomizer_v2.html` & `homepage_bubbles_atomizer_v3.html` preserved as historical references.
- **Architecture**: Single-Pass 60fps WebGL1 **Unified-Plane Smooth-Min (`smin`) SDF** shader (`#sphere-gl`) rendering the fixed dead-center Circular Magnifying Glass and all surrounding bubbles on the **exact same liquid glass plane** — bubbles seamlessly fuse into a continuous oval/hourglass bridge through the Center Lens with zero internal seam on both iOS Safari PWA and Chromium.
- **Locked Reveal, Auto-Hide & Edit Mode Spec**:
  - `REVEAL`: `Mode=firework | Dur=680ms | Stagger=120ms | AutoHide=15s | HideMode=pullin | HideDur=680ms | HideStagger=120ms | OuterFade=600ms`
  - **Ring-2 Sequence Order**: Both Appear (`firework`) and Disappear (`pullin`) follow the exact counter-clockwise sweep starting from Top-Left: **Top Left → Mid Left → Bottom Left → Bottom Right → Mid Right → Top Right**.
  - `PLUS_TAP`: Starts collapsed with **only the centered bubble (`rank === 0`) visible** (when collapsed on any bubble other than `+`, that centered bubble remains shown while `+` and all other rings disappear); **2 ways to reveal**: (1) **Single-Tap the centered bubble** reveals ONLY the **6 inner Ring-2 bubbles (`rank 1..6`)** in `firework` order and auto-hides smoothly via `pullin` after **15s** of inactivity, or (2) **Drag anywhere on screen** (even when collapsed) to glide & reveal all rings; **Reliable Tap-vs-Drag Disambiguation** (`HOME_DRAG_DEADZONE = 12px` Euclidean deadzone + direct `pointerup` hit-testing via `hitTestHomeBubble` & `handleHomeBubbleTap`) ensures bubbles never shift under a tap on iOS Safari PWA; **When collapsed on centered `+`**, 1 tap reveals Ring 2 (`230ms` debounce) and double-tap (`420ms` window) opens the radial directly; **When Ring 2 is open (or `+` is unselected `rank > 0`)**, **1 single tap on `+`** immediately opens the radial (with a `420ms` `radialOpenedAt` guard so double-tap also stays safely open); opening the radial turns `+` into the active atmosphere accent color (`#f59e0b`), **ricochets Ring 2+ outward away from `+`**, and reveals **4 Center-Lens-spec Liquid Glass sub-bubbles** rendered in `#sphere-gl`: **`Create`** *(formerly working name `Express`)* (`0, -124`) on top of `+` using **Concept 01 — The Blank Canvas (Editorial Zero-Box)** with compact `Generate Hooks →` pill, and **`Camera` (`-104, +84`) · `Text` (`0, +126`) · `Mic` (`+104, +84`)** below `+` for idea capture; the `+` radial page **stays alive** behind `Text`, `Mic`, and `Camera` so users can dismiss back to it and switch tools; **`Add Keyword` (`Text` & `Mic`) Pop-Up Glass** *(locked from `popup_glass_atomizer.html`, dedicated 2-Pass Separable WebGL1 Gaussian Blur FBO pipeline `#popup-gl`)*: `POPUP_GLASS: K=0.75 | RGB=2.5px | Bev=6px | Blur=36px | EdgeSharp=21% | DarkTint=7% | Frost=3% | Rim=3% | WarmRim=13% | Shd=36% | Rad=24px` + `BACKDROP: Blur=2px | Dark=85%`; **Settings** uses 3 clean stacked sub-pages (`Your Account` progressive 1–4 auto-saving verified IDs, `Edit Mode` 3-ring `1+6+12` direct drag-and-drop with zero-adjacent-repetition auto-fill on Home Ring 3+, `Custom Gemini API Key`) with borderless inline `←` back arrow beside each sub-page title; **Outer rings (`rank >= 7`, Ring 3+)** appear **only while dragging/moving**, collapse cleanly at rest around ANY centered `Selected Bubble`, and display **icons only (NO labels from Ring 3 onwards)**; **4 supported platforms only**: `TikTok · Instagram · Threads · Facebook` (YouTube removed app-wide).
  - **Navigation Chrome**: Constant `+` app logo (`#home-logo-btn`) anchored at **bottom-center** (replacing the old separate Reset icon button `#recenter-btn`): resets to Titik Nol on Home, smoothly rotates `45°` into `×` whenever inside any bubble/menu/edit-mode/pop-up, and exits/closes on tap.
- **Locked Unified-Plane Fluid Liquid Glass Optics**:
  - **CENTER_LENS**: `Size=140px (+2px Swell) | FluidMerge=54px | MergeDist=142px | MagSnap=46% | Mag=1.24x | K=1.7 | RGB=6.5px | Bev=26% | Blur=0px | Tint=0% | Rim=3% | Spec=0%`
  - **BUBBLES(ALL)**: `K=1 | RGB=6px | Bev=14% | Blur=0px | Tint=0% | Rim=7% | Spec=0% | Shd=48% | SelBri=138% | UnselBri=90% | IcoOp=100% | LblOp=49%`
  - **GRID**: `Size=108px | DX=143px | DomeR=240px | Icon=32px | Vig=20% | Ring2=[ideas,humbaprint,plan,notes,copywriting,shoot]`

### 6. Official `+humba` Color & Atmosphere Preset (`Storyteller Warm Obsidian`) & 4 Final Atomizers
- **Locked Color & Atmosphere Spec**:
  - `THEME_MODE`: `lens | Motif=thumbprint (10%) | Palette=Storyteller`
  - `ACCENT`: `#f59e0b (hi:#fde68a, lo:#b45309)` on Warm Obsidian (`#0f0b0c`)
  - `ATMOSPHERE`: `Intensity=25% | Spread=58% | Drift=40% | Warmth=95% | SubGlow=0%`
- **4 Final Reference Atomizers**:
  1. `homepage_master_atomizer.html` (`Home_Page_Bubbles` — Unified-Plane Fluid SDF + Edit Mode)
  2. `color_atmosphere_atomizer.html` (`Storyteller Warm Obsidian` + Motif `+humbaprint`)
  3. `slide1_glass_logos_sim.html` (`Onboard_Social_Media`)
  4. `persona_master_atomizer_v3.html` (`TYPE A (+humba)` Persona Cards)


---

## `+humba` Master Priority List (AI Script Generation & Module Learning — Living Spec v1.0)

Whenever designing or modifying `+humba`'s AI prompts, `+humbaprint` fields, `Vault` / `Plan` workflows, or **Module Learning**, always enforce this **4-Tier Master Priority List** (ordered from highest-impact non-negotiables to fine-tuning; evolves incrementally as new insights are discovered):

### Tier 1 — Hard Constraints & Voice Anchor (Non-Negotiable)
1. **Language & Guardrails (`Do Not Say`)**: Output language / natural everyday register and strict taboos/exclusions override everything else.
2. **POV & Role Identity**:
   - **Personal**: Equipped Persona(s) (`Affiliate · UGC · Creator · Agent · Educator · Storyteller`) driven by the `3×3` **9 Hidden Sub-Stats** (`Self-Presence`, `Relatability`, `Narrative Flow` | `Authority`, `Trust`, `Practicality` | `Urgency`, `Brand Structure`, `CTA Directness`).
   - **Company**: **No Persona cards** — driven by `Position (Owner | Staff)` POV (`Owner` = founder/solo voice, `Staff` = team voice).
3. **Studied Voice DNA** *(when present)*: Extracted rhythm, slang, phrasing, and pacing from `Upload` clips, `Study Inspo`, or user's own account acts as the top style anchor.

### Tier 2 — Soul, Flavor & Factual Grounding (Human vs. Generic AI)
4. **Gene Pool (`Pool` Tab)**: Honeycomb trait/niche/hobby bubbles (~7–8 editable words, e.g. `warm`, `cheerful`, `kampung`, `gold`, `craft`) shaping tone, metaphors, and everyday voice across both Personal & Company.
5. **Identity, Niche, Product / Services & USP** *(+ Brand Name & Business Location if physical)*: Concrete factual grounding to prevent generic or hallucinated claims.
6. **Story Dump / Idea Input** (`Vault → 1. Story` + `Review` flag): The specific message or story for that single video.

### Tier 3 — Structure & Production Mechanics
7. **Content Type / Review Placement**:
   - **Company Content Types** (in `Vault → 2. Setup` & `Plan`): `Promo · Showcase · Expert · Culture` (where `Culture` uses a lightweight **Shot & Scene Breakdown** mode rather than a long spoken script, while still appearing in `Plan`).
   - **Review Placement**: `Direct · Beginning · Middle · End`.
8. **Target Duration & Video Style**: Duration (`15s · 30s · 60s · 90s+`) sets word budget; Style (`Visual + Text · Voiceovers · On Camera: Full Script / Bullet Points`) sets output format.
9. **Selling Style & Hook Vibe**: `Value / Story · Soft-Sell · Direct Sell` and `Auto · Problem · Curiosity · Story`.

### Tier 4 — Audience Calibration & Finishing Touches
10. **Target Audience**: `Local vs Global`, `Age (IN–OUT)`, and `Gender`.
11. **Default CTA**: Explicit closing CTA (falls back to Persona `ctaStyle` if blank).
12. **Weekly Posting Rhythm**: Governs 30-day `Plan` content-mix scheduling rather than single-script phrasing.

### Module Learning Live Tuning Knobs
- Future **Module Learning** adjusts only the 3 highest-leverage adaptive levers rather than mutating all 12 items:
  1. **9 Hidden Sub-Stats** (`#2`),
  2. **Gene Pool Weights** (`#4`),
  3. **Hook Vibe & Duration/Pacing** (`#8–#9`).

---

## `+humba` Blueprint v2.0 (Module Learning, 4-Step Vault/Express & Zero-Friction `+humbaprint`)

Strictly **builds on top of** (never overrides) the 4-Tier Master Priority List and the `3×3` 9 Hidden Sub-Stats locked above:

1. **Silent Ever-Learning Engine (`A + B`)**:
   - **A (Silent Edit Diff)**: Compares AI output (`aiSnapshot`) against user edits in `hook`, `body`, `cta`, `caption` and stores lightweight style/brevity preference lessons.
   - **B (Hook Selection & Script Retention)**: Learns from which of the 5 Hooks the user picks, which `Content Depth` is kept, and which active `Gene Pool` words stay associated with crafted scripts.
   - Tunes clamped deltas (`±15`) on top of the base **9 Hidden Sub-Stats** (or `Company Owner|Staff` tone), **Gene Pool Weights**, **Hook Vibe & Duration/Point-Pacing**, and **Content Depth & Platform-Native Preference**.
2. **Voice Anchor vs. Inspo Separation**:
   - **`Your Account` (`Your ID`)**: Used strictly for the creator's own voice, phrasing, and delivery (even on low-view accounts).
   - **`Inspo Account` & `Inspo Video` (Upload, 0 KB stored)**: Gemini Video studies pacing, hook timing, and shot breakdown cleanly as structural inspiration, fused with the creator's own voice.
3. **Platform-Native Playbook (`TikTok · Instagram · Threads · Facebook`)**:
   - Scripts and copywriting captions work hand-in-hand with distinct per-platform treatment (TikTok = ultra-fast 1.5s visual/spoken hook + crisp straight-to-point caption; Instagram = save/share-worthy structure + scannable micro-story; Threads = raw conversational thought-starter, non-ad voice; Facebook = fuller narrative context + clear direct action).
4. **Content DNA, Fact Grounding & Point-Budgeting**:
   - **3 Content Depths**: `Straightforward` (fast benefits), `Breakdown` (explain each ingredient/feature one-by-one), `Holistic` (whole-life benefit & comparison vs. alternatives).
   - **3 Fact Sources**: `Snap Pamphlet` (0 KB Gemini Vision OCR), user quick story/product highlights, and `AI Product Research` (Search Grounding + high-performing staple angles in that niche).
   - **Duration Point Budgets**: `15s` (`1–2` core pts), `30s` (`3–4` pts), `60s` (`5–6` pts, enriching sparse feature lists with holistic/comparison value instead of filler), `90s+` (`6–8` layered pts).
5. **Unified 4-Step Dot-Only `Vault` & `Create` Engine** *(formerly working name `Express`)*:
   - **4 Dots Only (No text step labels `1. Story / 2. Setup / 3. Script`)**: Both Vault cards and inside `idea-detail` show 4 dots (`●○○○` → `●●●●` = Story · Setup · 5 Hooks · Script).
   - After Step 1 (`Story`), user gets two frictionless choices (no repeated `Skip` buttons): **`Create Script`** (jumps straight to **Step 3: 5 Hooks**) or **`Input More Data`** (**Step 2: Setup** → Platform, Depth, Duration, Style, Pamphlet / Inspo Video → **Step 3: 5 Hooks**).
   - **Hook-First Workflow**: Both `Vault` and Home radial **`Create`** (styled as **Concept 01 — The Blank Canvas**, zero boxes, inline underlined switcher, compact `Generate Hooks →` button) generate **5 distinct Hooks** (`Curiosity · Story · Fact · Bold · Value`) first so the selected hook locks the script trajectory and trains Module Learning before crafting Step 4 (`Script`).
6. **Zero-Friction `+humbaprint` & `1/4 → 4/4` Indicator**:
   - Onboarding & `+humbaprint` replace `Max 5 words` with **1 sentence** (*"I create content about..."*) and **remove manual `Brand / Topic / Story` buttons**.
   - AI uses live Google Search Grounding to auto-detect real-world brands (e.g. `Public Gold`); ONLY if an unlisted/new business name (e.g. `Dinding Putih`) is not found online does AI ask **1 polite inline clarifying question** instead of guessing.
   - Replaces `Not really ↻` with **`More Angles +`** (keeps already-selected angles and replaces only unselected chips, up to 10 max).
   - Non-compulsory `1/4 → 4/4` completion state renders as a subtle **4-segment Amber Gold arc** around the Home `+humbaprint` bubble and a soft clickable **`+humbaprint not complete`** note below the Home top `+` logo (automatically hides once `4/4` is reached, including naturally after 3+ scripts via Module Learning).

