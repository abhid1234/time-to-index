# Results

_Generated 2026-12-15 07:36 UTC · 97 events · 197 provider probes graded · 54 control probes · $0.89 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `parallel/fast` | 10m–3.0d | 3.0d–3.0d | 33% (10–70) | 31% (18–47) | 1.3k chars | $1.04 | $24.50 | 47 |
| `exa/auto` | 10m–3.0d | 10m–3.0d | 62% (31–86) | 56% (39–72) | 1.4k chars | $7.15 | $68.60 | 48 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 20% (4–62) | 24% (13–40) | 310 chars | $5.21 | $250.00 | 48 |
| `parallel/advanced` | 3.0d–3.0d | 3.0d–3.0d | 69% (42–87) | 46% (31–62) | 985 chars | $5.21 | $27.22 | 47 |

## Pipeline false-positive rate

| arm | payloads re-graded | false positives | rate (95% CI) | upper bound |
|---|---|---|---|---|
| `brave/web` | 33 | 0 | 0.0% (0–10) | 10% |
| `exa/auto` | 32 | 0 | 0.0% (0–11) | 11% |
| `parallel/advanced` | 32 | 0 | 0.0% (0–11) | 11% |
| `parallel/fast` | 32 | 0 | 0.0% (0–11) | 11% |

_Counterfactuals not registry-verified in this render; `tti decoy` verifies them. Zero observed is not a zero rate; quote the upper bound._
## Pre-registration

```
  plan bac218770f209b20 · v1 · registered 2026-08-31
  · Declared in the plan, not enabled in this run (no key): serper/search, tavily/basic
```
