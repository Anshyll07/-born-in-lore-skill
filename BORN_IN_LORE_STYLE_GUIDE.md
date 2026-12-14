# Born in Lore 2D Graphic-Novel & Chibi Storytelling — 1:1 Code Replication Specification

> **Drop-in instruction file for Claude.** When given this file, the accompanying `references/` folder (52 reference frames & timing strips extracted across `00:00–10:00` of *What If You Were Born as Ghost? | Call of Duty* by Born in Lore), plus a **Topic** and **Target Duration**, write the 2nd-person script, generate audio, and render a finished `1920x1080 @ 30fps` 2D vector storytelling MP4 replicating this exact visual, animation, and editorial style using **100% pure deterministic code** (SVG / HTML5 Canvas 2D — zero stock footage, zero 3D models, zero film grain).
>
> **CRITICAL OVERRIDE — EXCLUDE SOURCE CHANNEL BRANDING & CTAs:** Reference frames contain the source channel's `@borninlore` / red `B` wax-seal watermark, `"GHOST · THE COMIC"` source tags, and a mid-roll subscribe/membership CTA. **STRICTLY EXCLUDE `@borninlore`, red `B` wax seals, `"GHOST · THE COMIC"` branding, and mid-roll subscribe/membership cards** unless the user explicitly provides their own channel handle, badge, or CTA. Dynamically adapt all Era/Location pills, Chapter Cards, dossiers, maps, and newspapers to the user's **Topic** and **Target Duration**.

---

## 1. Execution Protocol (Topic + Duration → Finished MP4)

When the user supplies `TOPIC` and `DURATION` (e.g. `"What If You Were Born as a Roman Gladiator?", 6 minutes` or `"What If You Were Born as Nikola Tesla?", 8 minutes`), execute these 5 phases in strict order:

1. **Inspect References First**: Read the relevant PNGs and timing strips in `./references/` before coding any character rig, background, map, dossier, or UI element. Never approximate proportions, stroke weights, cel planes, or easing curves from memory.
2. **Write the 2nd-Person Script Using the Exact Formula (Section 2)**:
   - Target word budget: **`155–162 WPM`** (`target_words = round(duration_minutes * 158)`). Strict 2nd-person present tense, median **`6.0` words/sentence**.
   - Macro arc: `~20s` ultra-fast Cold-Open Flash-Forward Hook (`~85 cuts/min`) → VHS Rewind (`02`) into humble origin → `~1` Chapter per `60–70s` separated by `52f` (`1.73s`) Black Chapter Cards (`03`) inside `~1.87s` VO silences → pre-climax breather (`~23 cuts/min`) → `2×` betrayal/action climax (`45–50 cuts/min`).
3. **Generate Audio & Word-Level Timestamps First**:
   - Synthesize calm, intimate, dry-compressed baritone male narration (e.g. Edge TTS / ElevenLabs / MiniMax) at `~158 WPM`.
   - Extract exact word timestamps so every hard cut, speech bubble pop, stamp slam, map draw-on, and `-1f to -2f` pre-triggered SFX locks precisely to the narration.
4. **Build Deterministic Pure-Code 2D Vector Render Engine**:
   - **Recommended Stack**: **HTML5 Canvas 2D / SVG + Remotion or Puppeteer** deterministic frame capture (`1920x1080 @ 30fps`, strictly **on 1s**, exposing `window.__renderFrame(frame)`) piped directly to **FFmpeg** (`libx264 -crf 16 -pix_fmt yuv420p -r 30`).
   - **Zero `Math.random()` / Zero Frame Drift**: Every rain streak, corkboard speckle, VHS band, and particle derives from seeded `mulberry32(seed)` indexed purely by `frame`.
5. **Mandatory Self-Audit Before Delivery**:
   - Render a `1fps` contact sheet of your finished MP4 (`ffmpeg -i out.mp4 -vf "fps=1,scale=480:270,tile=4x5" sheet_%02d.jpg`), inspect every tile side-by-side against `./references/`, and fix any line-weight mismatch, unblurred adult portrait BG, missing vignette, outlined flames, or linear UI pop before delivering.

---

## 2. Exact Script, Pacing & Storytelling Formula (Studied 1:1 from Audio)

### Narrative Voice & Cadence Rules (`1,584` words / `217` sentences measured)
- **Strict 2nd-Person Immersion**: **`9.9%` of all words** (`~0.72`/sentence) are `you / your / you're / you'd`. Never use 3rd-person lecture tone or YouTube filler (*"In this video we'll..."*).
- **Punchy Sentence Architecture**: **Median `6.0` words** (`30.4% ≤ 4 words`, `74.6% ≤ 9 words`, `<6% > 15 words`). Alternate `10–13 word` visual setups with `1–4 word` hammer drops (*"You freeze."*, *"Gone."*, *"He talks."*, *"Too late."*).
- **Rhetorical Hooks & Micro-Pauses**:
  - **`~1.0/min` Rhetorical Questions** (*"And the man who finally kills you?"*, *"But right now?"*, *"Why would your own general do this?"*) followed by a `0.3–0.6s` pause and a `1–5 word` reveal.
  - **`~1.5/min` Ellipsis Beats (`…`)**: `0.25–0.45s` mid-sentence suspense air right before a visual twist (*"What was left… was just a ghost."*).
  - **`~1.0/min` Quoted Character Lines**: Ultra-short dialogue lines delivered via Comic Speech Bubbles (`08`, `22`, `23`, `41`) — **zero subtitles during narration!**
- **Zero-Gore Symbolic Violence Rule**: Depict lethal/tragic beats via **pure-black rim-lit silhouettes + white impact flashes + hard blackouts (`24`, `25`, `27`, `52`)**, dropped props/spotlights, or wall-cast shadows — **NEVER** realistic blood splatter or mutilated graphic-novel faces.

### 5-Part Narrative & Pacing Arc (`35.8 cuts/min` overall, median shot `1.43s`)
1. **Cold-Open Flash-Forward Hook (`0:00–0:21`, `~85 cuts/min`, `0.70s` med, `165–170 WPM`)**:
   - Formula: *"If you were born as [Subject], you'd [Feat 1]. Then [Feat 2]. Then [Feat 3]. And [Ultimate Irony]? [Punchline]."* (`01`, `19`) → `0.6s` pause → `29f` **VHS `<< REW` (`02`)** → *"But right now? You're a baby. No [Icon 1]. No [Icon 2]."* (`06` blueprint holograms) → *"And the scariest thing in your world? [Origin Threat]."*
2. **Childhood / Origin Act in Tier-1 Chibi (`~30–45s`, `32–36 cuts/min`, `1.7s` med)**:
   - Establish origin home (`04`, `07`), formative conflict (`08`), and visual motif callback (`09`), culminating in a dramatic **glass-shatter flash morph** (`9f`) from Chibi to Tier-2 Adult (`11`).
3. **Chaptered Adult Escalation (`~1 Chapter / 60–70s`, `31–38 cuts/min`, `1.5s` med)**:
   - Every chapter opens with the exact `52f` (`1.73s`) `#000000` **Chapter Card (`03`)** inside `~1.87s` VO silence, followed by a top-right gold **Era/Location Pill (`04`, `13`, `18`)** establishing the new setting.
   - Weave tactical maps (`33`–`35`), corkboards (`36`, `37`), newspapers (`38`, `50`), dossiers (`39`, `40`), and CRTs (`41`–`43`) between Tier-2 character beats (`12`–`23`) and Tier-3 silhouette action (`24`–`27`).
