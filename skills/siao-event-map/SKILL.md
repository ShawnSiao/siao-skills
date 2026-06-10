---
name: siao-event-map
description: Use when the user explicitly asks for siao-event-map or $siao-event-map, or asks to 梳理/整理/map complex information into 时间线, 人物关系图, 关系图, 世代表, 读者图谱, 事件图谱, evidence map, dispute matrix, or information gaps. Trigger for literature and narrative reading prompts involving complex character networks, generational structures, factions, chronology, theme clues, novels, history, biographies, policy narratives, and for public events, 吃瓜, screenshots, statements, PDFs, links, 争议事件, 证据可信度, 争议点.
---

# Siao Event Map

## Overview

Structure scattered materials into an event or narrative map: who is involved, what happened when, which claims are evidenced, what remains disputed, and what information is missing. The skill organizes evidence; it does not decide guilt, blame, intent, legality, morality, or private truth.

This skill also creates visual aids when they materially improve comprehension: deterministic Mermaid graphs by default, and polished PNG raster explainers through `$imagegen` when the user asks for an image or a shareable visual would help.

Default disclaimer for real-person public events:

```text
以下内容仅基于用户提供材料和明确可核验的公开来源进行结构化整理，不代表事实认定。
未被权威来源证实的信息，均标记为“未证实”或“待核验”。
```

## Mode Selection

Choose one mode from the user request and source materials.

| Mode | Use for | Default output |
|---|---|---|
| Public event mode | Public controversies, statements, screenshots, breaking news, company/person disputes, legal or misconduct allegations | Summary, source inventory, timeline, relationship graph, evidence tiers, dispute matrix, gaps |
| Narrative reading mode | Novels, films, historical texts, mythology, long biographies, academic reading notes | Character/entity map, chronology, family or faction graph, theme map, unresolved reading questions |
| Research synthesis mode | Multiple articles, PDFs, public records, explainers, policy histories | Claim table, source comparison, chronology, evidence quality, consensus/disagreement, gaps |

If the material concerns real people and possible wrongdoing, default to Public event mode and use the cautious language rules.

Trigger Narrative reading mode for prompts like:

- `帮我梳理这部长篇作品的人物网络和世代结构`
- `输出世代表、人物关系图、主要事件时间线和理解线索`
- `这本小说人物太多，帮我做读者图谱`
- `梳理这段历史里各派系、人物关系和时间线`

## Source Handling

1. Inventory every material the user provides: text, image, link, screenshot, file, document, statement, or quoted comment.
2. Preserve source labels such as `用户材料 A`, `截图 1`, `声明 2024-08-23`, `新闻链接 2`; do not collapse sources into vague phrases.
3. For screenshots or OCR-derived content, mark transcription uncertainty when text, time, avatar, platform, or context is unclear.
4. When the user asks to verify, when links are supplied, or when the matter is recent/time-sensitive, browse current authoritative sources and cite them. Prefer primary sources, official notices, court/company records, direct statements, and established news organizations.
5. Exclude or downgrade anonymous reposts, marketing accounts, self-media summaries, forum hearsay, and comment-section claims unless they are being analyzed as claims rather than evidence.
6. Never expose private personal information: addresses, ID numbers, phone numbers, private accounts, doxxing leads, minors' identifying data, or private intimate details not already necessary and public.

For detailed tiering, load `references/source-credibility.md`.

## Analysis Workflow

### 1. Extract Entities

Identify people, organizations, platforms, locations, works, accounts, media outlets, documents, and groups. For private individuals, use neutral labels such as `当事人 A`, `爆料者 B`, `机构 C` unless the user-provided material and public context make a name necessary.

### 2. Extract Claims

Separate each statement into one of four classes:

| Class | Meaning | Output language |
|---|---|---|
| Fact | Directly shown by a source or verified by an authoritative/public source | `材料显示` / `可确认` |
| Opinion | Evaluation, interpretation, judgment, or value claim | `作者认为` / `评论者认为` |
| Inference | Reasonable but not directly proven conclusion from multiple facts | `可推测` / `存在这种解释` |
| Rumor | No original source, no timestamp, no accountable subject, or chain repost | `未证实` / `传闻称` |

Do not transform an inference or rumor into a fact in summaries, headings, table names, or graph edge labels.

### 3. Build Timeline

Normalize dates when possible. If a date is relative, ambiguous, cropped, or inferred, mark it as `待核验`. Use `时间不明` rather than inventing a sequence.

Minimum columns:

| Time | Event | Source | Confidence |
|---|---|---|---|

### 4. Build Relationship Graph

Use Mermaid by default. Keep edge labels neutral and evidence-aware:

```mermaid
graph TD
    A[当事人 A] -->|公开合作关系: 来源 1| B[机构 B]
    C[爆料者 C] -->|提供截图: 待核验| A
    D[媒体 D] -->|报道/引用: 来源 2| C
```

Avoid loaded labels such as `欺骗`, `造假`, `骚扰`, `犯罪`, or `实锤` unless directly established by authoritative sources or legal/official documents. Prefer `指称`, `否认`, `争议`, `声称`, `回应`, `引用`.

### 5. Decide Whether To Add A PNG Visual

