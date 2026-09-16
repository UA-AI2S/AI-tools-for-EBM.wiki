Welcome to the AI-tools-for-EBM wiki!

# Evidence-Based Medicine — AI-Assisted Literature Discovery for PICO Questions
## 30-Slide Talk Outline (20 Minutes) + 20-Minute Hands-On Activity Guide

**Audience:** Graduate medical students, Evidence-Based Medicine (EBM) course
**Total Session Length:** 40 minutes (20 min presentation + 20 min hands-on activity)
**Learning Focus:** Using AI research tools to accelerate and strengthen literature discovery for a clinical PICO question, without compromising evidentiary rigor
**File:** `EBM_AI_Literature_Search_Talk.pptx` (30 slides)
**Date Created:** 2026-09-15

---

## Bloom's Taxonomy Progression

| Level | Session Focus | Slides |
|-------|---------------|--------|
| **Remember** | PICO framework, session objectives, terminology | 1–3 |
| **Understand** | Why AI tools matter for EBM search; the four tool categories | 4–12 |
| **Apply** | Tool selection logic; PICO-structured prompting | 13–19 |
| **Analyze** | Strategic vs. comprehensive review approaches; verifying AI output | 20–24 |
| **Evaluate / Create** | Synthesis workflow, pitfalls, best practices, action plan | 25–30 |

Bloom's taxonomy governs both the slide sequence and the design of the worked examples: early slides ask students to recall and recognize; middle slides require applying a framework to a live PICO question; closing slides require judging the trustworthiness of AI-discovered evidence — the core evaluative skill EBM training is meant to build.

---

## Slide Map

| # | Type | Title | Bloom | ~Time |
|---|------|-------|-------|-------|
| 1 | Title | AI Tools for Evidence-Based Medicine: Searching the Literature with a PICO Question | Remember | 20s |
| 2 | Content | Today's Journey — Agenda | Remember | 20s |
| 3 | Content | Learning Objectives | Remember | 30s |
| 4 | Content | PICO Refresher: The Anatomy of a Searchable Clinical Question | Remember | 40s |
| 5 | Content | Why AI Tools for Literature Search? | Understand | 40s |
| 6 | Content | The Central Caveat: AI Accelerates Search, It Does Not Replace Appraisal | Understand | 40s |
| 7 | **Section Divider** | Four Categories of AI Research Tools | Understand | — |
| 8 | Content | Category 1 — Semantic Search | Understand | 45s |
| 9 | Content | Category 2 — Research Question Answering | Understand | 45s |
| 10 | Content | Category 3 — Citation Network Analysis | Understand | 45s |
| 11 | Content | Category 4 — Synthesis & Summarization | Understand | 45s |
| 12 | Content | The Four Categories at a Glance (Comparison Matrix) | Understand | 40s |
| 13 | **Section Divider** | Tool Selection Logic | Apply | — |
| 14 | Content | Tool Selection Logic: Matching Tool to PICO Search Stage | Apply | 45s |
| 15 | Visual | Decision Tree: From PICO Question to Tool Choice | Apply | 40s |
| 16 | **Section Divider** | Prompting AI Tools with a PICO Question | Apply | — |
| 17 | Content | Turning PICO into a Structured AI Query | Apply | 40s |
| 18 | Content | Prompt Library — Discovery & Question-Answering Tools | Apply | 45s |
| 19 | Content | Prompt Library — Network & Synthesis Tools | Apply | 45s |
| 20 | **Section Divider** | Strategic vs. Comprehensive Review | Analyze | — |
| 21 | Content | Strategic (Rapid) vs. Comprehensive (Systematic) Review Approaches | Analyze | 45s |
| 22 | **Section Divider** | Verifying AI-Discovered Literature | Analyze | — |
| 23 | Content | The Verification Protocol — Seven Checks | Analyze | 45s |
| 24 | Content | Case in Point: Citation Hallucination | Analyze | 30s |
| 25 | **Section Divider** | From Search to Synthesis | Apply · Create | — |
| 26 | Content | The Synthesis Process — Nine Steps from PICO to Evidence Summary | Apply · Create | 45s |
| 27 | Content | Common Pitfalls and How to Avoid Them | Evaluate | 40s |
| 28 | Content | Best Practices — Eight Rules for Responsible AI-Assisted Search | Evaluate | 40s |
| 29 | Content | Summary — What to Carry Forward | Evaluate | 30s |
| 30 | Closing | Hands-On Activity Bridge & Resources | Evaluate | 20s |

