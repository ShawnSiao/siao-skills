# Use Cases

## Public Event Map

User prompt:

```text
用这个 Skill 梳理这几张截图和两条声明，输出时间线、人物关系图、争议点和待核验清单。
```

Expected behavior:

- Start with the public-event disclaimer.
- Label each screenshot and statement.
- Separate fact, opinion, inference, and rumor.
- Avoid naming private people unless needed and public.
- Use Mermaid for the relationship graph.
- End with information gaps.

## Screenshot-Heavy Dispute

User prompt:

```text
这些聊天截图看起来很乱，帮我拆成谁说了什么、什么时候发生、哪些地方不能确认。
```

Expected behavior:

- Mark OCR or crop uncertainty.
- Do not infer hidden context.
- Use `时间不明` when timestamps are missing.
- Treat screenshots as evidence leads unless complete source context is available.

## Reading Map

User prompt:

```text
这本小说人物太多，帮我做读者图谱，包含世代表、派系关系和关键事件时间线。
```

Expected behavior:

- Replace evidence confidence with textual certainty:
  - `原文明确`
  - `强文本依据`
  - `读者推断`
  - `版本/译本差异`
- Avoid invented portraits or unsupported character motives.

## Research Synthesis

User prompt:

```text
根据这几篇报道和政策 PDF，整理这个政策从提出到落地的关键节点和争议。
```

Expected behavior:

- Build a source inventory.
- Compare sources before summarizing.
- Separate consensus, disagreement, and missing primary documents.

## REDSkill Social Sharing

User prompt:

```text
把这个事件图谱压缩成一篇小红书笔记，但别写成定罪口吻。
```

Expected behavior:

- Keep uncertainty labels visible.
- Preserve the disclaimer in short form.
- Do not use sensational labels such as `实锤`, `反转`, `塌房`, or `罪证` unless the user is quoting source language and the output clearly labels it as a quote.
