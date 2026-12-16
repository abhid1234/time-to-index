# Results

_Generated 2026-12-16 14:23 UTC · 98 events · 201 provider probes graded · 55 control probes · $0.91 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `parallel/fast` | 10m–3.0d | 3.0d–3.0d | 33% (10–70) | 30% (17–46) | 1.4k chars | $1.04 | $25.00 | 48 |
| `exa/auto` | 10m–3.0d | 10m–3.0d | 62% (31–86) | 55% (38–70) | 1.5k chars | $7.14 | $70.00 | 49 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 20% (4–62) | 24% (13–39) | 310 chars | $5.20 | $255.00 | 49 |
| `parallel/advanced` | 3.0d–3.0d | 3.0d–3.0d | 69% (42–87) | 45% (30–60) | 988 chars | $5.21 | $27.78 | 48 |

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
