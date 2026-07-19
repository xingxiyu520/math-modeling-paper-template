# 数学建模论文 LaTeX 模板

本目录是个人数学建模论文模板，基于 `cumcmthesis.cls` 整理，适合全国大学生数学建模竞赛及课程建模论文写作。

## 文件说明

- `main.tex`：论文主文件，按优秀建模论文常见结构组织。
- `cumcmthesis.cls`：论文格式类文件。
- `.latexmkrc`：使用 XeLaTeX 编译的配置。
- `figures/`：放置图片、流程图和结果图。

## 编译方式

推荐在本目录运行：

```powershell
latexmk -xelatex main.tex
```

也可以运行：

```powershell
xelatex main.tex
xelatex main.tex
```

编译成功后会生成 `main.pdf`。

## 使用步骤

1. 修改 `main.tex` 开头的题目、题号、报名号、学校、队员、日期等信息。
2. 按摘要、问题重述、问题分析、模型假设、符号说明、模型建立与求解、模型检验、灵敏度分析、优缺点、结论、参考文献和附录的顺序填写内容。
3. 图片放入 `figures/`，用 `\includegraphics` 引用。
4. 参考文献不要编造；比赛时优先引用题目数据来源、算法教材、官方统计资料或真实论文。

## 写作与图表规范

- 摘要按三段写：背景与方法、主要结果、结论与创新。段首不要手动输入空格，模板会自动缩进 2 个汉字宽度。
- 流程图和示意图不要截图，也不要用 AI 生成图。建议用 TikZ、draw.io、Visio、ProcessOn、Python 或 R 自己绘制，并导出 PDF、SVG 或高清 PNG。
- 图中文字必须清晰可读。复杂流程图优先画成格子式结构，少用花哨边框。
- 正文图表宽度尽量统一。模板中已设置 `\figurewidth` 和 `\tablewidth`，默认均为 `0.86\textwidth`。
- 标题只写内容本身，不写“建模步骤”“求解步骤”这类说明性括号。步骤说明放在正文枚举里。
- 正文参考文献引用统一使用 `\upcite{bib:xxx}`，不要用 `\cite{bib:xxx}`。
- 附录只放正文没有出现、但支撑结论所必需且正文放不下的内容；没有必要强行写附录 C。

电子版提交如需去掉封面和编号页，可把 `main.tex` 第一行改为：

```latex
\documentclass[withoutpreface,bwprint]{cumcmthesis}
```
