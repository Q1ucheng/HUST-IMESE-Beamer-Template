# v1：THU 风格版

v1 直接基于 THU-Beamer-Theme 复制修改，保留原模板的紫色标题栏、双行页脚、配色、顶栏、封面样式和默认的 4:3 比例（可切换为 16:9）。仓库的总览和预览见上一级 [README](../README.md)。

## 相对 THU 原模板的改动

1. 隐藏 Beamer 的翻页导航按钮；页脚保留原 THU 的“当前页 / 总页数”页码。
2. 数学公式设为 Latin Modern Math；中文设为黑体（Windows 的 `SimHei`）。为使用 Unicode 数学字体，去掉了原模板的 `T1` 编码设置。
3. 标题、作者、单位、日期、首页 Logo 和中文字体/数学字体集中在 [`imese-config.tex`](imese-config.tex)。
4. 汇报内容为《Attention Is All You Need》，共 19 页，包含公式、复杂度表、WMT 2014 结果表和消融表。
5. 首页徽标使用 [`Basic-Pics/yllogo-single.png`](Basic-Pics/yllogo-single.png)。
6. 页脚第一行左侧为“Wayne Zhao”，右侧为“华中科技大学医疗装备科学与工程研究院”。

## 文件

| 文件 | 说明 |
| --- | --- |
| [`slide.tex`](slide.tex) | 主文件，通过 `\usetheme{IMESE}` 加载主题 |
| [`beamerthemeIMESE.sty`](beamerthemeIMESE.sty) | 主题样式文件，原 `Tsinghua.sty`，已重命名 |
| [`imese-config.tex`](imese-config.tex) | 个性化配置文件 |
| [`ref.bib`](ref.bib) | 参考文献数据库 |
| [`slide.pdf`](slide.pdf) | 已编译的 19 页示例 |
| [`LICENSE`](LICENSE) | 原 THU 模板的 LPPL 许可文件 |
| `Basic-Pics/` | 首页徽标资源 |

## 编译

使用 XeLaTeX + BibTeX：

```bash
xelatex slide.tex
bibtex slide
xelatex slide.tex
xelatex slide.tex
```

也可以直接：

```bash
latexmk -xelatex slide.tex
```

当前配置中的中文字体是 Windows 的 `SimHei`。如果换到 macOS 或 Linux，请在配置文件中改成系统中的黑体字体。

## 配置

编辑 [`imese-config.tex`](imese-config.tex)。首先可以设置画幅：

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

- `\title`、`\author`、`\institute` 的方括号内容是页脚对应位置的短文本。
- 首页 Logo 路径为 `\imeselogo`；宽度为 `\imeselogowidth`，会随画幅自动选择（也可以在配置中自行调整分支）。
- 数学字体修改 `\setmathfont{latinmodern-math.otf}`。
- 中文字体修改三条 `\setCJK...font`。

## 说明

- 默认画幅是原 THU 模板的 4:3；把配置中的 `\imeseAspectRatio` 改为 `169` 即可切换为 16:9。16:9 下首页 Logo 会自动缩小，避免封面溢出。
- 结果表中 Transformer (big) 的 EN--FR 按所给论文 PDF 版本写为 41.0；后续版本为 41.8，幻灯片中已加脚注。
- 参考文献页使用小字号以保持单页。
- 主题的视觉设计源自 THU-Beamer-Theme，许可与致谢见仓库根目录的 [`LICENSE`](../LICENSE)。