*Total: ~20 minutes.* Given the pace (roughly 40 seconds per slide), slides function as a dense visual reference; the deeper explanation lives in the speaker's spoken delivery and in the reference tables below, which double as a leave-behind handout.

---

## Key Interactive Moments (Speaker Notes)

- **Slide 1:** Quick poll — "Has anyone already used an AI tool to search for a paper this semester?"
- **Slide 6:** Show one real example of an AI tool citing a plausible-sounding but non-existent paper, to anchor the verification message early.
- **Slide 15:** Ask one student to think aloud through the decision tree using their own PICO question.
- **Slide 24:** Brief pair discussion — "If you had used this citation without checking, what would have happened to your evidence table?"
- **Slide 30:** Transition directly into the hands-on activity — no break.

---

## Slide 4 Content — PICO Refresher

| Element | Definition | Example |
|---------|-----------|---------|
| **P** — Population/Patient | Who is the clinical question about? | Adults with type 2 diabetes |
| **I** — Intervention | What is being done or considered? | Low-carbohydrate diet |
| **C** — Comparison | What is the alternative? | Low-fat diet |
| **O** — Outcome | What result matters clinically? | Glycemic control (HbA1c) |

A well-formed PICO question is also the best unit of input for an AI search tool: it constrains the query enough to produce a focused, screenable result set, and it gives the verification step a fixed standard to check retrieved evidence against.

---

## Slide 5–6 Content — Why AI Tools, and the Central Caveat

**Why AI tools help:**
- Compress hours of manual database screening into minutes of triage
- Surface studies that a single keyword string misses (synonym variation, differing terminology across subfields)
- Extract structured data (population, design, effect size) from long full texts without manual re-reading
- Lower the barrier to trying multiple question framings quickly

**The central caveat:**
- Large language models can generate citations that read as plausible but do not exist ("citation hallucination") — this is a documented failure mode across general-purpose and some specialized AI tools alike.
- AI-generated summaries can misread a study's population, sample size, or statistical significance.
- No AI tool available in 2026 is a validated substitute for structured critical appraisal (e.g., Cochrane Risk of Bias, GRADE). Every tool in this session should be understood as **accelerating discovery**, not **replacing appraisal**.

---

## Slides 8–12 — Core AI Research Tools by Category

### Category 1: Semantic Search
Tools that take a natural-language or PICO-style question and retrieve conceptually related papers, ranked by relevance rather than exact keyword match.

| Tool | What It Does | Notable for EBM Use |
|------|-------------|---------------------|
| **Semantic Scholar** | Free semantic search across 200M+ papers with AI-generated relevance ranking; no account required | Strong baseline free tool; good starting point before narrowing |
| **Consensus** | Searches 220M+ peer-reviewed papers and returns a "Consensus Meter" showing how retrieved studies agree or disagree on a claim, plus a "Deep Search" mode that produces a structured, citation-backed synthesis | Fast directional signal for a yes/no clinical claim — but the meter reflects only the papers retrieved for that query, not a formal meta-analysis |
| **Perplexity** | General-purpose AI answer engine with real-time web retrieval and inline citations | Useful for background/context searches and current-events framing; citation sourcing is broader and less peer-review-filtered than Consensus or Semantic Scholar |

### Category 2: Research Question Answering
Tools built to answer a specific research question by screening a candidate set of papers and extracting structured data from each.

| Tool | What It Does | Notable for EBM Use |
|------|-------------|---------------------|
| **Elicit** | Screens and extracts data across candidate papers into a structured table (population, method, outcome); strong at high-volume systematic screening | Well suited to building the first-pass evidence extraction table for a PICO question |
| **SciSpace** | Combines multi-database search with in-workspace PDF reading, data extraction, and drafting | Useful when you already have a short list of full texts and need paper-by-paper structured extraction |

### Category 3: Citation Network Analysis
Tools that map the citation relationships around one or more "seed" papers to reveal influential or related work that a keyword search alone would miss.

