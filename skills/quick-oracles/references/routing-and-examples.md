# Worked Example, Provider Routing, and Budget Rules

Read this file when you need a worked example of the report block, when a provider hits a credit limit or error, or when adjusting token budgets.

## Worked example: failed round 1, repair, and host decision

| # | check | result |
|:--|:--|:--|
| 1 | `BRIEF` | `gpt-6-astra`, `kimi-k3` (`slop/briefs/20261116_why_small_gain.md`); exercises: `none`; my view: `"the gain is small because the labels are few"` (not withheld) |
| 1 | `ECHO` | new: `none`; refinements: `"use more direction sets"`, `"train for longer"`; split: `none` -> **`FAILED TO BRAINSTORM`** |
| 1 | `COMPRE` | restatement: astra `"a lens fitted to predict later states"` (wrong: fitted to Qwen's gradient, per `src/lucid3/probe_loss.py:41`); vents: kimi `"brief omits the loss formula and gives only two options to pick from"`; scatter: `none` -> **`FAILED TO INFORM`** |
| 1 | `VERIFY` | `not checked` |
| 1 | `REPAIR` | removed diagnosis and option menu; added label formula, real goal, and prior results table; asked `"what would explain this if our explanation is wrong?"`; fresh readers `glm-5.3` (sceptic), `muse-spark-1.3` (control) |
| 2 | `BRIEF` | `glm-5.3`, `muse-spark-1.3` (`slop/briefs/20261116_why_small_gain_v2.md`); exercises: `glm: Empiricist`, `muse: Dueling Jargon (Control Theory)`; my view: `withheld` |
| 2 | `ECHO` | new: glm `"the dose is chosen on 2 items, so the comparison is dominated by dose noise"`; refinements: `none`; split: muse `"evaluation too small to rank methods"` vs glm `"fit is the limit"` -> **`passed`** |
| 2 | `COMPRE` | restatements: both ok; vents: `none`; scatter: `none` -> **`passed`** |
| 2 | `VERIFY` | `"dose chosen on 2 items"` vs `outputs/runs/<run>/calibration.json` (`"n_calib=2"`) -> **`holds`** |
| 2 | `REPAIR` | `none needed` |
| — | `DECIDE` | **adopt:** calibrate dose on 8 items before next comparison (from glm, verified); **reject/defer:** muse's 200-item synthetic benchmark (side probe; does not unblock calibration); **main loop:** keep active sweep running on pueue and apply 8-item calibration on next iteration |

Keep the same record in the review file, with the brief of each round and each answer in full.

## Provider credits are a routing problem

- On an exhausted subscription, credit limit, or unavailable provider: read the exact error, then find another configured provider for the same model (`subagent({action: "models"})` in Pi, or `pi --list-models` from CLI). Catalogue presence is not proof of credits or authentication; test the replacement through the same tool.
- Use the replacement within the approved budget. State the provider change and record the failed route. Never repeat a known credit failure, invent a model ID, or use another project's credentials.
- If the exact model is unavailable, use an allowed equivalent of the same family. If the user fixed the model or provider, ask before making a substitution that matters.
- A different provider is a fresh run: reuse the neutral brief and evidence, not signed or encrypted state from another backend. Record it as a replacement, not an extra independent opinion.
- Report a routing blocker only after checking permitted alternatives. State any model-tier or spend change explicitly.

## Budget and extension rules

- Each run has `4,000` generated tokens (reasoning included) shared across tool-using turns.
- At the limit, the child keeps its conversation, loses its tools, and gets one final-answer call with minimum thinking and a separate `2,000`-token allowance. Mark a second truncation as an incomplete answer rather than retrying automatically.
- `PI_REVIEW_TOKENS` and `PI_ANSWER_TOKENS` override the two allowances before Pi starts (integers `>= 16`). Every new run gets a fresh allowance. Input tokens and external tool costs have no cap.
- Load `pi-quick-oracles.ts` only in the oracle child, never in the parent session. Unknown APIs and incompatible explicit Anthropic thinking budgets stop with an error. Preserve signed or encrypted state across turns instead of replacing it with visible text.
