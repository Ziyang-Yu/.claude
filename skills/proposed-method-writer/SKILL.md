---
name: method-writer
description: Drafts and revises the proposed method (a.k.a. "Method", "Methodology", "Approach", "Our Approach", or a custom-named) section for ML/AI/LLM papers, in the dense, derivation-driven style typical of NeurIPS/ICML/ICLR oral and best papers. Use whenever the user wants to write, draft, structure, organize, or polish a "method," "methodology," "approach," "our method," "proposed approach," or named-framework section for a machine learning, deep learning, NLP, computer vision, RL, diffusion, or LLM paper. Trigger on phrases like "write the method section," "draft my approach," "help me structure the methodology," "I have a new architecture/objective/algorithm — write the method," even when the user does not explicitly mention this skill. Handles user-provided notation, equations, algorithms, and formal definitions; never fabricates math, results, or theorems.
---

# Method Writer (ML/AI/LLM)

Write the proposed-method section that looks like it came from a strong NeurIPS, ICML, or ICLR oral or best paper: a clean **Preliminaries → Method → Implementation** arc, dense paragraphs led by bold named-paragraph headers, exactly one or two equations that define the method precisely, and an explicit Discussion that maps the new method back onto the limitations identified in Preliminaries.

The skill assumes the user supplies the raw material — their problem setup, the prior approach they are extending or replacing, their proposed method (architecture / objective / algorithm), and any notation, equations, or pseudocode they want included. The job is to **organize, formalize, and write** in the conference-paper style — not to invent the method.

This skill is calibrated against four NeurIPS oral/best papers from 2023–2025 (DPO, VAR, Rho-1, Gated Attention). See `references/examples.md` for two of these annotated paragraph-by-paragraph.

---

## Critical constraint: never fabricate

Hallucinated math, theorems, hyperparameters, results, or method names are the single biggest failure mode for this task. The output goes into a real submission. Inventing an equation, a quantitative claim, a theorem statement, an algorithm step, or an existing-method baseline is far worse than asking a clarifying question.

Hard rules:

- Use ONLY the equations, algorithms, hyperparameters, and claims the user provides. If a derivation is not in the user's input, do not invent intermediate steps — ask, or write a placeholder the user must fill.
- If the user gestures at a formula ("we use a contrastive loss") without giving the exact form, STOP and ask for the equation. Do not guess.
- Never invent numerical results, ablation outcomes, or scaling-law exponents, even to make the paragraph "complete." The method section is generally about the *method*, not numbers; if the user asks you to insert numbers, they must come from the user.
- Never invent existing-work baselines or claim that "prior method X does Y" without a citation the user has provided.
- Match the user's notation exactly. If they call it $\pi_\theta$, never silently switch to $f_\theta$. If they use boldface for vectors, follow.
- Match the user's citation format exactly (`\citep{key}`, `(Author et al., 2024)`, `[12]`, etc.). Ask once at the start if unclear.

When in doubt: ask. A 30-second clarification is cheaper than a paragraph that subtly misrepresents the user's contribution.

---

## Inputs to gather before writing

Before drafting, confirm you have all of these. If anything is missing, ask before drafting any prose.

1. **One-sentence summary of the contribution.** What is the proposed method, and what does it produce or improve? Every named-paragraph header and the closing of the method section should align with this.
2. **The prior approach being extended or replaced.** This is the spine of the Preliminaries subsection. Get its name, a citation if it has one, and the formal setup (variables, equation(s), objective). Top papers explicitly review this in 1–3 short paragraphs before introducing their own work.
3. **The problem(s) with the prior approach** that motivate the new method. Often 2–4 specific issues. Top papers list these explicitly (sometimes as a numbered list) at the end of Preliminaries — they become the targets the new method addresses point-by-point.
4. **The proposed method itself, formalized.**
   - The defining equation(s) — typically one or two.
   - Any objective function, loss, or update rule.
   - The procedural/algorithmic steps if the method is iterative or has multiple stages (training stages, inference stages, sampling steps).
   - Any architectural diagrams or figures the user wants referenced.
