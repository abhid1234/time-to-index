# Results

_Generated 2026-12-23 20:06 UTC · 107 events · 225 provider probes graded · 61 control probes · $1.01 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `exa/auto` | 10m–6.0h | 10m–6.0h | 67% (39–86) | 57% (41–72) | 1.4k chars | $7.13 | $49.00 | 55 |
| `parallel/advanced` | 10m–6.0h | 3.0d–3.0d | 71% (47–87) | 42% (29–58) | 1.1k chars | $5.19 | $23.33 | 54 |
| `parallel/fast` | 6.0h–24.1h | 3.0d–3.0d | 44% (19–73) | 30% (18–45) | 1.4k chars | $1.04 | $14.00 | 54 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 17% (3–56) | 23% (13–37) | 290 chars | $5.18 | $285.00 | 55 |

## Pipeline false-positive rate

| arm | payloads re-graded | false positives | rate (95% CI) | upper bound |
|---|---|---|---|---|
| `brave/web` | 38 | 0 | 0.0% (0–9) | 9% |
| `exa/auto` | 37 | 0 | 0.0% (0–9) | 9% |
| `parallel/advanced` | 37 | 0 | 0.0% (0–9) | 9% |
| `parallel/fast` | 37 | 0 | 0.0% (0–9) | 9% |

_Counterfactuals not registry-verified in this render; `tti decoy` verifies them. Zero observed is not a zero rate; quote the upper bound._
## Pre-registration

```
  plan bac218770f209b20 · v1 · registered 2026-08-31
  · Declared in the plan, not enabled in this run (no key): serper/search, tavily/basic
```
