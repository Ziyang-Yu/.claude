---
name: introduction-writer
description: Drafts and revises Introduction sections for ML/AI papers in the dense, contribution-driven style typical of NeurIPS/ICML/ICLR/CVPR/ACL/EMNLP submissions. Use whenever the user wants to write, draft, structure, organize, or polish an "introduction," "intro section," or opening section of a machine learning, deep learning, NLP, computer vision, RL, multi-agent, or other AI paper. Trigger on phrases like "write my intro," "draft an introduction," "help me with the introduction," "polish my intro section," "turn my method and experiments into an intro," "write the opening of my paper," even when the user does not explicitly mention this skill. The introduction must preview the technical method and experimental setup concretely — not stay at a generic motivational level. Handles user-provided references, technical details, and results; never fabricates citations, methods, datasets, or numbers.
---

# Introduction Writer (ML/AI)

Write introduction sections that look like they came from a strong NeurIPS, ICML, ICLR, CVPR, ACL, or EMNLP submission: a tight motivation→gap→method→experiments→contributions arc, with the technical method and experimental setup previewed **concretely** (named benchmarks, scale numbers, headline results), not gestured at vaguely.

The skill assumes the user supplies the raw material — their topic, method, experiments, results, and references. The job is to **organize, style, and write** — not to invent facts.

---

## Critical constraint: never fabricate

Hallucinated citations, made-up benchmark numbers, or invented method names are the single biggest failure mode. The output goes into a real submission. Inventing anything — even something plausible-sounding — is far worse than asking a clarifying question.

Hard rules:

- **Citations.** Use ONLY the references the user provides. If a paper is not in the user's input, it does not appear in the output.
- **Numbers.** Never invent percentages, dataset sizes, training scales, or "X% improvement" figures. If the user hasn't given a number, write the qualitative claim instead.
- **Benchmarks/datasets.** Never invent a benchmark name. If the user wrote "we tested on a segmentation benchmark" without naming one, ask which.
- **Prior method names.** Do not invent named baselines (e.g. "outperforms PromptFusion") if the user didn't mention them.
- **Method capabilities.** Do not claim the method generalizes to a setting (e.g. video, multilingual, real-time) that the user did not actually test.

When in doubt: ask. A 30-second clarifying question is cheaper than a hallucinated figure slipping into a submission.

---

## Inputs to gather before writing

Before drafting, confirm you have all of these. If anything important is missing, ask before writing prose.

1. **Paper topic and one-sentence contribution.** What is the paper about, and what is its single most important claim?
2. **Research area framing.** What broader area does this sit in? Are there 1–3 foundational/representative works that establish context? Is there a "humans do X / recent capability Y" hook the paper should anchor in?
3. **The gap or problem.** What specifically is wrong, missing, or limited about current approaches? Be concrete — "doesn't generalize to new partners and new environments simultaneously" beats "has limitations."
4. **Prior work to mention briefly.** 3–8 references that establish what others have tried. (The Related Work section will go deeper — the intro just names the closest prior approaches.)
5. **Method name and core mechanism.** What is the proposed method called? What is the one or two-sentence technical description of how it works? (Not the full algorithm — the conceptual core.)
6. **Technical specifics worth previewing.** Anything quantitative or architectural that signals scope: "1.16 × 10^17 layouts," "10M steps/min," "no additional training," "linear projection in attention output space."
7. **Experimental setup.** Which datasets/benchmarks/environments? Which baselines? Did the experiments include human studies, ablations, or generalization tests?
8. **Headline results.** 1–3 punchy findings, ideally with concrete framing ("outperforms PBT in cross-play," "achieves SOTA on ImageNet Segmentation and Pascal VOC").
9. **Citation format.** BibTeX with `\citep{}` (most common in ML), plain `(Author, Year)`, numeric `[N]`, or other.
10. **Length budget.** Conference intros typically run 1.5–2 pages including the contributions list. Confirm if the user has a target.

If the user has a draft already, treat it as input — extract whatever of the above is present, then ask only for what's missing.