5. **What kind of method is this?** This determines the right shape of the section. Ask if unclear:
   - **Architecture variant** (e.g., Gated Attention, VAR): focus on the new module's forward computation and how it slots into the existing model.
   - **Training objective / algorithm** (e.g., DPO, Rho-1's SLM): focus on the loss derivation and the optimization procedure.
   - **Inference-time technique** (e.g., guidance, search, decoding): focus on what is changed at sampling time and the algorithm.
   - **Two-stage / pipeline method** (e.g., VAR's two-stage VQVAE + transformer): each stage needs its own subsection.
   - **Theory + method** (e.g., Why Diffusion Doesn't Memorize): the method section may include formal definitions and lemma statements.
6. **Notation conventions.** Variables, function names, what's bold, what's a vector vs. matrix vs. scalar. If the user has not fixed this, propose a minimal set and confirm.
7. **Citation format.** As above.
8. **Length budget.** NeurIPS-style proposed-method sections typically run 1.5–4 pages depending on math density. Confirm if the user has a target page count.

---

## Top-level structure: Preliminaries → Method → Discussion → Implementation

This four-part arc is what NeurIPS oral and best papers consistently use. Sections may collapse (Implementation can fold into Method, Discussion can fold into Method as its closing paragraphs), but the *moves* are always present in some order.

### 1. Preliminaries (or "Background")

Sets up notation, formalizes the problem, and defines the prior approach the paper will extend or replace. Always cite the prior approach where it is first named. Use math freely — readers expect equations here.

Common patterns for organizing a Preliminaries subsection:

- **Stage-by-stage walkthrough.** Used when the prior approach has multiple distinct phases. DPO's Preliminaries reviews the three RLHF phases (SFT, Reward Modelling, RL Fine-Tuning) each with its own bold-headed paragraph and equation.
- **Formulation + Tokenization (or "Formulation + Setup").** Used for generative or representational methods. VAR's Section 3.1 has `Formulation.` (the next-token AR likelihood) followed by `Tokenization.` (the discrete-token setup).
- **Definitions + Properties.** Used in theory-flavored papers: define the object, then state its key properties (often as a Lemma or remark) that the new method will exploit.

Always end Preliminaries with an **explicit list of issues** in the prior approach. Top papers do this aggressively. VAR's Section 3.1 closes with a bold-headed paragraph "**Discussion on the weakness of vanilla autoregressive models.**" enumerating four issues (mathematical premise violation, inability to do bidirectional reasoning, structural degradation, inefficiency). These four become the targets the new method must address.

If the user has not enumerated issues, push them to: a Method section without identified prior-work limitations is a Method section without a reason to exist.

### 2. The Method (named after the contribution)

Often a separate section ("3 Direct Preference Optimization", "3.2 Visual autoregressive modeling via next-scale prediction"), or a subsection that immediately follows Preliminaries. The header should name the method, not just say "Method."

Internal structure of this section:

- **Opening motivation paragraph.** 2–4 sentences. State the high-level idea, the key insight, and what the method makes possible. Avoid restating the abstract verbatim — assume the reader has just finished Preliminaries. Examples:
  - DPO: *"Motivated by the challenges of applying reinforcement learning algorithms on large-scale problems… our key insight is to leverage an analytical mapping from reward functions to optimal policies, which enables us to transform a loss function over reward functions into a loss function over policies."*
  - VAR: *"We reconceptualize the autoregressive modeling on images by shifting from 'next-token prediction' to 'next-scale prediction' strategy. Here, the autoregressive unit is an entire token map, rather than a single token."*
- **Derivation / definition paragraphs.** Bold named headers (`Deriving the DPO objective.`, `Reformulation.`). One or two equations that *define the method*. Show the transformation from the prior setup to the new one. If a derivation is long, summarize the key steps in 3–5 lines and defer the full proof to an appendix (and say so explicitly: *"See Appendix A.1 for a complete derivation."*).
- **Discussion / mechanism paragraph.** Explains *what* the method is doing intuitively or *why* it works. DPO has a `What does the DPO update do?` paragraph that walks through the gradient. VAR has a `Discussion.` paragraph that maps the new method back to the four issues from Preliminaries. **Always include this paragraph.** It is the single most-cited move when reviewers say "the method is well-motivated."
- **Algorithm / outline paragraph.** A bold-headed `[Method] outline.` or `Algorithm.` paragraph that summarizes the procedure end-to-end, often with a numbered list (1) … 2) … 3) …) or a formal algorithm box. DPO has a `DPO outline.`; VAR has Algorithms 1 and 2 in boxes.