4. **Pre-Climax Exposition Breather (`~45–60s`, `~23 cuts/min`, `2.5s` med holds)**:
   - Deliberately slow down on dense maps (`35`), dossiers (`40`), and quiet dialogue (`22`, `41`) to build calm before the turn.
5. **Climax Acceleration (`~45–60s`, `45–50 cuts/min`, `0.95s` med)**:
   - Double cut rate (`2×`) using **signature gunshot/impact flash-cuts (`52`)**: `0.27s` white washout → `0.33–0.87s` solid `#000000` blackout → tight emotional ECU (`23`) → symbolic aftermath (`44`–`46`).

---

## 3. Visual Architecture & 4-Tier Character System (Exact Geometry & Ink)

Strictly segregate all characters into these 4 non-mixing tiers (at `1920x1080`):

| Tier | Proportions & Usage | Ink Line Hierarchy (`1080p`) | Cel-Shading, Eyes & Hands | Reference |
|---|---|---|---|---|
| **Tier 1: Chibi Childhood & Flashbacks** | Baby **`1:1.3`** (stays Chibi even in adult scenes!), child **`1:2.0`**, Chibi adult **`1:2.3–2.5`**. Used ONLY in childhood act, babies, & sepia memory insets (`09`, `10`). | Uniform thick **`6–8px`** `#0D0A09` outer contour (`8–10px` CU); **`3–4px`** inner seams. | **1 sharp lower-right crescent face shadow** (no airbrush). Eyes: glossy 2-catchlight dark circles w/ no sclera (neutral), `^ ^` arcs (happy), OR wide white sclera + blue sweatdrop `#A8D0E6` (panic). Tiny `v` nose; rounded mittens w/ 3 finger ticks. | `06`, `07`, `08`, `09`, `10` |
| **Tier 2: Semi-Realistic Graphic-Novel Adult** *(Primary — Archer/comic vector)* | Full-body **`1:6.5–7.0`** (`21`); bust shoulders **`2.3–2.8×`** head width (`11`, `13`, `18`). Used for ALL adult scenes (`01`, `11`–`23`). | **Strict 3-weight rule**: **`4–5px`** pure black `#0A0807` outer contour (`8–12px` ECU `16`); **`2.0–3.5px`** clothing/gear seams; **`1.2–1.8px` muted shadow-tint ink** (`#5A2D14` warm / `#4E3D45` cold) for facial creases — **NEVER thick black!** | **Hard-edged 3–4-plane polygonal cel-shading** split sharply down nose/philtrum (`#EBC19E` hi / `#DFAA83` base / `#AD7450` shadow / `#7D4F34` core); dark crescent neck-collar shadow band + shoulder seam arcs (`11`, `13`); almond eyes w/ thick black upper lash + colored iris + **single `3px` white glint**; `1–2px` jaw/buzzcut stipple; 5-finger hands w/ nails, double knuckle creases & dorsal tendons (`14`, `21`). Female markers: arched brows, 2–3 outer lashes, two-tone lips (`14`). | `01`, `11`–`23` |
| **Tier 3: Rim-Lit Action Silhouettes** | Realistic **`1:6.5`** pure `#050507` human bodies. Used for ALL lethal violence, stealth raids, riots, & spectators (`24`–`27`, `43`, `52`). | Zero internal lines; **`2.5–4.5px` key-side-only colored rim stroke** facing light source (`#E89038`/`#F5D28A` fire/amber, `#83A8F2` moonlight, `#DCEBFF` sky-white) — **NEVER 360° neon glow!** | Optional glowing eyes in dramatic rebirth (`25`). **Hybrid Frame Rule (`27`)**: render anonymous enemy attackers as Tier-3 silhouettes alongside full-color Tier-2 named heroes in the same shot. | `24`, `25`, `26`, `27`, `43`, `52` |
| **Tier 4: Faceless Dossier Icons** | Simplified faceless silhouette heads/busts inside corkboard Polaroids & infographics (`36`, `37`). | Uniform **`2.5–3px`** dark outline, flat 1–2 tone uniform/gear fill. | Zero facial features so mass targets/victims read instantly as graphic data. | `36`, `37` |

- **Dynamic Mask / Gear Micro-Rules**: White skull paint/masks are **NEVER flat `#FFFFFF`** — tint them to ambient scene lighting (`#C8D4EA` cold night `16`, `17`; `#E8DEC8` sunset `18`; `#DFDDD4` daylight `22`) with full 3-plane cel-shading and sharp eyes visible inside dark eye sockets (`16`, `17`). Translucent colored goggles (`18`, `23`) MUST show eyes underneath and reflect key threat silhouettes during climax ECUs (`23`). Tactical vests use repeating `1.5px` `X` box-stitch MOLLE webbing (`17`, `18`).

---

## 4. Motion, Animation Cadence, Camera & Transition Grammar

### Core Cadence & Character Rigidity Rules (Empirically Verified across 18,000 Frames)
- **Strictly `30.0 fps` ON 1s**: `96.0–97.7%` of active motion changes every single frame (`ZERO` animating on 2s/3s/4s; `ZERO` global shutter motion blur).
- **Character Rigidity Rule (CRITICAL — Verified in `49`)**:
  - **ZERO lip-sync mouth flaps, ZERO periodic idle eye blinks, ZERO portrait torso breathing bob** on Tier-1 Chibi and Tier-2 Adult characters!
  - Create cinematic life via: (a) **rigid 2.5D parallax cutout drift** (`1.15×–1.35×` BG camera speed, `+8–15 px/s`), (b) **instant 1-frame expression swaps** on story beats (closed mouth → open shout, calm → wide-eyed), and (c) **pop-in Comic Speech Bubbles (`49`)**.
  - Reserve **hinged 2-bone 30fps limb puppets** strictly for **Tier-3 action silhouettes** (`52`: `4f` `easeOutQuad` arm raise `-55°→0°`; `24f` full run cycle at `~95 px/s`; `7f` blast ragdoll) and isolated prop-action hands.

### Camera Physics, 2.5D Parallax & 15 Hz Nyquist Impact Shake
- **Ken Burns Defaults (`n=55` steady shots)**: `76.4%` slow zoom-in (**median `+3.42%/s`**, default `+2.8–3.5%/s`; dramatic `+5.0–6.5%/s`; establishing street dolly `+41.4%/s` `47`; map flight `+11.7%/s` `51`), `9.1%` zoom-out (`-2.1%/s`), `14.5%` static. Median pan `20.3 px/s` (`p75: 38.8 px/s`). **Horizon roll strictly `0°`** (reserve tilt for UI cards/props and rare `19°` death-fall ECUs).
- **Curved Camera Reframes (`40`)**: Deliberate move from overview to detail (e.g., dossier photo → spiral notepad) uses symmetric **`easeInOutCubic` over `30–36f` (`1.0–1.2s`)**.
- **5-Plane Parallax Depths**: `0.00×` screen-locked HUD (gold Era pill) | `0.50×` far sky | `1.00×` mid BG | `1.15–1.35×` hero cutout | `1.45–1.80×` FG grass/leaves/OTS silhouettes (`17`, `20`, `47`).
- **Exact 15 Hz Nyquist Impact Shake (`48`, `52`)**: Alternating-sign X every frame (`(-1)^f`) + `~7.5 Hz` Y wave:
  - *Light Stamp Slam (`48`)*: Peak `10–13px`, **`11f` linear decay**.
  - *Heavy Gunshot / Explosion (`52`)*: Peak `20–26px`, **`7–10f` exponential decay (`0.84^f`)** + additive cream-white screen flash (`+70` luma peak on `f01`, `6–7f` decay) → `0.33–0.87s` solid `#000000` blackout!

