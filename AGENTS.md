# LaTeX 模板仓库

仓库根目录负责集合说明和导航。先在 `templates/` 中定位目标模板。各模板独立维护，以下路径相对于所选模板，具体入口和依赖以本地源码为准。保留现有版式、示例风格与许可证，修改范围限于本次任务。

## 按任务选入口

- [知识笔记](templates/knowledge-note/main.tex)从 `main.tex` 进入。宏包、样式和自定义命令分别在 `config/packages.tex`、`config/styles.tex`、`config/macros.tex`。文献使用 `biblatex` 和 `bib/references.bib`。
- [论文报告](templates/thesis-report/main.tex)的文档类和宏包在 `config/packages.tex`，样式在 `config/styles.tex`。参考文献由 `content/references.tex` 中的 `thebibliography` 排版。
- [日常汇报](templates/daily-presentation/main.tex)的幻灯片在 `main.tex`，主题在 `collegeBeamer.sty`。改主题时检查引用的 `src/` 素材。
- 笔记和报告的正文、封面按 `main.tex` 的引用查找 `content/` 下的目标文件。模板说明与展示图看该模板的 `README.md` 和 `assets/figures/`。

## 验证与边界

- 只改说明或协作指令时检查 diff、链接与 `git diff --check`。改 TeX、样式、字体或引用时，在对应模板目录用 `latexmk -xelatex -outdir=out main.tex` 或模板支持的工具链验证。输出放在已忽略的 `out/` 或独立临时目录，保护已跟踪的 `main.pdf`。
- 检查受影响页面，公共宏或字体改动再覆盖代表性章节。文献改动检查未解析引用，知识笔记另查 Biber 处理结果。缺字体、宏包或编译器时列明缺项，继续可做的静态检查，勿用替代字体掩盖问题或将编译失败标为已验证。
- 任务内的源文件编辑和临时编译可直接完成。保留已有文献、图片和正式产物。提交和推送遵循用户的全局 Git 约定。替换正式 PDF、修改系统字体或全局 TeX 环境以及另行发布版本须有相应授权。
