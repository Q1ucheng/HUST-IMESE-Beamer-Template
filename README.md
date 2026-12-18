# HUST IMESE Beamer Theme

华中科技大学医疗装备科学与工程研究院的个人用（非官方）组会汇报 Beamer 模板。基于 [THU-Beamer-Theme](https://github.com/Trinkle23897/THU-Beamer-Theme) 修改，**独立分出个人配置**。

Update: 现已支持 4:3 与 16:9 画幅切换

仓库包含两个版本：**v1** 保留 THU 原模板的紫色标题栏和双行页脚；**v2** 改为白底紫色加粗标题，页脚合并为单行，有更大的空白空间可供正文书写。

## 预览

| v1 | v2 |
| :---: | :---: |
| [![v1 封面](preview/v1-cover.png)](preview/v1-cover.png) | [![v2 封面](preview/v2-cover.png)](preview/v2-cover.png) |
| [![v1 内容页](preview/v1-content.png)](preview/v1-content.png) | [![v2 内容页](preview/v2-content.png)](preview/v2-content.png) |

## 版本对比

| 项目 | v1 | v2 |
| --- | --- | --- |
| 内容页标题 | 紫色底、白字 | 白底、紫色加粗字 |
| 首页标题 | 原 THU 紫色标题框 | 保持不变 |
| 页脚 | 两行：作者/单位 + 标题/页码 | 单行：作者在左、标题居中、页码在右 |
| 页脚单位 | 显示在底栏 | 只在首页显示 |
| 翻页导航按钮 | 隐藏 | 隐藏 |
| 字体 | Latin Modern Math + 黑体 | 同 v1 |
| 页面比例 | 4:3（默认）/ 16:9 可切换 | 同 v1 |
| 示例页面数 | 19 | 19 |

两个版本中的内容仅用于展示模板效果。

## 特性

- 使用 **XeLaTeX** 编译，中文通过 `ctex` 支持。
- 数学公式使用 **Latin Modern Math**。
- 中文正文使用 **黑体**（Windows 的 `SimHei`），并通过 `AutoFakeBold` 保留加粗效果。
- 标题、作者、单位、日期、首页 Logo、Logo 宽度和字体集中在各自版本的配置文件中。
- 页面比例可在配置文件中切换：`43` 为 4:3，`169` 为 16:9；16:9 下会自动缩小首页徽标以避免封面溢出。
- 保留 THU 模板的章节进度顶栏、自动目录以及章节开始的目录页。
- 示例内容包含公式、表格和 BibTeX 参考文献。
- v1 和 v2 各自包含完整的源文件、图片资源、参考文献和编译好的 PDF，可以独立使用。

## 快速开始

仓库中的 `v1/` 和 `v2/` 都是独立目录，编译前先进入对应目录。新建一份组会汇报时，建议先完整复制对应版本的目录，再修改其中的 `slide.tex` 和 `imese-config.tex`。

```bash
cd v2
latexmk -xelatex slide.tex
```

手动编译：

```bash
xelatex slide.tex
bibtex slide
xelatex slide.tex
xelatex slide.tex
```

编译 v1 时进入 `v1/`，执行相同命令。更详细的版本说明见 [v1/README.md](v1/README.md) 和 [v2/README.md](v2/README.md)。

### 环境要求

- TeX Live 2023 及以上（本项目在 TeX Live 2026 下验证）。
- XeLaTeX 和 BibTeX。
- 建议安装完整的 TeX Live，以包含 `beamer`、`ctex`、`fontspec`、`unicode-math`、`booktabs` 等所用宏包。
- Windows 系统需要安装 `SimHei` 字体；如果使用 macOS 或 Linux，请在配置文件中换成系统的黑体字体。

不要使用 pdfLaTeX 编译。

## 自定义

进入所用版本目录中的 `imese-config.tex`（[v1](v1/imese-config.tex) / [v2](v2/imese-config.tex)），首先设置画幅：

```tex
% 43 = 4:3（默认）；169 = 16:9
\providecommand{\imeseAspectRatio}{43}
```

然后修改标题和个人信息：

```tex
\title[Attention Is All You Need]{Attention Is All You Need}
\subtitle{组会文献汇报}
\author[Wayne Zhao]{Wayne Zhao}
\institute[华中科技大学医疗装备科学与工程研究院]{华中科技大学医疗装备科学与工程研究院}
\date{2026年12月14日}
```

- `\title[...]` 的短标题在 v2 页脚中居中显示。
- `\author[...]` 的短姓名在页脚左侧显示。
- 首页 Logo 路径：

```tex
\newcommand{\imeselogo}{Basic-Pics/yllogo-single.png}
```

LaTeX 路径请使用正斜杠 `/`。Logo 宽度由配置中的 `\imeselogowidth` 控制：4:3 下为 `0.2\linewidth`，16:9 下会自动改为 `0.125\linewidth`，避免封面溢出。

- 数学字体在配置文件中通过 `\setmathfont{latinmodern-math.otf}` 设置。
- 中文字体通过三条 `\setCJK...font` 命令设置。
- 页面布局、页脚、标题栏等样式逻辑在 `beamerthemeIMESE.sty` 中。

关于两个文件：

- `beamerthemeIMESE.sty`：主题样式，决定页面“长什么样”；
- `imese-config.tex`：个人配置，决定写什么标题、作者、单位、日期、Logo 和字体。

## 目录结构

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── preview/
│   ├── v1-cover.png
│   ├── v1-content.png
│   ├── v2-cover.png
│   └── v2-content.png
├── v1/
│   ├── slide.tex
│   ├── slide.pdf
│   ├── beamerthemeIMESE.sty
│   ├── imese-config.tex
│   ├── ref.bib
│   ├── README.md
│   ├── LICENSE
│   └── Basic-Pics/
└── v2/
    ├── slide.tex
    ├── slide.pdf
    ├── beamerthemeIMESE.sty
    ├── imese-config.tex
    ├── ref.bib
    ├── README.md
    ├── LICENSE
    └── Basic-Pics/
```

## 说明

- 默认画幅是原 THU 模板的 4:3。在 `imese-config.tex` 中把 `\imeseAspectRatio` 从 `43` 改为 `169`，即可切换为 16:9；两个版本都已验证 4:3 和 16:9 均可正常编译。16:9 下首页 Logo 会自动缩小，以适配较矮的页面。
- v2 中的内容页标题为紫色加粗字，标题页的大标题保留原 THU 的紫色标题框。
- 示例中的 Transformer (big) EN--FR BLEU 按所给 PDF 版本写为 41.0；论文后续版本修订为 41.8，幻灯片中已加脚注。
- 参考文献使用 BibTeX；如果文中的引用显示为空或问号，请先运行一次 `bibtex slide`，再重新运行 XeLaTeX。
- 如果报错提示找不到 `SimHei`，请安装该字体，或者在配置文件中替换成系统已有的黑体字体。

## 许可与致谢

本项目的视觉设计来自 [THU-Beamer-Theme](https://github.com/Trinkle23897/THU-Beamer-Theme)，原主题采用 LPPL 1.3c 许可；修改后的主题文件保留了来源和修改说明，许可证全文见 [LICENSE](LICENSE)。本项目是个人组会汇报模板，并非清华大学官方模板。

示例内容为《Attention Is All You Need》的文献汇报，仅用于展示模板功能和汇报排版。
