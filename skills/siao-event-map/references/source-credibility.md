# Source Credibility Reference

Use this reference when assigning evidence confidence. Rate the source and the claim separately: a reliable source can report an unverified allegation, and an unreliable source can still contain a verifiable timestamp or direct quote.

## Evidence Tiers

| Tier | Label | Typical sources | Use in output |
|---|---|---|---|
| 1 | 高 | Official notices, court documents, regulator records, company filings, direct public statements, archived original links | `可确认` if the claim directly follows from the source |
| 2 | 中高 | Original screenshots with visible account/time/context, complete recordings, first-party posts, signed statements, reputable news citing named sources | `材料显示` with source caveats |
| 3 | 中 | Partial screenshots, OCR text, summarized statements with some metadata, multiple consistent secondary reports | `较有依据，但仍需原始材料` |
| 4 | 中低 | Anonymous summaries, comment screenshots, marketing-account reposts, hearsay with some contextual detail | `未证实，作为线索保留` |
| 5 | 低 | No source, no timestamp, no accountable subject, chain repost, cropped image without context | `传闻/无法核验` |

## Claim-Level Adjustments

Increase confidence when:

- The original link is available and archived.
- The date, account, platform, and surrounding context are visible.
- Multiple independent primary sources align.
- A named party confirms a narrow factual point.

Decrease confidence when:

- The material is cropped, edited, translated without original, or missing timestamp.
- The same screenshot appears only through reposts.
- The source has a direct incentive to mislead.
- The claim combines fact with motive, intent, or moral judgment.
- The material concerns private relationships, sex, minors, crime, medical status, or identity.

## Split Compound Claims

Do not rate a bundled sentence as one unit.

Bad:

| Claim | Confidence |
|---|---|
| A knew about B's conduct and helped cover it up | 中 |

Better:

| Claim | Confidence | Reason |
|---|---|---|
| A and B had a working relationship | 高 | Source 1 shows public collaboration |
| A knew about the alleged conduct | 低 | Only anonymous repost says this |
| A helped cover it up | 低 | No direct evidence in materials |

## Confidence Language

| Confidence | Suggested wording |
|---|---|
| 高 | `公开材料可确认` / `来源直接显示` |
| 中高 | `材料较完整，可信度较高` |
| 中 | `有一定依据，但仍需原始链接或完整上下文` |
| 中低 | `只能作为线索，不能作为事实认定` |
| 低 | `无可靠来源，暂按未证实处理` |
| 待核验 | `缺少必要上下文，无法判断` |
