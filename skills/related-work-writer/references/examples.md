# Annotated Examples

Two strong related-work sections from real ML/AI papers, annotated sentence-by-sentence to show which pattern from `SKILL.md` each move implements. Use these as concrete reference whenever the abstract patterns feel ambiguous.

---

## Example 1: Multi-Agent Systems (MaAS-style paper)

This paper proposes a multi-agent searching framework based on an "agentic supernet." It uses three subsections, organized broad → narrow → cross-field analogy.

### Subsection 1: **LLM-Agents and Agentic Systems.**

> Building on the success of single agents (Shen et al., 2024; Zhu et al., 2024b; Zhong et al., 2024), studies have shown that grouping multiple LLM-based agents into multi-agent systems (MAS) can substantially enhance individual model capabilities (Wang et al., 2024a),

→ **Part 1 (open the area):** establishes the broader area with a grouped foundational citation parenthetical, then states the key claim of the area with another supporting citation.

> as demonstrated in early attempts such as AutoGen (Wu et al., 2023), LLM-Debate (Du et al., 2023), and AgentVerse (Chen et al., 2023b).

→ Names representative methods with citations (method-outside-cite-inside pattern). Acts as a bridge into Part 2.

> However, they heavily relied on manually crafted designs, which constrained the adaptability and flexibility of agents in addressing unforeseen challenges (He et al., 2023; Chen et al., 2023b).

→ **Part 3 (pivot — but mid-section here, used as a hand-off to the next subsection):** "However" identifies the limitation of the area cleanly. Note the citation supports the limitation claim, not the original methods.

> As a result, automated agentic system design has gained increasing attention in the academic community.

→ Bridge sentence to the next subsection. Subsection 1 is unusually short because its real job is to set up Subsection 2.

### Subsection 2: **Automating Agentic Systems.**

> Efforts to automate the design of agent-based systems can be broadly classified into the following categories: (I) Prompt Optimization, such as PromptBreeder (Fernando et al., 2023), DsPy (Khattab et al., 2023), and EvoPrompt (Guo et al., 2023); (II) Inter-agent Communication, which focuses on orchestrating interactions between agents, including GPTSwarm (Zhuge et al., 2024), DyLAN (Liu et al., 2023), EvoMAC (Hu et al., 2024b), AgentPrune (Zhang et al., 2024a) and G-Designer (Zhang et al., 2024b); and (III) Agent Profiling, represented by AgentVerse (Chen et al., 2023b), EvoAgent (Yuan et al., 2024), and AutoAgents (Chen et al., 2023a).

→ **Part 2 (categorize):** textbook Roman-enumeration taxonomy. Three categories, 3–5 cited methods each, with a one-clause description of what each category does. This single sentence does most of the section's work.

> Further, ADAS (Hu et al., 2024a) and AgentSquare (Shang et al., 2024) provide more comprehensive automation for single-agent design, while AFlow (Zhang et al., 2024c) achieves multi-agent workflow automation using Monte Carlo tree search (MCTS).

→ Continued Part 2 — promotes a few "higher-level" methods that don't fit cleanly in the taxonomy but are important to mention. Note: still descriptive, not yet critical.

> However, these high-performing methods still follow the paradigm of searching for a single final system, whereas MaAS searches for distribution of architectures with lower average inference costs (LLM calls, token cost, etc.).

→ **Part 3 (pivot):** the prototypical "However X, whereas user's-paper Y" structure. The limitation is specific ("searching for a single final system"). The contrast names the user's contribution and the concrete benefit ("lower average inference costs").

### Subsection 3: **AutoML.**

> Automating the design of agentic systems is an emerging topic, yet the history of AutoML (He et al., 2021) provides clear precedents.

→ **Part 1 (open the area), cross-field framing:** opens not with the field itself but with the analogy. Single survey citation establishes credibility.

> Notably, the progression of agentic automation mirrors that of neural architecture search (NAS) (Ren et al., 2021).

→ States the analogy explicitly with a survey citation for the parallel field.

> Core NAS techniques, such as reinforcement learning (Zoph, 2016), evolutionary algorithms (Liu et al., 2021), Bayesian optimization (BO) (White et al., 2021), and MCTS (Wang et al., 2021), have inspired analogous approaches in agentic automation, from policy gradient in (Zhuge et al., 2024) to evolutionary search in (Yuan et al., 2024), BO in (Shang et al., 2024), and MCTS in (Zhang et al., 2024c).

→ **Part 2 (categorize), cross-field analogy variant:** maps four techniques across two fields in a single sentence. Each technique gets a citation in the parent field AND a citation in the child field. This is the "analogy" pattern at full power.

> In NAS, however, these black-box methods were eventually eclipsed by efficient supernet training (White et al., 2023), culminating in seminal works like DARTS (Liu et al., 2018) and SNAS (Xie et al., 2018).

→ Sets up the *next move* in the parent field — the move the user's paper will mirror. This is the analogy paying off.

> Inspired by this, we introduce the first MAS searching framework leveraging an agentic supernet, posing new paradigms and challenges for agentic automation.

→ **Part 3 (pivot):** "Inspired by this, we introduce..." — the cross-field analogy variant of the pivot. Names the contribution and frames it as the natural next step in the analogous trajectory.

---

## Example 2: Continuous Domain Adaptation / Domain Generalization paper

This paper proposes a method for temporal domain generalization. Two subsections, organized as adjacent-area → primary-area.

### Subsection 1: **Continuous Domain Adaptation.**

> Domain Adaptation (DA) has received great attention from researchers in the past decade (Ben-David et al., 2010; Ganin et al., 2016; Tzeng et al., 2017) and readers may refer to (Wang & Deng, 2018) for a comprehensive survey.

