# Research Brainstorming & Debate Exercises (Beta)

> **Status: Beta (not yet empirically tried).**
> **TODO:** Whenever you try an exercise, record whether it worked or flopped (and why) so we can collect strikes **for (`+`)** and **against (`-`)** each exercise and prune the ones that do not pay off.

An expansive menu of exercises to use in `BRIEF` (Round 1 framing) or `CLASH` (Round 2 discussion) when standard open questions produce echo, vague prose, or stuck thinking.

**Asymmetric assignment (preserve diversity of thought):**
- **Rotate exercises per participant** rather than giving the whole panel the same exercise (for example: Oracle A gets *Pseudocode + Empiricist*, Oracle B gets *LaTeX + Information Theory*, Oracle C gets *Bayesian Hypothesis Table*).
- **Give extra reference material to one participant only:** if you have a domain concept index, a field glossary, or a Bayesian-science guide, hand it to *one* oracle while keeping the others unprimed so they retain independent priors.

Log which exercise each participant ran in the review file and track whether it passed `ECHO`, surfaced a verified claim that changed `DECISION`, or exposed a hidden brief defect via `BRIEF VENT`.

## 1. Representation & formalization shifts

Prose hides ambiguity and makes `VERIFY` expensive. Forcing different representations exposes hidden gaps between what sounds plausible and what actually works.

| Exercise | How to run it | Failure mode it breaks |
|---|---|---|
| **Pseudocode vs LaTeX** | Give Oracle A and Oracle B the same neutral brief. Require Oracle A to state its diagnosis and proposal as tensor-shaped pseudocode (`pseudopy`, exact shapes and test-time inputs); require Oracle B to formalize the same problem in LaTeX (objective, identifiability, bounds, gradients). | Exposes gaps between "sounds valid in math" and "which tensors actually exist at test time without privilege." |
| **Formalize before clashing** | Before running `CLASH`, ask each disagreeing oracle to compress its prose claim into one equation, invariant, or falsifiable `if-then` prediction. | Stops two models from arguing over rhetoric instead of mechanisms. |
| **Neutral-parts restatement** *(CFAR: Functional Fixedness)* | Strip project codenames and method labels (`"Dreamer"`, `"J-lens"`, `"router"`) from the brief; describe only tensors, read/write sites, and measured numbers. Ask an outside-field oracle what problem this actually is. | Breaks functional fixedness caused by loaded method names. |
| **Minimal toy counterexample** | Require each oracle to build the smallest 2-D or 3-state toy example where the current approach succeeds vs fails, with exact numbers. | Surfaces unstated assumptions (linearity, support overlap, rank) in half a page. |

## 2. Dueling lenses & orthogonal field jargon

Standard multi-family panels still share generic ML blog priors. Assigning distinct canonical vocabularies forces genuinely orthogonal decompositions.

| Exercise | How to run it | Failure mode it breaks |
|---|---|---|
| **Dueling Jargon** *(`ml-debug` `JARGON.md`)* | Send the same neutral brief to 2–3 oracles, assigning each a distinct field vocabulary from `ml-debug/docs/JARGON.md` and requiring it to formalize the problem in that field's terms:<br>• **Information Theory:** entropy $H(X)$, $D_{\text{KL}}(P \parallel Q)$, mutual information / discriminative bits $I(Y;C)$, EIG, channel capacity.<br>• **Experimental Design & Statistics:** confound, construct validity, saturation, paired difference, clustered SE, positive/negative control.<br>• **Optimization & Numerical Methods:** condition number $\kappa$, preconditioning, gradient noise scale, hard constraint vs soft penalty.<br>• **Control Theory / RL:** identifiability, off-support exploitation, action mismatch, observability/controllability Gramians.<br>• **Debugging & Fault Localization:** defect vs failure, minimal reproducer, bisection, invariant assertion. | Breaks single-discipline tunnel vision; prevents all oracles from converging on the same ML default framing. |
| **Empiricist vs Theoretician** | Oracle A argues as a pure empiricist (assumes bug, leakage, confound, metric saturation, or sample noise until ruled out by raw records). Oracle B argues as a pure theoretician (assumes a geometric, statistical, or identifiability barrier even with infinite bug-free data). | Prevents premature theorizing over buggy runs *and* prevents endless tweaking of a theoretically blocked method. |
| **Steelman vs Scrap-It** | Oracle A builds the strongest case for the current approach plus the one measurement that would prove it. Oracle B assumes the current approach is a dead end and must propose a replacement that still meets the user's real goal. | Counters host confirmation bias and politeness bias. |

## 3. Bayesian & statistical belief-updating

Useful when evidence is noisy, weak, or spread across many small runs — aligns directly with `ml-debug-scout`'s `P(goal)` tracking.

