# 知识笔记 LaTeX 模板

本模板用于日常学习、知识积累、课程笔记、数理推导、算法整理和代码片段记录。

## 目录结构

```text
knowledge-note/
├── main.tex
├── main.pdf
├── config/
│   ├── packages.tex
│   ├── styles.tex
│   └── macros.tex
├── content/
│   ├── cover.tex
│   ├── chapter1.tex
│   ├── chapter2.tex
│   ├── chapter3.tex
│   ├── chapter4.tex
│   └── chapter5.tex
├── assets/
│   ├── figures/
│   └── logos/
└── bib/
    └── references.bib
```

## 使用方式

```bash
cd templates/knowledge-note
latexmk -xelatex main.tex
```

如果使用参考文献，请根据本地工具链情况运行 `biber` 或交给 `latexmk` 自动处理。

编译前请确保已安装 **Noto Serif CJK SC**（常规与粗体）、**TeX Gyre Pagella**、**TeX Gyre Pagella Math**、**TeX Gyre Heros** 和 **DejaVu Sans Mono**。Noto Serif CJK SC 是显式指定的系统字体，不随本模板附带；缺少字体时需先安装，再重新编译。

## 模板能力

- 中文与英文混排，中文正文使用 Noto Serif CJK SC。
- 西文使用 Palatino 风格的 TeX Gyre Pagella，数学使用配套的 TeX Gyre Pagella Math。
- 三线表、伪代码、代码块。
- 定义、假设、定理、例子、证明等彩色信息框。
- 按章节拆分正文内容，便于长期维护。

## 效果展示

### 字体选择

字体设置集中在 [`config/styles.tex`](config/styles.tex)。中文正文选用 Noto Serif CJK SC，其宋体衬线与笔画对比和 Palatino 风格的西文、数学字体相协调；中文粗体使用该字体的真实 Bold 字重，斜体环境中的中文保持直立字形。西文无衬线字体为 TeX Gyre Heros，代码等宽字体为 DejaVu Sans Mono。
以下展示图保留原版字体快照。当前字体配置的实际效果请以重新编译的 PDF 为准。
![中文正文与粗体展示](assets/figures/fonts-chinese.png)

![西文字体展示](assets/figures/fonts.png)

### 三线表

![三线表](assets/figures/three-line-table.png)

### 伪代码

![伪代码](assets/figures/pseudo-code.png)

### 代码块

![代码块](assets/figures/codesnippet.png)

### 彩色信息框

| 类型 | 具体特征 | 色系 |
| --- | --- | --- |
| 定义 (Definition) | 基础、奠基、概念性 | 青色 |
| 假设 (Assumption) | 前提、约束、理想化 | 紫色 |
| 定理/引理/命题 (Theorem etc.) | 严谨、结论、核心成果 | 深红 |
| 例子 (Example) | 具体、说明、辅助 | 橙色 |
| 证明 (Proof) | 推导、过程、逻辑链 | 灰色 |

![彩色信息框](assets/figures/colorfulframe.png)

![例子信息框](assets/figures/colorfulframe-example.png)