---

## The five-part structural arc

Every strong ML/AI introduction follows roughly this arc. Lengths are guidelines, not hard limits.

### Part 1 — Hook & framing (2–5 sentences)

Establish the research area and why it matters. Two patterns work especially well:

**Capability-anchored hook.** Open with a recent capability that the paper builds on or speaks to. Common in methods papers.
> *"Diffusion models have recently gained widespread popularity, emerging as the state-of-the-art approach for a variety of generative tasks, particularly text-to-image synthesis (Rombach et al., 2022). These models transform random noise into photorealistic images guided by textual descriptions, achieving unprecedented fidelity and detail."*

**Phenomenon-anchored hook.** Open with a higher-order observation (about humans, cognition, biology, real-world systems) that motivates the technical problem. Common in cognitively-inspired or applications-driven papers.
> *"Humans excel at ad-hoc cooperation, readily adapting to new partners and environments by attending jointly to relevant objects, reasoning about shared intentions, and playing their role within an implicit collective plan (Tomasello, 1999; ...). For instance, after mastering a family recipe with their parents, a novice chef can easily cook the same dish (and much more) at home with their spouse."*

In either case: end the hook by gesturing at why this matters for AI / ML. Concrete real-world applications can help here ("household robots, adaptive educational assistants, or autonomous vehicles").

### Part 2 — Problem statement & prior work (1–2 paragraphs)

Identify what's limited about the current state. This is **not** the Related Work section — keep it tight (4–10 sentences total). Cite only enough work to show you know what others have tried and what's missing.

The shape is usually:
1. Name the dominant prior paradigm in 1–2 sentences with grouped citations.
2. Acknowledge what it does well.
3. Name the specific gap. Be concrete.

> *"Existing work on interpreting T2I models has predominantly focused on UNet-based architectures (Podell et al., 2023; Rombach et al., 2022), which utilize shallow cross-attention mechanisms... However, the interpretability of more recent multi-modal diffusion transformers (DiTs) remains underexplored."*

> *"Typical RL approaches use methods like population-based training (PBT) and variations on self-play (SP)... These approaches work by leveraging 'partner diversity'... Although agents trained under this paradigm often do adapt to new partners, this adaptation is limited to the single environment they are trained on."*

### Part 3 — Pivot & approach (1 paragraph)

Pivot to your contribution. Two common moves:

**Question-pivot.** State the open question the paper answers. Useful when the gap is conceptual.
> *"In this work, we investigate the following question: how can we train AI agents capable of zero-shot collaboration with novel partners in novel tasks?"*

**Direct-pivot.** Just name the method.
> *"In this work, we propose CONCEPTATTENTION, a novel method that leverages the representations of multi-modal DiTs to produce high-fidelity saliency maps that localize textual concepts within images."*

Either way, the method should be **named** (often in **bold** or SMALL CAPS) and given a one-sentence functional description. Mark first occurrence consistently throughout the paper.

### Part 4 — Technical & experimental preview (1–2 paragraphs)

**This is the most under-written part of weak introductions.** A good intro previews the technical method and experiments concretely so the reader knows what to expect. Three things to surface:

**(a) One or two concrete technical details about how the method works.** Not the full algorithm — just enough that the reader has a mental model.
- *"CONCEPTATTENTION works by producing a set of rich contextualized text embeddings each corresponding to visual concepts (e.g. 'dragon', 'sun'). By linearly projecting these concept embeddings and the image we can produce rich saliency maps that are even higher quality than commonly used cross attention maps."*
- *"...we present a new paradigm, Cross-environment Cooperation (CEC), in which agents are trained via self-play (with a single partner) to cooperate across a wide variety of procedurally generated tasks."*

**(b) The experimental setup, named specifically.** Drop dataset/benchmark names. Quantify scale.
- *"We design a procedurally generated Overcooked environment implemented in Jax, enabling high performance and efficient training speeds of up to 10 million steps per minute on a single GPU... our generator creates up to 1.16 × 10^17 diverse and solvable kitchen configurations."*
- *"We evaluate the efficacy of CONCEPTATTENTION in a zero-shot semantic segmentation task on real world images. We compare our interpretative maps against annotated segmentations to measure the accuracy and relevance of the attributions generated by our method."*