### Exact UI, Graphic & Transition Motion Table
| Element / Transition | Exact Frames (`30fps`) | Easing & Measured Mechanics | Reference |
|---|---|---|---|
| **Tilted Callout Pill** | **`10f`** (`0.33s`) | **`easeOutBack(s=1.88)`** (`+11.9%` overshoot at `f05`) + linear untilt `-12.9° → -3.0°` (`-5.0°` alert) | `04`, `33`, `47` |
| **Curved White Arrow** | **`6–7f`** at `+5f` delay | **`easeOutQuad`** `stroke-dashoffset` draw-on (`25–35 px/f`), open V-chevron on last `2f` (2-pass outline, zero seam notch) | `12`, `18`, `47` |
| **Comic Speech Bubble** | **`9f`** (`0.30s`) | **`easeOutBack(s=1.91)`** (`+12.2%` overshoot) + linear untilt `-10.3° → 0.0°`; static after settle | `08`, `22`, `49` |
| **Rubber Stamp Slam** | **`3f`** slam + **`11f`** shake | **`easeInCubic`** `1.9× → 1.0×`, alpha `30% → 92%`, tilt `-13°`; triggers 15 Hz shake on landing frame `start + 2` (`f=2` 0-indexed) | `14`, `37`, `39`, `48` |
| **Red Marker `X` / Lines** | **`7f \`** + `2f` + **`5f /`** | `linear`/`easeOutQuad` `18px` round-cap `#D4281E` strokes (`\` TL→BR first, `/` TR→BL second); strikethroughs `5–6f` each (`+2f` stagger) | `36`, `48` |
| **Spinning Newspaper** | **`25f`** (`0.83s`) | Exact **`easeOutCubic`** on BOTH scale (`0.15× → 1.0×`) & CW spin (`540°–720°` → `-3.0°`); headline snaps `+3f` | `38`, `50` |
| **Map Dashed Route** | **`33f`** (`1.10s`) | **`linear`** Bezier `stroke-dashoffset` (`~36.5 px/f`) over `+11.7%/s` zoom + tracking pan; `4f` pin pop | `33`, `34`, `35`, `51` |
| **Corkboard Assembly** | `6–8f` cards / `11f` yarn | Polaroids drop `easeOutQuad` (`1.25×→1.0×`, `y -40→0`); red yarn draws `linear` pin-to-pin (`11f`/string) | `36`, `37` |
| **Cursive Dossier Note** | `~24f` / short phrase | **`linear`** left-to-right clip reveal (`~0.75 chars/f`) paired w/ `36f` `easeInOutCubic` camera push | `40` |
| **Black Chapter Card** | **`52f`** (`1.73s`) template | `6f` `#000` lead-in → **`10f` linear fade-in** → **`24f` static hold** → **`9f` linear fade-out** → `3f` `#000` tail (`6+10+24+9+3 = 52f`) → `14f` next scene fade-in | `03` |
| **Era Gold Pill** | **`7–10f`** (`0.27s`) | **`easeOutQuad`** opacity `0 → 1` (zero scale/slide); strictly `0.0×` screen-pinned | `04`, `13`, `18` |
| **Blueprint Hologram** | `1–4f` in / `14–21f` / **`4f` pop** | Pop-out: `8` radial white-on-`#4B89DC` burst ticks expand over `4f` (`easeOutQuad`) as dashed overlay vanishes | `06` |
| **VHS Rewind (`REW`)** | **`29f`** (`0.97s`) | 3 scrolling white/RGB tracking bars + scanlines + `6f` blinking `◀◀ REW` + `1–2f` reverse flashbacks → `5f` white flash | `02` |
| **Scene Transitions Mix** | `70.5%` Hard Cuts | `12.1%` Quick Dissolves (`2–3f`) \| `7.5%` Fade-to-Black (`11f` / chapters) \| `5.2%` Whip/VHS \| `4.6%` Warm Flash-Cuts (`6.5f`) | `02`, `03`, `52` |

---

## 5. Color Palettes, All 5 Lighting Grades, DOF & Optical Surface Rules

- **Global Optical Finish**: **ZERO film grain** (measured noise floor `std = 0.436`), **ZERO chromatic aberration** (except VHS `02`), and **MANDATORY heavy warm-dark radial vignette** (median corner/center luma ratio **`0.2107`** darkening corners toward `#090507`).
- **Master DOF & Background-Reuse Rule**:
  - **`0px` Blur (Razor-Sharp Vector)**: All Tier-1 Chibi interiors (`06`, `07`, `08`), wide establishing shots (`04`, `28`), cutaways (`30`), split-screens (`31`), and tabletop maps/dossiers/corkboards (`33`–`40`).
  - **`10–18px` Gaussian DOF Blur**: Mandatory behind ALL Tier-2 Adult medium/close-up portraits (`01`, `12`–`20`, `22`, `23`). **Literally reuse the exact vector wide-shot plate with `σ≈12–16px` Gaussian blur** (compare sharp `07` → blurred `12`, and sharp `28` → blurred `22`!). Blur OTS foreground shoulders `12–15px` as well.
  - **Overscan Edge-Bleed Rule (Mandatory)**: Draw all BG plates with **`>= 48px` overscan bleed on all 4 edges** (or `baseScale >= 1.05` during DOF blur / impact shake) so `ctx.filter = "blur(14px)"` and `±26px` 15 Hz camera shakes NEVER darken borders or expose black edge bars.
  - **Directional Speed Blur (`29`)**: Apply `blurX ≈ 25–30px, blurY = 0` strictly to BG architecture behind crisp moving vehicles.

### All 5 Mandatory Character Lighting Grades (Re-Grade Every Rig to Ambient Light!)
| Lighting Grade | Skin / Mask / Rim Hex Tokens | Environment & Mood Usage | Reference |
|---|---|---|---|
| **1. Warm Fire / Sunset Rim** | Skin `#EB9444` / `#B86122`; mask `#E8DEC8`; rim **`#FF7A1A` / `#F28C38`** (`3–6px` + optional `15–25px` soft outer halo); plum-to-amber sky `#3A1E32 → #B85A4A → #F2A35E` | Opening hook, sunset fields, burning buildings, pub/candlelight interiors | `01`, `18`, `21` |
| **2. Cold Night / Prison / Moonlight** | Skin mauve-grey `#9A8488` / `#5D4A52`; mask ice-blue **`#C8D4EA`** / `#98A9C7`; rim **`#8BB8F0` / `#5C82D6`** (`3–4px`); sky `#080E27 → #18254F` | Prisons, hospitals, night jungle raids, helicopter interiors, rain streets | `13`, `16`, `17`, `41` |
| **3. Neutral Overcast Daylight** | Natural warm peach `#D8A47C` / `#A47250`; mask `#DFDDD4`; **ZERO outer rim halo**; bright sky `#5B87B3` / pastel architecture | Daytime exteriors, bright clinical/domestic offices, favela/desert daylight | `14`, `22`, `28` |
| **4. Sepia & Golden Memory Flashback** | Monochrome sepia `#E8D8A8` / `#A89460` + `#211608` dark-sepia ink; either **vertical `1–2px` pale film scratches (`09`)** OR **radiant `#FFF3B8` ceiling bloom (`15`)** OR wavy memory inset (`10`) | Childhood trauma recalls, bittersweet memories, historical flashbacks | `09`, `10`, `15` |
| **5. Backlit Shadow Mask & Inferno Underlight** | **(5A)** Soft feathered dark-brown shadow covering upper `70%` of face + warm shoulder rim & glowing ember (`19`). **(5B)** Upward orange-crimson underlight on chin/nose/cheek + glowing FG grass spikes (`20`) | Mysterious villain reveals, ominous betrayal tension, inferno climaxes | `19`, `20` |

