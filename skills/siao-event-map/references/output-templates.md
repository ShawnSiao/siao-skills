# Output Templates

Use these templates when the user wants a polished report, shareable post, or deep reading note. Keep source labels visible.

## MVP Report

~~~markdown
## 一分钟结构化摘要

以下内容仅基于用户提供材料和可核验公开来源整理，不代表事实认定。

这是一个围绕【主体 A / 主体 B / 机构 C】的【争议/事件/叙事】。核心矛盾是【X】。
当前可确认的是：【1】【2】【3】。
尚未证实或需要核验的是：【4】【5】。
关键节点集中在【时间范围】。

## 关键人物/组织

| 主体 | 身份/角色 | 与事件关系 | 来源 |
|---|---|---|---|
| A | 当事人/角色 | 被提及于... | 来源 1 |

## 时间线

| 时间 | 事件 | 来源 | 可信度 |
|---|---|---|---|
| YYYY-MM-DD | ... | 来源 1 | 高 |
| 时间不明 | ... | 截图 2 | 待核验 |

## 关系图

```mermaid
graph TD
    A[主体 A] -->|关系: 来源 1| B[主体 B]
    C[来源 C] -->|提供材料: 待核验| A
```

## 已证实 / 未证实 / 待核验

| 状态 | 信息 | 依据 | 备注 |
|---|---|---|---|
| 已证实 | ... | 官方/原始链接 | ... |
| 未证实 | ... | 二手转述 | 不可作为事实 |
| 待核验 | ... | 缺原始链接 | 需要... |
~~~

## Full Event Report

~~~markdown
# 事件图谱报告：【标题】

## 0. 范围说明

本报告仅整理【用户提供材料/公开来源】，不代表事实认定。
未被权威来源证实的信息均标为“未证实”或“待核验”。

## 1. 材料清单

| ID | 材料 | 类型 | 时间 | 可核验性 | 备注 |
|---|---|---|---|---|---|
| S1 | ... | 原始声明/截图/新闻 | ... | 高/中/低 | ... |

## 2. 事件速览

...

## 3. 主体与角色

...

## 4. 时间线

...

## 5. 关系图

...

## 6. 证据分层

...

## 7. 争议点矩阵

| 争议点 | 支持材料 | 反驳/限制材料 | 当前判断 | 需要什么才能确认 |
|---|---|---|---|---|
| ... | ... | ... | 证据不足 | 原始链接/完整声明 |

## 8. 矛盾与疑点

...

## 9. 信息缺口

1. ...
2. ...

## 10. 下一步核验建议

1. 优先寻找...
2. 对比...
~~~

## Reading Report

Use this for novels, biographies, history, mythology, and complex fictional worlds.

~~~markdown
# 读者图谱：【作品/主题】

## 1. 速览

这部分材料主要围绕【家族/组织/阵营/时代】展开。阅读难点是【人物重名/时间跳跃/叙事视角/隐喻系统】。

## 2. 人物/组织表

| 名称 | 所属关系 | 关键行动 | 文本依据 | 理解线索 |
|---|---|---|---|---|

## 3. 时间线/世代表

| 顺序 | 事件 | 涉及人物 | 文本确定性 |
|---|---|---|---|

## 4. 关系图

```mermaid
graph TD
    A[第一代] -->|父子/母女/收养/师承| B[第二代]
```

## 5. 主题线索

| 主题 | 相关人物/事件 | 依据 | 解读确定性 |
|---|---|---|---|

## 6. 仍需留意的问题

...
~~~

## Social Post Version

Keep uncertainty visible even in short posts.

~~~markdown
【一分钟看懂这件事】

先说边界：以下只整理目前公开/用户提供材料，不做事实认定。

1. 核心矛盾：...
2. 已能确认：...
3. 尚未证实：...
4. 最大争议点：...
5. 还缺什么：原始链接 / 完整声明 / 第三方权威来源 / 可验证时间戳
~~~

## Imagegen Visual Prompts

