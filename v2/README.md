# v2：THU Beamer 模板的个人修改版

v2 是在 v1（[`../v1/`](../v1/)）基础上复制出来的完整可编译版本；v1 与本版本并存。

## v2 相对上一版的改动

1. **内容页标题**：去掉标题的紫色底，标题文字改为紫色并加粗。首页的大标题保持原 THU 样式不变。
2. **底栏**：由两行合并为一行，内容依次为：
   - 左侧：汇报人（`\author[...]` 中的短姓名）
   - 居中：汇报标题（`\title[...]` 中的短标题，当前为 `Attention Is All You Need`）
   - 右侧：页码（原 THU 样式的“当前页 / 总页数”）

原页脚中的单位改为只在首页显示，不再放在底栏。Beamer 的翻页导航按钮仍然隐藏。

其余内容与 v1 一致：数学公式为 Latin Modern Math，中文为黑体（SimHei），共 19 页，包含公式、复杂度表、实验结果表、消融表和参考文献。

## 文件

| 文件 | 说明 |
| --- | --- |
| [`slide.tex`](slide.tex) | 汇报内容 |
| [`beamerthemeIMESE.sty`](beamerthemeIMESE.sty) | 主题样式文件，原 `Tsinghua.sty`，已重命名；含 v2 标题栏和页脚修改 |
| [`imese-config.tex`](imese-config.tex) | 个性化配置：标题、作者、单位、日期、Logo、字体 |
| [`ref.bib`](ref.bib) | 参考文献 |
| [`slide.pdf`](slide.pdf) | v2 编译结果 |
| [`LICENSE`](LICENSE) | 原 THU 模板的 LPPL 许可文件 |
| `Basic-Pics/` | 首页徽标 |

## 配置说明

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

- 页脚左侧取 `\author[...]` 的方括号内容。
- 页脚居中取 `\title[...]` 的方括号内容。
- 页脚右侧的页码由主题自动生成，格式为“当前页 / 总页数”。
- `\institute` 的内容只显示在首页。
- 首页 Logo 路径和字体设置也在该文件中。
- 默认画幅是 4:3；把 `\imeseAspectRatio` 改为 `169` 即可切换为 16:9。16:9 下首页 Logo 会自动缩小，避免封面溢出。

## 编译

使用 XeLaTeX + BibTeX。推荐：

```bash
latexmk -xelatex slide.tex
```

手动编译顺序：

```bash
xelatex slide.tex
bibtex slide
xelatex slide.tex
xelatex slide.tex
```

请确认系统已安装 `SimHei` 字体。