| Exercise | How to run it | Failure mode it breaks |
|---|---|---|
| **Bayesian Hypothesis Table & `P(goal)`** | Require each oracle to list 3–5 mutually exclusive hypotheses (always including `Bug / Eval Confound` and `Unknown`), assign prior probabilities summing to 100% plus `P(goal \| current path)`, and compute the qualitative likelihood ratio $P(E \mid H_i) / P(E \mid H_j)$ for the single cheapest discriminating test. | Replaces verbal hedges (*"serious possibility"* — Sherman Kent's 20%–80% trap) with checkable probability updates and expected information gain. |
| **Stacked Weak Evidence & Correlation Audit** *(Irving 2026: Hidden Correlations)* | Feed all small, noisy prior results and ask the oracle to evaluate them as stacked weak evidence: which clues are genuinely independent vs correlated copies of the same confound (the jury-trial trap), and what is the combined update to `P(goal)`? | Stops hosts from either dismissing weak signals completely *or* double-counting correlated runs as independent confirmation. |
| **Pre-Mortem / Murphyjitsu** *(CFAR: Inner Simulator)* | *"Assume it is two weeks from now and our planned run failed despite falling training loss. Write the exact post-mortem of what went wrong, ranked by probability, and the cheapest precondition that catches each one before training."* | Catches silent bugs, proxy Goodharting, and missing ceilings before burning compute. |

## 4. Crux-finding & structured debate protocols

Drawn from scalable oversight / debate research ([Irving & yams 2026](sources/irving_2026_obstacles_to_scalable_oversight.md)) and [CFAR Double Crux](sources/cfar_2022_debate_and_brainstorming.md), adapted for **unclear or talking-past-each-other debate** rather than adversarial lying.

| Exercise | How to run it | Failure mode it breaks |
|---|---|---|
| **Double Crux Clash** *(CFAR)* | After Round 1 splits, tell both oracles to stop arguing conclusions and find one **shared causal `if-then` statement** (*"if X holds, both pick A; if X fails, both pick B"*), operationalized as an action (*"run X before Y"*). | Turns output-level stalemates into shared causal models and runnable tests. |
| **Single Crux Pointer** *(Doubly-Efficient Debate, Brown-Cohen et al. 2024)* | Ban second essays in `CLASH`. Each oracle may point to **one** specific `file:line`, equation, or sub-10-minute measurement where the other model's argument breaks, so the host only has to verify that single node. | Keeps `VERIFY` fast and prevents essay-length debates the host won't read. |
| **Blind Disambiguation** *(Cross-Examination, Barnes & Christiano 2020)* | When a dispute hinges on a fuzzy term or unstated prediction, ask a **fresh copy** of Oracle A what it meant or predicts on a concrete test case *without* showing Oracle B's critique. | Prevents accidental goalpost-shifting or retroactive redefinition after seeing a rebuttal. |
| **Prover–Falsifier Split** *(Prover–Estimator, Brown-Cohen et al. 2025)* | Oracle A writes a numbered step-by-step derivation from observations to proposed design. Oracle B is forbidden from proposing a new design; its sole job is to identify the single weakest step and the cheapest falsifier for it. | Stops Oracle B from changing the subject onto its own pet architecture instead of scrutinizing Oracle A's logic. |

## 5. Unstuck & reframing exercises

Use when `ECHO` fails repeatedly, when the project has looped on one benchmark, or when a brainstorm risks distracting from the real goal ([CFAR Handbook](sources/cfar_2022_debate_and_brainstorming.md)).

| Exercise | How to run it | Failure mode it breaks |
|---|---|---|
| **Unmoved-Axes Audit** *(CFAR: Resolve Cycles)* | *"Here is every run we tried so far. What do ALL of them have in common? Name 3 axes we have never moved on, and pick the cheapest one to move."* | Breaks local-optimum ruts where every new idea tweaks the same axis. |
| **Orient-Only — No Solutions Allowed** *(CFAR: Hamming Circle / OODA)* | Explicitly forbid oracles from recommending architectures or experiments. Their only job is to explain *why* the problem has not been solved yet and what remains unobserved. | Stops premature jumping to solutions before the host understands what is happening. |
| **Goal Factoring / Narrow-Framing Break** *(CFAR; Kahneman 2003)* | Separate the user's real goal from the current proxy/benchmark and ask: *"If we drop the current method and keep only the real goal and hard constraints, what are 3 totally different mechanisms to reach it?"* | Breaks narrow framing around the last failed run. |
| **Zero-Training / 10-Minute Ceiling** *(CFAR: Resolve Cycles)* | *"You have 10 minutes on one GPU and zero training allowed. What is the sharpest ceiling or feasibility check you would run first?"* | Exposes impossible sites/targets before sinking hours into training. |

## Comparing exercises empirically (collecting strikes `+` / `-`)

When trying exercises across consultations, tag the review file with `exercises: <oracle: name>` and add a strike (`+` worked / `-` flopped) with a one-line reason below. Score four observable outcomes:

1. **Passed `ECHO` on Round 1?** (new mechanism/framing vs refinements only)
2. **`BRIEF VENT` yield:** did it expose a real gap or leading bias in the brief?
3. **Decision impact:** did a **verified** claim change `DECISION` (`adopt` or `reject/defer`) without derailing the main loop?
4. **Cost:** rounds and tokens spent to reach a verified crux.

| exercise | `+` | `-` | notes |
|---|---:|---:|---|
| *(TODO: record first runs here)* | 0 | 0 | — |