→ **Part 1 (open the area):** prototypical opener — broad claim about the field, three foundational citations, plus a survey pointer in the same sentence. Memorize this template.

> Under the big umbrella of DA, continuous domain adaptation considers the problem of adapting to target domains where the domain index is a continuous variable (temporal DA is a special case when the domain index is 1D).

→ Narrows from the parent field to the specific subarea relevant to the paper. Defines the subarea precisely.

> Approaches to tackling such problems can be broadly classified into three categories: (1) biasing the training loss towards future data via transportation of past data (Hoffman et al., 2014; Ortiz-Jimenez et al., 2019), (2) using time-sensitive network parameters and explicitly controlling their evolution along time (Kumagai & Iwata, 2016; 2017; Mancini et al., 2019), (3) learning representations that are time-invariant using adversarial methods (Wang et al., 2020).

→ **Part 2 (categorize):** numbered-group taxonomy. Each category gets a one-clause functional description and 1–3 citations. Note the descriptive richness — every category tells you *what kind of intervention* the methods make.

> The first category augments the training data, the second category reparameterizes the model, and the third category redesigns the training objective.

→ Synthesis sentence — re-summarizes the taxonomy at a higher level of abstraction (data / model / objective). Useful for cementing the categorization in the reader's mind.

> However, data may not be available for the target domain, or it may not be possible to adapt the base model, thus requiring Domain Generalization.

→ **Part 3 (pivot):** "However" identifies the assumption all three categories share, then names the alternative paradigm that motivates the next subsection. Acts as both a pivot and a bridge.

### Subsection 2: **Domain Generalization (DG).**

> A diversity of DG methods have been proposed in recent years (Muandet et al., 2013; Motiian et al., 2017; Li et al., 2017a; Balaji et al., 2018; Dou et al., 2019; Nasery et al., 2021; Yu et al., 2022).

→ **Part 1 (open the area):** simple opener with a heavy citation parenthetical to establish breadth.

> According to (Wang et al., 2021), existing DG methods can be categorized into the following three groups, namely: (1) Data manipulation: This category of methods focuses on manipulating the inputs to assist in learning general representations. There are two kinds of popular techniques along this line: a). Data augmentation (Tobin et al., 2017; Tremblay et al., 2018), which is mainly based on augmentation, randomization, and transformation of input data; b). Data generation (Liu et al., 2018; Qiao et al., 2020), which generates diverse samples to help generalization. (2) Representation learning: This category of methods is the most popular in domain generalization. There are two representative techniques: a). Domain-invariant representation learning (Ganin et al., 2016; Gong et al., 2019)... b). Feature disentanglement (Li et al., 2017b)... (3) Learning strategy: This category of methods focuses on exploiting the general learning strategy to promote the generalization capability, e.g, ensemble learning (Mancini et al., 2018), meta-learning (Dou et al., 2019), gradient operation (Huang et al., 2020), etc.

→ **Part 2 (categorize), nested taxonomy variant:** the survey citation gives the categorization legitimacy. Three top-level categories, each with 2 sub-techniques (a/b), each sub-technique with grouped citations and a brief description of what they do. This is the most thorough version of the categorization pattern.

> Existing works above consider generalization across categorical domains, while in this paper, we assume the domain index set is across time (namely, temporal), and the domain shifts smoothly over time.

→ **Part 3 (pivot, version 1):** "Existing works above consider X, while in this paper, we Y" — alternative pivot wording that contrasts assumptions rather than capabilities. Very clean.

> Unfortunately, there is only very little work under this setting.

→ Acknowledges sparse prior work in the precise gap — a deliberate move that motivates citing the few works that do exist next.

> The first work called Sequential Learning Domain Generalization (S-MLDG) (Li et al., 2020) proposed a DG framework over sequential domains based on the idea of meta-learning. A more recent work called Gradient Interpolation (GI) (Nasery et al., 2021) proposes a temporal DG algorithm to encourage a model to learn functions that can extrapolate well to the near future by supervising the first-order Taylor expansion of the learned function.

→ **Part 2 supplement:** because the gap area is small, the section walks through every prior work in it individually. Each gets ~1 sentence describing what it does specifically.

> However, neither work can adaptively learn the temporal drift across the domains while keeping the strong expressiveness of the learned model.

→ **Part 3 (pivot, version 2 — closer-competitor pivot):** "However, neither X nor Y can do Z" — names the precise capability gap that the paper's contribution will fill. This is the strongest form of the pivot when the field has a few close competitors.

---

## Cross-cutting takeaways

Reading both examples in parallel, notice:

1. **Every subsection has a Part 3 pivot.** No exceptions. Even the bridging subsection 1 of Example 1 ends with a "However."
2. **Citation parentheticals do work.** They group same-claim citations chronologically, and they sit next to the specific claim they support — never floating alone.
3. **Taxonomies use a parallel grammar.** "(I) Prompt Optimization, such as A, B, C; (II) Inter-agent Communication, including D, E, F" — same syntactic frame for each category. Helps the reader scan.
4. **The user's paper is named or described in the pivot.** Not just contrasted abstractly. "MaAS searches for distribution of architectures..." / "we assume the domain index set is across time."
5. **Prose is dense.** Almost no sentence exists just to set up the next sentence. When a bridging sentence does appear ("As a result, automated agentic system design has gained increasing attention"), it's short.
6. **Bold subsection headers end with a period** and the paragraph runs as flowing prose, not a new line: `**Domain Generalization (DG).**` then immediately the prose.