| Tool | What It Does | Notable for EBM Use |
|------|-------------|---------------------|
| **ResearchRabbit** | Free citation mapping from seed papers; surfaces "Similar Work," "Earlier Work," and "Later Work" | Best used *after* an initial structured search, to catch what the keyword search missed |
| **Connected Papers** | Builds a visual similarity graph from a single seed paper | Fast way to see the shape of a research area at a glance; free tier is capped |
| **Litmaps** | Builds a citation network from seed papers and can monitor it for newly published related work | Useful for an ongoing question (e.g., a thesis topic) that needs periodic re-checking |

### Category 4: Synthesis and Summarization
Tools that help a student read, condense, or ask grounded questions of a set of papers already collected.

| Tool | What It Does | Notable for EBM Use |
|------|-------------|---------------------|
| **NotebookLM (Gemini Notebook)** | Answers questions and generates summaries grounded strictly in a closed set of uploaded sources | The safest synthesis tool for high-stakes clinical questions, because it will not draw on ungrounded outside claims when restricted to your uploaded, verified papers |
| **Scholarcy** | Converts a paper into a structured flashcard summary (objectives, methods, results, limitations) with extracted figures/tables | Fast triage tool for deciding whether a paper merits full reading; not a substitute for reading methods and results in full before inclusion |

### Slide 12 — Comparison Matrix

| Category | Primary Use in EBM Workflow | Free Tier Available | Best Search Stage |
|----------|-----------------------------|----------------------|--------------------|
| Semantic Search | Broad discovery from a natural-language/PICO question | Yes (all three) | Stage 1: Initial discovery |
| Research Question Answering | Screening and structured data extraction | Yes (limited) | Stage 2: Screening & extraction |
| Citation Network Analysis | Filling gaps a keyword search missed | Yes (capped) | Stage 3: Comprehensiveness check |
| Synthesis & Summarization | Reading and condensing a verified paper set | Yes (limited) | Stage 4: Synthesis & write-up |

---

## Slides 14–15 — Tool Selection Logic

**Selection logic, by PICO search stage:**

1. **"I have a PICO question and no papers yet."** → Start with a **Semantic Search** tool (Consensus for a directional evidence signal on a yes/no clinical claim; Semantic Scholar for a broader free discovery pass; Perplexity for background/context only).
2. **"I have a candidate set of papers and need to screen or extract data."** → Use a **Research Question Answering** tool (Elicit for volume screening and a structured extraction table; SciSpace for paper-by-paper extraction from full texts).
3. **"I want to check whether my search missed anything important."** → Use a **Citation Network** tool (ResearchRabbit or Connected Papers from your strongest seed paper; Litmaps if the question needs ongoing monitoring).
4. **"I have a verified set of papers and need to synthesize or draft."** → Use a **Synthesis** tool (NotebookLM restricted to your uploaded, verified PDFs; Scholarcy for a fast structured summary of any single paper).

### Decision Tree (Slide 15)

```
START: What do I need right now?
│
├── BROAD DISCOVERY (no papers yet) → Consensus / Semantic Scholar / Perplexity
│
├── SCREEN & EXTRACT (have candidates) → Elicit / SciSpace
│
├── CHECK FOR GAPS (have seed papers) → ResearchRabbit / Connected Papers / Litmaps
│
└── SYNTHESIZE VERIFIED SET → NotebookLM / Scholarcy
```

**Rule of thumb for clinically important questions:** never rely on a single category. A minimally rigorous AI-assisted search combines at least one Semantic Search tool with one Citation Network tool, because the two catch different kinds of missed literature — the first misses papers using different terminology for the same concept ("citation islands"), the second misses papers with no citation link to your seed papers yet.

---

## Slides 17–19 — Turning PICO into a Structured AI Query

**Principle:** the more of the PICO structure that appears explicitly in the prompt, the more precise and screenable the tool's output.

**Weak prompt:** "Does diet help diabetes?"
**PICO-structured prompt:** "In adult patients with type 2 diabetes (P), does a low-carbohydrate diet (I), compared to a low-fat diet (C), improve HbA1c control (O)? Limit to randomized controlled trials published after 2018."

