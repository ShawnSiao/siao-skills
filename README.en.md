# siao-skills

> Agent Skills for turning scattered materials into structured, source-aware, reusable analysis.

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-green)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20%7C%20Codex%20%7C%20Cursor-blue)](#installation)

Chinese: [README.md](README.md)

## Skills

### Siao Event Map

`siao-event-map` structures public event materials, screenshots, long posts, statements, news links, PDFs, comments, and complex narrative materials into:

- one-minute structured summaries
- people / organization / role maps
- timelines
- evidence credibility layers
- dispute matrices
- confirmed / unconfirmed / needs-verification lists
- information gaps and next verification steps
- optional image explainers, reading cards, and one-image summaries

It is not limited to online controversies. The same method can help readers map complex novels, history, policy documents, company incidents, and long-form investigations.

In Codex or ChatGPT environments with `imagegen`, `siao-event-map` can call `$imagegen` after the structured analysis to create PNG relationship maps, timeline cards, evidence-layer visuals, or reading aids. When the user asks for an image, do not substitute SVG, HTML, Mermaid-only output, or code-native diagrams.

### Siao World Cup Match Predictor

`siao-worldcup-match-predictor` creates source-labeled FIFA World Cup pre-match prediction briefs and completed-match reviews. It checks schedule, squads, injuries, tactics, rest/travel, weather, public sentiment, expert views, and public market movement before giving probabilities, likely scorelines, confidence, data gaps, and risk factors.

It is football analysis only. It does not provide betting advice, staking plans, parlays, bookmaker selection, handicap picks, or guaranteed outcomes.

## Example

```text
Use $siao-event-map to analyze these materials:
1. A's statement screenshot
2. B's long post
3. two news links
4. a reposted timeline from comments

Return a short summary, timeline, relationship graph, evidence layers, and verification gaps.
```

## Trigger Troubleshooting

Implicit skill triggering differs by runtime and thread state. To test reliably, use `$siao-event-map` in the same request that needs the skill, and start a fresh thread or reload the runtime after editing installed skill files. Asking later whether a skill was used only audits the previous turn; it cannot retroactively apply the skill.

The skill keeps uncertainty visible:

~~~markdown
This report only structures user-provided materials and verifiable public sources.
It does not make factual or legal determinations.

## Relationship Graph

```mermaid
graph TD
    A[Person A] -->|public collaboration: Source 1| C[Org C]
    B[Person B] -->|published statement: Source 2| A
    D[Online claim] -->|provided screenshots: needs verification| A
```
~~~

## Installation

After publishing the repo to GitHub:

```bash
npx skills add <your-github-user>/siao-skills
```

Claude Code plugin style:

```text
/plugin marketplace add <your-github-user>/siao-skills
/plugin install siao-skills
```

Manual single-skill install:

```bash
git clone https://github.com/<your-github-user>/siao-skills.git
cp -R siao-skills/skills/<skill-name> ~/.codex/skills/<skill-name>
```

## Skills

| Skill | Use for | Status |
|---|---|---|
| `siao-event-map` | Public events, disputes, screenshots, PDFs, timelines, relationship maps, evidence credibility, complex narrative reading, image explainers | MVP |
| `siao-worldcup-match-predictor` | FIFA World Cup pre-match prediction briefs, win/draw/loss probabilities, scoreline forecasts, advancement probabilities, completed-match prediction reviews | MVP |

## Example Prompts

```text
Use $siao-worldcup-match-predictor to create a World Cup Team A vs Team B pre-match prediction brief with probabilities, likely scoreline, data gaps, and risk factors. Do not provide betting advice.
```

## Principles

- Each skill must be independently distributable.
- `SKILL.md` stays concise; long templates and examples live in `references/`.
- Real-person disputes use source-labeled, privacy-preserving, non-defamatory language.
- Predictions include source timestamps, data gaps, confidence levels, and non-betting boundaries.
- README examples show outcomes before implementation details.
