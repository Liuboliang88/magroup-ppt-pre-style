---
name: magroup-ppt-pre-style
description: Use this skill whenever the user asks to create a computational chemistry, AI-for-chemistry, molecular-generation, molecular-crystal, MD-trajectory, theoretical chemistry, electronic-structure, quantum chemistry, materials chemistry, or research-group presentation in "Ma'groupPPT" style, especially with the trigger phrase "使用Ma'groupPPT汇报风格制作PPT". It turns raw PPTX, Word/docx, PDF, Markdown, notes, abstracts, papers, or rough text into a polished group-report PPTX using the learned Ma group academic template rules: deep-blue Microsoft YaHei titles, cover/title/agenda/body/page-number grammar, formula fonts, Futura English references, and dense but readable computational-chemistry and AI-chemistry layouts.
---

# Ma'groupPPT Report Style

Create editable PowerPoint decks for computational chemistry and AI-for-chemistry research-group presentations. The user expects a group-specific academic PPT, not a generic business deck. Preserve the template's layout grammar, typography, and rhythm while rebuilding the story from the user's new raw materials.

## Trigger And Scope

Use this skill when the user says any of:

- `使用Ma'groupPPT汇报风格制作PPT`
- `Ma group PPT`
- `Ma'groupPPT`
- `课题组汇报风格`
- `计算化学/理论化学/电子结构/重元素材料/量子化学/AI化学大模型/分子晶体生成/MD轨迹 PPT`
- They provide raw PPTX, Word/docx, PDF, Markdown, manuscript text, paper notes, an abstract, or figure legends and ask for a research-group presentation.

Use the Presentations skill/plugin for PPTX generation and verification when available. Treat supplied PPTX, Word/docx, PDF, Markdown, or text files as content sources unless the user explicitly says they are the visual template. The bundled reference deck is only a style reference.

## Reference Files

Read `references/style-guide.md` before building a deck. If the task needs template inspection, use `assets/reference-template.pptx` as the reference deck.

## Deck Goal

The finished deck should look like a serious computational chemistry / AI chemistry group presentation:

- restrained white canvas with deep-blue academic structure
- dense scientific information, but with readable hierarchy
- native editable diagrams/tables/formulas wherever practical
- figures and citations integrated like manuscript evidence, not decoration
- no marketing-style hero pages, generic card grids, gradient-heavy SaaS design, or decorative filler

## Mandatory Workflow

1. Ingest the user's raw materials.
   - For PPTX: extract slide text, figures, captions, citations, and any existing section flow.
   - For Word/docx, PDF, Markdown, or pasted text: identify title, research question, methods, datasets, molecular systems, models, results, figures/tables, conclusions, and references.
   - Keep exact scientific terms, chemical formulas, method names, acronyms, units, and citations.
2. Derive the topic.
   - Summarize the core theme as one concise Chinese title for slide 1.
   - Do not reuse the reference template's topic unless the user's material is actually about it.
3. Build a research presentation outline.
   - Generate the agenda from the user's content; do not copy the reference deck's section names.
   - Prefer 4-6 sections for group meeting / project presentation decks.
   - Common section types: 研究背景与科学问题, 理论方法与模型, 计算流程与技术路线, 结果与讨论, 机制分析, 工作基础/进展, 总结与展望.
4. Create a slide-by-slide plan.
   - Every body slide needs one clear role: background, challenge, method, workflow, benchmark, result, mechanism, comparison, summary, or outlook.
   - Put one dominant proof object on each slide: figure, table, equation block, workflow, energy diagram, orbital/electronic-structure diagram, benchmark plot, or comparison matrix.
   - Avoid filling slides with prose. Convert raw paragraphs into bullets, labels, callouts, and evidence objects.
5. Build the deck using the Ma'groupPPT design system.
6. Render and inspect all slides before delivery. Fix collisions, unreadable text, missing citations, formula font fallbacks, and page-number inconsistency.

## Fixed Slide System

### Slide Size

Use 16:9 widescreen. The reference template is 13.333 x 7.5 inches.

### Slide 1 Cover

Create a cover that summarizes the PPT's core topic.

