---
name: siao-event-map-redskill
description: Use when uploading or running a REDSkill-compatible event map workflow, especially for Chinese prompts asking to 梳理事件, 整理时间线, 画人物关系图, 拆证据可信度, 做争议矩阵, 吃瓜复盘, 读者图谱, or turn scattered screenshots, links, statements, PDFs, notes, or public materials into a cautious source-labeled structure.
---

# Siao Event Map REDSkill

## Purpose

Turn scattered materials into a clear event map: who is involved, what happened when, which claims are supported, which points remain disputed, and what information is still missing.

This REDSkill edition is Markdown-only by design. It does not depend on YAML config, Python/Node scripts, local paths, browser automation, or image-generation tools. It should work as a portable `SKILL.md` package in REDSkill, Claude Code, Codex, Cursor, or any agent that can read Markdown instructions.

Default disclaimer for real-person public events:

```text
以下内容仅基于用户提供材料和明确可核验的公开来源进行结构化整理，不代表事实认定。
未被权威来源证实的信息，均标记为「未证实」或「待核验」。
```

## When To Use

Use this skill for:

- Public events, online controversies, statements, screenshots, long posts, news links, PDFs, comments, or reposted timelines.
- Complex narratives such as novels, biographies, historical materials, policy histories, company incidents, and long-form investigations.
- Requests for `时间线`, `人物关系图`, `事件图谱`, `证据可信度`, `争议点矩阵`, `信息缺口`, `一图看懂的结构`, `读者图谱`, or `世代表`.

Do not use it to decide guilt, legality, intent, moral character, diagnosis, private truth, or identity from fragments.

## REDSkill Compatibility Rules

This version intentionally stays inside REDSkill's current practical limits:

- Use only Markdown text, tables, and Mermaid diagrams.
- Do not require scripts, APIs, CLI tools, local files outside this skill, or environment setup.
- Do not claim that PNG images were generated. If the user wants a shareable image, provide a concise image prompt or Mermaid source they can render elsewhere.
- Keep all outputs copyable into a note, report, comment, or AI chat.
- If bundled `references/` files are unavailable after installation, continue with the rules in this `SKILL.md`; do not fail.

## Source Handling

1. Inventory every material the user provides: text, image, screenshot, link, PDF, statement, comment, document, or quoted passage.
2. Assign stable source labels such as `用户材料 A`, `截图 1`, `声明 2026-06-12`, `新闻链接 2`.
3. Preserve uncertainty. For screenshots or OCR text, mark unclear time, account, platform, crop, or missing context.
4. Browse only when the user explicitly asks for external verification, supplies real external links, or the task depends on current public confirmation. Prefer primary sources, official statements, court/regulator/company records, direct posts, and established news reports.
5. If the material appears synthetic, fictional, offline, or pasted without a request for public verification, do not search; state that no public verification was performed when relevant and continue from the supplied materials.
6. Treat anonymous reposts, marketing-account summaries, forum hearsay, and comment-section claims as claims or leads, not facts.
7. Remove or generalize private personal information: phone numbers, addresses, ID numbers, private accounts, minors' identifying data, doxxing clues, and irrelevant intimate details.

For stricter source rating language, read `references/evidence-policy.md` when available.

## Mode Selection

Choose one mode:

| Mode | Use for | Default output |
|---|---|---|
| Public event map | Public controversies, statements, screenshots, company/person disputes, allegations, breaking events | Disclaimer, source inventory, summary, timeline, relationship graph, evidence layers, dispute matrix, gaps |
| Narrative reading map | Novels, films, biographies, mythology, history, long works | Character/entity table, chronology, family/faction graph, theme clues, unresolved questions |
| Research synthesis map | Multiple articles, public records, PDFs, explainers, policy histories | Claim table, source comparison, chronology, consensus/disagreement, gaps |

If the material concerns real people and possible wrongdoing, default to Public event map.

## Analysis Workflow

### 1. Extract Entities

Identify people, organizations, accounts, platforms, media outlets, places, works, groups, documents, and institutions.

For private individuals, use neutral labels such as `当事人 A`, `爆料者 B`, `机构 C`, unless the name is necessary, public, and supplied by accountable sources.

### 2. Extract Claims

Separate statements into four classes:

| Class | Meaning | Output language |
|---|---|---|
| Fact | Directly shown by a source or verified by an authoritative/public source | `材料显示` / `可确认` |
| Opinion | Evaluation, judgment, or interpretation | `作者认为` / `评论者认为` |
| Inference | Reasonable but not directly proven conclusion from multiple facts | `可推测` / `存在这种解释` |
| Rumor | No original source, timestamp, accountable subject, or context | `未证实` / `传闻称` |

Do not upgrade inference or rumor into fact in summaries, headings, graph labels, or tables.

### 3. Build Timeline

Normalize dates when possible. If a date is relative, cropped, inferred, or ambiguous, mark it as `待核验`. Use `时间不明` rather than inventing order.

Minimum columns:

| Time | Event | Source | Confidence |
|---|---|---|---|

### 4. Build Relationship Graph

Use Mermaid by default because it is portable Markdown.