### Signature World Archetypes, Maps, Print/Tech Props & Vector FX
- **3 Tactical Map Modes**:
  - *Type A — Vintage Parchment (`33`)*: Aged `#E8D5B0` land, `#C9C2AC` ocean, `3px` brown coasts, animated `#C61D18` routes/footprints, crimson alert pill.
  - *Type B — Abstract Scalloped Flight Blobs (`34`, `51`)*: Vignetted light-grey canvas (`#E0E2E2→#848787`), ultra-simplified wavy pastel landmass blobs (sage/olive/sand), curved dashed red flight arc (`#CC251C`) to open target ring.
  - *Type C — Folded Topographic Contour Map (`35`)*: Cream paper, vertical dashed center crease, olive contour rings, silver-paperclipped Polaroids, hand-drawn red & dark-navy marker routes.
- **Modular Tabletop, Corkboard & CRT Systems**:
  - *Corkboards (`36`, `37`)*: Speckled ochre `#C99652→#3F230D` or dot-grid tan, tilted Polaroids, glossy 3D red pushpins, `4px` `#D62820` red yarn, black grunge vs red double-border stamps.
  - *Modular Dark-Wood Briefing Desk (`39`, `40`)*: Horizontal dark wood planks `#2E1E12→#170E08`, cream cardstock dossiers, solid `#0A0807` redaction bars, silver paperclips, ruled spiral notepad w/ live blue cursive (`40`).
  - *Newspapers (`38`, `50`)*: `#EFECE0` print, classic serif masthead over double rules, 2-color condensed black+crimson headline, grayscale portrait, **simplified `#8E8A82` grey bars for body text** (never tiny unreadable greeking!).
  - *Tech CRTs & TV Walls (`41`–`43`)*: Bolted dark bezel w/ horizontal scanlines & red REC dot (`41`); angled 6-CRT phosphor-green `#0B1D14` / `#6EE8A0` wireframe security blueprints (`42`); 4×3 vintage brown CRT `BREAKING NEWS` shop wall behind rounded spectator silhouettes (`43`).
- **Special Spatial Layouts**: **Comic-Panel Pullout (`05`)** (`#C9C2B3` cream gutter, `7–8px` black panel borders); **2D Underground Cutaway (`30`)** (`~38%` starry navy sky w/ concentric-halo moon over `~62%` stratified soil, vertical white dashed depth gauge, coffin); **50/50 Split-Screen (`31`)** (`8px` cream vertical divider, dark teal vs dark crimson radial BGs, tilted bottom pills).
- **Strict Vector Fire, Explosion & Weather FX Rules**:
  - **Fire (`44`) & Fireball Explosions (`45`)**: **ZERO BLACK OUTLINES!** Pure 3–4 nested flat sharp-pointed flame polygons (`#C93414 → #EE6C1B → #F6BD32 → #FFF4B2`) or 3-layer scalloped fireball clouds interleaved behind sharp dark FG silhouettes + soft blurred smoke plumes.
  - **ONLY Outlined Blast Exception (`46`)**: Towering nuclear mushroom cloud cap/stem uses a crisp **`3px` black outer rim** while inner gold/cream glow layers stay un-outlined, paired with a rolling outlined counter.
  - **Rain (`04`, `29`) & Flashlight Cones (`26`)**: Sparse `1.5–2px` translucent `#D7E4F2` streaks slanted `10–15°` (plus horizontal puddle ripples on wet streets `04`); `#FFFFFF` bulb dot + linear-gradient `#C4DEC2` (`28%→0%`) sharp triangular cones (`26`).

---

## 6. Typography, UI Hierarchy & Safe Zones

**Strict Local Font Bundling (`@font-face` Required)**: Bundle local `.woff2`/`.ttf` files (e.g. `@fontsource/*`) and declare explicit `@font-face` rules for ALL 6 font roles BEFORE calling `await document.fonts.ready`. **TRAP**: Per CSS spec, `document.fonts.check()` returns a false-positive `true` when no `@font-face` rule is declared (causing silent fallback to Georgia/system serif on headless Chromium!). Verify loaded `FontFace.status === "loaded"` AND visually confirm Blackletter/Fraktur glyphs on Chapter Cards in contact-sheet QC. **Never use one generic sans font across all roles, and NEVER add narration subtitles.**

- **CSS Fallback Stacks**: Blackletter (`"UnifrakturMaguntia", "Pirata One", "Old English Text MT", serif`) | Tracked Serif (`"Cinzel", "Playfair Display", Georgia, serif`) | Bold Sans (`"Montserrat", "Barlow Condensed", "Arial Black", sans-serif`) | Typewriter (`"Courier Prime", "Special Elite", "Courier New", monospace`) | Stencil (`"Black Ops One", Impact, sans-serif`) | Hand-Marker (`"Caveat", "Permanent Marker", cursive`).

| UI / Text Mode | Exact Font Role & Casing | Geometry, Colors, Stroke & Tilt | Placement & Safe Rules | Reference |
|---|---|---|---|---|
| **1. Black Chapter Card** | Tracked Serif (`Cinzel`, `+0.32em`, `#D4A955`) + **Blackletter** (`UnifrakturMaguntia`/`Pirata One`, Title Case, `#F7EAD1` + soft warm glow) | Solid `#000000` canvas; centered circular gold ring (`84px`, `4–5px` `#D4A955`) w/ topic emblem above `CHAPTER I` & Blackletter title | Center-locked (`x=960`), `52f` linear fade template; **omit `@borninlore` footer** | `03`, `25` |
| **2. Top-Right Era / Location Pill** | Tracked Uppercase Serif (`Cinzel`/`Playfair Display`, `~22px`, `#F5E6C8`, middot separators) | **`0°` horizontal** (NEVER tilted!), `#12100E` @ `88%` alpha, `rx=10px`, **`1.5–2px` gold `#C8A262` border** | Fixed top-right (`right: 48px, top: 44px`), `0.0×` screen-pinned; adapt text to user topic | `04`, `13`, `18` |
| **3. Tilted Callout / Context Banner** | Bold Geometric/Condensed ALL-CAPS Sans (`Montserrat`/`Barlow Condensed`, `36–40px`, `#0A0807`) + optional lowercase subtitle | `#F5F2E8` cream fill, `rx=10–12px`, **`3.5–4px` `#0A0807` border**, hard offset shadow (`+5px,+5px`), tilted **`-2°` to `-4°`**. *Alert variant (`33`)*: `#F8E8E6` fill, `#9E1B16` border & text | Top-left/bottom-left (`x ≥ 64, y ≥ 46`), `10f easeOutBack` pop-in (`47`) | `04`, `13`, `28`, `33`, `47` |
| **4. Outlined Callout + Curved Arrow** | Bold ALL-CAPS Sans (`34–40px`, `#FFFFFF` + **`5–8px` black outer stroke**, `lineJoin: round`) + smaller sentence-case subtitle | Zero box; tilted `±2°–5°`; paired w/ smooth quadratic Bezier **`6–9px` white arrow** wrapped in **`3–4px` black outline** + open V-chevron | Aimed directly at subject head/prop; draws `6–7f` at `+5f` (`47`) | `12`, `18`, `28`, `47` |
| **5A. Comic Speech Bubble (Style A)** | Bold Humanist/Geometric Sans (**sentence-case**, `32–36px`, `#0A0807`; ALL-CAPS only on screams `23`) | Capsule pill (`rx=40px`), `#FFFFFF→#E4E4E4` vertical gradient, **`4px` black border**, **long sharp straight triangular tail** (`150–240px`) | Near speaker's mouth/mic (`x: 90–1830, y: 70–960`), `9f easeOutBack` (`49`) | `08`, `22`, `23`, `49` |
| **5B. Comms Bubble (Style B)** | Same bold sentence-case sans | `#FFFFFF→#CBCBCB` vertical gradient, **NO black border on pill body** (optional thin edge on tail) | Reserved strictly for CRT video-links / radio comms | `41` |
| **6. Yellow Narrator Caption Box** | **Bold Italic ALL-CAPS Sans** (`#090807`) | **Sharp 90° corners (`rx=0px`!)**, tilted `-1°`, `#FFE75E→#C69D26` gradient, `4px` black border, hard shadow | Iconic comic punchline box (distinct from speech bubbles!) | `32` |
| **7. Print, Stencil & Hand-Marker** | Typewriter (`Courier Prime`) for dossiers/CRTs (`39`–`42`); Military Stencil (`Black Ops One`) for `DECEASED` (`39`); Cursive/Marker (`Caveat`/`Permanent Marker`) for Polaroids & notes (`37`, `40`) | **Double-border rubber stamps (`14`, `37`, `48`)**: `5px` outer + `2px` inner w/ `4px` gap, `#C61D18`/`#D4281E` @ `85–92%` alpha, tilted `-8°` to `-14°` | Keep inside `x: 64–1856, y: 46–1016` safe margins | `14`, `37`–`42`, `46`, `48` |

