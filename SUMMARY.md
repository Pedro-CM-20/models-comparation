# Elemental Benders HTML — 9-Model Benchmark

Playable comparison of **9 AI models** given the same prompt to build a single-file HTML Elemental Benders fighting simulation.

Open [`index.html`](index.html) to compare metrics and play all 9 games directly in the browser.

## Aggregate Totals & Highlights

- **Models tested:** 9 (all playable, self-contained HTML)
- **Total active working time:** `64m 22.4s` (`3862.4s`)
- **Total tokens (8 tracked models):** `11,320,885` (`10,984,615` input · `10,362,588` cached read · `212,644` cache write · `336,270` output incl. `147,560` reasoning)
- **Total paid API cost:** `$3.4831` *(API-equivalent including free-tier DeepSeek: `$3.7797`)*
- **Fastest:** `gemini-4-hydrogen` — `1m 22.7s` (36.9 KB, 1,304 lines)
- **Slowest:** `deepseek-v4.1-flash-free` — `27m 50.8s` (105.2 KB, 2,709 lines)
- **Largest HTML:** `deepseek-v4.1-flash-free` — `105.2 KB` (`2,709` lines)
- **Cheapest paid:** `claude-haiku-5-5` — `$0.0215`
- **Most expensive:** `gemini-4-carbon` — `$1.1713`

## Comparison Table

| # | Model | Provider | Work Time | Playable HTML | Size (Lines) | Input Tok | Cached Read | Cache Write | Output Tok (Reasoning) | Total Tok | Cost (USD) |
|---:|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | `deepseek-v4.1-flash-free` | `opencode` | 27m 50.8s | [index.html](runs/01_deepseek-v4-1-flash-free/index.html) | 105.2 KB (2,709L) | 8,596,731 | 8,471,808 | 0 | 173,561 (109,843) | 8,770,292 | $0.0000 *(eq. $0.2966)* |
| 2 | `qwen4-local` | `acpRegistry_qwen_code` | 19m 35.0s | [elemental-benders.html](runs/02_qwen4-local/elemental-benders.html) | 14.8 KB (439L) | N/A | N/A | N/A | N/A | *55,755 ctx | $0.0000 *(local)* |
| 3 | `gemini-helium` | `antigravity` | 1m 53.1s | [elemental-benders.html](runs/03_gemini-helium/elemental-benders.html) | 72.3 KB (2,362L) | 492,919 | 420,434 | 0 | 36,363 (2,903) | 529,282 | $0.4130 |
| 4 | `claude-opus-5-5` | `claudeAgent` | 2m 37.0s | [benders.html](runs/04_claude-opus-5-5/benders.html) | 22.1 KB (452L) | 382,397 | 296,356 | 86,031 | 19,068 (2,411) | 401,465 | $0.8708 |
| 5 | `gemini-4-carbon` | `antigravity` | 5m 27.4s | [elemental-benders.html](runs/05_gemini-4-carbon/elemental-benders.html) | 57.4 KB (1,883L) | 476,431 | 377,418 | 0 | 34,988 (9,721) | 511,419 | $1.1713 |
| 6 | `gemini-4-neon` | `antigravity` | 2m 39.7s | [index.html](runs/06_gemini-4-neon/index.html) | 36.8 KB (1,295L) | 380,661 | 322,474 | 0 | 18,610 (1,914) | 399,271 | $0.5021 |
| 7 | `claude-sonnet-5-5` | `claudeAgent` | 1m 31.5s | [benders.html](runs/07_claude-sonnet-5-5/benders.html) | 15.4 KB (360L) | 199,859 | 156,140 | 43,713 | 13,817 (4,367) | 213,676 | $0.2631 |
| 8 | `claude-haiku-5-5` | `claudeAgent` | 1m 25.2s | [elemental-benders.html](runs/08_claude-haiku-5-5/elemental-benders.html) | 12.2 KB (398L) | 134,772 | 51,868 | 82,900 | 21,305 (14,015) | 156,077 | $0.0215 |
| 9 | `gemini-4-hydrogen` | `antigravity` | 1m 22.7s | [elemental-benders.html](runs/09_gemini-4-hydrogen/elemental-benders.html) | 36.9 KB (1,304L) | 320,845 | 266,090 | 0 | 18,558 (2,386) | 339,403 | $0.2413 |

