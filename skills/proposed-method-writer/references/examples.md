# Annotated Examples

Four NeurIPS oral / best paper method sections, dissected to show which pattern from `SKILL.md` each move implements. Use these as concrete reference whenever the abstract patterns feel ambiguous, or when the user asks "what does a good method section for [my type of paper] look like?"

The four cover the most common method-paper shapes:

1. **DPO** (NeurIPS 2023 Outstanding Paper) — *training-objective contribution.* Detailed walkthrough below.
2. **VAR** (NeurIPS 2024 Best Paper) — *generative-architecture contribution.* Detailed walkthrough below.
3. **Rho-1** (NeurIPS 2024 Best Runner-Up) — *analysis-driven method.* Short pattern note at the end.
4. **Gated Attention** (NeurIPS 2025 Best Paper) — *minimal architectural-modification contribution.* Short pattern note at the end.

---

## Example 1: DPO — Direct Preference Optimization (NeurIPS 2023 Outstanding Paper)

This paper introduces a new training objective that replaces RLHF. Its method-section arc is the textbook training-objective shape: **Preliminaries (3-stage walkthrough of RLHF) → Method (derivation + gradient + outline) → Theory (equivalences + diagnosis) → Implementation (deferred to appendix)**.

### Section 3: Preliminaries

> We review the RLHF pipeline in Ziegler et al. and later. It usually includes three phases: 1) supervised fine-tuning (SFT); 2) preference sampling and reward learning and 3) RL optimization.

→ **Stage-by-stage walkthrough opener.** A single sentence enumerates the three phases the rest of the section will cover, each in its own bold-headed paragraph. This is the cleanest way to set up Preliminaries when the prior approach is itself a multi-stage pipeline.

> **SFT:** RLHF typically begins by fine-tuning a pre-trained LM with supervised learning on high-quality data for the downstream task(s) of interest (dialogue, summarization, etc.), to obtain a model $\pi^{\text{SFT}}$.

→ **Stage 1 paragraph.** Bold-named header (`SFT:`), one sentence, one defined symbol ($\pi^{\text{SFT}}$). Notice no equation here — SFT is too standard to need one.

> **Reward Modelling Phase:** In the second phase the SFT model is prompted with prompts $x$ to produce pairs of answers $(y_1, y_2) \sim \pi^{\text{SFT}}(y \mid x)$. … The BT model stipulates that the human preference distribution $p^*$ can be written as: [Eq. 1]. … [Eq. 2 — reward MLE loss].

→ **Stage 2 paragraph with equations.** This stage gets two displayed equations because they are objects the new method will *replace* — DPO will derive its own loss in terms of these. Numbered (1) and (2) so they can be referenced.

> **RL Fine-Tuning Phase:** During the RL phase, the learned reward function is used to provide feedback to the language model. … [Eq. 3 — KL-regularized reward maximization].

→ **Stage 3 paragraph with the key equation.** Eq. 3 (KL-constrained reward maximization) is the equation the new method will solve in closed form. Including it here is essential — without it, the method section's derivation has nothing to start from.

→ **Note: no explicit "Discussion of issues" paragraph in DPO's Preliminaries.** DPO's issues are implicit: RLHF is multi-stage, requires sampling during training, requires fitting a separate reward model. Instead of an explicit list, DPO surfaces these in the *opening of Section 4*. This is acceptable when the issues are best stated in contrast to the new method, but the explicit-list pattern (used by VAR below) is generally clearer.

### Section 4: Direct Preference Optimization

> Motivated by the challenges of applying reinforcement learning algorithms on large-scale problems such as fine-tuning language models, our goal is to derive a simple approach for policy optimization using preferences directly. Unlike prior RLHF methods, which learn a reward and then optimize it via RL, our approach leverages a particular choice of reward model parameterization that enables extraction of its optimal policy in closed form, without an RL training loop. As we will describe next in detail, our key insight is to leverage an analytical mapping from reward functions to optimal policies, which enables us to transform a loss function over reward functions into a loss function over policies.

→ **Opening motivation paragraph.** Three sentences, three moves: (1) state the goal ("derive a simple approach for policy optimization using preferences directly"), (2) contrast with prior approach ("Unlike prior RLHF methods, which X, our approach Y"), (3) name the key insight ("our key insight is to leverage an analytical mapping…"). Memorize this template — it is the gold standard for opening a Method section.

