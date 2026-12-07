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
