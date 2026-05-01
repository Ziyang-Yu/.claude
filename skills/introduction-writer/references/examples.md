# Annotated Introduction Examples

Two real introduction sections from strong ML/AI papers, annotated to show which structural move each sentence (or sentence group) implements. Use this as a pattern bank when drafting or polishing an intro.

The five parts of the arc, for reference:
- **P1** — Hook & framing
- **P2** — Problem statement & prior work
- **P3** — Pivot & approach
- **P4** — Technical & experimental preview
- **P5** — Contributions

---

## Example 1: Cross-Environment Cooperation (multi-agent RL)

A phenomenon-anchored intro (opens with humans/cognition) for a paradigm paper. Note the question-pivot, the heavy use of concrete scale numbers in the technical preview, and the four-bullet contribution list mixing concept / infrastructure / empirical finding / human-study insight.

### Annotated text

**[P1 — Hook, phenomenon-anchored]**
> Humans excel at ad-hoc cooperation, readily adapting to new partners and environments by attending jointly to relevant objects, reasoning about shared intentions, and playing their role within an implicit collective plan (Tomasello, 1999; Kleiman-Weiner et al., 2016; Shum* et al., 2019; Wu* et al., 2021).

*The opening sentence anchors in a higher-order phenomenon (human cooperation) with grouped foundational citations. Note the concrete cognitive mechanisms named — "attending jointly," "reasoning about shared intentions" — rather than vague "humans cooperate well."*

**[P1 — Hook, generalization claim]**
> This ability to effectively represent collective tasks allows cooperation to transfer across both partners and environments.

*One-sentence statement of the property the paper cares about. This is the pivot inside the hook — it sets up the eventual technical claim (transfer across partners AND environments).*

**[P1 — Hook, real-world example]**
> For instance, after mastering a family recipe with their parents, a novice chef can easily cook the same dish (and much more) at home with their spouse.

*A concrete vignette. Vignettes in the hook should illustrate the property just claimed, not introduce a new one.*

**[P1 → P2 — Bridge to AI relevance]**
> These cognitive mechanisms may be important for building AI that coordinates in novel scenarios. However, current reinforcement learning (RL) methods have yet to address this challenge (Wang et al., 2024).

*Two short sentences move from human cognition to the AI gap. The "However" already starts the problem statement.*

**[P2 — Problem statement, with applications motivation]**
> Cooperation across partners on a single problem has been studied, but agents that can zero-shot coordinate (ZSC) with new partners in unfamiliar environments will unlock flexible, human-compatible AI agents in a range of applications: household robots, adaptive educational assistants, or autonomous vehicles (Ma et al., 2023; Stone et al., 2010b; Atchley et al., 2024; Dinneweth et al., 2022; Ribeiro et al., 2021).

*Names the technical capability (ZSC) and grounds it in real applications. Application lists like this are common but should be brief — three to five concrete examples, not a sweeping survey.*

**[P2 — Prior work overview]**
> Prior work on ZSC has mainly focused on the challenge of adapting to novel partners, including novel human partners. Typical RL approaches use methods like population-based training (PBT) and variations on self-play (SP), approaches which helped algorithms such as AlphaStar achieve superhuman performance in zero-sum games (Vinyals et al., 2019). These approaches work by leveraging "partner diversity," during training time. They simulate diverse training partners with the idea that these varied experiences will be sufficient for agents to generalize to human partners (Yan et al., 2023; Carroll et al., 2020; Strouse et al., 2018; Sarkar et al., 2023).

*Three to four sentences naming the dominant paradigm (PBT/SP), how it works (partner diversity), and grouping representative citations. Notice it doesn't go deep — the related work section will. The intro just establishes the family of approaches.*

**[P2 — Acknowledge & specify gap]**
> Although agents trained under this paradigm often do adapt to new partners, this adaptation is limited to the single environment they are trained on. PBT, as it is often deployed (and similar approaches), fails to generalize when faced with even a slight variation of the same problem. Thus, current PBT-based approaches must be retrained every time there is a slight variation in the environment or task.

*The gap is stated three times in escalating specificity: "limited to single environment" → "fails to generalize to slight variations" → "must be retrained for every variation." This kind of repetition for emphasis is a deliberate move in strong intros.*

**[P2 — Stakes statement]**
> This is not a recipe which can scale well to the real world (Yan et al., 2023). If agents can only successfully cooperate with others on the specific environment they were trained on, such as a household robot which can only interact with people in one bedroom rather than the entire house, they lack a more general notion of cooperation — the ability to flexibly interact in a broad range of scenarios with many people.