> **Deriving the DPO objective.** We start with the same RL objective as prior work, Eq. (3), under a general reward function $r$. Following prior work, it is straightforward to show that the optimal solution to the KL-constrained reward maximization objective in Eq. (3) takes the form: [Eq. 4 — closed-form optimal policy].

→ **Bold-named derivation header.** `Deriving the DPO objective.` is more informative than `Method.`. The paragraph starts from a numbered equation in Preliminaries (Eq. 3) and produces the next equation (Eq. 4). This Preliminaries-to-Method handoff via equation numbers is the cleanest way to chain a derivation.

> See Appendix A.1 for a complete derivation. Even if we use the MLE estimate $r_\phi$ … However, we can rearrange Eq. (4) to express the reward function in terms of its corresponding optimal policy … [Eq. 5].

→ **Defer the proof, summarize the algebra.** "See Appendix A.1 for a complete derivation" is the canonical move. The main text shows just enough algebra (3–4 sentences + 2 equations) for the reader to follow the logic.

> Substituting the reparameterization in Eq. (5) for $r^*(x,y)$ into the preference model Eq. (1), the partition function cancels … [Eq. 6 — preference probability in terms of optimal policy]. The derivation is in Appendix A.2.

→ **Chain to the next equation, defer details.** Each step references prior numbered equations and points to the appendix for the full derivation.

> Now that we have the probability of human preference data in terms of the optimal policy rather than the reward model, we can formulate a maximum likelihood objective for a parametrized policy $\pi_\theta$. Analogous to the reward modeling approach (i.e. Eq. (2)), our policy objective becomes: [Eq. 7 — the DPO loss].

→ **The defining equation arrives.** Eq. 7 is the equation a reader would screenshot. Note it is reached by analogy to Eq. 2 (the reward MLE loss in Preliminaries) — the analogy makes the new objective immediately legible.

> **What does the DPO update do?** For a mechanistic understanding of DPO, it is useful to analyze the gradient of the loss function $\mathcal{L}_{\text{DPO}}$. The gradient with respect to the parameters $\theta$ can be written as: [gradient equation, with `\underbrace{...}` annotations marking the role of each factor]. … Intuitively, the gradient of the loss function increases the likelihood of the preferred completions $y_w$ and decreases the likelihood of dispreferred completions $y_l$. Importantly, the examples are weighed by how much higher the implicit reward model rates the dispreferred completions …

→ **Mechanism / intuition paragraph.** This is the `Discussion.` move from the SKILL.md, with a more specific header. The paragraph (1) presents the gradient with annotated terms, (2) gives an English-language intuition, (3) calls out the importance of a non-obvious term ("the examples are weighed by …, accounting for the strength of the KL constraint"). Reviewers cite paragraphs like this as evidence that the method is "well-motivated" and "well-understood."

> **DPO outline.** The general DPO pipeline is as follows: 1) Sample completions $y_1, y_2 \sim \pi_{\text{ref}}(\cdot \mid x)$ for every prompt $x$, label with human preferences to construct the offline dataset of preferences $\mathcal{D} = \{x^{(i)}, y_w^{(i)}, y_l^{(i)}\}_{i=1}^N$ and 2) optimize the language model $\pi_\theta$ to minimize $\mathcal{L}_{\text{DPO}}$ for the given $\pi_{\text{ref}}$ and $\mathcal{D}$ and desired $\beta$. In practice, one would like to reuse preference datasets publicly available …

→ **Procedure / outline paragraph.** Bold-named (`DPO outline.`), uses inline numbered list (1) … 2) …) instead of an algorithm box. Closes with practical considerations ("In practice, one would like to reuse preference datasets …") that bridge to the implementation appendix.

### Section 5: Theoretical Analysis (optional)

This section's job is to establish formal properties of the method. It exists in DPO because the method *deserves* theory — there's a non-obvious change-of-variables, and reviewers will ask whether the new objective is equivalent to the old one. For empirical-only methods, this section can be omitted.

> **5.1 Your Language Model Is Secretly a Reward Model.** … Definition 1 (equivalence relation between reward functions). Lemma 1 / Lemma 2 (consequences of equivalence). Theorem 1: Under mild assumptions, all reward classes consistent with the Plackett-Luce models can be represented with the reparameterization … (Proof Sketch.) (Proof in Appendix A.6.)

