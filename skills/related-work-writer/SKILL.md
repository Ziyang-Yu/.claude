---
name: related-work-writer
description: Drafts and revises Related Work sections for ML/AI papers in the dense, taxonomic, gap-pivot style typical of NeurIPS/ICML/ICLR/CVPR/ACL/EMNLP submissions. Use whenever the user wants to write, draft, structure, organize, or polish a "related work" or "related works" section, literature review, or background section for a machine learning, deep learning, NLP, computer vision, RL, multi-agent, or other AI paper. Trigger on phrases like "write my related work," "draft a related works section," "organize these papers into a related work," "I have a topic and subtopics — write the related work," even when the user does not explicitly mention this skill. Handles user-provided references and subtopics; never fabricates citations.
---

# Related Work Writer (ML/AI)

Write related work sections that look like they came from a strong NeurIPS, ICML, or ICLR submission: bold thematic subsection headers, dense paragraphs, taxonomic organization of prior art, and a clear "however/we"-style pivot at the end of every subsection that positions the user's paper.

The skill assumes the user supplies the raw material — their topic, the subtopics they want, and the references for each subtopic. The job is to **organize, style, and write** — not to invent.

---

## Critical constraint: never fabricate

Hallucinated citations are the single biggest failure mode for this task. The output goes into a real academic paper that the user will submit. Inventing an author-year tuple, a method name, or a paper that does not exist is far worse than asking a clarifying question.

Hard rules:

- Use ONLY the references the user provides. If a paper is not in the user's input, it does not appear in the output.
- If the user mentions a method by name without giving a citation (e.g. "I want to mention DARTS here"), STOP and ask for the reference.
- If the user gives a reference but the description is too thin to write about it, ASK what the paper does. Do not guess from the title.
- Never invent author-year tuples, even for famous papers.
- Match the user's citation format exactly (`\citep{key}`, `(Author et al., 2024)`, `[12]`, etc.). If unclear, ask once at the start.

When in doubt: ask the user instead of guessing. A 30-second question is cheaper than a 200-word rewrite or, worse, a fake citation slipping into a submission.

---

## Inputs to gather before writing

Before drafting, confirm you have all of these. If anything is missing, ask before drafting any prose.

1. **Paper context.** A 1–3 sentence description of the user's topic and main contribution. Every subsection's closing pivot will point toward this.
2. **Subtopics / thematic groupings.** Ordered list of the bold-headed subsections (e.g. "LLM-Agents and Agentic Systems," "Automating Agentic Systems," "AutoML"). If the user has not decided, propose a structure based on their references and confirm before writing.
3. **References per subtopic.** Each reference needs a citation key/format AND a brief note on what the work does or claims. Group them by which subtopic they belong to — this drives the taxonomy in Part 2 below.
4. **Citation format.** BibTeX with `\citep{}` (most common in ML), plain `(Author, Year)`, numeric `[N]`, or other.
5. **Length budget.** ML/AI conference subsections typically run 5–10 sentences, ~100–200 words each. Confirm if the user has a target.

---

## Structural template for each subsection

Every subsection follows this three-part arc. This is the dominant pattern in the strongest related-work sections in top ML/AI venues.

### Part 1 — Open with the area (1–2 sentences)

Establish the broader research area the subsection covers. Cite foundational or representative works. Optionally point readers to a survey for breadth.

Opening moves that work:

- "X has received great attention from researchers in the past decade (A et al., 2010; B et al., 2016; C et al., 2017) and readers may refer to (D et al., 2018) for a comprehensive survey."
- "Building on the success of X (A et al., 2024; B et al., 2024; C et al., 2024), studies have shown that..."
- "A diversity of X methods have been proposed in recent years (A et al., 2013; B et al., 2017; C et al., 2018)."

### Part 2 — Categorize prior work (3–6 sentences)

Do not just list papers. Group them into a taxonomy. Three patterns work especially well:

**Roman or arabic enumeration inline.** Useful when prior work splits cleanly into 2–4 categories.

> "Efforts to automate X can be broadly classified into the following categories: (I) Prompt Optimization, such as A (cite), B (cite), and C (cite); (II) Inter-agent Communication, including D (cite), E (cite), and F (cite); and (III) Agent Profiling, represented by G (cite), H (cite), and I (cite)."

**Numbered groups with sub-techniques.** Useful when each category has internal structure.

> "Approaches can be classified into three groups: (1) Data manipulation, with two popular techniques: a) data augmentation (A, B), and b) data generation (C, D); (2) Representation learning..."

**Cross-field analogy.** Strong when the user's paper draws inspiration from a parallel field (e.g. NAS → agentic automation).

