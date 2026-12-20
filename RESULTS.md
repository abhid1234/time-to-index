# Results

_Generated 2026-12-20 19:50 UTC · 105 events · 221 provider probes graded · 60 control probes · $1.00 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `exa/auto` | 10m–6.0h | 10m–6.0h | 64% (35–85) | 57% (41–72) | 1.4k chars | $7.13 | $55.00 | 54 |
| `parallel/advanced` | 10m–6.0h | 3.0d–3.0d | 69% (44–86) | 42% (29–58) | 994 chars | $5.19 | $25.00 | 53 |
| `parallel/fast` | 6.0h–24.1h | 3.0d–3.0d | 38% (14–69) | 30% (18–45) | 1.4k chars | $1.04 | $18.33 | 53 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 17% (3–56) | 21% (11–35) | 290 chars | $5.19 | $280.00 | 54 |

## Pipeline false-positive rate

| arm | payloads re-graded | false positives | rate (95% CI) | upper bound |
|---|---|---|---|---|
| `brave/web` | 37 | 0 | 0.0% (0–9) | 9% |
| `exa/auto` | 36 | 0 | 0.0% (0–10) | 10% |
| `parallel/advanced` | 36 | 0 | 0.0% (0–10) | 10% |
| `parallel/fast` | 36 | 0 | 0.0% (0–10) | 10% |

_Counterfactuals not registry-verified in this render; `tti decoy` verifies them. Zero observed is not a zero rate; quote the upper bound._
## Pre-registration

```
  plan bac218770f209b20 · v1 · registered 2026-08-31
  · Declared in the plan, not enabled in this run (no key): serper/search, tavily/basic
```