→ **Equivalence-claim move.** Definition + two Lemmas + a Theorem. The Theorem statement is preceded by "Under mild assumptions" — never state assumptions after the theorem.

> **5.2 Instability of Actor-Critic Algorithms.** We can also use our framework to diagnose instabilities with standard actor-critic algorithms used for the RLHF, such as PPO. … In this setting, we can interpret the normalization term in $f(r_\phi, \pi_{\text{ref}}, \beta)$ as the soft value function of the reference policy …

→ **"Diagnose prior method's failure" move.** Uses the new framework to explain *why* an existing baseline (PPO) is unstable. This is a high-leverage move when applicable: it converts the method's theory into a critique of prior work.

### Implementation: deferred

DPO has no separate Implementation Details section in the main text — those are in Appendix B. This is acceptable when implementation is straightforward (a binary cross-entropy loss with a reference model). For more complex methods (VAR), implementation gets its own main-text section.

---

## Example 2: VAR — Visual Autoregressive Modeling (NeurIPS 2024 Best Paper)

This paper introduces a new generative architecture (next-scale autoregressive instead of next-token). Its method-section arc is the textbook generative-architecture shape: **Preliminaries (formulation + tokenization + explicit issues list) → Method (reformulation + discussion-vs-issues + new tokenization + algorithm boxes) → Implementation (separate section)**.

### Section 3.1: Preliminary — autoregressive modeling via next-token prediction

> **Formulation.** Consider a sequence of discrete tokens $x = (x_1, x_2, \ldots, x_T)$, where $x_t \in [V]$ is an integer from a vocabulary of size $V$. The next-token autoregressive posits the probability of observing the current token $x_t$ depends only on its prefix $(x_1, x_2, \ldots, x_{t-1})$. This unidirectional token dependency assumption allows for the factorization of the sequence $x$'s likelihood: [Eq. 1].

→ **Bold-named formulation paragraph.** Single equation that defines the prior approach (next-token AR). Notation introduced once and reused throughout.

> **Tokenization.** Images are inherently 2D continuous signals. To apply autoregressive modeling to images via next-token prediction, we must: 1) tokenize an image into several discrete tokens, and 2) define a 1D order of tokens for unidirectional modeling. … [Eqs. 2, 3, 4, 5 — VQVAE encoding, quantization, decoding, training loss].

→ **Bold-named setup paragraph for the discrete-token side.** A 4-equation block establishes the VQVAE pipeline. Notice the structure: each equation is one logical step (encode → quantize → look up → reconstruct + loss).

> **Discussion on the weakness of vanilla autoregressive models.** The above approach of tokenizing and flattening enable next-token autoregressive learning on images, but introduces several issues:
> 1) **Mathematical premise violation.** [explanation] …
> 2) **Inability to perform some zero-shot generalization.** [explanation] …
> 3) **Structural degradation.** [explanation] …
> 4) **Inefficiency.** [explanation, concluding "$O(n^6)$ computational cost."]
>
> Issues 2) and 3) are evident (see examples above). Regarding issue 1), we present empirical evidence in Appendix A. The proof of issue 3) is detailed in Appendix B. These theoretical and practical limitations call for a rethinking of autoregressive models in the context of image generation.

→ **The explicit-issues paragraph.** This is the most important paragraph in VAR's Preliminaries. Four issues, each numbered, each with a bold sub-header in the running text, each in 1–3 sentences. The closing sentence ("These theoretical and practical limitations call for a rethinking…") motivates the next section.

These four issues are then *individually addressed* in Section 3.2's Discussion paragraph. This issue-list-then-respond pattern is the cleanest way to structure a method section in the prior-comparison style. Use it whenever the prior approach has multiple distinct flaws.

### Section 3.2: Visual autoregressive modeling via next-scale prediction

> **Reformulation.** We reconceptualize the autoregressive modeling on images by shifting from "next-token prediction" to "next-scale prediction" strategy. Here, the autoregressive unit is an entire token map, rather than a single token. We start by quantizing a feature map $f \in \mathbb{R}^{h \times w \times C}$ into $K$ multi-scale token maps $(r_1, r_2, \ldots, r_K)$ … The autoregressive likelihood is formulated as: [Eq. 6 — next-scale AR likelihood]. … This "next-scale prediction" methodology is what we define as visual autoregressive modeling (VAR), depicted on the right side of Fig. 4.