- Main title: user's core theme
- Use a deep-blue horizontal title band as the title bed. The band must stretch across the full slide width or nearly full slide width, matching the reference cover style; do not leave short side margins like a small centered bar.
- Title text: white, Microsoft YaHei (`微软雅黑`), 40 pt, bold
- Optional top project/course line only if the user provides it
- Always include editable placeholder metadata unless the user explicitly asks not to: `汇报人：XXX` below the title band and `XXXX年X月` near the bottom. Replace `XXX` and the date only when the user provides exact values.
- Optional group, institution, project, or application unit fields may be added only if present in source or user prompt.
- Do not include the reference template's project name, speaker, or funding text unless the user provides them

### Slide 2 Agenda

Create a generated agenda page.

- Top title must be exactly `目录`
- Title: Microsoft YaHei, 36 pt, bold, deep blue
- The agenda page is not a cover page, so it must also use the standard top deep-blue divider line below the title. Use the same long divider / embedded page-number system as body slides unless the user explicitly asks for an unnumbered agenda.
- Agenda entries: Microsoft YaHei, 32 pt, bold
- Use the reference-like agenda rhythm: vertical list with Chinese-numeral section markers.
- For the main agenda page, keep all agenda entries visually uniform. Do not make the first item a different unfilled style or use active/inactive highlighting unless the deck also contains separate section-divider agenda slides.
- If section-divider agenda slides are intentionally used later, then active deep-blue / inactive gray highlighting may appear only on those divider slides.
- Agenda content is generated from the user's material, not copied from the reference template

### Body Slides

Every body slide uses the same top system:

- Single-slide title at top: Microsoft YaHei, 32 pt, deep blue. For normal body pages, center the title optically when it is short; allow left alignment only when the title is too long.
- A solid deep-blue horizontal divider line below the title. The divider must span nearly the full slide width like the reference template, starting at or near the left slide edge and continuing to the right page-number area. Do not make a short centered divider.
- Automatic page number must be embedded into the deep-blue divider system at the far right, using the reference-like `-5-` / `-05-` style: the blue line runs before the page number, the page number sits on the same horizontal axis as the line, and a short blue line segment continues after it. Do not float the page number above, below, or detached from the line.
- Page-number style must be consistent across all body slides
- Body content must fill the slide more like the reference pages: use the full 16:9 canvas, keep only modest outer margins, scale diagrams/tables/text groups up when the page looks underfilled, and avoid small content floating in the upper-left or center with excessive whitespace.
- Reserve a bottom citation rail when citations exist: the slide body should end above this rail, not collide with it.
- Body text: minimum 14 pt, maximum 24 pt
- Use integer font sizes only. Do not set fractional font sizes; PowerPoint should not show sizes with decimal points after opening the generated PPTX.
- Chinese body font: Microsoft YaHei (`微软雅黑`)
- English body font: Futura (`futura` if that is the installed font name); use Arial only as a fallback if Futura is unavailable
- Formula variables, mathematical letters, orbital symbols, and equation runs: Cambria Math. If the user says `Cambiria Math`, interpret it as Cambria Math.
- Brief English literature citations: Futura, 9 pt, unobtrusive but readable, and placed only in the bottom citation rail.

### Section Divider / Agenda Repeats

For longer decks, repeat the agenda page at section transitions. Highlight the active section in deep blue and gray out completed or inactive sections. Keep the agenda page title as `目录`.

### Ending Slide

Use a simple academic ending slide such as `谢谢各位专家！敬请批评指正！` or a user-provided acknowledgement. Keep it restrained and consistent with the deep-blue/red emphasis system.

## Visual Language

Use the template's deep academic palette:

- Primary deep blue: `#002060` for titles and structural text
- Secondary deep blue: `#133984` for filled bars, section labels, and emphasis blocks
- Dark navy: `#000066` for active agenda markers
- Red emphasis: `#C00000` for key scientific bottlenecks, conclusions, and highlighted terms
- Neutral gray: `#BFBFBF` for inactive agenda markers and secondary structure
- White background as the default canvas

Use red sparingly. Red marks claims, bottlenecks, important keywords, error/accuracy highlights, or final conclusions.

## Computational Chemistry And AI Chemistry Content Rules

When converting raw material, actively preserve and structure:

