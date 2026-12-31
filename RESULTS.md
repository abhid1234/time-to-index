# Results

_Generated 2026-12-31 00:00 UTC · 108 events · 229 provider probes graded · 62 control probes · $1.03 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `exa/auto` | 10m–6.0h | 10m–6.0h | 67% (39–86) | 58% (42–73) | 1.4k chars | $7.13 | $49.88 | 56 |
| `parallel/advanced` | 10m–6.0h | 3.0d–3.0d | 71% (47–87) | 44% (30–59) | 1.1k chars | $5.18 | $23.75 | 55 |
| `parallel/fast` | 6.0h–24.1h | 3.0d–3.0d | 44% (19–73) | 32% (20–47) | 1.4k chars | $1.04 | $14.25 | 55 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 17% (3–56) | 24% (14–39) | 290 chars | $5.18 | $290.00 | 56 |

## Pipeline false-positive rate

| arm | payloads re-graded | false positives | rate (95% CI) | upper bound |
|---|---|---|---|---|
| `brave/web` | 39 | 0 | 0.0% (0–9) | 9% |
| `exa/auto` | 38 | 0 | 0.0% (0–9) | 9% |
| `parallel/advanced` | 38 | 0 | 0.0% (0–9) | 9% |
| `parallel/fast` | 38 | 0 | 0.0% (0–9) | 9% |

_Counterfactuals not registry-verified in this render; `tti decoy` verifies them. Zero observed is not a zero rate; quote the upper bound._
## Pre-registration

```
  plan bac218770f209b20 · v1 · registered 2026-08-31
  · Declared in the plan, not enabled in this run (no key): serper/search, tavily/basic
```
