# Worked Example, Provider Routing, and Budget Rules

Read this file when you need a worked example of the report block, when a provider hits a credit limit or error, or when adjusting token budgets.

## Worked example: failed round 1, repair, and host decision

```text
quick-oracles: 2 rounds
round 1  gpt-6-astra, kimi-k3; brief: slop/briefs/20261116_why_small_gain.md
         BRIEF          my view in the brief: "the gain is small because the labels are few" (not withheld)
         ECHO           new perspective: none
                        refinements only: "use more direction sets", "train for longer"
                        disagreement: none
                        FAILED TO BRAINSTORM
         COMPREHENSION  astra restated the problem as "a lens fitted to predict later states": wrong:
                        the model is fitted to Qwen's gradient, per src/lucid3/probe_loss.py:41
                        vents: kimi "brief omits the loss formula and gives only two options to pick from"
                        scatter/off-goal: none
                        FAILED TO INFORM
         VERIFY         not checked
         REPAIR         for round 2: removed my diagnosis and the two options; added the label formula,
                        the real goal, and the table of earlier results; asked "what would explain this
                        if our explanation is wrong?"; fresh readers glm-5.3 (sceptic), muse-spark-1.3 (control)
round 2  glm-5.3, muse-spark-1.3; brief: slop/briefs/20261116_why_small_gain_v2.md
         BRIEF          my view in the brief: withheld
         ECHO           new perspective: glm "the dose is chosen on 2 items, so the comparison is dominated by dose noise"
                        refinements only: none
                        disagreement: muse "the evaluation is too small to rank methods" against glm "the fit is the limit"
                        passed
         COMPREHENSION  both restatements correct
                        vents: none
                        scatter/off-goal: none
                        passed
         VERIFY         "dose chosen on 2 items" checked against outputs/runs/<run>/calibration.json ("n_calib=2"): holds
         REPAIR         none needed
DECISION adopt: calibrate the dose on 8 items before the next comparison (from glm's claim, verified)
         reject/defer: muse's request to pause and build a new 200-item synthetic benchmark (side probe; does not unblock calibration)
         main loop: keep the active sweep running on pueue and apply the 8-item calibration to the next iteration
```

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
