# 吴政鸿 · 作品集

一个单页动效作品集：`index.html` + 放在 `assets/` 里的图片，没有框架、没有构建步骤、没有外部字体和追踪。双击 `index.html` 就能看，也可以直接丢到 GitHub Pages / Netlify / 任何静态托管上。

- 在线地址：https://cilin-dash.github.io/portfolio/
- 同源 PDF：`portfolio.pdf`（由本页打印导出，A4 纵向 10 页：封面 + 8 个项目 + 关于）

页面顺序：**封面 → 01 AdLab → 02 具身智能 Skills → 03 北京高校 OPC 社区 → 04 LookRoom → 05 WallDive → 06 hLime → 07 MJ 象棋 → 08 第四范式（实习） → 关于我**。
每个项目是一整屏，往下一屏刚好是一个项目。

## 内容

| 屏 | 内容 | 素材 |
| --- | --- | --- |
| 封面 | `Portfolio` 手写 P + 三个入口 | — |
| 01 AdLab | 跨境电商广告生成与分析助手：项目负责人、团队源码、在线体验 `adlab.top` | `al-report` / `al-compare` / `image13` |
| 02 具身智能 Skills | 基于 PhanthyMotus 的 3 个具身智能 Skill：装配防错 / 仪表巡检 / 设备故障预检，独立开发 | 3 张 `.sk` 卡片（无图） |
| 03 北京高校 OPC 社区 | 首期 FDE 公益实训课第 1 组 · 团队网站，21 个页面，个人 / 企业双端，FastGPT 问答 | `opc-home` / `opc-works` / `opc-positions` |
| 04 LookRoom | Windows 桌面端 AI 换衣间：独立开发 | `lr-studio` / `lr-lightbox` / `lr-faceswap` |
| 05 WallDive | Windows 桌面端壁纸工坊：独立开发，Steam 创意工坊抓取 / 解包 / 本地库 | `wal-library` / `wal-export` / `wal-discover` |
| 06 hLime | Android 待办：独立开发，1.0 → 1.4 | `hl-list` / `hl-new` / `hl-edit` |
| 07 MJ 象棋 | Android 中国象棋：单屏 App + 内置引擎 + 可选大模型，独立开发 2.1.0 | `mj-play` / `mj-mate` / `mj-cfg` |
| 08 第四范式（实习） | 在第四范式（范式智能，06682.HK）做 Skill 开发实习生：公司介绍 + 4 个代表产品（先知 AIOS 5.0 / 式说 AIGS / Phancy / PhanthyMotus），带数据来源 | 无图（数字卡 + 产品卡，纯文字） |
| 关于我 | 照片、数字、技能、信息表、全部链接 | `avatar.jpg` |

图片都是 WebP；改图只需替换 `assets/` 里同名文件。

## 改内容

- 页面锚点：`#cover` / `#adlab` / `#skills` / `#opc` / `#lookroom` / `#walldive` / `#hlime` / `#mjxiangqi` / `#internship` / `#about`（都在 `index.html` 的 `<section class="panel">` 上）。
- 链接已全部接上：GitHub（`cilin-dash`）、AdLab 体验与团队源码、`phanthymotus-skills` 源码、OPC 社区在线 / 源码、WallDive / LookRoom / hLime / MJ 象棋源码、安装包与在线试玩、第四范式官网与 PhanthyMotus 官网。
- 新增一个项目：复制一个 `<section class="panel proj">`，`id` / `data-no` / `data-band` / `.pnum` / `.pj-title` 一起改；顶栏的 `01/10` 页码会按 section 数量自动算。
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

## 小吴问答（页面内置 chatbot）

右下角「问问小吴」悬浮按钮会打开一个聊天面板；`关于我` 的「全部链接」里也有入口。它是**纯前端本地知识库**：约 30 组问答（我是谁 / 实习（第四范式）/ 第四范式公司与代表产品 / 7 个项目 / 具身 Skills / OPC 社区 / 技能 / 奖项 / 产品方法 / 联系方式 / 链接等）+ 关键词打分匹配 + 追问记忆，不联网、不调大模型、不需要 API Key，不会编数字；答不上来会给出邮箱和 GitHub。

- 改答案：`index.html` 里 `<script>` 开头的 `var KB = [ ... ]`，每条 `{k:[关键词...], a:'回答', links:[['按钮文字','url']]}`；`CHIPS` 是输入框上方的快捷问题；`PROJ` 是追问时用的项目关键词。
- 调试：打开 `index.html?chat=1` 自动展开面板；`?chat=想验证的问题` 会自动提问（仅用于截图验收）。
- 打印 / 导出 PDF 时自动隐藏（不影响 10 页 PDF）。
- 想接真大模型：不要把 Key 放前端；加一个后端代理（Cloudflare Worker / Vercel Function）转发到 DeepSeek / 智谱等，再把 `ask()` 里的本地匹配替换成 fetch 即可。
