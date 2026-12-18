# Results

_Generated 2026-12-18 08:49 UTC · 101 events · 205 provider probes graded · 56 control probes · $0.92 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `parallel/fast` | 10m–3.0d | 3.0d–3.0d | 33% (10–70) | 29% (17–45) | 1.4k chars | $1.04 | $25.50 | 49 |
| `exa/auto` | 10m–3.0d | 10m–3.0d | 62% (31–86) | 56% (39–71) | 1.5k chars | $7.14 | $71.40 | 50 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 20% (4–62) | 23% (13–38) | 301 chars | $5.20 | $260.00 | 50 |
| `parallel/advanced` | 3.0d–3.0d | 3.0d–3.0d | 69% (42–87) | 44% (29–59) | 988 chars | $5.20 | $28.33 | 49 |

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