### Prompt Library — Discovery & Question-Answering Tools

| Tool | Example PICO-Structured Prompt |
|------|--------------------------------|
| **Consensus** | "Does [Intervention] reduce [Outcome] compared to [Comparison] in [Population]? Restrict to randomized controlled trials." |
| **Semantic Scholar** | Structured keyword query combining the PICO terms and their common synonyms/MeSH-adjacent phrasing (e.g., "low-carbohydrate diet" OR "carbohydrate restriction," "HbA1c" OR "glycemic control") |
| **Perplexity** | "Summarize current clinical guidance on [Intervention] vs. [Comparison] for [Outcome] in [Population], with sources. Flag any claim not tied to a specific citation." |
| **Elicit** | "Screen these papers for randomized controlled trials comparing [Intervention] to [Comparison] in [Population]. Extract: sample size, study duration, primary outcome, and effect size into a table." |
| **SciSpace** | "From this paper, extract: population, intervention, comparator, primary outcome, effect size, and stated limitations." |

### Prompt Library — Network & Synthesis Tools

| Tool | Example Prompt / Workflow |
|------|----------------------------|
| **ResearchRabbit / Connected Papers** | Seed with your strongest, most-cited RCT on the topic; review "Similar Work" and "Earlier/Later Work" for papers the keyword search did not surface. |
| **Litmaps** | Build a network from 3–5 seed papers; enable monitoring to catch newly published trials on the same PICO question. |
| **NotebookLM** | "Using only the uploaded PDFs, summarize the direction and consistency of findings on [Outcome] across these studies. Cite each source by file name for every claim." |
| **Scholarcy** | "Summarize this trial into a structured card: population, intervention, comparator, outcome, effect size, and limitations." |

---

## Slide 21 — Strategic vs. Comprehensive Review Approaches

| Dimension | Strategic (Rapid) Review | Comprehensive (Systematic) Review |
|-----------|--------------------------|-------------------------------------|
| **Purpose** | Answer a single clinical question quickly, e.g., for a case discussion or point-of-care decision | Produce a defensible, exhaustive evidence base, e.g., for a thesis, guideline, or publication |
| **Time Investment** | 15–30 minutes | Days to weeks |
| **Typical Tools** | Consensus, Perplexity, one citation-network pass | Full PRISMA-compliant workflow: multiple databases, AI tools as adjuncts only, dual independent screening |
| **Acceptable Evidence Base** | Top few high-quality, recent studies | All eligible studies, including grey literature, with a documented and reproducible search strategy |
| **Rigor Requirement** | Sufficient for informal clinical reasoning and classroom discussion | Requires registered protocol, risk-of-bias assessment for every included study, and reproducible methods reporting |
| **Common Error** | Mistaking rapid AI output for exhaustive evidence | Treating any single AI tool as sufficient in place of the full systematic process |

**Key teaching point:** the tools in this session are well suited to a strategic review. None of them, alone or combined, is a substitute for a registered systematic review protocol when the stakes call for one (e.g., a clinical guideline, a thesis, a publication).

---

## Slides 23–24 — Verification Protocol for AI-Discovered Literature

Every AI-discovered citation should pass through the following seven checks before it enters an evidence table or a clinical argument:

1. **Confirm the paper exists.** Independently locate it in PubMed, a publisher site, or a recognized database. Do not accept an AI-generated citation as real until it is found this way.
2. **Check indexing and peer-review status.** Confirm the journal and publication type; note if the source is a preprint.
3. **Verify the AI's summary against the actual abstract or full text.** AI-generated study snapshots can misread a study's population, design, or statistical significance — treat every AI summary as a triage filter, not a final read.
4. **Assess study design and risk of bias** using a standard critical appraisal tool appropriate to the design (e.g., Cochrane RoB2 for RCTs, Newcastle-Ottawa for observational studies).
5. **Cross-check key statistics** (sample size, effect size, confidence interval) directly against the primary source before citing them — never repeat a number an AI tool extracted without independently confirming it in the paper.
6. **Check for retraction or correction status** (e.g., via Retraction Watch or the publisher's own site).
7. **Document the AI tool, version/date, and exact query used**, the same way a manual database search string would be documented in a methods section — this preserves reproducibility and creates an audit trail.

**Case in point (Slide 24):** citation hallucination — an AI tool generating a plausible author list, journal name, and year for a paper that does not exist — is a documented and recurring failure mode across general-purpose AI systems and remains a live risk with specialized research tools. This is the single most important reason Check 1 above is non-negotiable.

---

## Slide 26 — The Synthesis Process: Nine Steps from PICO to Evidence Summary

1. Define the PICO question and a documented search strategy.
2. Run a broad discovery pass using one or more Semantic Search tools.
3. Screen and triage candidate papers using a Research Question Answering tool; apply explicit inclusion/exclusion criteria.
4. Map the citation network from your strongest included papers to catch high-influence work the keyword search missed.
5. Extract structured data for every included study into a single evidence table (via Elicit, SciSpace, or Scholarcy, or manually).
6. Verify every included study against the seven-point Verification Protocol before it counts as evidence.
7. Synthesize using a Synthesis tool restricted to your verified, closed set of papers — never let a synthesis tool draw on the open web for a high-stakes clinical claim.
8. Write the narrative synthesis or GRADE-style summary of findings, explicitly stating the confidence level in the body of evidence.
9. Document which AI tools were used, for which step, and on what date — consistent with emerging institutional and disciplinary norms for disclosing AI assistance in academic and clinical work.

---

## Slide 27 — Common Pitfalls and How to Avoid Them

| Pitfall | Why It Happens | How to Avoid It |
|---------|-----------------|-------------------|
| **Citation hallucination** | AI tools can generate plausible but nonexistent references | Apply Verification Check 1 to every citation before use |
| **Over-trusting a single consensus score** | A tool's "agreement meter" reflects only the papers it retrieved, not a formal meta-analysis | Treat any single-number consensus indicator as a directional signal, not a result |
| **Search islands** | Semantic search embeddings can miss conceptually related work phrased differently across subfields | Pair semantic search with a citation-network tool on every clinically important question |
| **Uploading identifiable patient data** | Convenience of pasting real case details into a chat-based tool | Never enter PHI or identifiable patient information into any tool that is not institutionally approved and HIPAA-compliant |
| **Confusing a strategic search for a comprehensive one** | Rapid AI tools feel exhaustive because the output looks complete | Match the review approach (Slide 21) to the actual stakes of the question before drawing conclusions |
| **Anchoring on the first framing of the question** | The first AI response feels authoritative | Test at least two different PICO phrasings before finalizing a search strategy |
| **Ignoring publication and indexing bias** | Most AI research tools search only indexed, published, English-language literature | Explicitly note this limitation in any strategic or comprehensive review write-up |
| **No documented search trail** | AI queries feel informal, unlike a database search string | Record tool, version, date, and exact query for every AI-assisted search step |

---

## Slide 28 — Best Practices: Eight Rules for Responsible AI-Assisted Search

1. **Triangulate.** Use at least one Semantic Search tool and one Citation Network tool for any clinically important question.
2. **Verify before you cite.** Every statistic, every citation, every claim — checked against the primary source.
3. **Query in PICO structure**, not vague natural language.
4. **Restrict synthesis tools to a closed, verified corpus.** Never let a synthesis tool browse the open web for a high-stakes clinical claim.
5. **Document your search strategy** with the same rigor as a database search string.
6. **Match your review approach to the stakes** — strategic for point-of-care questions, comprehensive and protocol-driven for guideline-level or publication-bound questions.
7. **Escalate appropriately.** For guideline-level or high-stakes clinical questions, consult a medical librarian and follow a full systematic review process.
8. **Treat AI tools as a fast, tireless research assistant — never as an evidentiary authority.** The clinical judgment remains yours.

---

## Slides 29–30 — Summary and Bridge to the Activity

**Summary:** AI research tools meaningfully accelerate literature discovery for a PICO question across four distinct jobs — semantic search, question answering, citation network analysis, and synthesis. Matching the right tool to the right stage of the search is the applied skill; verifying every AI-discovered claim against the primary source is the non-negotiable safeguard. Used this way, these tools shorten the distance between a clinical question and a defensible evidence base — they do not shorten the distance to a defensible clinical conclusion, which still requires critical appraisal.

**Bridge:** the next 20 minutes put this into practice — participants will run one real PICO question through the full workflow: discovery, screening, network check, and verification.

---

# 20-Minute Hands-On Activity Guide

## Objective
Apply the tool selection logic and the seven-point verification protocol to a live PICO question, producing a small, verified evidence table.

## Format
Pairs or groups of three. Each group works from the same sample PICO question (below) or, time permitting, substitutes a question relevant to their own clinical interest.

## Sample PICO Question
> In adult patients with type 2 diabetes (**P**), does a low-carbohydrate diet (**I**), compared to a low-fat diet (**C**), improve glycemic control as measured by HbA1c (**O**)?

## Materials Needed
- Laptop or tablet with internet access per pair
- Access to: Consensus (or Semantic Scholar as a free alternative), one Research Question Answering tool (Elicit or SciSpace), one Citation Network tool (ResearchRabbit or Connected Papers)
- The PICO Evidence Worksheet (template below), printed or shared digitally

## Timed Sequence (20 minutes)

| Time | Step | Task |
|------|------|------|
| 0–2 min | **Setup** | Form pairs; confirm each pair's PICO question; open the worksheet |
| 2–7 min | **Step 1 — Broad Discovery** | Run the PICO-structured query in Consensus (or Semantic Scholar). Identify 3 candidate studies. Record title, year, and study design on the worksheet |
| 7–12 min | **Step 2 — Screen & Extract** | Use Elicit or SciSpace to extract sample size, comparator, and primary outcome for the 3 candidate studies |
| 12–16 min | **Step 3 — Citation Network Check** | Seed ResearchRabbit or Connected Papers with the strongest candidate study; identify one additional paper the initial search missed |
| 16–19 min | **Step 4 — Verification** | For one extracted statistic (e.g., a reported HbA1c reduction), independently confirm it against the actual abstract or full text. Note on the worksheet: verified / not verified / could not confirm |
| 19–20 min | **Report Out** | Each pair shares one finding: either a study that strengthened their answer, or a discrepancy the verification step caught |

## PICO Evidence Worksheet (Template)

| Study (Title, Year) | Tool Used to Find It | Design | Sample Size | Comparator | Key Outcome Reported | Verified Against Primary Source? (Y/N) | Notes |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |
| *(Citation network find)* | | | | | | | |

## Facilitator Debrief Questions
- Did the citation-network step surface a study the initial semantic search missed? Why might that be?
- Did the verification step change how confident you are in any single finding?
- Which tool combination would you use differently for a comprehensive systematic review versus this rapid, strategic pass?
- What would you record in a methods section to make this search strategy reproducible?

---

## Resources

- Semantic Scholar: semanticscholar.org
- Consensus: consensus.app
- Perplexity: perplexity.ai
- Elicit: elicit.com
- SciSpace: scispace.com
- ResearchRabbit: researchrabbit.ai
- Connected Papers: connectedpapers.com
- Litmaps: litmaps.com
- NotebookLM: notebooklm.google.com
- Scholarcy: scholarcy.com
- Cochrane Risk of Bias Tool (RoB2): training.cochrane.org
- GRADE Working Group: gradeworkinggroup.org
- Retraction Watch Database: retractiondatabase.org

---

## Summary Reference Tables

### Data/Privacy Reminder for Clinical Training Contexts
No patient-identifiable information or protected health information should be entered into any of the tools covered in this session unless the tool is institutionally approved and HIPAA-compliant. Use de-identified case descriptions or published study data only.

### Tool Quick-Select
| Search Stage | Recommended Tool(s) |
|--------------|----------------------|
| Broad discovery from a PICO question | Consensus, Semantic Scholar, Perplexity |
| Screening & structured extraction | Elicit, SciSpace |
| Catching missed literature | ResearchRabbit, Connected Papers, Litmaps |
| Synthesizing a verified paper set | NotebookLM, Scholarcy |

### Review Approach Selector
| Question Stakes | Approach |
|------------------|----------|
| Point-of-care, case discussion, classroom exercise | Strategic (rapid) review |
| Guideline development, thesis, publication | Comprehensive (systematic) review with full PRISMA process |