→ **Reformulation paragraph.** Bold-named (`Reformulation.`). Three moves: (1) state the high-level shift ("next-token" → "next-scale"), (2) introduce the new variable structure (multi-scale token maps $r_1, \ldots, r_K$), (3) display the defining equation (Eq. 6) and name the method (`VAR`) with a forward reference to the figure (`Fig. 4`).

> **Discussion.** VAR addresses the previously mentioned three issues as follows:
> 1) The mathematical premise is satisfied if we constrain each $r_k$ to depend only on its prefix … This constraint is acceptable as it aligns with the natural, coarse-to-fine progression characteristics like human visual perception …
> 2) The spatial locality is preserved as (i) there is no flattening operation in VAR, and (ii) tokens in each $r_k$ are fully correlated. The multi-scale design additionally reinforces the spatial structure.
> 3) The complexity for generating an image with $n \times n$ latent is significantly reduced to $O(n^4)$ …

→ **Discussion paragraph that maps the new method back onto the issues from Preliminaries.** Same numbering as the issue list (1, 2, 3 — VAR addresses three of the four issues; issue 2 about zero-shot is addressed in Sec. 6). This point-by-point mapping is the move that makes the method section feel inevitable rather than arbitrary.

> **Tokenization.** We develop a new multi-scale quantization autoencoder to encode an image to $K$ multi-scale discrete token maps $R = (r_1, r_2, \ldots, r_K)$ necessary for VAR learning (6). We employ the same architecture as VQGAN but with a modified multi-scale quantization layer. … We empirically find this residual-style design, akin to [50], can perform better than independent interpolation. Algorithm 1 shows that each $r_k$ would depend only on its prefix $(r_1, r_2, \ldots, r_{k-1})$. … [Algorithm 1: Multi-scale VQVAE Encoding, Algorithm 2: Multi-scale VQVAE Reconstruction]

→ **New-method version of `Tokenization.` paragraph.** Re-uses the same header that appeared in Preliminaries (good — signals "this replaces that"). One sentence justifies a non-obvious design choice ("We empirically find this residual-style design … can perform better than independent interpolation"). Algorithms 1 and 2 are displayed in numbered boxes with explicit `Inputs:`, `Hyperparameters:`, `Return:`.

### Section 4: Implementation details

> **VAR tokenizer.** As aforementioned, we use the vanilla VQVAE architecture and a multi-scale quantization scheme with $K$ extra convolutions (0.03M extra parameters). We use a shared codebook for all scales with $V = 4096$. Following the baseline, our tokenizer is also trained on OpenImages with the compound loss (5) and a spatial downsample ratio of 16×.

→ **Bold-named tokenizer-implementation paragraph.** Architecture, codebook size, training data, loss reference (Eq. 5 from Preliminaries), downsample ratio — all in 4 sentences. Concrete numbers (`0.03M`, `V = 4096`, `16×`) but no result claims.

> **VAR transformer.** Our main focus is on VAR algorithm so we keep a simple model architecture design. We adopt the architecture of standard decoder-only transformers akin to GPT-2 and VQGAN with adaptive normalization (AdaLN), which has widespread adoption and proven effectiveness in many visual generative models. … Our model shape follows a simple rule like [43] that the width $w$, head counts $h$, and drop rate $d_r$ are linearly scaled with the depth $d$ as follows: [Eq. 7 — scaling rule]. Consequently, the main parameter count $N$ of a VAR transformer with depth $d$ is given by: [Eq. 8 — parameter count]. All models are trained with the similar settings: a base learning rate of $10^{-4}$ per 256 batch size, an AdamW optimizer with $\beta_1 = 0.9, \beta_2 = 0.95$, decay = 0.05, a batch size from 768 to 1024 and training epochs from 200 to 350 …

→ **Bold-named transformer-implementation paragraph.** Two equations specifying scaling rule (Eq. 7) and parameter count (Eq. 8). Optimizer hyperparameters in inline parenthetical. The opening sentence ("Our main focus is on VAR algorithm so we keep a simple model architecture design") is a deliberate move — preempts reviewer questions about whether the gains come from architectural tricks.

---