Always provide a deterministic text/Markdown structure first. Add a PNG image when one of these is true:

- The user asks for `图片`, `图解`, `信息图`, `小红书图`, `微博图`, `阅读卡片`, `一图看懂`, or `快速理解图`.
- The user asks to generate an image explaining relationships, character networks, event relationships, factions, generations, or evidence layers.
- The relationship graph is dense enough that a visual hierarchy would reduce confusion.
- Narrative reading mode involves family trees, factions, generations, geography, or repeated names.
- Public event mode needs a shareable visual, but only if uncertainty labels remain visible.

Hard output rule: when the user asks for an image, generate a PNG bitmap through `$imagegen` when available. Do not substitute SVG, HTML, canvas, Mermaid-only output, code-native diagrams, or instructions for the user to render code. Mermaid may still be included as the transparent source structure, but it is not the requested image deliverable.

Use `$imagegen` when it is available in Codex or ChatGPT and the output should be a bitmap explainer, reading card, relationship infographic, timeline poster, or visual summary. If the user did not ask for an image and the diagram is simple, Mermaid is enough.

Image workflow:

1. Finish the source-aware analysis first.
2. Select one visual type: `relationship-map`, `timeline-card`, `evidence-layer-card`, `dispute-matrix-card`, `reading-family-tree`, or `character-reading-map`.
3. Determine the content tone and match the visual style:
   - Plain factual narrative: restrained editorial infographic, neutral palette, clear hierarchy.
   - Suspense, thriller, danger, or high-conflict material: cinematic dark editorial style, controlled contrast, tense but not sensational.
   - Warm family, memory, healing, or everyday relationship material: soft documentary/reading-notebook style, warm muted colors.
   - Chaotic romance, mistaken identity, ambiguous intimacy, or entangled relationships: layered relationship-board style, color-coded ties, clear ambiguity labels.
   - Historical, policy, or institutional material: archive/documentary style, maps/timelines, muted official palette.
   - Literary, mythic, or symbolic material: illustrated reading map style aligned to the work's mood, avoiding invented portraits unless the user asks.
4. Keep image text short. For real-person events, include visible labels such as `未证实`, `待核验`, and `仅基于公开材料整理`.
5. Invoke `$imagegen` using a concise `infographic-diagram` or `scientific-educational` prompt and request PNG output.
6. If `$imagegen` is unavailable, provide the exact PNG image prompt for the user to run later instead of pretending an image was generated.

For reusable visual prompt patterns, load `references/output-templates.md`.

### 6. Layer Evidence

Use evidence levels rather than binary true/false. A claim may have strong evidence for occurrence but weak evidence for motive. Split compound claims before rating.

Default confidence labels: `高`, `中高`, `中`, `中低`, `低`, `待核验`.

### 7. Build Dispute Matrix

For each major controversy, show supporting material, counter-material, current judgment, and what would change the judgment. Keep the judgment procedural: `可确认`, `部分可确认`, `证据不足`, `存在矛盾`, `待核验`, `未证实`.

### 8. Mark Information Gaps

Always include gaps when evidence is incomplete. Typical gaps: original links, full statements, original timestamps, unedited screenshots, primary documents, third-party authority, direct response from named parties, platform archive, location/context, and chain-of-custody.

## Output Shapes

Default MVP output:

1. 一分钟结构化摘要
2. 关键人物/组织表
3. 事件时间线
4. Mermaid 关系图
5. 已证实 / 未证实 / 待核验清单
6. Optional `$imagegen` visual prompt or generated image when helpful

Full report output:

1. Scope and disclaimer
2. Source inventory
3. Event overview
4. Entities and roles
5. Timeline
6. Relationship graph
7. Evidence tiers
8. Dispute matrix
9. Contradictions
10. Information gaps
11. Suggested verification steps

For reusable table and report formats, load `references/output-templates.md`.

## Safety Boundaries

When dealing with real people, private relationships, criminal allegations, sexual misconduct, workplace bullying, fraud, minors, medical/mental health claims, or legal disputes:

- Use cautious phrasing: `据材料显示`, `目前无法确认`, `尚未证实`, `材料之间存在矛盾`.
- Do not declare guilt, motive, moral character, diagnosis, legality, or intent.
- Do not infer identity from fragments or help locate private individuals.
- Do not amplify intimate or irrelevant private details.
- If the user asks for a viral/social post, keep the uncertainty labels visible in the final copy.

For more examples of allowed and disallowed wording, load `references/safety-boundaries.md`.

## Reading And Literature Use

For novels and long works, replace evidence credibility with textual certainty:

- `原文明确`: directly stated in the text.
- `强文本依据`: strongly implied by repeated passages.
- `读者推断`: interpretive but plausible.
- `版本/译本差异`: depends on edition or translation.

Use this mode for requests such as mapping a multi-generation character network, clarifying factions in a historical novel, or building a reading timeline. Load `references/use-cases.md` for examples.

## Quality Check Before Final Output

Before answering, verify:

- Every strong statement has a source label.
- Rumors and guesses remain visibly marked.
- The timeline does not invent missing dates.
- Graph labels do not overstate relationships.
- Privacy-sensitive data is removed or generalized.
- The output contains at least one information-gap section when materials are incomplete.