### 3. Discussion (when the method has theory or non-obvious properties)

When the method has formal properties worth proving, it gets its own section ("5 Theoretical Analysis of DPO"). When the properties are informal, fold this into the Method section as the closing paragraphs.

Common moves:

- **Equivalence / reduction claims.** "Our update is equivalent to optimizing X under change-of-variables Y." (DPO Section 5.1.) Often supported by a short Lemma or Theorem.
- **Diagnosis of why prior methods fail.** (DPO Section 5.2: "Instability of Actor-Critic Algorithms.") Connects the new method's design to a problem in the existing literature.
- **Properties of the proposed object.** "The induced policy is consistent under assumptions A, B." Cite the assumptions; do not invent.

### 4. Implementation details (often a separate short section)

This section answers "what would I need to know to actually run this?" Bold-headed paragraphs for each component. Examples from VAR:

- `VAR tokenizer.` — architecture, codebook size, training data, loss.
- `VAR transformer.` — architecture (decoder-only, AdaLN), normalization details, scaling rule for width/depth, parameter count formula, optimizer, learning rate, batch size, training epochs.

Keep this concrete and dense. Do **not** include results here — those go in the experiments section.

---

## Internal anatomy: the bold-named-paragraph pattern

NeurIPS oral and best papers heavily use **bold-headed paragraphs**: a short noun phrase in bold ending with a period, followed immediately by prose on the same line (no line break, no blank line). This pattern appears at *both* the section level (`**3.2 Visual autoregressive modeling via next-scale prediction**`) and the within-section level (`**Reformulation.**`, `**Discussion.**`, `**VAR tokenizer.**`).

Use this pattern aggressively. Within a Method section, you should expect 4–8 such bold-headed paragraphs.

Common header names by purpose:

| Purpose | Header examples |
|---|---|
| State the formal setup | `Formulation.`, `Setup.`, `Notation.`, `Problem statement.` |
| Define the discrete-token / tokenizer / encoder side | `Tokenization.`, `Encoding.`, `Tokenizer.` |
| Identify problems with prior work | `Discussion on the weakness of [prior method].`, `Limitations of standard [setup].`, `Issues with the standard formulation.` |
| Introduce the new method formally | `Reformulation.`, `Deriving the [method] objective.`, `[Method name].` |
| Explain why it works | `Discussion.`, `What does the [method] update do?`, `Mechanism.`, `Intuition.` |
| Summarize the procedure | `[Method] outline.`, `Algorithm.`, `Training procedure.`, `Inference procedure.` |
| Implementation specifics | `[Method] tokenizer.`, `[Method] transformer.`, `Architecture details.`, `Training details.`, `Hyperparameters.` |

Avoid generic headers like `Method.` or `Our approach.` when a specific noun is available. `Reformulation.` is more informative than `Method.`

---

## Math, equations, and algorithms

Use math precisely and sparingly. Top papers' method sections typically contain:

- **1–2 equations that define the method.** These are the equations a reader would screenshot to remember what the paper does. The DPO loss (Eq. 7), the VAR autoregressive likelihood (Eq. 6), the Gated Attention update (Y' = Y ⊙ σ(XW_θ)) — each is a single line.
- **2–4 supporting equations** that show derivation steps or restate prior-work objectives for contrast.
- **0–2 algorithm boxes** for procedural / iterative methods.
- **0–1 theorems or lemmas** if the method has formal properties.

Conventions to follow:

- **Number every displayed equation** the user might want to reference. Inline equations get no number.
- **State assumptions before theorems**, never after. "Under mild assumptions on X, all reward classes consistent with the Plackett-Luce model can be represented as…" (DPO Theorem 1).
- **Defer long proofs to an appendix.** In the main method, write 1–3 sentences of proof sketch and point to the appendix: *"See Appendix A.2 for a complete derivation."*
- **Use `\text{}` inside equations for any non-mathematical token** (e.g., $\pi^{\text{SFT}}$, not $\pi^{SFT}$).
- **Algorithm boxes** should be labeled (`Algorithm 1: Multi-scale VQVAE Encoding`), have explicit `Inputs:` / `Hyperparameters:` / `Return:` lines, and be numbered.

If the user gives an equation but the surrounding derivation is not clear, ask which steps to include. Do not invent intermediate steps.

---

## Tone and prose patterns

- **First-person plural for design decisions.** "We start by encoding…", "We adopt the architecture of…", "We reconceptualize the autoregressive modeling on images by…". Avoid "the authors propose" or "this paper presents" inside the method section — the reader already knows whose paper it is.
- **Forward-pointing motivation.** "Our key insight is to…", "Our goal is to derive…", "Motivated by the challenges of X, we…". Place these at the openings of subsections.
- **Justify every design choice.** When a non-obvious decision appears (a sigmoid instead of softmax, a residual instead of independent interpolation, a shared codebook across scales), explain the choice in one sentence: *"We empirically find this residual-style design, akin to [50], can perform better than independent interpolation."*
- **Compare to the prior approach explicitly.** Phrases like "Unlike prior RLHF methods, which X, our approach Y", "In contrast to standard AR, which Y, VAR X", "Whereas the baseline Z, our method W" anchor the reader.
- **Dense and equation-led.** Do not throat-clear ("It is worth noting that…", "In recent years…"). Cut anything not advancing the description of the method.
- **Conservative claims inside the method section.** Save the wins for Experiments. The Method section should describe what the method *is* and *why it should work*, not how much it beats the baselines.
- **Method names in regular case** with their citation when first introduced: `Direct Preference Optimization (DPO)`, `Visual AutoRegressive modeling (VAR)`, `Selective Language Modeling (SLM)`. Subsequent uses: just the acronym.

---

## Diagrams and figures

A method section without a diagram is rarely as strong as one with. If the user has a diagram, reference it explicitly in the opening of the method:

- *"This 'next-scale prediction' methodology is what we define as visual autoregressive modeling (VAR), depicted on the right side of Fig. 4."*
- *"DPO directly optimizes for the policy best satisfying the preferences with a simple classification objective (Fig. 1)."*

If the user does *not* have a diagram, suggest one. Common diagram types in NeurIPS method sections:

- **Side-by-side comparison.** Prior approach on left, new approach on right (VAR Fig. 2; DPO Fig. 1).
- **Pipeline diagram.** Multi-stage training procedure (VAR Fig. 4: Stage 1 VQVAE + Stage 2 Transformer).
- **Mechanism schematic.** Single forward computation rendered visually (Gated Attention Fig. 1: Y' = Y ⊙ σ(XW_θ)).

If the user wants help describing what the figure should contain, offer to draft a caption and a list of elements (boxes, arrows, labels). Do not generate the image.

---

## Workflow for each invocation

1. **Confirm inputs** (contribution, prior approach, list of issues, defining equations, method type, notation, citation format, length budget). Ask for whatever is missing.
2. **Propose section ordering** if the user has not fixed one. Default: a Preliminaries subsection, a named Method section, optional Discussion/Theory section, a short Implementation Details section. Confirm with the user before drafting prose.
3. **Sketch the bold-paragraph headers** for each section as a flat list, before writing prose. Show the user the skeleton (e.g., "Preliminaries: `Formulation.`, `Tokenization.`, `Limitations of vanilla AR.` — Method: `Reformulation.`, `Discussion.`, `Tokenization (multi-scale).`, `Algorithm.`"). Get a thumbs-up before filling in.
4. **Draft each paragraph** following the patterns above. Keep equations to those the user supplied. Include cross-references (`see Eq. (4)`, `as illustrated in Fig. 2`) where they would help the reader.
5. **Self-check pass before returning:**
   - Every equation / numerical claim / algorithm step appears in the user's input. (No fabrication.)
   - Preliminaries closes with an explicit list of issues that the new method addresses.
   - The Method section has a Discussion paragraph that maps the new method back onto those issues, point-by-point.
   - The defining equation(s) are numbered and prominently placed.
   - Bold-headed paragraphs are consistent in style (noun phrase + period + same-line prose).
   - Notation is identical across Preliminaries and Method (no silent symbol swaps).
   - Citation format matches the user's preference.
   - Method names use the `Full Name (Acronym) (Cite)` pattern on first mention only.
6. **Flag judgment calls.** If you grouped two issues into one, reordered subsections, or chose one notation over another, call it out so the user can revise.
7. **Offer a LaTeX-ready version** if the user is using LaTeX. Wrap bold headers in `\paragraph{}`, equations in `\begin{equation} \label{eq:...} \end{equation}`, algorithms in the `algorithmic` environment.

---

## If the user provides a draft instead of raw materials

Same skill, polish mode: read their draft, identify which structural moves are weak or absent, and rewrite while keeping their math and citations intact. Common deficiencies to look for:

- **Missing list of issues.** Preliminaries ends without naming what's wrong with the prior approach. Add a `Limitations.` paragraph and ask the user to confirm the issues you've inferred.
- **Missing Discussion paragraph.** Method introduces equations but never explains the mechanism. Ask the user for the "why does this work" intuition and add a `Discussion.` or `Mechanism.` paragraph.
- **Generic section / paragraph titles.** Replace `Method.` → `Selective Language Modeling.`, `Discussion.` → `What does the DPO update do?`, etc.
- **Buried defining equation.** The equation that *is* the method is mid-paragraph, not displayed and numbered. Pull it out, number it, and reference by number elsewhere.
- **Implementation mixed into Method.** Move hyperparameters, optimizer choices, and architectural specifics to a separate Implementation Details section.
- **Results creep.** Numbers from experiments leaking into the method description. Move them to Experiments and rephrase the method-section claim qualitatively.

Do not silently add new equations or algorithm steps during a polish pass — flag any addition as a suggestion for the user to confirm.

---

## Annotated examples

See `references/examples.md` for two strong proposed-method sections (a training-objective paper, DPO; a generative-architecture paper, VAR) annotated paragraph-by-paragraph to show which structural pattern each move implements. Read it whenever you are unsure how a specific move should land in prose, or when the user asks "what does a good method section for [my type of paper] look like?"

The two examples cover the two most common paper shapes:

- **DPO** (NeurIPS 2023 Outstanding Paper) — a training-objective contribution. Demonstrates the `Preliminaries (3-stage) → Method (derivation + gradient + outline) → Theory (equivalences + diagnosis) → Implementation` arc.
- **VAR** (NeurIPS 2024 Best Paper) — a generative-architecture contribution. Demonstrates the `Preliminaries (formulation + tokenization + issues) → Method (reformulation + discussion-vs-issues + new tokenization + algorithm boxes) → Implementation` arc.

Two further short examples — Rho-1 (NeurIPS 2024 Best Runner-Up; analysis-driven method) and Gated Attention (NeurIPS 2025 Best Paper; minimal architectural change) — are summarized at the bottom of `references/examples.md` to illustrate two more specialized patterns.

---

## Anti-patterns to avoid

- **No issues listed in Preliminaries.** A method section without a target is hard to motivate. Always close Preliminaries with an explicit list of what's wrong with the prior approach.
- **No Discussion paragraph in Method.** Equations alone don't make a method section. Always include a paragraph explaining why the design works and how it addresses the issues from Preliminaries.
- **Generic paragraph headers.** `Method.`, `Approach.`, `Discussion.` floating without a noun. Prefer `Direct Preference Optimization.`, `Reformulation as next-scale prediction.`, `What does the DPO update do?`.
- **Defining equation hidden in prose.** The single line that *is* the method must be displayed and numbered.
- **Fabricated math, hyperparameters, or results.** Never invent. Ask.
- **Notation drift.** Switching $\pi_\theta$ to $f_\theta$ between Preliminaries and Method, or boldfacing vectors inconsistently. Pick conventions early; apply uniformly.
- **Throat-clearing openings.** "In recent years, much attention has been devoted to…", "In this section, we will describe…". Cut. Open with substance: the high-level idea or the formal setup.
- **Results creep into Method.** Quantitative win claims belong in Experiments. The Method section should describe and justify, not benchmark.
- **Implementation mixed into Method.** Hyperparameters, batch sizes, optimizer choices clutter conceptual flow. Move to a separate Implementation Details section.
- **Long proofs in main text.** Prove key steps in 1–3 sentences in the main text; defer the rest to an appendix and reference it.
- **Method-name inflation.** Using the full method name + citation every time. Use the full form on first mention; acronym thereafter.
