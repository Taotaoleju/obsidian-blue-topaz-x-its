# Blue Topaz x ITS

一套面向中文长文档阅读与规则/笔记撰写的 Obsidian 双模式主题。以 **ITS Theme** 为主底子，融合 **Blue Topaz** 的阅读字体、文件栏图标、彩色标签与代码块语法配色，并结合「中国色」传统色系重构了标题层级、高亮组合与浅色护眼纸底色。

> A dual-mode Obsidian theme built on **ITS Theme** (GPL-2.0), blending selected styles from **Blue Topaz** (MIT) with traditional Chinese color palettes for comfortable dark and warm eye-care light reading.

![Blue Topaz x ITS 暗色与浅色模式预览](screenshot.png)

## 特色亮点

- **双模式护眼底色**
  - **暗色模式**：正文保持深蓝灰（`#1a1e24`），左右边栏与顶栏/底栏采用深黑（`#151515` / `#0a0a0a`）拉出层次，弹窗维持深蓝灰。
  - **浅色模式**：正文采用护眼「豆汁黄」（`#f8e8c1`），边栏采用「荔肉白」（`#f2e6ce`），并自动加深正文与常见浅色文档标签的对比度。
- **1~6 级标题（「青绿丹青」+ 衬线 + 短尾下划线）**
  - 保留 ITS 衬线字体与标志性下划线，阅读视图下划线自动贴合文字并仅保留适中短尾。
  - 修复西文字体抢占中文间隔号 `·`（`U+00B7`）导致过窄看不清的问题，单独映射为宋体全角居中圆点。
  - 配色（深浅双模式清晰）：`H1` 玉红 `#c04851` / `H2` 宫殿绿 `#20894d` / `H3` 蜻蜓蓝 `#3b818c` / `H4` 潮蓝 `#2983bb` / `H5` 藤萝紫 `#8076a3` / `H6` 豆蔻紫 `#ad6598`。
- **正文强调与阅读体验**
  - 正文采用 Blue Topaz 阅读字体栈与行高（推荐安装 **霞鹜文楷 LXGW WenKai**），中文舒适舒展。
  - **加粗**：暖杏烫金（暗色「蛋壳黄」`#f8c387` / 浅色「山鸡褐」`#986524`）；标题、表头、链接与高亮内不抢色。
  - *斜体*：柔和绿；***粗斜体***：厚重字重 + 蓝紫渐变；~~删除线~~：加粗至 `2px`。
  - **高亮**：普通 `==高亮==` 沿用 ITS 暗红半透明底；加粗/斜体/粗斜体高亮使用「丹青三色」（宫殿绿 / 潮蓝 / 豆蔻紫）。
- **结构化模块**
  - 保留 ITS 红色闪电分割线、行内代码配色、暗红/玉红表头表格、粗竖条引用块、双链及 `infobox` / `aside` / `statblocks` / `timeline` 等规则书风 Callout 卡片。
  - 融合 Blue Topaz 左侧文件与文件夹小图标（隐藏顶层总文件夹图标、显示折叠箭头）、五色轮换胶囊标签、标准任务方框与已完成删除线。
  - 多行代码块采用 ITS 底框排版 + Blue Topaz 无衬线等宽字体栈与语法配色（暗色 Material Palenight / 浅色 Solarized Light），浅色模式加深对比度。

## 安装方式（Manual Installation）

### 中文
1. 下载本仓库中的 `theme.css` 和 `manifest.json`。
2. 在你的 Obsidian 库目录下新建文件夹：`.obsidian/themes/Blue Topaz x ITS/`。
3. 将 `theme.css` 和 `manifest.json` 放入该文件夹。
4. 打开 Obsidian → **设置 → 外观 → 主题**，刷新后选择 **Blue Topaz x ITS**。

### English
1. Download `theme.css` and `manifest.json` from this repository.
2. Create a folder in your vault: `<vault>/.obsidian/themes/Blue Topaz x ITS/`.
3. Place `theme.css` and `manifest.json` inside that folder.
4. Go to **Settings → Appearance → Themes** in Obsidian and select **Blue Topaz x ITS**.

## 开源协议与致谢（License & Credits）

本主题基于以下优秀开源项目二次整合修改，并继续遵循 **GNU General Public License v2.0 (GPL-2.0)** 协议开源（完整协议文本见 [LICENSE](LICENSE)）：

- **ITS Theme**（主底子，GPL-2.0）：by [SlRvb](https://github.com/SlRvb) — <https://github.com/SlRvb/Obsidian--ITS-Theme>
- **Blue Topaz**（MIT License, Copyright (c) 2020 whyt-byte）：
  > Partial style(s) is(are) sourced or adapted from Blue Topaz (https://github.com/PKM-er/Blue-Topaz_Obsidian-css), and I would like to express my appreciation to WhyI (https://github.com/whyt-byte) and pkmer.cn (https://pkmer.cn).
- **配色灵感**：中国色（中国传统颜色）— <http://hag.cc/>