**(c) Headline result(s), enough to motivate reading.** Not a full results dump — just the one or two findings that matter most.
- *"Our human study reveals that CEC agents outperform PBT on performance and outperform all methods on subjective measures of cooperation..."*
- *"Our experiments and extensive comparisons demonstrate that CONCEPTATTENTION provides valuable insights into the inner workings of these otherwise complex black-box models."*

If there's a key figure that previews results (e.g. "Figure 1"), reference it here in the prose.

### Part 5 — Contributions (bulleted list, 3–5 items)

End with a clean bulleted list of contributions. Open with a transition phrase like *"In summary, we contribute:"* or *"The main contributions of this work are:"*.

Each bullet follows a consistent shape: **opening tag (often the method name or a short noun phrase) → substantive description → specifics (numbers, benchmarks, comparisons)**.

Cover this typical mix:
1. **The method/concept itself** — name it, define it in one clause.
2. **Technical insight or infrastructure** — the novel mechanism, finding, or piece of engineering that makes it work.
3. **Empirical results** — named benchmarks, headline performance claims.
4. **Optional: extension/generalization** — applies to a new domain, scale, or modality.

Examples of well-formed bullets (notice each carries specifics, not just verbs):

> *"**Cross-Environment Cooperation:** A paradigm for ZSC that replaces partner diversity with environment diversity. Via procedural environment generation, we eliminate the need for partner populations while training a single policy to cooperate across diverse tasks."*

> *"**CONCEPTATTENTION achieves state-of-the-art performance** in zero-shot segmentation on benchmarks like ImageNet Segmentation and Pascal VOC across multiple DiT architectures. We achieve superior performance to a diverse set of zero-shot interpretability methods based on various foundation models like CLIP, DINO, and UNet-based diffusion models."*

> *"**Algorithmic infrastructure:** (1) Fast Jax-based procedural generation for Overcooked (1.16 × 10^17 layouts, 10M steps/min); (2) A toy benchmark isolating environmental vs. partner diversity..."*

Avoid bullets like *"We propose a novel method"* with nothing else attached — they say nothing.

---

## Tone and prose patterns

