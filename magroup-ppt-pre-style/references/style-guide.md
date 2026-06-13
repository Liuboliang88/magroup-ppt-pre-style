# Ma'groupPPT Style Guide

This guide is distilled from the supplied reference deck `assets/reference-template.pptx` and the user's explicit rules. Learn the reusable style, not the reference deck's scientific topic. The style applies to both traditional computational chemistry and AI-for-chemistry research presentations.

## Reference Deck Audit

- Source file: `重元素材料的电子结构计算方法研究_马海波_专业课题组答辩PPT模板.pptx`
- Slide count: 21
- Size: 16:9 widescreen, 13.333 x 7.5 inches
- Dominant fonts observed: Microsoft YaHei (`微软雅黑`), `futura`, Cambria
- Dominant colors observed: `#002060`, `#133984`, `#000066`, `#C00000`, `#BFBFBF`, white

## Learned Layout Grammar

### Cover

The cover uses a sober academic composition. The core title is the first visual signal, set as white bold Chinese type over a deep-blue rectangular band. The title band should stretch across the full slide width or nearly full width, as in the reference cover. Include editable placeholders such as `汇报人：XXX` and `XXXX年X月` when exact metadata is not supplied.

### Agenda

The agenda uses large bold Chinese entries and numbered/Chinese-numeral section markers. For the main agenda page, all agenda entries should share one uniform format: same blue bar, same white text, same marker treatment. Do not make the first item visually special unless the slide is explicitly a section divider. The top title should be `目录`, not the reference deck's `汇报提纲`.

The agenda page is not a cover page. It should also carry the standard deep-blue divider line below the title, with the embedded page-number system when page numbers are used.

### Body Header

Body slides use:

- title near top, deep blue, Microsoft YaHei, 32 pt
- horizontal deep-blue divider line below the title, spanning almost the full slide width
- page number embedded in the line at the far right, in reference-like `-5-` / `-05-` style, with a short blue segment continuing after the number
- white canvas, with blue/red emphasis inside the scientific content

### Scientific Body

The reference deck frequently uses these structures:

- scientific figure clusters with labels and red keywords
- goal strip under a title
- deep-blue bars labeling columns or stages
- red conclusions at the bottom
- small citation footers in a dedicated bottom citation rail, not inside the main content field
- comparison structures for methods, software, and applications
- section-divider agenda slides between chapters

### Content Scale And Fit

The reference pages use the full 16:9 slide: titles, figures, tables, and conclusion strips feel fitted to the canvas. When generating new slides, avoid small content floating in the middle with large unused margins. Scale the main proof object and supporting labels up until the page reads as deliberately filled while preserving readability and avoiding collisions.

### Bottom Citation Rail

When citations exist, create a bottom rail:

- one thin black horizontal line above the citation area
- Futura 9 pt citation text below the line
- one citation per line when there are multiple references
- no citations embedded under blue section bars or inside the main content flow
- body content must stop above the citation rail

## Typography

Use Microsoft YaHei for Chinese text. Use Futura for English labels and citations. Use Cambria Math for mathematical and formula symbols.

Body text limits:

- normal body: 14-24 pt
- compact labels: 14-16 pt
- key statement / goal strip: 20-24 pt
- body slide title: 32 pt
- agenda title: 36 pt
- agenda entries: 32 pt
- cover title: 40 pt
- brief English citation: 9 pt

Use integer font sizes only. Avoid fractional PowerPoint font sizes in all editable text.

## Color Use

- `#002060`: main title and core structure
- `#133984`: filled bars, section headers, important structural emphasis
- `#000066`: active agenda marker
- `#C00000`: high-value scientific emphasis and final conclusion
- `#BFBFBF`: inactive agenda elements and secondary dividers
- white: default background and reversed type on dark blue

Avoid broad decorative gradients. The style should read as a lab/project defense deck, not a commercial pitch deck.

## Content Transformation Rules

Raw PPTX, Word/docx, PDF, Markdown, or pasted text should become a research presentation:

- paragraph -> concise claim + evidence object
- method description -> workflow or method-comparison table
- result paragraph -> figure/table with direct labels and a red takeaway
- literature background -> compact evidence wall, with citations moved to the bottom citation rail
- formulas -> equation block with physical meaning labels
- conclusion paragraph -> numbered findings or outlook ladder
- AI chemistry notes -> data/model/result/physical-interpretation pipeline
- MD trajectory notes -> trajectory representation, learned parameters/features, predicted structured properties, and validation evidence
- molecular crystal generation notes -> generation task, constraints, validity/diversity/stability metrics, and representative generated structures

## Common Deck Arc

Use the arc implied by the source material; a good default for computational chemistry and AI chemistry presentations is:

1. 研究背景与科学问题
2. 理论方法与模型
3. 计算流程与技术路线
4. 结果与讨论
5. 机制分析与关键结论
6. 总结与展望

For AI chemistry or molecular-modeling work, a useful alternate arc is:

1. 科学问题与任务定义
2. 数据集/轨迹/结构表征
3. 模型架构与训练目标
4. 生成或预测结果
5. 物理化学解释与验证
6. 总结与展望

Do not force all six if the material naturally needs fewer.

## Anti-Patterns

Do not:

- copy the reference deck's topic or project text
- create marketing-style cover pages
- use generic rounded card grids as the main layout
- shrink dense text below 14 pt to make it fit
- omit source citations that were present in the raw material
- rasterize formulas by default
- place red emphasis on too many words
- let page numbers drift between slides
- shorten the top divider line or detach the page number from it
- omit the standard top divider line on the agenda page
- style main-agenda entries inconsistently when there are no section-divider agenda pages
- leave large unused whitespace that makes the slide look smaller than the reference template
- place slide-level citations inside the main content area instead of the bottom citation rail
- export editable text with fractional font sizes
- use English fallback fonts without noting it if Futura is unavailable