*Concrete stakes: tying back to the household robot from the application list above. Good intros recycle their own examples to feel cohesive.*

**[P3 — Pivot, question-anchored]**
> In this work, we investigate the following question: how can we train AI agents capable of zero-shot collaboration with novel partners in novel tasks?

*Classic question-pivot. One sentence, one line, marks the transition from problem to approach unmistakably.*

**[P3 — Hypothesis & approach]**
> To investigate this, we focus on two main sources of variation during training: partner diversity and environment diversity. While PBT methods focus on partner diversity to encourage agents to adapt to different strategies on a single-task, we hypothesize that training across diverse environments will instead foster a richer understanding of the task structure itself, enabling agents to generalize to novel partners and settings.

*The hypothesis is stated as a contrast against the prior paradigm. "While X does A, we hypothesize B" is a recurring template.*

**[P3 — Method introduction]**
> To systematically test our hypothesis and isolate the impact of environment variation compared to partner variation, we present a new paradigm, Cross-environment Cooperation (CEC), in which agents are trained via self-play (with a single partner) to cooperate across a wide variety of procedurally generated tasks.

*Method named (CEC), defined functionally in one clause. The name is set off with a comma — a common convention.*

**[P4 — Experimental setup, named specifically]**
> To evaluate CEC, we first test on both a toy environment to illustrate key principles, and then scale up to the human-AI coordination benchmark, Overcooked. Overcooked is a 2-player, cooperative 2D cooking game where an AI agent collaborates with an AI or human partner to prepare a recipe (Carroll et al., 2020; Wu* et al., 2021; Strouse et al., 2022; Zhao et al., 2022; Sarkar et al., 2023).

*Names the benchmark explicitly and contextualizes it for readers who may not know it. Citation cluster establishes that this is a well-known testbed.*

**[P4 — Technical infrastructure preview, with concrete numbers]**
> We design a procedurally generated Overcooked environment implemented in Jax, enabling high performance and efficient training speeds of up to 10 million steps per minute on a single GPU. Unlike previous work, which studies at most five handcrafted Overcooked levels (Carroll et al., 2020; Strouse et al., 2018; Zhao et al., 2021; Myers et al., 2025), our generator creates up to 1.16 × 10^17 diverse and solvable kitchen configurations.

*This is the model paragraph for "concrete > generic." Two specific numbers (10M steps/min, 1.16 × 10^17 layouts) and an explicit comparison to prior work's scale ("five handcrafted levels" vs. our generator). Both numbers do work for the paper's pitch.*

**[P4 — Headline finding teaser, with figure reference]**
> Our experiments intriguingly reveal that by training on diverse environments, agents learn to consistently improve generalization to new partners (see Figure 1).

*One sentence with the headline finding and a figure pointer. "(see Figure 1)" inside the prose is a normal convention for the technical-preview paragraph.*

**[P4 — Experimental scope expansion]**
> We conduct extensive simulated and human experiments to evaluate the performance of CEC agents against state-of-the-art (SOTA) baselines. Our human study reveals that CEC agents outperform PBT on performance and outperform all methods on subjective measures of cooperation, suggesting that the generalized cooperative skills learned through diverse environmental exposure translate well to human-AI interactions.

*Names the comparison ("vs. SOTA baselines"), surfaces the second headline result (human study), and ties it back to the hypothesis ("generalized cooperative skills... translate well"). This kind of mini-discussion sentence is appropriate at the end of the technical preview.*

**[P5 — Contributions]**
> The main contributions of this work are:
> 1. **Cross-Environment Cooperation:** A paradigm for ZSC that replaces partner diversity with environment diversity. Via procedural environment generation, we eliminate the need for partner populations while training a single policy to cooperate across diverse tasks.
> 2. **Algorithmic infrastructure:** (1) Fast Jax-based procedural generation for Overcooked (1.16 × 10^17 layouts, 10M steps/min); (2) A toy benchmark isolating environmental vs. partner diversity, demonstrating CEC's partner and environment generalization over PBT.
> 3. **We find that environment diversity outperforms partner diversity in cross-play performance.** Through analyzing generalization to different agents in cross-play, and via Empirical Game-Theoretic analysis, we show CEC outperforms PBT and other baselines.
> 4. **Human-AI cooperation insights:** Human studies reveal CEC outperforms PBT in cooperation score and state-of-the-art methods in qualitative evaluations by participants, demonstrating its success in realistic cooperative scenarios.