---

## 7. Audio, Music Ducking & Frame-Locked SFX Sync

- **Broadcast Master**: **`-14.2 LUFS`**, true peak **`-1.0 dBFS`**, `48 kHz` stereo.
- **Narration & Music Bed Ducking**: Dry-compressed intimate baritone VO sits at **`-23.0 dBFS`** median RMS; dark atmospheric music bed (tense pulse, melancholic strings, or stealth ostinato matching act mood) sits at **`-31.1 dBFS`** — an exact **`+8.1 dB` voice-to-bed delta** — swelling `+3–4 dB` cleanly during every `1.87s` Chapter Card VO silence (`03`).
- **Frame-Locked SFX Lead Rule (Empirically Measured)**:
  - **Heavy Impacts / Stamp Slams / Glass Shatters (`48`)**: Pre-trigger **`-1f` (`-33ms`)** before visual contact (`40–90 Hz` sub-bass thud `+13 to +26 dB` + crisp high-freq slap).
  - **Gunshots & Explosions (`45`, `52`)**: Pre-trigger **`-2f` (`-67ms`)** before the `1f` white screen flash (`-9 dBFS` peak crack + `20–100 Hz` boom tailing through the blackout).
  - **Whooshes & UI Pops (`47`, `49`, `50`)**: Filtered noise whoosh swells `-4f → 0f` across newspaper spin (`50`) & callout pops (`47`); crisp pop transient locks at `0f` (`+20 dB` high-freq).
  - **Tactile Loops (`02`, `06`, `40`, `51`)**: Soft pen/marker scratch locked `0f` to first/last dash on maps (`51`) & cursive notes (`40`); VHS motor/static locked across all `29f` (`02`); sci-fi pop on `4f` hologram burst (`06`).

---

## 8. Deterministic Render Recipe & Copy-Ready Code Primitives

Expose `window.__renderFrame(frame)` on a `1920x1080` Canvas/SVG page and pipe headless Puppeteer/Remotion frames to FFmpeg:
`ffmpeg -y -f rawvideo -pix_fmt rgba -s 1920x1080 -r 30 -i - -i mix.wav -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -b:a 192k -shortest out.mp4`

