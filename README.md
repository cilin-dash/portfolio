# 吴政鸿 · 作品集

一个单页动效作品集：`index.html` + 放在 `assets/` 里的图片，没有框架、没有构建步骤、没有外部字体和追踪。双击 `index.html` 就能看，也可以直接丢到 GitHub Pages / Netlify / 任何静态托管上。

- 在线地址：https://cilin-dash.github.io/portfolio/
- 同源 PDF：`portfolio.pdf`（由本页打印导出，A4 纵向 7 页：封面 + 5 个项目 + 关于）

页面顺序：**封面 → 01 AdLab → 02 LookRoom → 03 WallDive → 04 hLime → 05 MJ 象棋 → 关于我**。
每个项目是一整屏，往下一屏刚好是一个项目。

## 内容

| 屏 | 内容 | 素材 |
| --- | --- | --- |
| 封面 | `Portfolio` 手写 P + 三个入口 | — |
| 01 AdLab | 跨境电商广告生成与分析助手：项目负责人、团队源码、在线体验 `adlab.top` | `al-report` / `al-compare` / `image13` |
| 02 LookRoom | Windows 桌面端 AI 换衣间：独立开发 | `lr-studio` / `lr-lightbox` / `lr-faceswap` |
| 03 WallDive | Windows 桌面端壁纸工坊：独立开发，Steam 创意工坊抓取 / 解包 / 本地库 | `wal-library` / `wal-export` / `wal-discover` |
| 04 hLime | Android 待办：独立开发，1.0 → 1.4 | `hl-list` / `hl-new` / `hl-edit` |
| 05 MJ 象棋 | Android 中国象棋：单屏 App + 内置引擎 + 可选大模型，独立开发 2.1.0 | `mj-play` / `mj-mate` / `mj-cfg` |
| 关于我 | 照片、数字、技能、信息表、全部链接 | `avatar.jpg` |

图片都是 WebP；改图只需替换 `assets/` 里同名文件。

## 改内容

- 页面锚点：`#cover` / `#adlab` / `#lookroom` / `#walldive` / `#hlime` / `#mjxiangqi` / `#about`（都在 `index.html` 的 `<section class="panel">` 上）。
- 链接已全部接上：GitHub（`cilin-dash`）、WallDive / LookRoom 源码、LookRoom 安装包、hLime 源码/APK/全部版本、MJ 象棋源码/在线试玩/APK、AdLab 体验与团队源码。
- 新增一个项目：复制一个 `<section class="panel proj">`，`id` / `data-no` / `data-band` / `.pnum` / `.pj-title` 一起改；顶栏的 `01/07` 页码会按 section 数量自动算。
- 每屏顶部的蓝色页眉（`.band`）显示当前屏的编号和名字，滚动时自动更新，逻辑在脚本末尾。

## 动效（全部纯 CSS + 10 行 JS）

入场幕布 → 标题逐行上浮 → 手写 P 与 Contents 圈用 `stroke-dashoffset` 描出来 → 滚动进入时 `opacity/transform` 逐个出现 → 数字滚动 → 鼠标跟随的视差浮块 → 卡片悬停抬起 → 顶栏进度条。
`prefers-reduced-motion` 下全部自动关闭。

## 发布

```bash
# 方式 A：GitHub Pages
# 新建仓库 → 上传本文件夹全部内容 → Settings → Pages → main / root

# 方式 B：Netlify Drop / Cloudflare Pages
# 把整个文件夹拖进去，根目录为 index.html
```

本地预览：双击 `index.html`，或 `python -m http.server 8000` 后访问 `http://localhost:8000`。
