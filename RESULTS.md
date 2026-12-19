# Results

_Generated 2026-12-19 18:50 UTC · 104 events · 217 provider probes graded · 59 control probes · $0.98 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `exa/auto` | 10m–6.0h | 10m–6.0h | 60% (31–83) | 57% (41–72) | 1.5k chars | $7.13 | $63.00 | 53 |
| `parallel/advanced` | 10m–6.0h | 3.0d–3.0d | 67% (42–85) | 42% (29–58) | 994 chars | $5.19 | $27.00 | 52 |
| `parallel/fast` | 6.0h–24.1h | 3.0d–3.0d | 29% (8–64) | 30% (18–45) | 1.4k chars | $1.04 | $27.00 | 52 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 17% (3–56) | 21% (12–36) | 296 chars | $5.19 | $275.00 | 53 |

## Pipeline false-positive rate

| arm | payloads re-graded | false positives | rate (95% CI) | upper bound |
|---|---|---|---|---|
| `brave/web` | 36 | 0 | 0.0% (0–10) | 10% |
| `exa/auto` | 35 | 0 | 0.0% (0–10) | 10% |
| `parallel/advanced` | 35 | 0 | 0.0% (0–10) | 10% |
| `parallel/fast` | 35 | 0 | 0.0% (0–10) | 10% |

_Counterfactuals not registry-verified in this render; `tti decoy` verifies them. Zero observed is not a zero rate; quote the upper bound._
## Pre-registration

```
  plan bac218770f209b20 · v1 · registered 2026-08-31
  · Declared in the plan, not enabled in this run (no key): serper/search, tavily/basic
```
