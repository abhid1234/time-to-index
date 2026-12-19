# Results

_Generated 2026-12-19 02:38 UTC · 104 events · 213 provider probes graded · 58 control probes · $0.96 spent_

| provider | median TTI | p90 | 24h recall | staleness | text/result | $/1k events | $/1k fresh answers | n |
|---|---|---|---|---|---|---|---|---|
| `parallel/advanced` | 3.0d–3.0d | 3.0d–3.0d | 64% (39–84) | 42% (29–58) | 993 chars | $5.20 | $29.44 | 51 |
| `parallel/fast` | 10m–24.1h | 3.0d–3.0d | 29% (8–64) | 28% (17–44) | 1.4k chars | $1.04 | $26.50 | 51 |
| `exa/auto` | 10m–24.1h | 10m–24.1h | 56% (27–81) | 57% (41–72) | 1.5k chars | $7.13 | $74.20 | 52 |
| `brave/web` | 3.0d–3.0d | 3.0d–3.0d | 17% (3–56) | 22% (12–37) | 296 chars | $5.19 | $270.00 | 52 |

## Pipeline false-positive rate

| arm | payloads re-graded | false positives | rate (95% CI) | upper bound |
|---|---|---|---|---|
| `brave/web` | 35 | 0 | 0.0% (0–10) | 10% |
| `exa/auto` | 34 | 0 | 0.0% (0–10) | 10% |
| `parallel/advanced` | 34 | 0 | 0.0% (0–10) | 10% |
| `parallel/fast` | 34 | 0 | 0.0% (0–10) | 10% |

_Counterfactuals not registry-verified in this render; `tti decoy` verifies them. Zero observed is not a zero rate; quote the upper bound._
## Pre-registration

```
  plan bac218770f209b20 · v1 · registered 2026-08-31
  · Declared in the plan, not enabled in this run (no key): serper/search, tavily/basic
```
