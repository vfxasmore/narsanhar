# नरसंहार (NARSANHAR) — Part I (Episode 01)
### 3D Animated Short Film • Pre-Production & Production OS

> **Locked Duration:** 4 Min 54 Sec • **Aspect Ratio:** 2.39:1 Anamorphic (`3840×1606`) • **Scope:** 117 Shots / 147 Boards • **Target Lock:** 01 March 2027

**Co-Directors & Authors:**
- **Aayush More** (245001)
- **Ashish Thete** (245015)

---

## Live Links (GitHub Pages)
- **Pre-Production Master Showcase:** [https://vfxasmore.github.io/narsanhar/](https://vfxasmore.github.io/narsanhar/)
- **Unified Studio OS v2.6 (Live Production):** [https://vfxasmore.github.io/narsanhar/studio/](https://vfxasmore.github.io/narsanhar/studio/)
- **Live Demo Edition (2nd-Account Demo Sheet):** [https://vfxasmore.github.io/narsanhar/demo/](https://vfxasmore.github.io/narsanhar/demo/)

---

## Project Overview
**Logline:**  
*When a battlefield explosion damages combat android Unit-07, it triggers memories of an impoverished office worker tricked into a sinister medical trial—revealing that the nation's celebrated war machines are powered by living human brains.*

## Production Pipeline
- **3D & Rendering:** Blender 5.2.4 LTS (Cycles, `AgX`, Cycles Texture Cache)
- **Characters & Cloth:** UE MetaHumans (via Alpha Human Studio) + **Marvelous Designer** (`.abc` caches)
- **Motion Capture:** RGB Body Mocap (Humans + Unit-07) + UE Markerless Facial Mocap
- **EXR Output Spec:** Multilayer ZIP EXR — **16-bit Half Float** (RGBA + Light Groups) & **32-bit Full Float** (Cryptomatte, Mist/Z, Vector)
- **Compositing & Finishing:** Nuke (Rolling Light AOV Comp) → Edit & VFXASM Sound Mix → DaVinci Resolve Grade

---

## Repository Structure
```text
├── index.html                        # Public Pre-Production Showcase (41 spreads + 163 moodboards)
├── studio/
│   └── index.html                    # Unified Studio OS v2.6 (Live Co-Director Google Sheet Auto-Sync)
├── demo/
│   └── index.html                    # Live Demo Edition (Connected to Separate Demo Google Sheet)
├── assets/                           # Character turnarounds, concept art, 17 storyboard sheets, 163 moodboard refs
├── .nojekyll                         # Direct static serving on GitHub Pages
└── README.md
```
