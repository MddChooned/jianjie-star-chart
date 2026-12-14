### 见界总星图 · Jianjie Star Chart

<sub>**简体中文** | [English](./README.en.md) · 在线体验：[简体中文版](https://mddchooned.github.io/jianjie-star-chart/) / [English Demo](https://mddchooned.github.io/jianjie-star-chart/?lang=en)</sub>

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen.svg)](https://mddchooned.github.io/jianjie-star-chart/)

基于明崇祯七年（1634）梵蒂冈藏本《见界总星图》打造的**零依赖、单文件交互式中国古天文星盘工作台**，集 1:1 简体矢量化复原、近三万年岁差推演、真实天球视运动与星象连线复原于一体。

<p align="center">
  <img src="./docs/showcase-fullscreen-canglong-banner.png" alt="见界总星图 · 沉浸全屏模式与古代苍龙七宿复原" width="100%" />
</p>
<p align="center">
  <sub>沉浸全屏实拍：1634《见界总星图》夜间模式 · 公元0年（前1年）东方苍龙七宿古金砂连线复原</sub>
</p>

<details>
<summary><sub>展开查看：全盘全屏实时公转模式实拍</sub></summary>
<br />
<p align="center">
  <img src="./docs/showcase-fullscreen-canglong.png" alt="见界总星图 · 全盘全屏实时公转实拍" width="82%" />
</p>
</details>

---

#### 核心特性

- **1634 1:1 矢量复原**：重构 1,379 颗星体、819 条星官连线、339 组简体星名、二十八宿古度与近南极补星，支持圆点光晕 / 1634 原刻星芒切换。
- **近三万年岁差引擎**：内置 Vondrák (2011) 长期岁差模型（前 26000 年 – 今 2026 年）与 Hipparcos 三维恒星自行，含「觜参易位」动态演示。
- **真实视运动与沉浸全屏**：支持周年公转（默认 5天/秒）、周日自转、任意经纬度地平线与晨昏偕日消光；支持沉浸全屏（`F`）与交互引导设置（`H`）。
- **自定义星象与样式工作台**：支持九州分野 / 四灵 / 十二星座叠层、手动连线、场景分组样式（自定义色板 / 线宽 / 光影 / 单条改色）、内置苍龙七宿复原与 JSON 导出导入。
- **单文件双语离线运行**：内置 `EN / 中文` 一键切换、五大主题 + 透明底（含暗夜汉字透明度）及 SVG / 4K PNG 导出，单文件 `index.html` 即可离线运行。
- **《山海经》三维沙盘联动**：内置透明叠图与同源桥接接口，可与后续开源的《山海经》三维地理沙盘配合使用。

---

#### 快速使用

直接用现代浏览器打开 `index.html` 即可离线使用，或通过本地静态服务访问：

```bash
python3 -m http.server 8000
```

---

#### 开源协议与商业授权

本项目采用 **GNU AGPL-3.0** 协议开源（[LICENSE](./LICENSE)）：

- **遵守 AGPL-3.0 开源即免费（含免费商用）**：任何个人或商业机构均可免费使用、修改与商用；若修改或对外提供网页 / SaaS 等网络服务（AGPL-3.0 第 13 条），须保留版权声明并以相同 AGPL-3.0 协议公开完整衍生源码。
- **闭源商用需另行授权**：如希望集成至闭源商业产品且不公开衍生源码，请联系 [@MddChooned](https://github.com/MddChooned) 或通过 Issues 洽谈商业授权。

---

#### 致谢与史料说明

- **作者**：[@MddChooned](https://github.com/MddChooned) · **AI 协作开发**：Gemini 4 Carbon、Gemini 4 Neon
- **史料底本**：明崇祯七年（1634）徐光启、汤若望等编绘之梵蒂冈宗座图书馆藏本《见界总星图》（公有领域古籍）；本仓库仅含独立矢量化数据与程序代码，不含第三方受限扫描影像。