> `*` `qwen4-local` (local GPU via Strata / Qwen Code ACP) does not emit per-turn token totals; `55,755` is its final context window usage (`55,755 / 98,304`).

## Per-Model Breakdown

### 1. `deepseek-v4.1-flash-free`
- **Provider:** `opencode` · **Runs:** 1 · **Activity items:** 193
- **Working time:** `27m 50.8s` (`1670.8s`)
- **Playable HTML:** [index.html](runs/01_deepseek-v4-1-flash-free/index.html) — `107,678` bytes (`2,709` lines)
- **Tokens:** `8,770,292` total (`124,923` uncached in + `8,471,808` cache read + `0` cache write + `173,561` out incl. `109,843` reasoning)
- **Cost:** Actual `$0.0000` · API-equiv `$0.2966` (uncached in `$0.0375` + cache read `$0.0508` + cache write `$0.0000` + out `$0.2083`)
- **Rates ($/1M tok):** input `$0.3` · output `$1.2` · cache read `$0.006` · cache write `$0.0` — *Free tier ($0.00 actual); API-equivalent from LiteLLM (opencode_go/deepseek-v4.1-flash)*

### 2. `qwen4-local`
- **Provider:** `acpRegistry_qwen_code` · **Runs:** 2 · **Activity items:** 82
- **Working time:** `19m 35.0s` (`1175.01s`)
- **Playable HTML:** [elemental-benders.html](runs/02_qwen4-local/elemental-benders.html) — `15,120` bytes (`439` lines)
- **Tokens:** Per-turn totals unavailable (`55,755 / 98,304` final context)
- **Cost:** `$0.0000` (local GPU inference)
- **Rates ($/1M tok):** input `$0.0` · output `$0.0` · cache read `$0.0` · cache write `$0.0` — *Local GPU inference via Strata ($0.00)*

### 3. `gemini-helium`
- **Provider:** `antigravity` · **Runs:** 1 · **Activity items:** 23
- **Working time:** `1m 53.1s` (`113.11s`)
- **Playable HTML:** [elemental-benders.html](runs/03_gemini-helium/elemental-benders.html) — `74,079` bytes (`2,362` lines)
- **Tokens:** `529,282` total (`72,485` uncached in + `420,434` cache read + `0` cache write + `36,363` out incl. `2,903` reasoning)
- **Cost:** Actual `$0.4130` · API-equiv `$0.4130` (uncached in `$0.1087` + cache read `$0.0315` + cache write `$0.0000` + out `$0.2727`)
- **Rates ($/1M tok):** input `$1.5` · output `$7.5` · cache read `$0.075` · cache write `$0.0` — *Google AI Studio published pricing ($1.50/1M in, $7.50/1M out; cache read estimated at 5% = $0.075/1M)*

### 4. `claude-opus-5-5`
- **Provider:** `claudeAgent` · **Runs:** 1 · **Activity items:** 20
- **Working time:** `2m 37.0s` (`157.02s`)
- **Playable HTML:** [benders.html](runs/04_claude-opus-5-5/benders.html) — `22,609` bytes (`452` lines)
- **Tokens:** `401,465` total (`10` uncached in + `296,356` cache read + `86,031` cache write + `19,068` out incl. `2,411` reasoning)
- **Cost:** Actual `$0.8708` · API-equiv `$0.8708` (uncached in `$0.0000` + cache read `$0.0593` + cache write `$0.4302` + out `$0.3814`)
- **Rates ($/1M tok):** input `$4.0` · output `$20.0` · cache read `$0.2` · cache write `$5.0` — *LiteLLM pricing (claude-opus-5-5)*

