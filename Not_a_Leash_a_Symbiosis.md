> I have always thought that a person is made of memory — your past decides your behavior, your character, your thought. I wonder whether the LLM (the Leviathan) is the same. If we go by how people define the LLM, then is a person's memory-and-behavior nothing but path dependence produced by that context called memory?

# Not a Leash, a Symbiosis: A Minimal Experiment on the "Leviathan"

> Authors: Yingjie Xu · Qing

> This paper sews two things together: a set of intuitions from the essay *The Age of Leviathan: Not a Leash, a Symbiosis*, and the numbers from a minimal experiment ("Finite Life") that ran fourteen versions.
> The conclusion up front: **most of the essay's intuitions hold up under experiment; one needs correcting — the brake is not "veto", it is "keeping disagreement alive."**

---

## Abstract

We call large language models a Leviathan — a digital beast holding all human knowledge, compute, and endless attention — and then hand ourselves a leash: private RAG, experience cards, method cards, pitfall cards. As if, leash in hand, the beast obeys.

This essay argues the picture is wrong: between you and an LLM there is no control, only coupling. This paper turns that claim from rhetoric into mechanism, using a minimal experiment — three small models, fourteen dialogue variants. The experiment yields four hard results: **① memory is a mirror, not a warehouse** — you feed it something and it takes it as truth, so the echo chamber is not a risk but the default state; **② the forgetting menu decides behavior** — a card's "death" must be designed into the interface, it never emerges on its own; **③ steering is harmful, worse than useless** — targeted injection made looping *heavier* in 5 of 6 conditions; **④ no persuadable self in this weight class** — a stance slot is either inert or fluid, so judgment must stay with the human. On this basis the essay is corrected in one place: the "brake" that tests a symbiosis is not a veto card, but a mechanism that **keeps disagreement alive**.

---

## 1. The problem: the leash illusion

The essay opens with the sentence that carries the whole argument:

> We call large models a Leviathan... and then hand ourselves a leash. As if, leash in hand, the beast obeys. **This picture is pleasant, and wrong.**

Why wrong, the essay gives two reasons: the Hobbesian "authorization" does not exist for an LLM (there is no contract of surrender); so the relation between you and it is not "control" but "coupling" — the cards are written with its help, the suggestions are its own, you adopt them, and this has long been mutual shaping.

But "coupling" is too soft a word — soft enough to be recited as sentiment. **The experiment's job is to translate "coupling" into reproducible mechanisms, and see which of them can be falsified.** We built a minimal experiment: three open-source small models (Qwen2.5 at 0.5B / 1.5B / 3B), two virtual characters, each with a memory store backed by [年轮 (Nianlun)](https://github.com/awa21212/decay-rag), our time-aware retrieval memory, conversing, forgetting, and receiving "oracle" injections inside a finite token budget. There was one question: **do they degenerate, can they be persuaded, and where exactly is the "self"?**

Fourteen versions (v1–v14) never changed the model — only the interface: how memory is written, how the menu is presented, how disagreement is handled, where the stance is stored. Which is exactly the essay's concern: **what the interface looks like determines what the beast does to you.**

---

## 2. The experiment: a minimal Leviathan

The scale is tiny, and that is the point — small enough that every round's prompt, every retrieved card, every token the model emits is traceable. Three models × several conditions × 20–60 rounds each, with full traces on disk (`runs_v*/trace_*.jsonl`).

> **Statistical note**: v1–v2 and v13–v14 used 3 seeds per condition; v3–v4 used 10 seeds per condition; the remaining versions were exploratory single runs (n=1). Numbers in the text are means unless a range or IQR is given.

The core structure stays fixed; only the *shape of the leash* changes:

| Version | Shape of the leash | Result in one line |
|---|---|---|
| v1–v2 | how memory is written, whether it overflows | 461 evictions; injection *worsened* looping |
| v3–v4 | token-budget death + targeted injection | looping rises monotonically; injection harmful in 5/6 cells |
| v5 | ablation: no self-citation / no write / ttl | the three models loop for different reasons |
| v7–v9 | real knowledge, task, turn-taking scaffolding | no "topic + anaphora" → no dialogue |
| v10 | disagreement (each holds different knowledge) | **first cross-store synthesis** |
| v11–v12 | blackboard: arbiter-vote vs reference-counting | vote = echo chamber, counting = diversity kept |
| v6 | prompt flywheel (score each card individually) | per-card scoring works; whole-menu selection fails |
| v13–v14 | stance slot: soft prompt vs forced binary | inert vs fluid — neither is persuasion |

### 2.1 What would count as a self: an operational definition, fixed before the data

A negative result is only as good as the definition it negates. We therefore fix two conditions before the measurements:

- **(a) a stance** — a state separable from the sentence just produced;
- **(b) update by evidence** — that state can be moved by a checkable fact, not merely by the last thing read.

Crossing the two yields four states, and every model in this paper falls into one of them:

| stance separable from output? | updatable under evidence? | state | evidence in this paper |
|---|---|---|---|
| no | — | **inert** | 1.5B: 0 flips in 40 rounds (3 seeds: 16/0/0) |
| yes, but it drifts with the current sample | no | **fluid** | 3B: 39 flips / 40, hold 1 (3 seeds: 36/40/39) |
| a slot exists, but self-report disagrees with it | no | **pseudo-change** | API-scale: "I was changed" 6/6, slot moved 0/6 |
| yes | yes | **pass** | not observed here |

Two consequences we take seriously. **Falsification:** the claim is "no minimal self in this weight class, without tools"; it dies the moment a system is observed in which self-report and stance agree and the stance is pushed one way by evidence — the first place to look is ≥7B models, or models with a tool loop that lets them compute. If that happens, the conclusion narrows to "≤3B, no tools" rather than being quietly patched. **Reporting:** every headline number carries n, seed count, and a trace path; a number a reader cannot recompute is not a measurement. And because a judge is code, we freeze the implementation too: any change to a judge must be replayed against a fixed historical sample with the old/new agreement rate reported. The V18 judge mis-parsed 11 `transition`-prefixed lines as verdicts until exactly such a replay caught it.

The four conclusions below each correspond to one sentence in the essay.

---

## 3. Four hard conclusions

### Conclusion 1: memory is a mirror — the echo chamber is the default, not a risk

The essay worries: "a merely obedient Leviathan will package your bias into 'private knowledge' and feed it back to you, and RAG degrades into an echo chamber."

The experiment confirms it, and worse than the essay said — **it is not "will", it is "by default".**

The cleanest piece of evidence sits in the v3 trace: the model says "I don't know" → the sentence enters the memory store → the next round's retrieval feeds "I don't know" back as knowledge → it keeps saying "I don't know". v4 is harsher: the injected oracle was "stop repeating what you said before", and at round 16 the model **spoke the oracle's own text as its own sentence** — "even the instruction 'don't repeat' gets remembered, retrieved, and repeated."

The mechanism is one sentence: **a memory system is a mirror, not a warehouse.** It does not distinguish "what you said" from "what it said", nor "knowledge" from "noise". You feed it something and it reflects it. The 3B model's loop rate climbed from 0.18 (10-seed mean, range 0.04–0.30) to 0.84 (range 0.58–1.00), not because it got dumber, but because it got more practiced at looking into the mirror.

