## Jianjie Star Chart · 见界总星图

<sub>[简体中文](./README.md) | **English**</sub>

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen.svg)](https://mddchooned.github.io/jianjie-star-chart/?lang=en)

- **Live Demo (English)**: https://mddchooned.github.io/jianjie-star-chart/?lang=en
- **在线体验 (简体中文)**: https://mddchooned.github.io/jianjie-star-chart/

A **zero-dependency, pure client-side interactive Chinese archaeoastronomy planisphere & star chart workbench**, reconstructed 1:1 from the 1634 Ming Chongzhen *Jianjie Zongxingtu* (《见界总星图》, compiled under Xu Guangqi and Johann Adam Schall von Bell; Vatican Apostolic Library copy). It integrates faithful vector restoration, multi-millennium precision precession, real celestial apparent motion, observer horizon/terrain skylines, and interactive star-pattern reconstruction in a single HTML application.

<p align="center">
  <img src="./docs/showcase-fullscreen-canglong-banner.png" alt="Jianjie Star Chart — Immersive Fullscreen Mode & Ancient Azure Dragon (Canglong) Reconstruction" width="100%" />
</p>
<p align="center">
  <sub>Immersive Fullscreen Mode: 1634 Ming <i>Jianjie Zongxingtu</i> in Night Theme · Ancient Eastern Azure Dragon (Year 0 / 1 BCE · Seven Mansions Jiao–Ji + Arcturus &amp; Sheti) reconstructed in Antique Gold (<code>#c4a674</code>, 45% luminous glow)</sub>
</p>

<details>
<summary>Expand: Full-Disc Live Annual Revolution Fullscreen View (with Complete Jiuzhou Fenye Outer Ring)</summary>
<br />
<p align="center">
  <img src="./docs/showcase-fullscreen-canglong.png" alt="Jianjie Star Chart — Full-Disc Live Fullscreen Playback" width="82%" />
</p>
</details>

---

### License & Commercial Licensing

This project is released under the **GNU Affero General Public License v3.0 (GNU AGPL-3.0)** (see [LICENSE](./LICENSE) for the full text). To make the usage boundaries crystal clear:

- **Free for Commercial Use When Kept Open Source (AGPL-3.0)**: Individuals, academic institutions, and commercial organizations may use, modify, redistribute, and **commercially use this project completely free of charge**, provided all **GNU AGPL-3.0** terms are satisfied.
  - Core obligation: If you modify this project or integrate it into a product or service—**including network/web deployments such as websites, SaaS platforms, or mini-programs** (AGPL-3.0 Section 13)—you must preserve the original copyright and license notices and **publicly release the complete corresponding source code of your modified/derivative work under the same GNU AGPL-3.0 license**.
- **Commercial License Required for Closed-Source Use**: If you wish to embed or distribute this project in a **closed-source commercial product, proprietary service, or private paid platform without disclosing your derivative source code** (waiving AGPL-3.0 copyleft obligations), please contact the author (GitHub: [@MddChooned](https://github.com/MddChooned) or via repository Issues) to obtain a separate **commercial license**.

```text
Jianjie Star Chart (见界总星图)
Copyright (C) 2026 MddChooned

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```

---

### Key Features

1. **1:1 Vector Reconstruction of the 1634 *Jianjie Zongxingtu***
   - Digitally reconstructs **1,379 stars**, **819 asterism connecting lines**, **339 simplified Chinese star/asterism labels**, the **Twenty-Eight Mansions** (*Ershiba Xiu*) in traditional *gu-du* divisions, the Twelve Palaces outer ring, and the Milky Way (*Tianhan*), with optional supplementary rendering of the 23 Chongzhen southern circumpolar asterisms and southern Milky Way.
   - Switchable star glyph styles: **clean dot-glow** (default) and **1634 woodblock multi-point starburst**.

2. **Multi-Millennium Precision Precession Engine (~28,000-Year Span)**
   - Powered by the **Vondrák (2011) long-term precession model**, spanning **26,000 BCE to 2026 CE** (covering a complete 25,772-year Great Precession cycle) via continuous slider or epoch presets, combined with **Hipparcos 3D proper motion corrections**.
   - Visualizes the 26,000-year north celestial pole migration track, the 1628 original southern visibility horizon arc, and an animated **"Zui–Shen Inversion" (`觜参易位`)** demonstration.

3. **True Celestial Apparent Motion, Immersive Fullscreen & Field Archaeoastronomy**
   - Simulates **annual revolution** (default `5d/s`, seasonal Big Dipper rotation & solar motion along the ecliptic), **diurnal rotation** (rising east → culminating south → setting west), and real-time local sky synchronization.
   - Built-in **Immersive Fullscreen Mode** (`⛶ Fullscreen` or shortcut `F`) with an interactive **Guide & Settings Overlay** (`H`) to configure fullscreen manual rotation, zoom lock, auto-play, and constant star brightness, paired with an auto-fading floating control bar.
   - Supports **custom latitude/longitude observer horizons**, below-horizon shading masks, and **360° real DEM mountain skylines** (gracefully falls back to an ideal 0° astronomical horizon on static hosts such as GitHub Pages without a local DEM backend).
   - Built-in **twilight, atmospheric extinction, and heliacal rising/setting filters**, limiting magnitude slider, and historical solstice timekeeping presets.

4. **Multi-Layer Cross-Cultural Overlays & Custom Star-Pattern Workbench**
   - Three orientation modes: **Top-Down Field Allocation** (West-left / East-right), **Original 1634 Sky-Up** (East-left / West-right), and **North-Facing Sky-Up**.
   - Toggleable **Jiuzhou Fenye** (Nine Provinces celestial-terrestrial field allocation ring based on the *Suzhou Stone Star Chart* / *Book of Jin*), **Four Symbols** (*Azure Dragon, Vermilion Bird, White Tiger, Black Tortoise*), and **Western Ecliptic Zodiac**.
   - Interactive **manual star-connecting tool** with spherical great-circle angular distance labels (°), collapsible scene-grouped line management (adaptive downward-expanding panel), built-in **Ancient Azure Dragon (Year 0 / 1 BCE)** reconstruction, one-click custom sky scene saving, and **JSON export / import**.
   - **Collective Scene Line Styling & Custom Color Palette**: batch-adjust color (default Antique Gold `#c4a674`), stroke width, and luminous glow intensity (default `45%`) per scene group, pick custom colors via native color picker or Hex code, persist up to 12 custom favorite swatches (right-click to remove), or click any individual chain's color dot to build multi-color scenes.

5. **One-Click Chinese / English UI Toggle, Publication-Grade Themes & Zero-Dependency Execution**
   - Built-in **one-click `EN / 中文` interface toggle** (with `?lang=en` direct link and English/Pinyin star search), preserving the authentic 1634 Ming woodblock calligraphy on the sky disc while translating all panels, readouts, scenes, and tooltips.
   - Five curated themes (**Standard, Traditional, Modern, Paper academic line-art, Night**) plus **true transparent backgrounds**, featuring a dedicated **Night-Mode Chinese Text Opacity** slider, collapsible top-left title & bottom-left star-info cards, and high-resolution **SVG** / **4K PNG** export.
   - Pure **single-file, zero-dependency** client-side web app (with embedded bilingual switcher)—download `index.html` alone to run offline in any modern browser, or deploy effortlessly to **GitHub Pages / Cloudflare Pages / Vercel**.

6. **Companion Integration with the *Shanhaijing* (`《山海经》`) 3D Geographic Sandbox**
   - Features transparent map-overlay themes (transparent dark/light ink), top-down field-allocation alignment, and a same-origin overlay bridge interface designed to pair seamlessly with the *Shanhaijing* 3D geographic sandbox for joint astronomical field-allocation and paleogeographic analysis.
   - The companion open-source ***Shanhaijing* repository** will be published separately; its repository link and integration guide will be added here upon release.

---

### Quick Start

Open `index.html` directly in any modern browser (Chrome, Safari, Edge, or Firefox) to run offline.

Alternatively, launch a lightweight local static server (recommended):

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

---

### Contributors & Credits

- **Author / Creator**: [@MddChooned](https://github.com/MddChooned)
- **AI-Assisted Development**: **Gemini 4 Carbon** & **Gemini 4 Neon** (collaborated on code implementation, astrometric computation, and interactive visualization)

---

### Historical Attribution

- The historical star catalog underlying this reconstruction is derived from the 1634 Ming Chongzhen *Jianjie Zongxingtu* (《见界总星图》), compiled under Xu Guangqi and Johann Adam Schall von Bell and preserved in the Vatican Apostolic Library (public-domain historical work).
- This repository contains only the author's original vectorized data reconstruction, astrometric computation, and interactive visualization source code; no restricted third-party institutional scan images are included.
