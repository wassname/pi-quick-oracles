---
name: quick-oracles
description: "Runs iterative frontier-model consultations for discussion: flags too-little (ECHO) and too-much/off-goal (COMPREHENSION/SCATTER) disagreement, runs bounded clash, and keeps host context and decision."
---

# Quick oracles

> If the models have uniform opinions the setup failed to brainstorm. If they misunderstand it failed to inform. -- wassname, 2026-11-16 (spelling corrected)
>
> We are searching for a new perspective or concepts or insights. Not more of the same or clinging to existing ideas. -- wassname, 2026-11-16

Only you (the host) hold the full project context: the real goal, history, other tracks, and what a detour costs. An oracle sees only the slice in your brief, and decomposed subquestions easily lose their parent context ([Ought HCH myopia](https://ought.org/updates/2018-12-31-progress-update); [Irving & yams 2026](https://www.lesswrong.com/posts/aGrH2awzv57tZxCze/obstacles-to-scalable-oversight-1)). Good briefing takes iterations, so keep perspective at both ends: brief from the whole problem, iterate the brief when it fails, and decide against the real goal.

## The loop

```python
brief = write_neutral_brief(real_goal, active_loop, observations, already_measured)

while True:
    replies = run_oracles(brief, fresh_readers=True)
    echo_ok = has_new_perspective_or_viable_disagreement(replies)        # else FAILED TO BRAINSTORM
    comp_ok = restatements_match_code(replies) and on_goal(replies)      # else FAILED TO INFORM / ANCHOR
    vents   = read_brief_vents(replies)                                  # leads for REPAIR

    if not (echo_ok and comp_ok):
        if can_repair():
            brief = repair_brief(brief, echo_ok, comp_ok, vents)
            continue                                                     # send to fresh readers
        return report_block(status="FAILED", reason=...)

    verified = verify_key_claims_against_code_or_sources(replies)
    if competing_claims_change_decision(replies):
        clash = run_one_clash_round(replies, verified)                   # optional, 1 round max
        verified += verify_crux(clash)
    break

decision = host_decide(verified, adopt=..., reject_or_defer=..., main_loop=...)
return quote_first_summary(replies, verified) + report_block(rounds, decision)
```

## Runbook

### 1. Write the `BRIEF` (~500 words; request ~500 words back)

- State an **open question** with no option menu and no preferred answer.
- State the **real project goal, active loop, and constraints** in the user's words so readers see what is core work versus a side probe.
- Give **observations separate from interpretation**: describe components neutrally (inputs, sites, numbers rather than loaded method labels) and include an **already measured** list from the journal and logs, plus evidence against your current view.
- Write background claims as hypotheses (`"X may cause Y"`), withhold your diagnosis and other oracles' replies, and mark any quoted user opinions as claims under test.
- Ask each oracle to: (a) **restate the problem** in its own words first, (b) propose **other ways to see the problem** (*"What would explain this if our explanation is wrong?"*, *"What do all our attempts have in common — what axes are we not moving on?"*, *"How would another field state this?"*), and (c) end with an unscored **`BRIEF VENT:`** line (or `none`) flagging too little context or leading/narrow framing.
- Name the exact files to read and tell the oracle to stay within them so it does not burn its token budget exploring. With multiple oracles, assign distinct angles or rotate exercises from [references/debate-exercises.md](references/debate-exercises.md).

| leading | neutral |
|---|---|
| "We think loss weights are unbalanced. Agree?" | "Slope error is 0.94 at step 1,000 vs 0.92 reference. What could cause this?" |
| "Which is better, option A or option B?" | "What approaches could reach the goal under these constraints?" |

### 2. Run the oracles

- **Inside Pi:** call the `subagent` tool with agent `pi-quick-oracles`. Check available models with `subagent({action: "models"})` rather than guessing IDs.
- **Outside Pi (CLI harnesses such as `agy`, Claude Code, Codex):** invoke Pi headless with the package extension, or use the `moa` CLI when Pi is unavailable:
  ```bash
  pi -p --no-session --no-extensions -e <pkg>/pi-quick-oracles.ts \
    --model <provider/id> --thinking low --tools read,grep,find,ls \
    --append-system-prompt <pkg>/agents/pi-quick-oracles.md \
    @slop/reviews/brief.md "Give an independent second opinion."
  ```
- Consult one oracle at an uncertain branch, or several model families for independent perspectives. Keep separate branch questions independent on Round 1.

### 3. Check `ECHO`, `COMPREHENSION / SCATTER`, and `BRIEF VENT`

- **`ECHO` (too little disagreement):** classify each claim as *restatement*, *refinement* (same method tuned), or *new perspective* (different mechanism, framing, field concept, or unpredicted observation). Mark `FAILED TO BRAINSTORM` when replies contain only restatements, refinements, or picks from an option menu. State every new perspective in its strongest form before judging it.
- **`COMPREHENSION / SCATTER` (too much or off-goal disagreement):** read every reply in full and compare each restatement and mechanism against code, papers, or a small example. Mark `FAILED TO INFORM` if any single reader misreads a concept, or `FAILED TO ANCHOR` if readers talk past each other or drift onto off-goal side probes.
- **`BRIEF VENT`:** read every non-`none` vent as a direct lead for `REPAIR` and quote it to the user (`none` is not clearance).

### 4. `REPAIR` or `CLASH`

- **`REPAIR` (when `ECHO` or `COMPREHENSION / SCATTER` fails):** fix the brief and send it to **fresh readers** (asking the same readers to defend earlier replies repeats anchoring). For `ECHO`, remove diagnoses, menus, and loaded labels and add missing counter-evidence. For `COMPREHENSION / SCATTER`, fix the mechanism explanation, supply missing observations, and state the real goal and scope boundary explicitly.
- **`CLASH` (optional, 1 round max — when Round 1 passes with live competing claims that change the decision):** send each oracle only short attributed claims from the other plus verified quotes (never raw reasoning dumps). Ask for a clash of models that names the **single double crux** (one shared `if-then` statement and concrete `file:line`, equation, or cheap test). When a split turns on a fuzzy term or unstated prediction, disambiguate **blind** by asking a fresh copy of that oracle what it meant without showing the critique. Label `CLASH` non-independent.

### 5. `VERIFY` and `DECIDE`

- **`VERIFY`:** check every claim you act on against code, primary sources, or a quick calculation and record the source quote. Leave dense, unpacked claims as `not checked` (absence of refutation is not evidence that a claim holds).
- **`DECIDE` (host owns context):** weigh verified claims against the full project goal and active loop. Separate core changes from side probes; keep an active autonomous loop running unless a verified finding invalidates the main path. Record `adopt`, `reject/defer`, and `main loop` explicitly.

## Required report block

Present generous verbatim quotes (2–3 sentences) of the key oracle claims and verified findings above this block, then include one `round` entry per round that ran (keep the full briefs, replies, and block in the review file):

```text
quick-oracles: <n> rounds
round 1  <model A>, <model B>; brief: <path>
         BRIEF          my view in the brief: "<quote>" | withheld
                        user's views in the reading: marked as claims under test | not present
         ECHO           new perspective: <oracle> "<different mechanism, framing, or concept>" | none
                        refinements only: "<adjustment of current approach>" | none
                        disagreement: <A> "<quote>" against <B or me> "<quote>" | none
                        passed | FAILED TO BRAINSTORM
         COMPREHENSION  <oracle> restated the problem as "<verbatim quote>": correct | wrong: <what>, per <file:line>
                        vents: <oracle> "<verbatim quote>" | none
                        scatter/off-goal: none | "<where readers talked past each other or drifted off goal>"
                        passed | FAILED TO INFORM | FAILED TO ANCHOR
         VERIFY         "<verbatim claim>" checked against <file:line or computation> ("<source quote>"): holds | does not hold | not checked
         REPAIR         for round 2: removed "<text>"; added <observation or source>; fresh readers <models>
                        | none needed | not repaired: <reason>
round 2  ...            (or: clash 1  <model A> <-> <model B>; not independent; <double crux / what shifted>)
DECISION adopt: <what changes in the main plan, and which verified claim caused it> | none
         reject/defer: <oracle suggestions or side probes declined, and why> | none
         main loop: <what stays running / why it was or was not paused>
```

- Quote verbatim from each reply (restatement, key claim, any non-`none` `BRIEF VENT`) and checked sources; if a report can be written without reading, reading gets skipped.
- Report every failed or unrepaired round explicitly (`none` where true; never write "the oracles agree", "consensus", or "3 of 4 oracles", and never report oracle credence as evidence).
- An explicit one-shot request limits call count, not evidence standards; a promised rerun is not an executed rerun.

## References

- Worked 2-round example, provider-credit fallback routing, and `4,000`/`2,000` token-budget rules: read [references/routing-and-examples.md](references/routing-and-examples.md) when a provider fails, credits run out, or you need a worked report example.
- Beta menu of research brainstorming & debate exercises (rotate per participant; give any extra concept or Bayesian-science lens to one oracle only): read [references/debate-exercises.md](references/debate-exercises.md) when a brief echoes, stays vague in prose, or stalls on a stuck problem.
- Primary source excerpts behind these rules: [references/sources/cfar_2022_debate_and_brainstorming.md](references/sources/cfar_2022_debate_and_brainstorming.md) and [references/sources/irving_2026_obstacles_to_scalable_oversight.md](references/sources/irving_2026_obstacles_to_scalable_oversight.md).

<!-- First version: Pi/OpenAI. Rewritten 2026-11-16 by Claude (PI, Fable). Refactored 2026-12-29 by AGY/Gemini into a short runbook with a loop overview, progressive disclosure into references/, headless Pi CLI command, BRIEF VENT, SCATTER/CLASH, and 3-part DECISION. -->