- methods: DFT, TDDFT, CASSCF, CASPT2, NEVPT2, DMRG, MRCI, CCSD(T), X2C, DKH, SOC, ECP, relativistic Hamiltonians, active spaces
- systems: metal complexes, rare earths, actinides, catalysts, batteries, optical materials, nuclear fuel cycle materials, functional materials
- quantities: energies, spin states, orbitals, active orbitals/electrons, kcal/mol, eV, cm^-1, Å, reaction barriers, oscillator strengths
- evidence: orbital diagrams, energy-level diagrams, reaction coordinates, benchmark tables, method-comparison matrices, workflow charts, literature comparison figures
- AI chemistry directions: molecular crystal generation, molecular/materials generative models, chemistry foundation models, graph neural networks, equivariant neural networks, diffusion models, flow matching, transformers, large language models for chemistry, multimodal molecular models, structure-property prediction, MD trajectory representation learning, and MD-parameter-to-structured-property prediction
- AI evidence: dataset curation, representation choice, model architecture, training objective, benchmark split, baseline comparison, ablation study, uncertainty/calibration, generated-structure validity, physical constraints, MD trajectory features, property-prediction metrics, and case studies

Do not simplify away scientific meaning. If a paragraph is dense, split it into a visual proof object plus concise labels rather than deleting key terms. For AI chemistry work, show the chain from chemical question -> data/trajectory/structure representation -> model -> prediction/generation result -> physical interpretation.

## Layout Families

Use varied academic layouts rather than repeating one grid:

- title + large scientific figure + right-side explanatory labels
- two-column method comparison
- top goal strip + central workflow
- equation block + annotated physical interpretation
- benchmark table with red/blue emphasis
- reaction/energy profile with direct labels
- orbital/electronic-structure schematic
- figure triptych with citation footers
- result-summary ladder or numbered claims
- summary/outlook slide with 3-4 concrete conclusions

Avoid three consecutive slides with the same composition.

## Source And Citation Handling

- Preserve citation text from the user's raw material.
- Do not place literature citations inside the main content area, figure labels, title block, or blue content bars unless the citation is part of a figure image from the source.
- Put slide-level citations at the very bottom of the slide in a dedicated citation rail, separated from the content by one thin black horizontal line.
- Use short footnote-style citations in Futura 9 pt for brief English references.
- If there are multiple citations on one slide, sort or preserve their reading order and place each citation on its own line in the bottom rail.
- Keep the citation rail visually quiet: black or dark gray text, no blue fill, no decorative box. The rail should look like the reference template's bottom footnote area.
- For Chinese author + English journal citations, keep the author text readable and journal text in Futura where possible.
- Do not invent papers, author names, journal titles, years, or DOI values.
- If a citation is incomplete, keep it as supplied and optionally mark it as `citation incomplete` in internal notes, not on the slide unless the user asks.

## Formula And Typography Rules

- Use Cambria Math for variables and equation symbols.
- Use normal text font for Chinese explanatory text around formulas.
- Keep subscripts/superscripts as real formatting when the presentation tool supports it.
- Do not rasterize formulas unless editable construction is impossible.
- If a formula must be rasterized, keep it high resolution and visually aligned with surrounding text.

## QA Checklist

Before delivering:

- Slide 1 has the generated core theme in white Microsoft YaHei 40 pt bold on deep-blue rectangle.
- Slide 1 title band spans the full or nearly full slide width and includes editable `汇报人：XXX` and `XXXX年X月` placeholders when no exact metadata is provided.
- Slide 2 title is `目录`, Microsoft YaHei 36 pt bold.
- Slide 2 has the standard long deep-blue divider line below `目录`.
- Agenda entries are Microsoft YaHei 32 pt bold, generated from source content, and visually uniform on the main agenda page.
- Body slide titles are Microsoft YaHei 32 pt deep blue.
- Body slides have a long deep-blue divider line below the title that spans nearly the full width.
- Body slides have consistent automatic page numbers embedded in the divider line at the right end, with the line continuing after the number.
- Body slide content uses the available page area well and does not look shrunken, underfilled, or shifted away from the reference-like full-page composition.
- Body text stays within 14-24 pt, except cover, agenda, citations, and page numbers.
- Brief English references are Futura 9 pt, placed only below a thin black bottom citation line, one citation per line.
- Formula variables and equation runs use Cambria Math where possible.
- No text overlaps figures, lines, page numbers, or citation footers.
- Figures and tables have enough room for labels.
- Every scientific claim has a visible proof object or source-derived support.
- The final PPTX is editable and renders cleanly.
- Inspect generated PPTX font sizes when feasible; reject fractional font sizes in editable text.

## User-Facing Delivery

Return the final PPTX path and a short note listing:

- number of slides
- source materials used
- whether any citations/formulas required fallback handling
- any missing source information that the user may want to fill later
