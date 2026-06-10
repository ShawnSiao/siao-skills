---
name: siao-worldcup-match-predictor
description: Use when the user explicitly asks for siao-worldcup-match-predictor or $siao-worldcup-match-predictor, or asks for FIFA World Cup/世界杯 match prediction, 赛前预测, 比分预测, 胜平负概率, 晋级概率, prediction brief, or post-match prediction review.
---

# World Cup Match Predictor

## Purpose

Use this skill to produce evidence-based FIFA World Cup match predictions. Treat predictions as editorial analysis, not betting, financial, or investment advice. Publish concise reasoning summaries only; do not reveal or store hidden chain-of-thought.

Scope: use this for FIFA World Cup finals matches and directly related official World Cup match analysis. If the user asks about club football, other competitions, or general sports betting, say this skill is World Cup-focused and either provide a clearly scoped one-off football analysis or recommend a separate broader football skill.

## Portability Rules

- Do not assume any fixed project folders, filenames, schemas, scripts, or validation commands exist.
- First inspect the user's request and current workspace, then reuse whatever conventions are already present.
- If no local convention exists, produce a self-contained prediction brief in the response or in the user-requested output location.
- If the user asks for files but gives no structure, choose simple human-readable Markdown plus optional structured JSON only when useful.
- Use exact dates and source timestamps for time-sensitive facts.

## Data Freshness

Match predictions are time-sensitive. Before making or refreshing a prediction, browse or otherwise verify the latest available facts when tools permit. Squad lists, injuries, suspensions, weather, kickoff time, venue, odds movement, lineups, and expert views can change quickly.

If live verification is unavailable:

- clearly state that the prediction is provisional
- mark unavailable dimensions as data gaps
- do not assign high confidence
- avoid exact-looking probabilities beyond what the evidence supports
- ask the user for current source links when the missing data could materially change the result

## Evidence Inputs

Verify current facts from official or reputable sources before making or refreshing a prediction. Prefer:

- official match schedule, kickoff time, venue, host city, and stage
- FIFA ranking snapshots and ranking movement
- official squad lists, injuries, suspensions, and player availability
- recent competitive form and opponent strength
- tactical matchup, likely formations, pressing/build-up style, set pieces, and expected lineups
- key player quality, role fit, minutes load, club form, national-team form, and matchup advantages
- rest days, travel load, time zone changes, altitude, climate, and home/host context
- head-to-head history, tournament history, and stylistic history, weighted lightly when squads or coaches have changed
- weather, pitch condition, and venue-specific effects
- psychological context: pressure, motivation, elimination risk, opening-match tension, rivalry, morale, and coach stability
- public sentiment and media narrative, treated as context rather than proof
- reputable expert views, with disagreement noted instead of averaged away
- group table or knockout incentive context
- reputable market odds and odds movement only when clearly labeled and not treated as certainty

When facts are unavailable, say so and lower confidence instead of inventing details.

## Betting Boundary

Predictions are for editorial football analysis only.

Do not provide:

- betting advice, staking plans, bankroll sizing, or wager amounts
- parlay / 串关 recommendations
- handicap, over-under, Asian handicap, arbitrage, or bookmaker selection advice
- claims of guaranteed profit, lock picks, sure wins, or insider certainty
- instructions optimized for gambling execution

Odds may be used only as a public market-sentiment signal, clearly labeled as such. If the user asks for betting-oriented output, refuse that part and offer a non-betting match analysis with probabilities, evidence, uncertainty, and risk factors.

## Pre-Prediction Evidence Gate

Do not give the final predicted result, scoreline, or probabilities until after an explicit evidence pass covers all required dimensions:

| Dimension | Required check |
| --- | --- |
| Tactics | formations, style matchup, pressing, transitions, set pieces |
| Players | key players, role fit, form, depth, minutes load |
| Injuries | injuries, suspensions, doubtful players, late fitness news |
| Schedule | rest, travel, time zones, altitude, fixture congestion |
| History | head-to-head, tournament history, stylistic history |
| Public sentiment | media narrative, fan expectations, controversy, morale signals |
| Weather | forecast, temperature, rain/wind, pitch and venue conditions |
| Psychology | pressure, motivation, rivalry, elimination stakes, confidence |
| Odds movement | opening/current odds, meaningful line movement, market disagreement |
| Expert views | reputable previews, analyst consensus, dissenting expert arguments |

For each dimension, record one of: `supports Team A`, `supports draw`, `supports Team B`, `mixed`, or `unavailable`. If a dimension is unavailable, label it as a data gap and reduce confidence when appropriate. Never invent evidence to complete the gate.

## Prediction Method

1. Define the match context: teams, stage, kickoff, venue, and competitive incentives.
2. Build a source snapshot with URLs or citations and a verification timestamp.
3. Complete the Pre-Prediction Evidence Gate across tactics, players, injuries, schedule, history, public sentiment, weather, psychology, odds movement, and expert views.
4. Compare baseline team strength, squad quality, availability, form, tactics, and venue/travel factors.
5. Estimate probabilities. For group-stage matches, include Team A win, draw, and Team B win. For knockout matches, separate regulation-time probabilities from advancement probabilities.
6. Pick a predicted scoreline that matches the probability distribution and expected match script.
7. Assign confidence as low, medium-low, medium, medium-high, or high.
8. List risk factors that could change the result.

Probabilities should sum to 100% or 1.00. Avoid false precision when the input data is thin.

Use broad probability bands when evidence is thin:

| Confidence | Probability style |
| --- | --- |
| Low | broad ranges only, such as 35-40% |
| Medium | rounded numbers, such as 42% |
| High | still avoid false precision beyond whole percentages |

## Prediction Brief Template

Use this structure unless the target project already has a stricter format:

```markdown
# <Team A> vs <Team B> Prediction

## Match Context

- Match: <Team A> vs <Team B>
- Stage: <stage>
- Kickoff: <date and time with timezone>
- Venue: <stadium, city>
- Source snapshot: <timestamp>

## Evidence Pass

| Dimension | Read | Lean |
| --- | --- | --- |
| Tactics | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Players | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Injuries | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Schedule | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| History | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Public sentiment | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Weather | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Psychology | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Odds movement | <summary> | <Team A/draw/Team B/mixed/unavailable> |
| Expert views | <summary> | <Team A/draw/Team B/mixed/unavailable> |

## Prediction

| Outcome | Probability |
| --- | ---: |
| <Team A> win | <percent> |
| Draw | <percent> |
| <Team B> win | <percent> |

- Predicted result: <winner or draw>
- Predicted scoreline: <score>
- Confidence: <level>

## Factual Basis

- <verified fact>
- <verified fact>
- <known data gap, if any>

## Prediction Logic

1. <concise reasoning summary>
2. <concise reasoning summary>
3. <concise reasoning summary>

## Risk Factors

- <risk>
- <risk>

## Source Snapshot

- <source name>: <URL or citation>
- Verified at: <timestamp>

## Disclaimer

This is a football match prediction only. It does not constitute betting advice, investment advice, financial advice, or any guarantee of outcome.
```

## Completed Match Review

When reviewing a finished match, compare:

- predicted winner vs actual winner
- predicted scoreline vs final score
- assumptions that held up
- assumptions that failed
- model adjustment notes for future matches

Use `correct`, `partial`, or `wrong` only if the target project needs a rating.

## Self-Check

Before finalizing:

- current facts were verified from official or reputable sources
- tactics, players, injuries, schedule, history, public sentiment, weather, psychology, odds movement, and expert views were each checked or explicitly marked unavailable
- source snapshot and exact dates are present
- probabilities sum correctly
- confidence reflects data quality
- unavailable facts are labeled as gaps
- betting requests were not answered with staking, odds-picking, or gambling execution advice
- no hidden chain-of-thought is included
- disclaimers are present
- any existing local validation commands were run, or the absence of such commands is stated
