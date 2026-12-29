# Source excerpts: Obstacles to Scalable Oversight (Irving & yams, 2026)

- **Primary source:** Geoffrey Irving & yams, [*Obstacles to Scalable Oversight*](https://www.lesswrong.com/posts/aGrH2awzv57tZxCze/obstacles-to-scalable-oversight-1) (LessWrong / Resolution, 2026-12-16).
- **Why this source is here:** Grounds the host-context rule in [SKILL.md](../../SKILL.md) (decomposition myopia) and the debate mechanisms in [debate-exercises.md](../debate-exercises.md) (blind disambiguation / cross-examination, single-crux pointer, unrefuted-confusing-arguments warning, jagged family-specific heuristics, and hidden correlations). Note: our oracle setting is **unclear / bounded-model debate**, not adversarial untrusted debate.

## 1. Myopia in decomposed subquestions (why only the host can keep perspective)

> A human deep inside this HCH tree sees only their local context, not the wider structure. It’s possible no one in the tree would notice if the whole structure were caught in a large loop, with individual nodes unproductively passing transformations or components of a question between one another. That myopia is one major hurdle for this setting.
>
> Different groups have attempted to execute on this vision. Ought tried experiments in amplification. They built the HCH tree as a web app and asked real humans to do tasks. Ought started by using humans to decompose tasks, and it was very confusing for the participants. A human in the middle of one of these nodes wouldn’t know what question generated their subquestion, and the subquestion may rely on context lost in the decomposition process. That lost context can lead to important mistakes (Stuhlmüller 2018).

## 2. Cross-examination via context control (pinning down ambiguous definitions)

> One problem here comes from ambiguous definitions. A debater picks an ambiguous term, and then, depending on where they are in the tree of all possible debates later on, they claim different definitions. We solve this problem by tracing down this debate tree with debaters $A$ and $B$ to a node on the bottom of the debate tree. $B$ asks a copy of $A$ at some previous mental state, “What did you mean by this term?” There’s nothing $A$ can say that is uniformly good on both paths of the tree, and $A$ doesn’t know the future trajectory of the debate conditioned on either definition it deployed.
>
> There’s a more general strategy here: we have control over all the context the model has access to, and there may be quite a lot of flexibility in how we ask models these local questions. This tool of context control could perhaps be used in a few different ways in protocol design.

## 3. Bounded debaters, jagged family-specific heuristics, and confusing arguments

> Back to Beth Barnes and her experiments with human debaters: First they found the ambiguity problem, and they fixed it with cross-examination. They later found this boundedness problem. It manifested in the experiments as one of the debaters proposing a very confusing argument which had a flaw, but neither they nor their opponent knew where the flaw was, so the judge would select the confusing argument some of the time (Barnes 2020).

> Modern LLMs are not magic PSPACE oracles, and future LLMs won’t be either. Their heuristics will be incorrect a lot of the time, and we don’t know in advance when they’ll break down. Errors vary between different models, and different families of models. A good protocol has to account for that.

## 4. Doubly-efficient debate: point to the single key node

> Jonah Brown-Cohen, Georgios Piliouras, and I wrote a paper at DeepMind on the very simple case, called doubly-efficient debate (Brown-Cohen, Irving, and Piliouras 2024):
> 1. Write out the whole argument.
> 2. Ask a model to point out the key node.
> 3. Ask the human judge to inspect that node.

## 5. Hidden correlations in stacked evidence

> Jury trials have this problem. A prosecutor may argue that there are 15 pieces of circumstantial evidence against the defendant, each of which is only 10% likely if the defendant is innocent. Multiplying the numbers together gives a minutely small chance the defendant is innocent. Of course, these pieces of evidence are just correlated with one another, rather than independent, and so the pieces of evidence taken in conjunction don’t actually yield the tiny $10^{-15}$ chance of innocence. Lying about the relationships between probabilities is one hard-to-detect way to lie using statistical arguments.

## See also

- Barnes & Christiano (2020), *Writeup: Progress on AI Safety via Debate*
- Barnes (2020), *Debate Update: Obfuscated Arguments Problem*
- Brown-Cohen, Irving & Piliouras (2024), *Scalable AI Safety via Doubly-Efficient Debate*
- Stuhlmüller (2018), [*Ought Progress Update Winter 2018*](https://ought.org/updates/2018-12-31-progress-update)