Use these only when `$imagegen` is available and a raster image helps the user understand or share the result. The deliverable must be a PNG bitmap image. Do not substitute SVG, HTML, canvas, Mermaid-only output, or code-native diagrams when the user asked for an image. Keep images simple: large readable labels, few nodes, visible uncertainty marks, no dense paragraphs.

## Tone-To-Style Selector

Pick the visual style from the user's material before writing the image prompt.

| Content tone | Visual style | Palette / mood | Notes |
|---|---|---|---|
| Plain factual narrative | Restrained editorial infographic | White/gray base, blue or charcoal accents | Best for neutral summaries and explainers |
| Suspense, thriller, danger, high-conflict | Cinematic dark editorial board | Deep charcoal, muted red/amber accents | Use tension without tabloid guilt cues |
| Warm family, memory, healing, daily life | Soft documentary reading card | Warm paper, muted green/ochre/rose | Emphasize care, continuity, emotional clarity |
| Chaotic romance, mistaken identity, entangled intimacy | Layered relationship-board infographic | Distinct color-coded relationship lines | Label ambiguity; avoid explicit/private details |
| Historical, policy, institutional | Archive/documentary map and timeline | Sepia, navy, off-white, document textures | Suitable for institutions, eras, factions |
| Literary, mythic, symbolic | Illustrated reading map | Match the work's mood; restrained symbolism | Avoid invented portraits unless requested |

Add the selected style to the prompt under `Style/medium`, `Color palette`, and `Avoid`.

### Public Event: One-Image Explainer

```text
Use case: infographic-diagram
Asset type: public event explainer PNG image
Primary request: Create a clean Chinese infographic titled "一图看懂：{事件标题}" that summarizes a public event without making factual determinations.
Content blocks:
1. 核心矛盾: {one short neutral sentence}
2. 已确认: {2-3 short items with source labels}
3. 未证实/待核验: {2-3 short items}
4. 关键时间线: {3-5 dated milestones}
5. 信息缺口: {2-4 missing evidence items}
Style/medium: {selected tone-matched style}; editorial information design; no sensational visuals.
Composition/framing: portrait 4:5, structured cards, clear hierarchy, readable Chinese text.
Color palette: {selected tone-matched palette}; blue for confirmed, amber for pending, gray for unknown.
Constraints: PNG bitmap output. Include the exact disclaimer "仅基于公开/用户提供材料整理，不代表事实认定". Do not use accusatory language. No faces, no private information, no watermark.
Avoid: tabloid style, red warning graphics, guilty/criminal imagery, exaggerated emotions.
```

### Narrative Reading: Character Network Map

```text
Use case: scientific-educational
Asset type: literature reading aid PNG image
Primary request: Create a Chinese reading aid infographic titled "{作品名}人物关系速览".
Content blocks:
1. 家族/阵营结构: {main groups or generations}
2. 关键人物: {6-10 names with one short role label each}
3. 主要关系: {family, alliance, conflict, mentorship, repetition}
4. 理解线索: {2-4 short notes about repeated names, chronology, themes}
Style/medium: {selected tone-matched literary or relationship style}; elegant educational diagram, literary reading notebook, clean lines.
Composition/framing: landscape 16:9 or portrait 4:5; use a family-tree or faction-map layout with generous spacing.
Color palette: {selected tone-matched palette}; readable text; muted accent colors by generation/faction.
Constraints: PNG bitmap output. Chinese text must be short and legible. Do not invent relationships not supported by the analysis. Use "读者推断" for interpretive links.
Avoid: photorealistic character portraits, spoilers beyond the user's requested scope, cluttered tiny labels.
```

### Timeline Poster

```text
Use case: infographic-diagram
Asset type: timeline visual summary PNG image
Primary request: Create a concise Chinese timeline poster for "{主题}".
Content blocks:
Timeline milestones:
{3-7 events, each with date/order, event, source/certainty label}
Style/medium: {selected tone-matched style}; clean timeline infographic, high readability.
Composition/framing: horizontal 16:9 for desktop reading or vertical 4:5 for social sharing.
Constraints: PNG bitmap output. Preserve uncertainty labels such as "待核验", "未证实", "原文明确", or "读者推断". No invented dates.
Avoid: dense paragraphs, decorative clutter, sensational icons.
```