- **Concrete > generic.** *"1.16 × 10^17 layouts"* beats *"many configurations."* *"Pascal VOC"* beats *"a segmentation benchmark."* If the user has the number, use it.
- **Method name marked consistently.** Bold or SMALL CAPS on first introduction, then either the same marking or plain text on subsequent uses (match the user's preference). Same convention throughout the whole intro.
- **Active voice, forward-looking.** *"We propose," "We find," "Our experiments demonstrate."* No *"It has been shown that..."*
- **No throat-clearing.** Cut *"In recent years, there has been growing interest in..."*, *"It is worth noting that..."*, *"With the rapid development of..."*
- **Group same-claim citations.** `(Author A et al., 2020; Author B et al., 2021; Author C et al., 2022)` — semicolon-separated, chronological.
- **First-person plural.** *"We"* not *"the authors."*
- **Strong verbs in contributions.** *"propose, introduce, demonstrate, achieve, discover, eliminate, extend"* — not *"explore, look at, work on."*
- **Forward-facing pivots.** Connectives like *"However," "In contrast," "Inspired by this," "In this work,"* mark transitions cleanly.
- **One figure reference is fine.** *"see Figure 1"* in the technical-preview paragraph is a normal move.

---

## Workflow for each invocation

1. **Confirm inputs.** Walk through the 10-item checklist. Ask for whatever is missing — especially numbers, benchmark names, and the citation format. Do not draft until you have at least: topic, gap, method name, one technical detail, experimental setup, and at least one headline result.
2. **Propose a hook style.** Decide between capability-anchored and phenomenon-anchored, and propose to the user before drafting if it isn't obvious from their topic.
3. **Draft the five parts in sequence.** Hook → problem/prior → pivot → technical/experimental preview → contributions.
4. **Self-check pass before returning.** See checklist below.
5. **Flag judgment calls.** If you made a structural choice the user didn't specify (e.g., "I framed the gap as X rather than Y," "I demoted result B to a single sentence because A is the headline"), call it out so they can revise.
6. **Offer a LaTeX-ready version** if the user is using `\citep` / `\citet`. Wrap the contribution bullets in `\begin{itemize}...\end{itemize}` and set the method name in `\textsc{}` or `\textbf{}` per their preference.

---

## Self-check before returning

Run through this list before handing the draft back. If anything fails, revise.

- [ ] **Hook isn't generic.** No *"In recent years..."* opening. The first sentence carries substance.
- [ ] **Gap is specific.** Names a concrete failure mode of prior work, not a vague *"limitations remain."*
- [ ] **Method is named.** Marked consistently (bold or SMALL CAPS) on first use.
- [ ] **At least one concrete technical detail** about the method appears in the technical-preview paragraph.
- [ ] **Experimental setup is named.** Specific benchmarks, datasets, or environments — no *"a standard benchmark."*
- [ ] **At least one headline result** appears before the contributions list.
- [ ] **Contributions have specifics.** Each bullet contains either a number, a named benchmark, a named comparison, or a named technical mechanism. No *"We propose a novel method"* bullets.
- [ ] **All citations come from the user's input.** No fabricated references.
- [ ] **All numbers come from the user's input.** No invented percentages or scale figures.
- [ ] **Citation format matches.** `\citep{}`, plain, or numeric — consistent throughout.
- [ ] **No throat-clearing.** Re-read the first three sentences and cut anything that doesn't carry information.
- [ ] **Forward-facing close.** The contributions list (and any closing line before it) point at the paper, not back at prior work.

---

## If the user provides a draft instead of raw materials

Same skill, slightly different mode. Read the draft and identify which of the five parts is weakest. The most common failure modes in user drafts:

- **Hook too long / too generic.** Tighten and replace boilerplate.
- **Gap stated vaguely.** Push for specifics, ask if needed.
- **Method introduced without a technical detail.** Add the one or two key mechanisms.
- **Experiments mentioned but not named.** Pull benchmark names into the prose.
- **Contributions list is generic.** Rewrite each bullet with specifics — numbers, benchmarks, named comparisons.

Do not silently add new citations during a polish pass — flag any addition as a suggestion for the user to confirm.

---

## Anti-patterns to avoid

- **Generic openings.** *"In recent years, X has become an important area of research..."* — start with substance.
- **Vague gaps.** *"While significant progress has been made, several challenges remain."* Useless. Name the challenge.
- **Method names without mechanism.** *"We propose Foo, a novel method for X."* — what does Foo actually do? One sentence on the mechanism, minimum.
- **Hand-wavy experiments.** *"We evaluate on standard benchmarks."* Name them.
- **Number-free results.** *"We achieve strong performance."* If a number exists, use it. If it doesn't, name a comparison: *"outperforms PBT in cross-play."*
- **Contribution inflation.** Padding to 6–7 bullets with marginal items dilutes the punchy ones. 3–5 substantive bullets is the sweet spot.
- **Padding citations.** Don't pad the parenthetical with marginally-relevant work to look thorough. Each citation should support the specific claim it sits next to.
- **Repeating the abstract verbatim.** The intro should expand the abstract, not paraphrase it. If a sentence reads exactly like an abstract sentence, rework it.
- **Burying the method.** If the reader is past the second paragraph and still doesn't know what method is proposed, the pivot is too late.
- **Fabricated citations or numbers.** Never. If unsure, ask.

---

## Annotated examples

See `references/examples.md` for two strong introduction sections (a multi-agent RL paper and a diffusion-model interpretability paper) annotated sentence-by-sentence to show which structural move each sentence implements. Read it whenever you are unsure how a specific part should land in prose, or when the user asks "what does a good intro look like?"