> "Notably, the progression of X mirrors that of Y. Core Y techniques, such as A (cite), B (cite), C (cite), and D (cite), have inspired analogous approaches in X, from A' (cite) to B' (cite), C' (cite), and D' (cite)."

Always group multiple citations supporting the same claim inside one parenthetical: `(A et al., 2020; B et al., 2021; C et al., 2022)`.

### Part 3 — Pivot to the gap (1–3 sentences)

This is the most important sentence of every subsection. Use a pivot connector and identify what prior work fails to do — then point at the user's contribution.

Pivot starters that work:

- "However, [specific limitation of prior work], whereas [user's paper] [does X differently]."
- "Unfortunately, [specific shortcoming of prior work]."
- "Existing works above consider [X], while in this paper, we [Y]."
- "Inspired by this, we introduce [user's paper] — [one-sentence description]."
- "In [parallel field], however, these methods were eventually eclipsed by [Z]. Inspired by this, we [user's contribution]."

Avoid weak pivots like "Our work differs from prior work" or "We extend these ideas" — they don't say what the actual gap is. Be specific about what prior work cannot do.

---

## Tone and prose patterns

- **Dense and active.** Every sentence carries information. No throat-clearing ("It is worth noting that...", "In recent years there has been growing interest in...").
- **Critical but respectful.** "However, they heavily relied on manually crafted designs" — not "These works are bad." State the limitation neutrally.
- **Forward-facing closes.** The last sentence of a subsection should always face the user's paper, not look backward at prior work.
- **Method names in regular case** (AutoGen, EvoMAC, AgentPrune, DARTS) inline with their citations: "AutoGen (Wu et al., 2023)."
- **Subsection headers** are short noun phrases in bold, followed by a period: `**Domain Generalization (DG).**` Then the paragraph runs as prose without a line break.

---

## Citation grouping rules

- Same-claim citations go in one parenthetical, separated by semicolons: `(A et al., 2020; B et al., 2021; C et al., 2022)`. Order chronologically unless the user prefers otherwise.
- Method-with-citation: `AutoGen (Wu et al., 2023)` — method name outside, citation inside.
- Survey reference: parenthetical with "see" or "refer to": "readers may refer to (Wang & Deng, 2018) for a comprehensive survey."
- Avoid repeating the same citation twice in one paragraph if possible.

---

## Workflow for each invocation

1. **Confirm inputs** (topic, subtopics, refs-per-subtopic, citation format, length budget). Ask for whatever is missing.
2. **Propose subsection ordering** if the user has not fixed one. The conventional order is broad → narrow → closest competitor or cross-field analogy. Confirm with the user.
3. **Draft each subsection** using the three-part arc above (open the area → categorize → pivot to gap). Keep each subsection self-contained: a reader should be able to read just one and understand both the prior work and why the user's paper matters.
4. **Self-check pass before returning:**
   - Every citation appears in the user's input list. (No fabrication.)
   - Every subsection ends with a pivot pointing at the user's paper.
   - No filler / throat-clearing sentences.
   - Citation format matches the user's preference exactly.
   - Method names are not made up.
   - Subsection headers are bolded short noun phrases ending with a period.
5. **Flag judgment calls.** If you made a structural choice the user did not specify (e.g., "I grouped these three papers as one category," "I moved this reference from subtopic A to subtopic B because it fits better"), call it out briefly so they can revise.
6. **Offer a LaTeX-ready version** if the user is using `\citep`/`\citet`. Wrap the bold headers in `\textbf{}` or `\paragraph{}` per their preference.

---

## If the user provides a draft instead of raw materials

Same skill, slightly different mode: read their draft, identify which subsections are missing the three-part arc (usually the pivot is weak or absent), and rewrite using the patterns above while keeping their citations intact. Do not silently add new citations during a polish pass — flag any addition as a suggestion for the user to confirm.

---

## Annotated examples

See `references/examples.md` for two strong related-work sections (a multi-agent systems paper and a domain generalization paper) annotated to show which structural pattern each sentence implements. Read it whenever you are unsure how a specific move should land in prose, or when the user asks "what does a good X subsection look like?"

---

## Anti-patterns to avoid

- **Listing without grouping.** "Smith did X. Jones did Y. Lee did Z." — flat enumeration with no taxonomy.
- **Praise without critique.** "This excellent line of work..." — be neutral, identify limits.
- **Vague pivot.** "Our work differs in several ways" — specify the difference.
- **Generic openings.** "In recent years, X has become an important area of research..." — start with substance, not boilerplate.
- **Padding.** "It is also worth mentioning that..." — cut.
- **Fabricated citations.** Never. If unsure, ask.
- **Citation inflation.** Don't pad the citation parenthetical with marginally-relevant work to look thorough. Each citation should support the specific claim it sits next to.
