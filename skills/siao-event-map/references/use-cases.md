# Use Cases

## Public Controversy

Input:

- Long article alleging misconduct.
- Screenshots of statements from multiple parties.
- News links and reposted summaries.

Output:

- Source inventory.
- Neutral event overview.
- Timeline.
- Relationship graph.
- Evidence tiers.
- Dispute matrix.
- Information gaps and verification checklist.

Key risk:

- Do not convert allegations into factual findings.

## "吃瓜" Social Media Materials

Input:

- Weibo/Xiaohongshu/X screenshots.
- Comment threads.
- Anonymous claims.
- Reposted chat logs.

Output:

- One-minute summary.
- What is shown directly vs what is inferred.
- Low-confidence rumor bucket.
- Missing original links and timestamps.

Key risk:

- Cropped screenshots and comment claims usually belong in `中低` or `低`.

## Literary Reading: Multi-Generation Novel

Input:

- User asks to clarify repeated names, generational structure, major relationships, and chronology.

Output:

- Generation table.
- Character network graph.
- Character role map.
- Chronology of the main setting and central group.
- Theme map: repetition, memory, violence, myth/history, identity.
- Optional `$imagegen` reading aid: a generation-map or character-map image when the user asks for `图片`, `一图看懂`, `阅读卡片`, or when the repeated names make the text-only map hard to scan.

Use textual certainty instead of evidence credibility:

| Label | Meaning |
|---|---|
| 原文明确 | Directly stated in the work |
| 强文本依据 | Strongly implied by repeated passages |
| 读者推断 | Interpretive, plausible, not settled |
| 版本/译本差异 | Depends on edition or translation |

Example graph style:

```mermaid
graph TD
    A[第一代人物 A] -->|伴侣| B[第一代人物 B]
    A -->|后代| C[第二代人物 C]
    A -->|后代| D[第二代人物 D]
    B -->|记忆/秩序线索| E[核心群体]
```

Optional image prompt:

```text
Use the Narrative Reading: Character Network Map template in output-templates.md. Keep the image focused on generations and repeated names. Do not add invented portraits or unsupported relationships.
```

## Historical Or Policy Analysis

Input:

- Multiple historical articles, official documents, speeches, policy PDFs.

Output:

- Chronology.
- Actor map.
- Claim/source comparison.
- Consensus and disagreement.
- Evidence quality and archival gaps.

Key risk:

- Distinguish primary-source facts from historians' interpretations.

## Company/Product Incident

Input:

- Company announcement, customer complaints, product outage screenshots, media coverage.

Output:

- Incident timeline.
- Stakeholder map.
- Confirmed service facts.
- Claims from users vs company response.
- Open questions for support/legal/PR.

Key risk:

- Do not infer intent or liability from outage symptoms alone.