```javascript
// Born in Lore 1:1 Deterministic Motion, Camera, UI & Optical Primitives (1920x1080 @ 30fps on 1s)
export const FPS = 30, W = 1920, H = 1080;
export const clamp01 = (x) => (x < 0 ? 0 : x > 1 ? 1 : x);
export const lerp = (a, b, t) => a + (b - a) * t;
export const mulberry32 = (s) => () => { s |= 0; s = (s + 0x6D2B79F5) | 0; let t = Math.imul(s ^ (s >>> 15), 1 | s); t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t; return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };

// Measured Easing Curves (Section 4)
export const easeOutQuad = (t) => 1 - (1 - clamp01(t)) ** 2;
export const easeOutCubic = (t) => 1 - (1 - clamp01(t)) ** 3;                 // 25f newspaper spin (50)
export const easeInCubic = (t) => clamp01(t) ** 3;                            // 3f stamp slam (48)
export const easeInOutCubic = (t) => { t = clamp01(t); return t < 0.5 ? 4 * t ** 3 : 1 - ((-2 * t + 2) ** 3) / 2; }; // 36f reframe (40)
export const easeOutBack = (t, s = 1.90) => { t = clamp01(t); return 1 + (s + 1) * (t - 1) ** 3 + s * (t - 1) ** 2; }; // s=1.88 (+11.9% pill) / 1.91 (+12.2% bubble) (47, 49)

// Camera: Ken Burns (+3.2%/s default, 0 deg roll) + 36f curved reframe + exact 15 Hz Nyquist shake
// OVERSCAN: Draw BG plates >=48px beyond canvas edges (or baseScale >= 1.05) during shake/DOF so edges never expose black bars.
export function computeCamera({ frame, startFrame = 0, zoomPctPerSec = 3.2, panXPerSec = -16, panYPerSec = -4, baseScale = 1, shake = null, reframe = null }) {
  const dt = Math.max(0, (frame - startFrame) / FPS);
  let scale = baseScale * (1 + zoomPctPerSec / 100) ** dt, x = panXPerSec * dt, y = panYPerSec * dt;
  if (reframe && frame >= reframe.startFrame) {
    const p = easeInOutCubic((frame - reframe.startFrame) / reframe.durFrames);
    x += (reframe.dx || 0) * p; y += (reframe.dy || 0) * p; scale *= 1 + (reframe.dScale || 0) * p;
  }
  if (shake && frame >= shake.triggerFrame) {
    const sf = frame - shake.triggerFrame, dur = shake.durFrames ?? 11;
    if (sf < dur) {
      const env = shake.exponential ? (shake.decay ?? 0.84) ** sf : 1 - sf / dur;
      x += (sf % 2 === 0 ? -1 : 1) * (shake.ampX ?? 11) * env;
      y += Math.cos(sf * 1.55) * (shake.ampY ?? 10) * env;
    }
  }
  return { x, y, scale };
}

// 2.5D Parallax Plane: 0.0 HUD | 0.5 sky | 1.0 mid-BG (>=48px overscan) | 1.25 hero cutout | 1.6 FG
export function applyParallax(ctx, cam, depth = 1.0, extraDy = 0) {
  const s = 1 + (cam.scale - 1) * depth;
  ctx.translate(W / 2 + cam.x * depth, H / 2 + cam.y * depth + extraDy); ctx.scale(s, s); ctx.translate(-W / 2, -H / 2);
}

// Callout Pill (10f, s=1.88, -12.9->-3 deg) & Speech Bubble (9f, s=1.91, -10.3->0 deg)
export function getPopIn(frame, start, { dur = 10, s = 1.88, a0 = -12.9, a1 = -3.0 } = {}) {
  const f = frame - start; if (f < 0) return { visible: false, scale: 0, rad: 0 };
  const t = clamp01(f / dur);
  return { visible: true, scale: easeOutBack(t, s), rad: (lerp(a0, a1, t) * Math.PI) / 180 };
}

// Rubber Stamp Slam (3f: f=0..2, 1.9x->1.0x, alpha 0.30->0.92; trigger 11f shake on landing frame start + 2)
export function getStampSlam(frame, start, angleDeg = -13) {
  const f = frame - start; if (f < 0) return { visible: false, scale: 1.9, alpha: 0, rad: 0 };
  const t = clamp01(f / 2);
  return { visible: true, scale: lerp(1.9, 1.0, easeInCubic(t)), alpha: lerp(0.30, 0.92, t), rad: (angleDeg * Math.PI) / 180 };
}

// Spinning Newspaper (25f exact easeOutCubic: 0.15->1.0x + 720 deg CW -> -3 deg rest)
export function getNewspaperSpin(frame, start, { dur = 25, spinDeg = 720, restDeg = -3 } = {}) {
  const f = frame - start; if (f < 0) return { visible: false, scale: 0, rad: 0 };
  const p = easeOutCubic(f / dur);
  return { visible: true, scale: lerp(0.15, 1.0, p), rad: ((restDeg - spinDeg * (1 - p)) * Math.PI) / 180 };
}

// Black Chapter Card (exact 52f: 6f black [0..5] + 10f in [6..15] + 24f hold [16..39] + 9f out [40..48] + 3f black [49..51])
export function getChapterCardAlpha(frame, start) {
  const f = frame - start;
  if (f < 6 || f >= 49) return 0;
  if (f < 16) return (f - 5) / 10;
  return f < 40 ? 1 : Math.max(0, 1 - (f - 39) / 9);
}

// Animated Dashed Red Route (51) or Solid Outlined White Arrow (47: dash=[], outline="#0A0807", headSize=24)
// Draws shaft + open V-chevron in outline pass FIRST, then fill pass SECOND so outline never notches the shaft tip!
export function drawBezierRoute(ctx, p0, p1, p2, progress, { color = "#C8231D", lw = 7, dash = [16, 12], outline = null, olw = 13, headSize = 0 } = {}) {
  const tMax = clamp01(progress); if (tMax <= 0) return;
  const m = 1 - tMax, ex = m * m * p0.x + 2 * m * tMax * p1.x + tMax * tMax * p2.x, ey = m * m * p0.y + 2 * m * tMax * p1.y + tMax * tMax * p2.y;
  const ang = Math.atan2(2 * m * (p1.y - p0.y) + 2 * tMax * (p2.y - p1.y), 2 * m * (p1.x - p0.x) + 2 * tMax * (p2.x - p1.x));
  const traceShaft = () => { ctx.beginPath(); for (let i = 0; i <= 60; i++) { const t = (i / 60) * tMax, k = 1 - t; const x = k*k*p0.x + 2*k*t*p1.x + t*t*p2.x, y = k*k*p0.y + 2*k*t*p1.y + t*t*p2.y; i ? ctx.lineTo(x, y) : ctx.moveTo(x, y); } };
  const traceHead = () => { if (headSize <= 0 || tMax < 0.75) return; const hs = headSize * clamp01((tMax - 0.75) / 0.25); ctx.beginPath(); ctx.moveTo(ex - Math.cos(ang - 0.55) * hs, ey - Math.sin(ang - 0.55) * hs); ctx.lineTo(ex, ey); ctx.lineTo(ex - Math.cos(ang + 0.55) * hs, ey - Math.sin(ang + 0.55) * hs); };
  ctx.save(); ctx.lineCap = ctx.lineJoin = "round";
  if (outline) { ctx.setLineDash([]); ctx.strokeStyle = outline; ctx.lineWidth = olw; traceShaft(); ctx.stroke(); traceHead(); ctx.stroke(); }
  ctx.setLineDash(dash); ctx.strokeStyle = color; ctx.lineWidth = lw; traceShaft(); ctx.stroke();
  if (headSize > 0 && tMax >= 0.75) { ctx.setLineDash([]); traceHead(); ctx.stroke(); }
  ctx.restore();
}

// Mandatory Theatrical Vignette (verified 5% corner/center = 0.2078 vs 0.2107 target) & Impact Flash
export function drawVignette(ctx, strength = 0.84) {
  const g = ctx.createRadialGradient(W * 0.5, H * 0.48, H * 0.26, W * 0.5, H * 0.5, W * 0.55);
  g.addColorStop(0, "rgba(9,5,7,0)"); g.addColorStop(0.52, `rgba(9,5,7,${(strength * 0.30).toFixed(3)})`); g.addColorStop(1, `rgba(9,5,7,${strength.toFixed(3)})`);
  ctx.fillStyle = g; ctx.fillRect(0, 0, W, H);
}
export function drawImpactFlash(ctx, frame, trigger, decay = 7, peak = 0.68) {
  const f = frame - trigger; if (f < 0 || f >= decay) return;
  ctx.save(); ctx.globalCompositeOperation = "screen";
  ctx.fillStyle = `rgba(255,244,220,${(peak * (1 - f / decay)).toFixed(3)})`; ctx.fillRect(0, 0, W, H); ctx.restore();
}
```

---

## 9. Anti-Artifact & Quality Guardrails (10 Zero-Defect Rules)

Every rendered frame MUST pass all 10 binary checks:

1. **Zero Source Channel Leakage**: Exclude `@borninlore`, red `B` wax seals, `"GHOST · THE COMIC"` pills, and mid-roll subscribe/membership CTA modals unless the user explicitly supplies their own branding/CTA.
2. **Strictly 30fps on 1s — Zero Lip-Sync, Zero Idle Blinks, Zero Breathing Bob**: Never step animation on 2s/3s, and never add talking mouth flaps or periodic blinks to Tier-1/Tier-2 portraits (`49`). Drive life via 2.5D parallax (`1.15–1.35×`), 1-frame expression swaps, and speech bubbles.
3. **Strict Tier & Ink Segregation**: Never mix Tier-1 Chibi (`6–8px` ink, 1 crescent shadow, 2 eye glints) with Tier-2 Adult (`4–5px` outer black, **`1.2–1.8px` muted shadow-tint interior facial lines**, 3–4 hard cel planes, 1 eye glint, `11`). Never use soft airbrush gradients on faces.
4. **Master DOF Blur, Overscan Bleed + Heavy Vignette (`0.21` Ratio)**: Keep Chibi/wide/desk/map BGs at `0px` blur (`07`, `28`); apply `10–18px` Gaussian DOF blur to reused vector BGs behind ALL Tier-2 portraits (`12`, `22`); draw BG plates with **`>= 48px` overscan bleed** (or `baseScale >= 1.05`) during blur/impact shake so borders never show black bars; apply `drawVignette` (`0.21` corner ratio) to every non-title frame.
5. **Mandatory Ambient Scene Re-Grading**: Re-grade every character's skin, clothing, and white mask to match the active scene's lighting (cold prison/moonlight `13`, `16`, `17`; warm fire/sunset `01`, `18`; neutral daylight `22`; sepia flashback `09`, `15`; backlit/underlit `19`, `20`) — never leave flat peach skin or pure `#FFFFFF` masks in dark scenes.
6. **Zero Black Outlines on Fire & Explosions (Nuke Exception Only)**: Render flames (`44`) and scalloped explosions (`45`) as pure un-outlined 3–4 color vector layers. Only a nuclear mushroom cloud outer rim (`46`) gets a `3px` black stroke.
7. **Key-Side-Only Silhouette Rims & Zero-Gore Violence**: Apply `2.5–4.5px` colored rim strokes ONLY to light-facing contours of Tier-3 silhouettes (`24`–`27`, `52`) — never 360° neon glows, and never draw realistic blood/gore. Always follow major gunshot flashes (`52`) with a `0.33–0.87s` `#000000` blackout.
8. **Zero UI Mode Confusion**: Keep Horizontal Gold-Bordered Era Pills (`0°`, dark `#12100E`, serif `04`, `13`) strictly distinct from Tilted Cream Callout Banners (`rx=12`, `4px` black, `-3°`, caps `28`), Style A Speech Bubbles (`rx=40`, `4px` black, sentence-case `22`), Style B Borderless Comms Bubbles (`41`), and Sharp Yellow Narrator Boxes (`rx=0`, bold italic caps `32`). Never add narration subtitles.
9. **Exact Physics on UI & Chapter Cards**: Pop pills/bubbles with `easeOutBack(s=1.88 / 1.91)` + linear untilt (`47`, `49`); pair `3f` `easeInCubic` rubber stamps with `11f` 15 Hz shake triggered on landing frame `start + 2` (`48`); spin newspapers via `25f easeOutCubic` (`50`); never narrate over `52f` Black Chapter Cards (`03`).
10. **Mandatory Contact-Sheet Visual QC**: Run `ffmpeg -i out.mp4 -vf "fps=1,scale=480:270,tile=4x5" sheet_%02d.jpg`, inspect every sheet side-by-side against `./references/` (explicitly verifying loaded Blackletter glyphs on Chapter Cards, vignette darkness, zero edge-bleed bars, and arrow tips), and fix any defect before delivering.