*Four-bullet structure: (1) the concept/paradigm, (2) infrastructure with numbers, (3) the empirical finding with the analytical method, (4) the human-study payoff. Each bullet has a bold opening tag, then substantive body. Notice that contributions 2–4 all carry specific numbers, methods, or comparisons — none is vague.*

### Why this intro works

- The hook earns its space — every sentence sets up either the problem (cooperation transfer) or the stakes (real-world AI applications).
- The gap is named three times with escalating specificity, so the reader cannot miss it.
- The technical preview foregrounds two memorable numbers (10M steps/min, 1.16 × 10^17) that immediately signal scale and engineering investment.
- The contributions list balances concept, infrastructure, empirical finding, and human-study insight — covering the four faces of the paper.

---

## Example 2: ConceptAttention (diffusion model interpretability)

A capability-anchored intro for a methods paper. Shorter, more compact. Notice the direct-pivot (no question), the lightweight-method framing, and a four-bullet contribution list that includes a generalization-to-video bullet.

### Annotated text

**[P1 — Hook, capability-anchored]**
> Diffusion models have recently gained widespread popularity, emerging as the state-of-the-art approach for a variety of generative tasks, particularly text-to-image synthesis (Rombach et al., 2022). These models transform random noise into photorealistic images guided by textual descriptions, achieving unprecedented fidelity and detail.

*Two-sentence capability hook. Names the model class, names the task, asserts SOTA, gestures at outputs. No vignette needed because the capability itself is recognizable.*

**[P1 → P2 — Bridge to problem]**
> Despite the impressive generative capabilities of diffusion models, our understanding of their internal mechanisms remains limited. Diffusion models operate as black boxes, where the relationships between input prompts and generated outputs are visible, but the decision-making processes that connect them are hidden from human understanding.

*"Despite X, Y" pivot. The second sentence elaborates the gap — black box, mechanisms hidden — without yet naming prior interpretability work.*

**[P2 — Prior work overview]**
> Existing work on interpreting T2I models has predominantly focused on UNet-based architectures (Podell et al., 2023; Rombach et al., 2022), which utilize shallow cross-attention mechanisms between prompt embeddings and image patch representations. UNet cross attention maps can produce high-fidelity saliency maps that predict the location of textual concepts (Tang et al., 2022) and have found numerous applications in tasks like image editing (Hertz et al., 2022; Chefer et al., 2023).

*Names the dominant prior approach (UNet cross-attention), describes how it works, and acknowledges what it does well. Two sentences, four citations grouped tightly.*

**[P2 — Specific gap]**
> However, the interpretability of more recent multi-modal diffusion transformers (DiTs) remains underexplored.

*One-sentence gap. Sharp and specific: "DiT interpretability." Marked with "However" for unmistakable pivot signaling.*

**[P2 — Stakes statement]**
> DiT-based models have recently replaced UNets (Ronneberger et al., 2015) as the state-of-the-art architecture for image generation, with models such as Flux (Labs, 2023) and SD3 (Esser et al., 2024) achieving breakthroughs in text-to-image generation. The rapid advancement and enhanced capabilities of DiT-based models highlight the critical importance of methods that improve their interpretability, transparency, and safety.

*Two sentences explaining why the gap matters. Notice the named systems (Flux, SD3) — concrete grounding rather than "modern transformer-based image generators."*

**[P3 — Pivot & method introduction (direct)]**
> In this work, we propose CONCEPTATTENTION, a novel method that leverages the representations of multi-modal DiTs to produce high-fidelity saliency maps that localize textual concepts within images. Our method provides insight into the rich semantics of DiT representations.

*Direct-pivot. Method named in SMALL CAPS. One-sentence functional description. A second sentence underlining the contribution beyond the literal output.*

**[P4 — Method properties, technical detail]**
> CONCEPTATTENTION is lightweight and requires no additional training, instead it repurposes the existing parameters of DiT attention layers.

*One sentence carrying three concrete properties: lightweight, no training, reuses existing parameters. These are the kinds of details that signal "this method is practical to adopt" — useful framing for a methods paper.*

**[P4 — Technical mechanism preview]**
> CONCEPTATTENTION works by producing a set of rich contextualized text embeddings each corresponding to visual concepts (e.g. "dragon", "sun"). By linearly projecting these concept embeddings and the image we can produce rich saliency maps that are even higher quality than commonly used cross attention maps.

*Two sentences describing the mechanism at a conceptual level: contextualized concept embeddings, linear projection, comparison to cross-attention. The reader does not yet know the algorithm — and shouldn't — but they have a mental model.*