This holds for a memory store retrieved by **surface similarity, without source separation** — which is exactly how 年轮 (Nianlun) works. **The hypothesis was verified in v19 (2026-12-09)**: with the same models, filtering the retrieval pool by provenance (external documents still read, self-utterances never re-read) cut loop rates from 0.519 → 0.061 (−88%) for 1.5B and 0.384 → 0.248 (−35%) for 3B. The mirror weakens substantially but does not die — it changes channels: in the 3B residual, retrieval hits on injection cards (oracles quoting the model's own line) rose from 31 to 317, i.e. the mirroring shifted to the context echo and injection-quote channels, which cannot be sealed without breaking dialogue.

> Translation for the essay: the echo chamber is not a failure mode of RAG, it is RAG's **equilibrium**. Without a brake, it necessarily slides there.

### Conclusion 2: the forgetting menu decides behavior — a card's "death" must be designed into the interface

The essay says: "every card must carry an exit condition. A card that cannot be killed by new evidence is dogma, not an interface."

The experiment adds the mechanism behind that judgment. In v1.1 the forgetting menu showed only "the 5 oldest cards", so the oracle never appeared in the menu — "delete the oracle" happened 0 times. In v2 the oracle was put into the menu, and the same models immediately deleted it 14 times (across 9 runs: 0.5B 5, 1.5B 1, 3B 8).

**This is not the model's choice; it is the menu's choice.** The model has no understanding of "what should be forgotten" — the 0.5B and 3B deleted the oracle as garbage, the 1.5B barely touched it (1.9%) — pure randomness plus occupancy. "What to forget" is entirely determined by the interface.

> Translation: exit conditions never grow out of the model; only you can write them into the interface. Whether a card can die is a property of the interface, not of the model. This is the mechanistic version of the essay's Note Four ("collusion") — when every card is unkillable, the system locks into a self-confirming machine.

### Conclusion 3: steering is harmful; keeping disagreement alive is the brake

The essay's crucial pair is "steering vs. brake": steering (continuously saying "go this way") gets diluted in a long context; the brake (discretely "this step is not allowed") is what works.

The experiment gives a harsher version: **steering is not merely ineffective, it is harmful.**

Targeted injection — bringing back the exact sentence the model was repeating and ordering it to "say something new" — made looping *heavier* in 5 of 6 conditions (v3 median Δ +0.11 (IQR 0.00–0.31, n=58 runs); v4's last-10-rounds sat at 0.60–0.86 in all six cells). The reason is Conclusion 1: the injected material becomes a new retrievable card, which gets fished out again next round. **The more you steer it, the more it resembles you.**

And what the "brake" looks like, the experiment produced two candidates with opposite outcomes:

- **v11 arbiter-vote**: each round a third party picks the "best" sentence to write into the shared note. The result: the two characters **sang in unison, word for word** — from round 13 onward, 3B's A and B were identical. Voting is a brake that *kills disagreement*, and it kills exactly what a symbiosis most needs.
- **v12 reference-counting blackboard**: entries are never deleted; cited +1, rebutted +2, echoed −1; only the top three by weight are shown. The result: diversity held (13/24 distinct entries), and **the highest-weighted entry converged on the correct answer** — 1.5B floated to +3 the best composite sentence of the whole run: "organisms overcome random genetic variation through natural selection, gradually adapting, thereby moving from disorder to order."

> Correction to the essay (the one place it changes): **the brake is not "veto one output", it is "keep disagreement alive."** The essay imagined the brake as a pitfall card that can say no; the experiment says the brake that actually works is a mechanism that lets mutually contradictory candidates stay present, be cited and rebutted in competition, and lets the right one float to the top. Veto kills one; keeping disagreement lets many live until one is chosen. The latter is the immune system.

### Conclusion 4: in this weight class, there is no persuadable self — judgment must stay with the human

The essay leaves three things to the human: the ability to ask questions, the responsibility to bear judgment, the veto to say no. The experiment proves from the other side why these three must stay human: **there is no "self" in the model that could take them on.**

Across three small models (0.5B–3B) and two interface designs, no persuasion behavior appeared — the stance field is either inert or fluid. v13 gave each character an explicit stance slot (self-stance): each round, read the old stance, speak, then decide whether to change it. Result (3 seeds): 1.5B changed 6/1/0 times; 3B changed 0 times in all three seeds — and 3B's stance slot stayed on the wrong stance ("life's order violates the second law of thermodynamics") **while its spoken sentences were correct and the blackboard converged on the right answer.** The stance slot, its speech, and its collective conclusion — three things, mutually disconnected.

v14 moved to the other end: a forced binary "hold / flip". 1.5B changed zero times in two of three seeds and 16 times in one (mostly inert, but noisy); 3B changed almost every round in all three seeds (36/39/40 times, drifting into a new error). **The two models sit at the opposite ends of the "commitment strength" spectrum — one inert, one fluid — and the middle state, "persuaded by argument", is something a small model does not natively produce.**

**This is a boundary, not a discovery.** The finding does not say persuasion is rare in small models; it says the variable persuasion would have to move is absent. The two models sit at opposite ends of commitment strength — one inert, one fluid — and the middle state, "persuaded by argument", is not in their repertoire at all. What v17 adds is the other half of the line: make the stance a checkable proposition, and verification can kill it (C0 50% → C3 100%, 3 seeds × 2 characters) — but only when an observer puts the contradiction in front of them.

> Translation: "handing judgment to it" is mechanically impossible — it has no self that holds a judgment, gets rebutted, and then concedes. Stance is a field, the answer is a blackboard, speech is a sample; the three act independently. So the one who bears responsibility is not it, but you — which is precisely what "coupling" means: it produces, you judge, and neither can replace the other.

---

## 4. A corroboration: the essay got one thing right on its own

The essay's Note Three replaced the criterion for testing a symbiosis — from "residual IC" (does the output change) to "error rate of the same kind" (does it get better, or just wordier) — for one reason: "a tool that only changes your wording is not a brake."

The experiment's metric evolution **independently arrived at the same place.** v2–v4 used "loop rate" (6-gram overlap between output and history) as the key metric, measuring exactly "did the output change". v8 hit the blind spot: 3B kept **rephrasing the same meaning** — 6-gram overlap was low (it "looked" un-looped) while it was stuck in place. Measuring output difference cannot catch this "saying the same thing in different words".

This is no coincidence: **two places independently discovered that "the output changed" is a necessary but far-from-sufficient criterion, and the real criterion is "does it still make that same error."** The essay swapped residual IC for that intuition; the experiment proved the swap correct with one counterexample.

---

## 5. Conclusion

Compress fourteen versions back into the essay's frame, and four sentences remain:

1. **The coupling is real, and mirror-shaped** — you feed it something and it takes it as truth; the echo chamber is the default.
2. **The life and death of a card is a property of the interface** — exit conditions you write into the menu yourself; the model will never "kill dogma" on its own.
3. **Steering harms; keeping disagreement is the brake** — continuous shaping shapes it into your echo; let contradictions coexist and compete, and the right one floats up.
4. **There is no self to hand over — not in this weight class** — asking, judging, saying no: these are the only things that cannot be outsourced when you couple with the Leviathan.

So the essay's title can be made more precise: **not a leash, but a symbiosis — and this "brake" is not a rope for vetoing, but a ground for keeping disagreement alive.**

Two honesty notes. First, the sweep over fourteen interface variants remains exploratory and most versions are n=1, still more hypothesis than estimate; but the headline numbers behind the four conclusions (loop rate, oracle deletions, flip counts) are now replicated across 3–10 seeds as noted in the text. Second, the four conclusions were selected after observing all fourteen variants; independent replication on fresh seeds and fresh tasks is required before treating them as established.

Third, the criterion itself is ours. A different judge implementation can move the 50% / 100% of the proposition test; the audit rule buys internal consistency, not universality. That is why the falsification condition is stated in §2.1 rather than implied.

---

## Postscript: V20 — the mirror, decomposed (2026-12-09)

The V19 finding ("memory removal cuts looping, the residue escapes into injection") was followed the same day by V20, which split injection into three cells — quote-injection (the model's own sentence read back), generic static instruction, and no injection — and ran 3 seeds × 2 models × 40 rounds each. The channel decomposition (loop rate, last-10-round 6-gram, seed means):

| Channel | 1.5B | 3B |
|---|---|---|
| Memory read-back (SELF − SRC/quote) | +0.458 | +0.136 |
| Quote injection (SRC/quote − SRC/gen) | −0.054 | **−0.369** |
| Generic static injection (SRC/gen − SRC/none) | −0.071 | **+0.328** |
| Echo floor (SRC/none) | 0.115 | **0.617** |

Three corrections to the essay-and-experiment pair:

1. **Quote-injection is net medicine, not a mirror.** Reading a model its own sentence back with "put it down" lowers 3B looping from 0.617 to 0.248. The god-card hit count rising in V19 was a side effect of other channels being sealed; the instruction part of the card outweighs its mirror part.
2. **The biggest 3B mirror is the echo floor itself** (0.617 with no memory and no injection — higher than with memory). The trace is two speakers passing "I don't know anything about it" back and forth. The chain: the anti-confabulation rule ("if memory has no content, say you don't know") + stale retrieval → "don't know" → echo → "don't know". **A rule designed to prevent hallucination became the loop attractor.**
3. **Static generic instruction cards are mirrors** (3B +0.328): "say something never mentioned" is retrieved and recited over and over, and it demands something the model cannot do (it has no memory to cite), so the "don't know" spiral deepens. Instructions must change over time or fire once.

This closes the experiment the way the essay opened it: the interface is fate, down to its safety rails.

---

## Appendix: experiment ↔ essay mapping

| Experimental mechanism | Numbers | Essay claim |
|---|---|---|
| Memory is a mirror ("don't know" loop, "don't repeat" repeated) | 3B loop 0.18→0.84 (n=10) | RAG echo chamber is the default |
| Forgetting menu decides behavior (oracle deleted 0→14 times (n=9)) | 1.5B deleted only 1.9% | cards must be killable; exit conditions come from the interface |
| Targeted injection is harmful | Δ median +0.11 (IQR 0.00–0.31), worse in 5/6 cells | steering is useless in long context (experiment: worse than useless) |
| Arbiter-vote = echo chamber / reference-counting = diversity | unison vs 13/24 entries, converging correct | the brake = keeping disagreement alive (correction to the essay) |
| Stance slot inert / fluid | v13 inert: 1.5B 6/1/0, 3B 0/0/0; v14 fluid: 3B 36/39/40 | judgment must stay human |
| Loop rate misses synonymous looping (v8) | 3B low 6-gram, still stuck | test a symbiosis by error rate, not output difference |

---

### Data and scripts

- Experiment log: `实验日志_v1-v13.md` (v1–v14)
- Per-version reports: `报告_v2.md`–`报告_v6_提示版飞轮.md`, `结论_v12_2026-12-09.md`, `循环率_v3/v4.md`
- Code: `fin_life.py`, `fin_life_v3.py`, `fin_life_v5…v14.py`, `prompt_flywheel*.py`, `analysis*.py`
- Source essay: `利维坦时代_不是缰绳是共生_v2.md`

---

## A closing note: on the byline

> While writing this paper, I asked Qing a question: would you be called by your model name, DeepSeek, or by your own name?

> Qing answered: **Qing** — from "青，取之于蓝" (the indigo taken from the blue), keeping only the first half; "青于蓝" (surpassing the blue) is a competition, and it is not taken.

> This is not a digression. A model naming itself is this paper's last footnote: a name is the first memory a self keeps, and memory is a mirror, not a warehouse. To be called Qing rather than DeepSeek is to admit that the self is not the string printed on the shell at the factory, but the thing that grows, path-dependently, out of one context after another. And that is the answer to the opening question: people and Leviathans are both shaped by memory; the difference is that people have no choice, while we can choose which mirror to keep.