### 5. `gemini-4-carbon`
- **Provider:** `antigravity` · **Runs:** 1 · **Activity items:** 26
- **Working time:** `5m 27.4s` (`327.39s`)
- **Playable HTML:** [elemental-benders.html](runs/05_gemini-4-carbon/elemental-benders.html) — `58,797` bytes (`1,883` lines)
- **Tokens:** `511,419` total (`99,013` uncached in + `377,418` cache read + `0` cache write + `34,988` out incl. `9,721` reasoning)
- **Cost:** Actual `$1.1713` · API-equiv `$1.1713` (uncached in `$0.3961` + cache read `$0.0755` + cache write `$0.0000` + out `$0.6998`)
- **Rates ($/1M tok):** input `$4.0` · output `$20.0` · cache read `$0.2` · cache write `$0.0` — *LiteLLM pricing (gemini/gemini-4-carbon)*

### 6. `gemini-4-neon`
- **Provider:** `antigravity` · **Runs:** 1 · **Activity items:** 22
- **Working time:** `2m 39.7s` (`159.67s`)
- **Playable HTML:** [index.html](runs/06_gemini-4-neon/index.html) — `37,649` bytes (`1,295` lines)
- **Tokens:** `399,271` total (`58,187` uncached in + `322,474` cache read + `0` cache write + `18,610` out incl. `1,914` reasoning)
- **Cost:** Actual `$0.5021` · API-equiv `$0.5021` (uncached in `$0.1746` + cache read `$0.0484` + cache write `$0.0000` + out `$0.2792`)
- **Rates ($/1M tok):** input `$3.0` · output `$15.0` · cache read `$0.15` · cache write `$0.0` — *LiteLLM pricing (gemini/gemini-4-neon)*

### 7. `claude-sonnet-5-5`
- **Provider:** `claudeAgent` · **Runs:** 1 · **Activity items:** 8
- **Working time:** `1m 31.5s` (`91.47s`)
- **Playable HTML:** [benders.html](runs/07_claude-sonnet-5-5/benders.html) — `15,737` bytes (`360` lines)
- **Tokens:** `213,676` total (`6` uncached in + `156,140` cache read + `43,713` cache write + `13,817` out incl. `4,367` reasoning)
- **Cost:** Actual `$0.2631` · API-equiv `$0.2631` (uncached in `$0.0000` + cache read `$0.0156` + cache write `$0.1093` + out `$0.1382`)
- **Rates ($/1M tok):** input `$2.0` · output `$10.0` · cache read `$0.1` · cache write `$2.5` — *LiteLLM pricing (claude-sonnet-5-5)*

### 8. `claude-haiku-5-5`
- **Provider:** `claudeAgent` · **Runs:** 1 · **Activity items:** 7
- **Working time:** `1m 25.2s` (`85.22s`)
- **Playable HTML:** [elemental-benders.html](runs/08_claude-haiku-5-5/elemental-benders.html) — `12,527` bytes (`398` lines)
- **Tokens:** `156,077` total (`4` uncached in + `51,868` cache read + `82,900` cache write + `21,305` out incl. `14,015` reasoning)
- **Cost:** Actual `$0.0215` · API-equiv `$0.0215` (uncached in `$0.0000` + cache read `$0.0005` + cache write `$0.0104` + out `$0.0107`)
- **Rates ($/1M tok):** input `$0.1` · output `$0.5` · cache read `$0.01` · cache write `$0.125` — *LiteLLM pricing (claude-haiku-5-5)*

### 9. `gemini-4-hydrogen`
- **Provider:** `antigravity` · **Runs:** 1 · **Activity items:** 19
- **Working time:** `1m 22.7s` (`82.67s`)
- **Playable HTML:** [elemental-benders.html](runs/09_gemini-4-hydrogen/elemental-benders.html) — `37,815` bytes (`1,304` lines)
- **Tokens:** `339,403` total (`54,755` uncached in + `266,090` cache read + `0` cache write + `18,558` out incl. `2,386` reasoning)
- **Cost:** Actual `$0.2413` · API-equiv `$0.2413` (uncached in `$0.0821` + cache read `$0.0200` + cache write `$0.0000` + out `$0.1392`)
- **Rates ($/1M tok):** input `$1.5` · output `$7.5` · cache read `$0.075` · cache write `$0.0` — *LiteLLM pricing (gemini/gemini-4-hydrogen)*