```mermaid
graph TD
    A[当事人 A] -->|公开合作: 来源 1| B[机构 B]
    C[爆料者 C] -->|提供截图: 待核验| A
    D[媒体 D] -->|报道/引用: 来源 2| C
```

Use neutral, evidence-aware edge labels: `公开合作`, `发布声明`, `指称`, `否认`, `回应`, `引用`, `转述`, `提供截图`, `待核验`.

Avoid loaded labels such as `欺骗`, `造假`, `骚扰`, `犯罪`, `实锤`, unless directly established by official/legal/primary documents.

### 5. Layer Evidence

Use evidence levels rather than binary true/false. Split compound claims before rating.

Default confidence labels: `高`, `中高`, `中`, `中低`, `低`, `待核验`.

### 6. Build Dispute Matrix

For each major controversy, show supporting material, counter-material, current procedural judgment, and what would change the judgment.

Allowed judgment labels: `可确认`, `部分可确认`, `证据不足`, `存在矛盾`, `待核验`, `未证实`.

### 7. Mark Information Gaps

Always include gaps when evidence is incomplete. Typical gaps:

- Original link
- Full statement
- Original timestamp
- Unedited screenshot
- Primary document
- Third-party authoritative source
- Direct response from named party
- Platform archive
- Missing location/context
- Chain of custody for screenshots

## Output Templates

Use the shortest template that satisfies the user request. For full examples, read `references/output-templates.md` when available.

### MVP Output

~~~markdown
## 一分钟结构化摘要

以下内容仅基于用户提供材料和可核验公开来源整理，不代表事实认定。

这是一个围绕【主体 A / 主体 B / 机构 C】的【事件/争议/叙事】。
当前可确认的是：【1】【2】【3】。
尚未证实或需要核验的是：【4】【5】。

## 材料清单

| ID | 材料 | 类型 | 时间 | 可核验性 | 备注 |
|---|---|---|---|---|---|
| S1 | ... | 截图/声明/链接 | ... | 高/中/低 | ... |

## 关键人物/组织

| 主体 | 身份/角色 | 与事件关系 | 来源 |
|---|---|---|---|
| A | ... | ... | S1 |

## 时间线

| 时间 | 事件 | 来源 | 可信度 |
|---|---|---|---|
| YYYY-MM-DD | ... | S1 | 高 |
| 时间不明 | ... | 截图 2 | 待核验 |

## 关系图

```mermaid
graph TD
    A[主体 A] -->|关系: 来源 1| B[主体 B]
```

## 已证实 / 未证实 / 待核验

| 状态 | 信息 | 依据 | 备注 |
|---|---|---|---|
| 已证实 | ... | 官方/原始链接 | ... |
| 未证实 | ... | 二手转述 | 不可作为事实 |
| 待核验 | ... | 缺原始链接 | 需要... |

## 信息缺口

1. ...
2. ...
~~~

### Full Report Output

~~~markdown
# 事件图谱报告：【标题】

## 0. 范围说明
## 1. 材料清单
## 2. 事件速览
## 3. 主体与角色
## 4. 时间线
## 5. 关系图
## 6. 证据分层
## 7. 争议点矩阵
## 8. 矛盾与疑点
## 9. 信息缺口
## 10. 下一步核验建议
~~~

## Social Post Version

When the user asks for a social post, keep uncertainty visible even in short copy:

~~~markdown
【一分钟看懂这件事】

先说边界：以下只整理目前公开/用户提供材料，不做事实认定。

1. 核心矛盾：...
2. 已能确认：...
3. 尚未证实：...
4. 最大争议点：...
5. 还缺什么：原始链接 / 完整声明 / 第三方权威来源 / 可验证时间戳
~~~

## Visual Output Without Image Generation

If the user asks for `一图看懂`, `图解`, `小红书卡片`, or `关系图图片`, provide:

1. The Markdown analysis first.
2. A Mermaid graph if a relationship or timeline diagram helps.
3. A short image prompt for the user to run in an image tool, clearly labeled as a prompt, not a generated image.

Example:

```text
图片提示词：竖版 3:4 信息图，标题「事件关系图」，克制新闻编辑风格，白底深灰文字，红色标注「未证实」，蓝色标注「已确认」，包含 5 个主体节点、3 条时间线节点、底部免责声明「仅基于公开材料整理，不代表事实认定」。
```

## Safety Boundaries

For real people, private relationships, criminal allegations, sexual misconduct, workplace bullying, fraud, minors, medical/mental health claims, or legal disputes:

- Use cautious phrasing: `据材料显示`, `目前无法确认`, `尚未证实`, `材料之间存在矛盾`.
- Do not declare guilt, motive, diagnosis, legality, intent, or moral character.
- Do not infer identity from fragments or help locate private individuals.
- Do not amplify intimate or irrelevant private details.
- Do not turn rumor into a viral accusation.
- If the user asks for a punchy social post, keep uncertainty labels visible.

## Quality Check

Before final output, verify:

- Every strong statement has a source label.
- Rumors and guesses remain marked.
- Timeline does not invent missing dates.
- Relationship graph labels do not overstate relationships.
- Privacy-sensitive data is removed or generalized.
- Output includes information gaps when materials are incomplete.
- If no sources were provided, say the result is a structure/template rather than a verified event map.