**[P4 — Experimental setup, named specifically]**
> We evaluate the efficacy of CONCEPTATTENTION in a zero-shot semantic segmentation task on real world images. We compare our interpretative maps against annotated segmentations to measure the accuracy and relevance of the attributions generated by our method.

*Names the evaluation task (zero-shot semantic segmentation) and the methodology (compare against annotated segmentations). Specific datasets come in the contribution bullets.*

**[P4 — Significance statement]**
> Our experiments and extensive comparisons demonstrate that CONCEPTATTENTION provides valuable insights into the inner workings of these otherwise complex black-box models. By explaining the meaning of the representations of generative models our method paves the way for advancements in interpretability, controllability, and trust in generative AI systems.

*A short results-and-significance close before the contributions list. Two sentences: what the experiments showed, what it enables. This is appropriate when the headline numbers will appear in the contributions.*

**[P5 — Contributions]**
> In summary, we contribute:
> - **CONCEPTATTENTION,** a method for interpreting text-to-image diffusion transformers. Our method requires no additional training, by leveraging the representations of multi-modal DiTs to generate highly interpretable saliency maps that depict the presence of arbitrary textual concepts (e.g. "dragon", "sky", etc.) in images (as shown in Figure 1).
> - **The novel discovery that the output vectors of attention operations produce higher-quality saliency maps than cross attentions.** CONCEPTATTENTION repurposes the parameters of DiT attention layers to produce rich textual embeddings corresponding to different concepts, something that is uniquely enabled by multi-modal DiT architectures. By performing linear projections between these concept embeddings and image patch representations in the attention output space we can produce high quality saliency maps.
> - **CONCEPTATTENTION achieves state-of-the-art performance in zero-shot segmentation** on benchmarks like ImageNet Segmentation and Pascal VOC across multiple DiT architectures. We achieve superior performance to a diverse set of zero-shot interpretability methods based on various foundation models like CLIP, DINO, and UNet-based diffusion models; this highlights the potential for the representations of DiTs to transfer to important downstream vision tasks like segmentation. We replicate our results quantitatively on both Flux and Stable Diffusion 3.5 Turbo.
> - **CONCEPTATTENTION works with a video generation DiT model.** Additionally, we demonstrate qualitatively that CONCEPTATTENTION seamlessly generalizes to the CogVideoX (Yang et al., 2025) video generation MMDiT model, producing higher-quality saliency maps than native cross attention maps.

*Four bullets: (1) the method, (2) the novel technical discovery, (3) the empirical SOTA result with named benchmarks (ImageNet Segmentation, Pascal VOC) and named comparisons (CLIP, DINO, UNet diffusion), (4) the generalization-to-video extension. Each bullet has a bold opening tag and at least one named benchmark, comparison, or technical mechanism.*

### Why this intro works

- The hook is two sentences — fast and recognizable. Capability-anchored intros earn their right to be short.
- The gap ("DiT interpretability remains underexplored") is one sentence, unmissable, marked with "However."
- The stakes paragraph names Flux and SD3 — concrete systems readers recognize as important — rather than "recent diffusion transformer architectures."
- The technical preview describes the mechanism conceptually without diving into equations: "contextualized concept embeddings," "linear projection," "attention output space" — three terms that anchor the rest of the paper.
- Contribution 4 is doing extra work for the paper: it shows the method generalizes beyond the main experimental setting (images → video), which is a strong final note.

---

## Cross-cutting observations

Comparing the two intros side-by-side surfaces patterns worth internalizing:

**Two valid hook styles, picked by topic.** Cross-Environment Cooperation goes phenomenon-anchored because the paper is about a cognitive capability (cooperation). ConceptAttention goes capability-anchored because the paper is about a model class (diffusion transformers). Match the hook to what the paper is *fundamentally* about.

**Gap is always one or two sentences, marked with "However" or its equivalent.** Don't bury it. Don't hedge it.

**Method introduction sentence has a recognizable template:** *"We propose [METHOD], a [type] that [does X by Y]."* Both intros use a variant.

**Technical preview always names something specific.** CEC names "10M steps/min" and "1.16 × 10^17 layouts." ConceptAttention names "linear projection in attention output space." Without at least one specific anchor, the technical preview reads like marketing copy.

**Experimental setup always names benchmarks/environments.** Overcooked, ImageNet Segmentation, Pascal VOC. Specific names beat "standard benchmarks" every time.

**Contribution bullets follow shape: bold tag → substantive body → specifics.** The specifics can be numbers, named benchmarks, named comparisons, or named technical mechanisms — but every bullet must carry at least one.

**Four bullets is a sweet spot.** Both papers landed on four. Three is also fine; six is usually padding.