---

## 10. Reference Frame Catalog (`./references/`)

> Note: Source channel watermarks (`@borninlore`, red `B` seals) and `"GHOST · THE COMIC"` text appear in these source captures — study the layout, ink, lighting, and UI geometry only, and replace/omit all channel branding per the Critical Override.

| File | Time | Category | What to Match 1:1 |
|---|---|---|---|
| `01_hero_masked_opening_title.png` | `00:01.57` | Hero Portrait / Title | Opening Adult masked portrait: faceted skull mask cel-planes, thick orange fire rim, heavy DOF burning street, serif title lockup |
| `02_vhs_rewind_transition_fx.png` | `00:14.00` | VHS Rewind FX | `29f` VHS transition: horizontal scanlines, RGB-fringed scrolling tracking bars, top-right outlined `<< REW` |
| `03_chapter_card_blackletter_template.png` | `01:02.00` | Chapter Card Master | Pure `#000000` template: centered gold emblem ring, wide-tracked gold serif `CHAPTER I`, glowing cream Blackletter title |
| `04_street_dolly_multi_ui_rain.png` | `00:24.00` | 2.5D Street + Multi-UI | Rainy street perspective, wet road reflections, screen-pinned top-right gold Era pill, tilted cream callout pill + curved arrow |
| `05_comic_panel_pullout_gutter.png` | `07:50.00` | Comic-Panel Pullout | Meta comic page layout: `#C9C2B3` cream gutter, `7–8px` solid black panel borders, cropped adjacent panels |
| `06_chibi_baby_blueprint_hologram.png` | `00:16.10` | Chibi + Hologram FX | Baby Chibi (`1:1.3`) in crisp `0px`-blur bedroom + translucent icy-blue dashed blueprint hologram overlay |
| `07_chibi_family_zero_blur_interior.png` | `00:25.53` | Chibi Cast + 0px Blur | Chibi cast (`1:2.0–2.5`, `6–8px` ink, 1 crescent shadow, 2-glint eyes, mitten hands), tilted `MUM` pill, sharp `0px`-blur living room |
| `08_chibi_speech_bubble_doorway_light.png` | `00:41.87` | Chibi Panic + Bubble A | Wide white panic sclera, doorway amber light cone, canonical Style A `4px`-bordered white pill speech bubble w/ razor tail |
| `09_chibi_sepia_flashback_scratches.png` | `03:05.07` | Chibi Sepia Flashback | Chibi childhood recall with monochrome warm sepia grade + vertical `1–2px` pale film-scratch lines |
| `10_dual_tier_adult_chibi_memory_inset.png` | `05:31.23` | Dual-Tier Contrast | Grief-tinted Tier-2 Adult portrait beside tilted wavy-bordered sepia Tier-1 Chibi memory inset |
| `11_adult_portrait_cel_shading_master.png` | `01:01.00` | Adult Cel-Shading Master | Unobstructed Adult anatomy: 3–4 hard cel planes split down nose, `4–5px` outer / `1.5px` shadow-tint inner ink, buzzcut stipple |
| `12_adult_dof_bg_reuse_callout_arrow.png` | `01:15.40` | DOF Reuse + Arrow | Exact `07` living room reused with heavy `σ≈14px` Gaussian DOF blur behind crisp Tier-2 Adult + white outlined label & curved arrow |
| `13_adult_cold_prison_dual_badges.png` | `02:49.00` | Cold Grade + Dual HUD | Lighting Grade 2 (cold mauve-grey skin), dark neck-collar band, tilted top-left location card + horizontal top-right gold Era pill |
| `14_adult_female_dossier_red_stamp.png` | `04:06.53` | Female Rig + Stamp | Female Tier-2 facial construction (brows, lashes, two-tone lips), manila dossier, Post-it, translucent double-border red `NOT CLEARED` stamp |
| `15_adult_golden_sepia_memory_bloom.png` | `05:46.83` | Golden-Sepia Flashback | Lighting Grade 4: radiant `#FFF3B8` ceiling bloom, monochrome warm sepia cel-shading, `#211608` dark-sepia outlines, heavy BG blur |
| `16_adult_skull_facepaint_ecu_dynamic.png` | `06:32.97` | Skull Face-Paint ECU | Ambient ice-blue tinted paint (`#C8D4EA`, never `#FFFFFF`), 7-spoke eye sockets w/ sharp glowing amber eyes inside, `1.5px` shadow creases |
| `17_adult_moonlight_tactical_3plane.png` | `07:20.27` | Moonlight 3-Plane | 3-plane parallax (sharp FG palm leaves / crisp `X`-stitch MOLLE vest w/ `#8BB8F0` rim / blurred villa) |
| `18_adult_mw2_goggles_sunset_rim.png` | `07:57.00` | Sunset Rim + Goggles | Lighting Grade 1: warm orange rim + soft halo, semi-translucent orange goggles showing eyes underneath, top-right Era pill & arrow |
| `19_adult_backlit_villain_ucp_camo.png` | `00:12.87` | Backlit Shadow + Camo | Lighting Grade 5A: feathered dark upper-face shadow wash, amber rim, glowing cigar, square-pixel UCP camo & crisp name tapes |
| `20_adult_fire_underlit_fg_grass.png` | `09:44.60` | Inferno Underlighting | Lighting Grade 5B: upward orange-crimson inferno face lighting + sharp foreground spiky grass silhouette strip |
| `21_adult_fullbody_proportions_action.png` | `09:05.00` | Full-Body Proportions | Exact `1:6.5–7.0` full-body Tier-2 vector proportions, `2.5–3px` wide-shot lines, sunset meadow treeline & helicopter |
| `22_adult_neutral_daylight_rio_dof.png` | `08:20.60` | Daylight DOF + Bubble A | Lighting Grade 3 (neutral daylight, zero rim halo), exact `28` favela heavily DOF-blurred, Style A black-bordered speech bubble |
| `23_adult_climax_goggle_reflection_scream.png` | `09:25.00` | Climax Reflection ECU | Extreme climax detail: threat silhouette reflected inside BOTH translucent orange goggle lenses + bold `NO!` bubble |
| `24_silhouette_spotlight_cone_amber_rim.png` | `02:51.80` | Silhouette + Spotlight | Tier-3 pure-black silhouette w/ key-side-only `3px` amber rim stroke + hard translucent spotlight cone & elliptical floor pool |
| `25_silhouette_rebirth_glowing_eyes_gothic.png` | `06:50.00` | Fire Silhouette + Gothic | Heroic `#050403` silhouette w/ `#F2791D` fire rim, piercing amber eyes, heavy burning bokeh, tracked Blackletter title |
| `26_silhouette_night_raid_flashlight_cones.png` | `07:21.10` | Night Raid Silhouettes | Tactical silhouettes w/ electric-blue `#83A8F2` moon rim + volumetric translucent `#C4DEC2` triangular flashlight cones |
| `27_hybrid_silhouette_color_firefight.png` | `09:35.10` | Hybrid Tier Action | Anonymous enemies as Tier-3 black silhouettes (L) sharing frame with full-color Tier-2 heroes (R) + un-outlined blast + dual callouts |
| `28_establishing_sharp_favela_location_pill.png` | `08:15.00` | Sharp Wide + Pill | Razor-sharp `0px`-blur dense vector establishing wide (exact plate blurred in `22`) + tilted cream location pill + `LZ` arrow |
| `29_vehicle_speed_blur_rain_chase.png` | `05:12.77` | Speed-Blur + Rain FX | Horizontal directional motion blur (`blurX`) on BG buildings behind crisp black vehicle, cyan-rimmed driver & diagonal rain streaks |
| `30_underground_cutaway_soil_strata.png` | `03:38.00` | Underground Cutaway | 2D cross-section: `38%` starry sky + concentric-halo moon over `62%` stratified soil, vertical white dashed depth gauge & coffin |
| `31_split_screen_5050_comparison.png` | `04:23.00` | 50/50 Split-Screen | Symmetrical comparison split by crisp `8px` cream vertical divider over dark teal vs dark crimson radial BGs + tilted bottom pills |
| `32_yellow_narrator_box_cracked_mirror.png` | `06:36.10` | Yellow Narrator Box | Sharp-cornered (`rx=0`) golden-yellow gradient comic narrator box in bold italic ALL-CAPS + cracked beveled mirror reflection |
| `33_map_typeA_parchment_alert_pill.png` | `02:02.60` | Map Type A + Alert Pill | Vintage parchment map (`#E8D5B0`/`#C9C2AC`), animated crimson border routes, and blush-pink/crimson `NOW: TERRORISTS` alert pill |
| `34_map_typeB_abstract_flight_blobs.png` | `04:40.00` | Map Type B Flight Blobs | Ultra-simplified scalloped pastel landmass blobs on vignetted light-grey canvas + curved dashed red flight arc to target ring |
| `35_map_folded_tactical_polaroids.png` | `08:50.00` | Folded Tactical Map | Cream contour map w/ vertical dashed center fold, silver-paperclipped Polaroids, and hand-drawn red/navy 50/50 split routes |
| `36_corkboard_factory_faceless_icons.png` | `02:57.00` | Tier-4 Corkboard Board | 3-column dashed corkboard infographic featuring Tier-4 faceless mugshot Polaroids, thick red marker Xs, tickets & red yarn |
| `37_corkboard_investigation_stamps_yarn.png` | `05:41.23` | Investigation Corkboard | Speckled ochre corkboard, glossy 3D red pushpins, `4px` red yarn web, black grunge `DECEASED` vs red `SUSPECT` double-border stamps |
| `38_newspaper_settled_frontpage.png` | `05:44.47` | Settled Newspaper | Vintage `#EFECE0` front page tilted `-2.5°`: serif masthead, double rules, black+red headline, grayscale portrait, grey greeking bars |
| `39_dossier_mod_record_dogtags_desk.png` | `06:47.30` | MOD Dossier + Wood Desk | Modular dark-wood plank desk, cream cardstock personnel record, paperclipped dog tags, crimson stencil `DECEASED` stamp |
| `40_dossier_cursive_notepad_redactions.png` | `08:13.00` | Manila Dossier + Cursive | Tabbed manila file, typewriter fields, solid black redaction bars, spiral lined notepad w/ live blue cursive writing reveal |
| `41_tech_secure_link_crt_bubbleB.png` | `08:30.37` | CRT + Bubble Style B | Cool cyan-rimmed portrait + bolted `SECURE LINK` CRT scanline monitor + **Style B borderless white-to-grey gradient comms bubble** |
| `42_tech_green_wireframe_blueprints.png` | `08:36.47` | Green Wireframe CRTs | Angled 6-CRT phosphor-green (`#0B1D14`/`#6EE8A0`) security console with wireframe floorplans, keyhole icons & glowing LEDs |
| `43_tech_tv_wall_breaking_news.png` | `09:52.30` | 12-CRT TV Shop Wall | 4×3 grid of vintage brown 2-dial CRTs w/ scanlines & red `BREAKING NEWS` lower-thirds watched by 4 dark FG silhouettes |
| `44_fx_zero_outline_fire_house.png` | `06:44.13` | Zero-Outline Vector Fire | Proof of **zero-black-outline 4-layer geometric flames** (`#C93414→#EE6C1B→#F6BD32→#FFF4B2`) + jagged translucent shattered glass |
| `45_fx_zero_outline_explosions_palms.png` | `07:23.30` | Zero-Outline Explosions | Proof of **zero-black-outline 3-layer scalloped fireball blasts** interleaved behind sharp dark palm silhouettes + flying spark streaks |
| `46_fx_nuke_outlined_cap_rolling_counter.png` | `09:51.00` | Outlined Nuke Exception | Only outlined blast exception (`3px` black outer cap/stem, un-outlined inner glow) + tilted pill + bold outlined rolling counter |
| `47_timing_callout_dolly_arrow.jpg` | `00:21.57–00:21.93` | **Timing Strip** | `1f` (`30fps`), `4×3`: `+41.4%/s` dolly + screen-pinned gold pill + `10f easeOutBack` callout untilt + `+5f` curved arrow draw-on |
| `48_timing_stamp_slam_red_x.jpg` | `02:06.47–02:06.93` | **Timing Strip** | `1f` (`30fps`), `5×3`: `7f` red `\` (TL→BR) + **`3f easeInCubic` stamp slam** + **`11f` 15 Hz Nyquist shake** + `5f` `/` (TR→BL) + strikethroughs |
| `49_timing_speech_bubble_rigidity.jpg` | `02:13.57–02:13.93` | **Timing Strip** | `1f` (`30fps`), `4×3`: `9f easeOutBack` speech bubble untilt + proves **zero lip-sync / zero blink** rigid Tier-2 portraits |
| `50_timing_newspaper_spin_in.jpg` | `05:41.53–05:42.47` | **Timing Strip** | `2f` (`15fps`), `5×3`: corkboard cut → **`25f` exact `easeOutCubic` spinning newspaper** (`0.15×→1.0×`, `720° CW` → `-3.0°`) |
| `51_timing_map_route_drawon.jpg` | `04:38.73–04:39.67` | **Timing Strip** | `2f` (`15fps`), `5×3`: simultaneous `+11.7%/s` zoom + `-299 px/s` pan + steady `33f` linear curved dashed red Bezier route |
| `52_timing_silhouette_gunshot_flash.jpg` | `09:20.80–09:21.27` | **Timing Strip** | `1f` (`30fps`), `5×3`: Tier-3 silhouette `4f` arm raise → `1f` `+71.6` luma muzzle/screen flash + `7f` decay & 15 Hz shake → blackout |