## Example 3 (short): Rho-1 — Selective Language Modeling (NeurIPS 2024 Best Runner-Up)

Rho-1's method section follows an **analysis-driven shape** that is worth knowing as a variant.

The paper's Section 2 is structured as:

- **§2.1 Not All Tokens Are Equal: Training Dynamics of Token Loss.** An empirical analysis section *before* the method, characterizing how losses behave per-token over training. Reveals that most loss reduction happens on a small fraction of tokens. This is the "evidence" that motivates the method.
- **§2.2 Selective Language Modeling.** Then the method itself. Introduces the procedure as a 3-step pipeline (Train reference model → Score tokens → Train target model with selective loss), with the central equation:

$$\mathcal{L}_{\text{SLM}} = \frac{1}{N \cdot k\%} \sum_{i \in \text{Top-}k\%} \log P(x_i \mid x_{<i})$$

**Pattern note.** When the contribution depends on a non-obvious empirical finding ("not all tokens are equal"), put the analysis *before* the method, not after. The analysis becomes the "Preliminaries with issues" — it establishes both the formal setup and the gap the method fills. This shape is increasingly common in LLM papers (cf. analyses-then-method papers on emergent abilities, scaling laws, mechanistic interpretability).

---

## Example 4 (short): Gated Attention (NeurIPS 2025 Best Paper)

Gated Attention is the paradigm case of a **minimal-architectural-change** method. The contribution is a one-line modification:

$$Y' = Y \odot \sigma(X W_\theta)$$

where $Y$ is the SDPA output, $X$ is the layer input, and $\odot$ is element-wise multiplication. This is the entire method.

The method section's job in this case is *not* to produce a long derivation, but to:

1. **Identify the linearity bottleneck** in standard attention (the linear composition $X W_V \cdot \text{Attn} \cdot W_O$ is effectively one low-rank mapping). This becomes the "issue" in Preliminaries.
2. **State the gating modification** in a single equation.
3. **Discuss the design space** — where else could the gate go (Values, Keys, final dense)? Why is the chosen position the right one? This is the `Discussion.` move adapted for an architectural variant — instead of mapping back to issues, it justifies the specific choice among a space of alternatives.
4. **Connect to known phenomena.** Show how the modification mechanistically eliminates "attention sink" and "massive activations" — phenomena documented in prior work that the method *unintentionally* solves. This kind of "we fix a known problem as a side effect" framing is rhetorically powerful.

**Pattern note.** When the method is a small modification, the main length goes into Discussion (justifying the choice + connecting to known phenomena), not derivation. Inverting the typical word budget — Preliminaries short, Method short, Discussion long — is appropriate for this paper shape.

---

## Cross-cutting takeaways

Reading all four examples in parallel, notice:

1. **Every Preliminaries closes with issues.** Either explicitly (VAR's 4-issue list, Rho-1's training-dynamics analysis, Gated Attention's "linearity bottleneck") or implicitly (DPO's RLHF-is-complex-and-unstable framing). The Method section needs targets to address.

2. **The defining equation is always displayed and numbered.** DPO Eq. 7 (the loss). VAR Eq. 6 (the next-scale likelihood). Rho-1 Eq. for $\mathcal{L}_{\text{SLM}}$. Gated Attention's $Y' = Y \odot \sigma(X W_\theta)$. Without this single line, there is no method.

3. **A `Discussion.` paragraph always appears.** Sometimes named more specifically (`What does the DPO update do?`), sometimes generically (`Discussion.`), but the paragraph is always there: it explains *why* the design works. Skipping this is the most common reason reviewers say a method is "underbaked."

4. **Bold-named paragraph headers carry most of the structure.** Section numbers are coarse; the bold paragraphs are the actual unit of organization. A reader scanning the method section reads the bold headers first to understand the shape.

5. **Implementation is separated.** Hyperparameters, optimizers, batch sizes, and architectural specifics live in a dedicated subsection or appendix, not in the main method narrative. This keeps the conceptual flow clean.

6. **First-person plural is the default voice.** "We start by…", "Our key insight is…", "We adopt the architecture of…". Avoid "the authors" or "this paper proposes" inside the method section.

7. **Forward references to figures and appendices are constant.** "as illustrated in Fig. 4", "see Appendix A.1 for a complete derivation". These references make the section feel embedded in a coherent paper, not isolated.
