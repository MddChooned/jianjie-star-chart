## 见界总星图 · Jianjie Star Chart

<sub>**简体中文** | [English](./README.en.md)</sub>

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](./LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen.svg)](https://mddchooned.github.io/jianjie-star-chart/)

- **在线体验（简体中文）**：https://mddchooned.github.io/jianjie-star-chart/
- **Live Demo (English)**：https://mddchooned.github.io/jianjie-star-chart/?lang=en

基于明崇祯七年（1634）徐光启、汤若望等编绘之梵蒂冈藏本《见界总星图》打造的**零外部依赖、纯前端交互式中国古天文星盘工作台**，集 1:1 简体矢量化复原、近三万年严密岁差推演、真实天球视运动、观测点地平天际线与星象连线复原于一体。

> <sub>**Jianjie Star Chart** is a zero-dependency, browser-based interactive Chinese archaeoastronomy planisphere & star chart engine reconstructed 1:1 from the 1634 Ming Chongzhen *Jianjie Zongxingtu* (Vatican Apostolic Library copy), featuring multi-millennium Vondrák (2011) precession, Hipparcos 3D proper motion, horizon/terrain skylines, twilight & heliacal visibility simulation, and custom star-pattern reconstruction.</sub>

<p align="center">
  <img src="./docs/showcase-fullscreen-canglong-banner.png" alt="见界总星图 · 沉浸全屏模式与古代苍龙七宿复原（古金砂 #c4a674 · 45% 光影）" width="100%" />
</p>
<p align="center">
  <sub>沉浸全屏模式实拍：明崇祯七年（1634）《见界总星图》夜间模式 · 公元0年（前1年）东方苍龙七宿（角·亢·氐·房·心·尾·箕 + 大角摄提·阵车天辐）古金砂连线复原</sub>
</p>

<details>
<summary>点击展开查看：全盘全屏实时公转模式实拍（含完整九州分野外环）</summary>
<br />
<p align="center">
  <img src="./docs/showcase-fullscreen-canglong.png" alt="见界总星图 · 全盘全屏实时公转实拍" width="82%" />
</p>
</details>

---

### 开源协议与商业授权 · License

本项目采用 **GNU Affero General Public License v3.0（GNU AGPL-3.0）** 开源发布，完整协议条款见 [LICENSE](./LICENSE)。为便于清晰区分使用边界，特作如下说明：

- **遵守 AGPL-3.0 开源即免费（含免费商用）**：无论个人、科研教学机构还是商业公司，只要严格遵守 **GNU AGPL-3.0** 协议，即可**完全免费**使用、修改、分发，并**免费用于商业用途**。
  - 核心义务：如果您修改了本项目，或将其集成至自身产品对外提供服务（**包括但不限于**网页、SaaS 平台、小程序及任何网络交互服务，见 AGPL-3.0 第 13 条），您必须保留原版权与协议声明，并**以相同的 GNU AGPL-3.0 协议向用户公开完整对应的衍生源代码**。
- **不愿开源的闭源商用需另行获取商业授权**：如果您希望将本项目集成至**闭源商业软件、私有付费平台或专有商业产品**中，且**不希望公开您自身的衍生源代码**（豁免 AGPL-3.0 的强传染开源义务），请联系作者（GitHub: [@MddChooned](https://github.com/MddChooned) 或通过本仓库 Issues）洽谈单独的**商业授权**。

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

### 核心特性 · Features

1. **1634《见界总星图》1:1 简体矢量化复原**
   - 完整重构 **1,379 颗星体**、**819 条星官连线**、**339 组简体星官标注**、二十八宿古度刻度、十二宫外环与天汉银河，并支持补绘崇祯近南极 23 星官与南天汉。
   - 支持 **圆点光晕星**（默认）与 **1634 原刻木版多角星芒** 双样式一键切换。

2. **跨近三万年严密历元岁差引擎**
   - 内置 **Vondrák (2011) 长期岁差模型**，界面支持 **公元前 26000 年至公元 2026 年**（跨越完整 25,772 年大岁差周期）连续滑块与一键历元跳转，叠加 **Hipparcos 三维恒星自行修正**。
   - 内置 2.6 万年北极岁差极移轨、1628 原图南见界参考弧以及 **「觜参易位」** 动态演示。

3. **真实天球视运动、沉浸全屏观星与观象实测**
   - 支持 **周年四季公转**（默认 `5天/秒`，斗柄流转与黄道太阳）、**周日昼夜自转**（东升→南中→西落）与实时本地星空同步。
   - 内置 **沉浸全屏观星模式**（右下角 `⛶ 全屏` 或快捷键 `F`）与 **交互引导设置页**（快捷键 `H`），可独立开关并调节全屏下的手动旋转、缩放锁定、自动播放与全屏恒亮星点，并配有自动隐淡底部悬浮快捷胶囊。
   - 支持 **任意经纬度观测点地平线**、地下暗化遮罩及 **360° 真实 DEM 群山天际线**（在 GitHub Pages 等纯静态环境下无本地 DEM 服务时自动降级为理想球面 0° 真地平）。
   - 内置 **晨昏蒙影、地平消光与偕日升 / 偕日落筛选**、极限星等滑块及历史二至授时预演场景。

4. **多层中西星图对照与自定义星象工作台**
   - 支持 **俯视分野（酉左卯东）**、**原图仰视（卯左酉右）** 与 **面北仰视** 三视角切换。
   - 可按需叠合 **九州分野外环**（《苏州石刻天文图》/《晋书》十二次体系）、**四灵星象** 与 **西方黄道十二星座**。
   - 支持 **手动点星连线**、球面大圆角距标注、按场景可折叠分组管理（面板自动向下自适应展开）、一键保存自定义星象场景（含内置「古代苍龙星宿 (公元0年)」复原）以及 **JSON 导出 / 导入**。
   - 支持 **场景连线集体样式与自定义配色**：可批量调整整组连线的配色（默认古金砂 `#c4a674`）、线宽与光影强度（默认 `45%`），支持自由取色器、Hex 色码输入、自定义常用色块持久化保存（右键删除）以及点击单条星线色点独立改色。

5. **中 / 英一键切换、出版级多主题与零依赖离线运行**
   - 内置无侵入式 **中 / 英一键切换**（点击左上角 `EN / 中文` 按钮或通过 `?lang=en` 直达英文界面），保留 1634 原刻星盘汉字美学，同时支持英文 / 拼音检索核心星官与亮星。
   - 提供 **标准、古典、现代、Paper（学术出版线图）、夜间** 五大配色主题及 **纯透明底版**，夜间模式支持专属 **暗夜汉字透明度** 无级调节，左上角主面板与左下角星官详情卡均可一键收起隐藏，并支持导出高质量 **SVG** 与 **4K PNG**。
   - 纯前端**单文件零依赖**运行，无需后端服务，下载单个 `index.html` 即可双击离线使用（含内置中英切换），或一键部署至 **GitHub Pages / Cloudflare Pages / Vercel**。

6. **支持与《山海经》三维地理沙盘联动配合**
   - 内置纯透明叠图模式（透明黑线 / 透明白线）、俯视分野视角及同源叠合桥接接口，可与《山海经》地理沙盘无缝配合，用于天文分野、古历元星空与山川地理的空间叠合对照。
   - 配套的 **《山海经》开源项目仓库** 将于后续公开上传，发布后将在此补充链接与联动说明。

---

### 快速使用 · Quick Start

直接用现代浏览器（Chrome / Safari / Edge / Firefox）打开项目根目录的 `index.html` 即可离线运行。

如需通过本地静态服务器启动（推荐）：

```bash
python3 -m http.server 8000
```

随后在浏览器访问 `http://localhost:8000`。

---

### 贡献者与开发致谢 · Contributors & Credits

- **作者 / 发起人**：[@MddChooned](https://github.com/MddChooned)
- **AI 协作开发**：**Gemini 4 Carbon**、**Gemini 4 Neon**（参与本项目代码实现、天体力学与交互可视化协作开发）

---

### 史料渊源说明 · Historical Attribution

- 本项目的历史星表底本取材自明崇祯年间（1634）徐光启主持、汤若望（Johann Adam Schall von Bell）等参编、现藏于梵蒂冈宗座图书馆之《见界总星图》（公有领域古籍文献）。
- 本仓库仅包含作者独立完成的矢量化数据重构、天体力学计算与交互可视化程序代码，不包含第三方机构的受限扫描影像文件。
