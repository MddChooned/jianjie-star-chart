### Jianjie Star Chart · 见界总星图

<sub>[简体中文](./README.md) | **English** · Live Demo: [English](https://mddchooned.github.io/jianjie-star-chart/?lang=en) / [简体中文](https://mddchooned.github.io/jianjie-star-chart/)</sub>

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen.svg)](https://mddchooned.github.io/jianjie-star-chart/?lang=en)

> <sub>*A zero-dependency, single-file interactive Chinese archaeoastronomy planisphere workbench, reconstructed 1:1 from the 1634 Ming Chongzhen Jianjie Zongxingtu (Vatican Apostolic Library copy) with ~28,000-year precision precession, realistic celestial motion, and custom star-pattern reconstruction.*</sub>

<p align="center">
  <img src="./docs/showcase-fullscreen-canglong-banner.png" alt="Jianjie Star Chart — Immersive Fullscreen Mode & Ancient Azure Dragon Reconstruction" width="100%" />
</p>
<p align="center">
  <sub>Immersive Fullscreen: 1634 <i>Jianjie Zongxingtu</i> in Night Theme · Ancient Eastern Azure Dragon (Year 0 / 1 BCE) reconstruction</sub>
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/showcase-workbench-standard-en.png" alt="Jianjie Star Chart — Standard Theme (English Workbench UI)" width="100%" /><br />
      <sub>Standard Theme · English Workbench UI (Precession, Search &amp; Horizon)</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/showcase-workbench-traditional-zh.png" alt="见界总星图 · 古典模式（简体中文工作界面）" width="100%" /><br />
      <sub>Traditional Theme · Simplified Chinese UI (1634 Asterisms &amp; Scenes)</sub>
    </td>
  </tr>
</table>

---

#### Key Features

- **1:1 Vector Reconstruction (1634)**: 1,379 stars, 819 asterism lines, 339 labels, 28 Mansions *gu-du* ticks, and southern circumpolar supplements, with switchable dot-glow & 1634 starburst glyphs.
- **28,000-Year Precession Engine**: Vondrák (2011) precession (`26,000 BCE – 2026 CE`) + Hipparcos 3D proper motion, including animated *Zui–Shen Inversion* (`觜参易位`).
- **Celestial Motion & Immersive Fullscreen**: Annual revolution (`5d/s` default), diurnal rotation, custom lat/lon horizons, twilight/heliacal visibility, plus Fullscreen Mode (`F`) & interactive guide (`H`).
- **Custom Star-Pattern Workbench**: Toggleable Jiuzhou Fenye, Four Symbols & Western Zodiac overlays, manual star-connecting, collective/per-line custom styling (color palette, width, glow), built-in Azure Dragon scene, and JSON import/export.
- **Zero-Dependency Bilingual Single File**: Built-in `EN / 中文` switcher (`?lang=en`), 5 themes + transparent overlay modes (with Night text opacity), and SVG / 4K PNG export—runs offline from a single `index.html`.
- ***Shanhaijing* (`《山海经》`) 3D Sandbox Companion**: Includes transparent map-overlay themes and a bridge interface designed to pair with the upcoming open-source *Shanhaijing* 3D geographic sandbox.

---

#### Quick Start

Open `index.html` directly in any modern browser to run offline, or serve locally:

```bash
python3 -m http.server 8000
```

---

#### License & Commercial Licensing

Licensed under **GNU AGPL-3.0** ([LICENSE](./LICENSE)):

- **Free for Commercial Use When Open Source**: Free to use, modify, and use commercially under AGPL-3.0; modified deployments (including web/SaaS services, Section 13) must preserve notices and release complete derivative source code under AGPL-3.0.
- **Closed-Source Commercial License**: To embed without disclosing derivative source code, contact [@MddChooned](https://github.com/MddChooned) or open an Issue.

---

#### Credits & Attribution

- **Author**: [@MddChooned](https://github.com/MddChooned) · **AI-Assisted Development**: Gemini 4 Carbon, Gemini 4 Neon
- **Historical Source**: 1634 Ming *Jianjie Zongxingtu* (Xu Guangqi & Johann Adam Schall von Bell; Vatican Apostolic Library, public domain). Contains only original vectorized data and code—no third-party scan imagery.
