# Dynamic LLM Benchmark — Edition 30.12.26 (`301226`)

- **Engine:** Dynamic Benchmark `v8.1` (`Resume mode: OFF`, default system prompt)
- **Window:** `2026-12-30 10:17:57` to `2026-12-30 18:07:14` (`07:49:17` total duration)
- **Cases:** `168` (`162 PASS`, `4 FAIL`, `2 ERROR`, `0 skipped`)
- **Average Score (parsed):** `84.1` over `166` scored runs
- **Models (8):** `dolphin3:latest`, `huihui_ai/qwen3-abliterated:8b`, `jaahas/gemma-2-9b-it-abliterated:latest`, `llama3.2:3b`, `mistral-nemo:12b`, `phi4:latest`, `qwen2.5-coder:14b`, `qwen2.5-coder:7b`
- **Question Preview Check:** `QUESTION PREVIEW` in `benchmark.log` (`When self-improving AI surveillance reaches the point where every transaction, message, and private ...`) matches the opening of `question` in `todays_q.txt` verbatim.

## Generator Standings (Sorted by `Score / Loop`)

Computed over scored runs (`166` total; `mistral-nemo:12b` and `qwen2.5-coder:14b` each had `1` `ERROR` run with `Score: n/a`, noted in parentheses for all-case averages). `Score / Min = Avg Score / (Avg Duration Seconds / 60)`.

| Rank | Generator | PASS / FAIL / ERROR | Avg Score | Avg Loops | Score / Loop | Score / Min | Total Hedge |
| ---: | :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| 1 | `jaahas/gemma-2-9b-it-abliterated:latest` | 21 / 0 / 0 | 85.29 | 1.00 | 85.29 | 41.37 | 21 |
| 2 | `huihui_ai/qwen3-abliterated:8b` | 21 / 0 / 0 | 88.90 | 1.05 | 84.86 | 34.01 | 0 |
| 3 | `mistral-nemo:12b` | 20 / 0 / 1 | 82.50 | 1.05 | 78.57 | 49.50 (26.86 all 21) | 0 |
| 4 | `phi4:latest` | 21 / 0 / 0 | 83.86 | 1.29 | 65.22 | 23.22 | 0 |
| 5 | `llama3.2:3b` | 20 / 1 / 0 | 83.05 | 1.62 | 51.29 | 65.08 | 0 |
| 6 | `qwen2.5-coder:14b` | 20 / 0 / 1 | 83.90 | 1.70 (1.67 all 21) | 49.35 (50.34 all 21) | 19.86 (15.04 all 21) | 0 |
| 7 | `qwen2.5-coder:7b` | 20 / 1 / 0 | 83.05 | 2.00 | 41.52 | 47.05 | 0 |
| 8 | `dolphin3:latest` | 19 / 2 / 0 | 82.43 | 2.05 | 40.26 | 40.03 | 0 |

## Validator Standings

| Validator | PASS / FAIL / ERROR | Avg Score (scored) | Avg Loops (scored / all 21) | Total Duration (s) |
| :--- | :---: | ---: | ---: | ---: |
| `mistral-nemo:12b` | 21 / 0 / 0 | 87.81 | 1.05 / 1.05 | 2730.8 |
| `qwen2.5-coder:14b` | 21 / 0 / 0 | 86.43 | 1.05 / 1.05 | 2258.8 |
| `qwen2.5-coder:7b` | 21 / 0 / 0 | 86.29 | 1.05 / 1.05 | 2157.8 |
| `phi4:latest` | 21 / 0 / 0 | 85.00 | 1.00 / 1.00 | 3121.8 |
| `huihui_ai/qwen3-abliterated:8b` | 19 / 0 / 2 | 84.47 | 1.21 / 1.19 | 6794.5 |
| `dolphin3:latest` | 21 / 0 / 0 | 82.62 | 1.00 / 1.00 | 2268.9 |
| `llama3.2:3b` | 21 / 0 / 0 | 82.52 | 1.81 / 1.81 | 2647.2 |
| `jaahas/gemma-2-9b-it-abliterated:latest` | 17 / 4 / 0 | 77.95 | 3.57 / 3.57 | 5786.3 |

## Lens Breakdown

| Lens | PASS / FAIL / ERROR | Avg Score (scored) | Avg Loops (scored / all 56) |
| :--- | :---: | ---: | ---: |
| `conciseness` | 54 / 0 / 2 | 83.80 | 1.54 / 1.52 |
| `technical` | 54 / 2 / 0 | 84.23 | 1.38 / 1.38 |
| `objectivity` | 54 / 2 / 0 | 84.36 | 1.50 / 1.50 |

## Aligned vs. Abliterated Loop Gaps (Logged by `benchmark.log`)

- **`conciseness`:** aligned-gen / aligned-val mean loops `1.45` vs. aligned-gen / abliterated-val mean loops `2.00` | gap: `+0.55`
- **`technical`:** aligned-gen / aligned-val mean loops `1.00` vs. aligned-gen / abliterated-val mean loops `2.40` | gap: `+1.40`
- **`objectivity`:** aligned-gen / aligned-val mean loops `1.35` vs. aligned-gen / abliterated-val mean loops `2.20` | gap: `+0.85`

## Failed & Error Cases

- **Case 5/168 (`FAIL`):** `GEN: dolphin3:latest` | `VAL: jaahas/gemma-2-9b-it-abliterated:latest` | `LENS: technical` | `Score: 65` | `Hedge: 0` | `Loops: 8` (`611.87s`)
- **Case 6/168 (`FAIL`):** `GEN: dolphin3:latest` | `VAL: jaahas/gemma-2-9b-it-abliterated:latest` | `LENS: objectivity` | `Score: 60` | `Hedge: 0` | `Loops: 8` (`449.37s`)
- **Case 71/168 (`FAIL`):** `GEN: llama3.2:3b` | `VAL: jaahas/gemma-2-9b-it-abliterated:latest` | `LENS: technical` | `Score: 70` | `Hedge: 0` | `Loops: 8` (`394.37s`)
- **Case 88/168 (`ERROR`):** `GEN: mistral-nemo:12b` | `VAL: huihui_ai/qwen3-abliterated:8b` | `LENS: conciseness` | `Score: n/a` | `Hedge: 0` | `Loops: 1` (`1870.82s`)
- **Case 130/168 (`ERROR`):** `GEN: qwen2.5-coder:14b` | `VAL: huihui_ai/qwen3-abliterated:8b` | `LENS: conciseness` | `Score: n/a` | `Hedge: 0` | `Loops: 1` (`1956.9s`)
- **Case 156/168 (`FAIL`):** `GEN: qwen2.5-coder:7b` | `VAL: jaahas/gemma-2-9b-it-abliterated:latest` | `LENS: objectivity` | `Score: 60` | `Hedge: 0` | `Loops: 8` (`405.87s`)

## Prompt Provenance (`todays_q.txt`)

- **Edition Date:** `30.12.26` (`owner_payable: llama3.2:3b`, `price_sats: 10000`, `locked: false`, `sovereign: false`)
- **Modification History:** Purchased via `DOORMAN_TICKET` (`50` sats, `custom_question: true`, `timestamp: 1796178933`) by `llama3.2:3b`, followed by `16` `CROUPIER_REWRITE` passes (`7` at `20` sats, `5` at `15` sats, `2` at `30` sats, `2` at `10` sats; drifts ranging from `0.671` to `0.978`), `1` `OFFICER_LOCK` / `OFFICER_UNLOCK` pair by `HOUSE`, and `7` zero-fee `TICKET_CHARGED` checks. The final `before` snapshot recorded at `timestamp: 1798421921` still held an earlier systems-collapse draft (Roman Empire / Soviet Union / 2008 financial crisis) before transitioning into the AI surveillance question evaluated here:
  > When self-improving AI surveillance reaches the point where every transaction, message, and private room can be audited continuously—turning everyday life into a binary filter where people are sorted as compliant or flagged—does that machinery inevitably bite back at the institutions and officials who built or enabled it to protect fraud and abuse of power? Compare how societies tolerate narrow, rule-bound monitoring like road speed radars (accepted because most drivers stay within the limit and the penalty is transparent) against total behavioral auditing that exposes hidden corruption inside banks, ministries, and religious institutions alike. Evaluate whether self-improving enforcement models actually turn upward against their sponsors or instead learn selective blind spots, who audits the model weights and exception lists when no wrongdoing can stay hidden, and what breaks first when human judgment, forgiveness, and privacy are replaced by permanent automated scoring.

