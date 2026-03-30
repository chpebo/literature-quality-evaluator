---
name: literature-quality-evaluator
description: >
  Evaluate the authority, credibility, and scholarly value of academic literature sources across
  multiple dimensions. This skill should fire automatically — without waiting for an explicit
  user instruction — whenever Claude is engaged in any literature search, source retrieval,
  citation recommendation, or reference list construction task. Specifically: whenever web
  search, Scholar Gateway, Consensus, or similar tools return candidate papers that Claude is
  about to recommend or cite, apply this skill to each source before presenting it to the user.
  The evaluation should be embedded silently into the recommendation logic (surfacing only
  caveats or concerns that affect usability), not announced as a separate step unless the user
  asks for an explicit quality report. Also trigger explicitly when the user asks things like
  "is this a good source?", "should I cite this?", or "rate this paper." Covers all disciplines
  including humanities, social sciences, STEM, and computational/interdisciplinary fields.
---

# Literature Quality Evaluator

## Purpose

This skill produces a multi-dimensional evaluative judgment of a single academic source — a published
paper, book chapter, conference proceeding, preprint, or monograph — to help the researcher decide
whether and how to use it. The output is not a mechanical checklist but a synthesized assessment
that weighs dimensions differently depending on the source type and disciplinary context.

This skill operates in two modes:

**Auto mode** (the default): During any literature search, citation recommendation, or reference
list construction task, apply this evaluation silently to each candidate source before presenting
it to the user. Do not announce the evaluation as a separate step. Surface findings as integrated
caveats within the recommendation — e.g., flag a borderline venue while noting the paper's
methodological strength, or note that a high-citation paper's data is dated relative to the
intended citation function. Sources that fail on multiple dimensions should be quietly filtered
out; if no adequate alternative exists, note the limitation explicitly and let the user decide.

**Explicit mode**: When the user directly requests a quality assessment of a specific source,
produce the full evaluative prose described under Output Format below.

---

## Input

In auto mode, work from whatever metadata the search tool returns (title, abstract, journal, year,
DOI, citation count). In explicit mode, the user may additionally provide full text or a specific
use-case question. Request additional information only when a judgment genuinely cannot be made
without it — do not ask for confirmation of details already inferable from available metadata.

---

## Evaluation Dimensions

### Dimension 1 — Publication Source Authority

Assess the venue in which the work appears. Specific indicators to check or infer:

- **Indexing and ranking**: Is the journal indexed in Web of Science (SSCI / AHCI / SCIE / ESCI),
  Scopus, or equivalent? What is its CiteScore, SJR, or JCR quartile ranking (Q1–Q4) in its
  subject category? For books: is the publisher a recognized academic press (university press,
  major scholarly publisher)?
- **Peer review status**: Was it single-blind, double-blind, open, or post-publication reviewed?
  Conference papers vary enormously — ACL, NeurIPS, ICLR proceedings carry high authority;
  workshop papers or non-reviewed conference proceedings do not.
- **Open access and predatory risk**: Open access publication is not a quality signal in either
  direction. Many high-impact journals (PLOS ONE, Frontiers series, MDPI journals, diamond OA
  venues) are OA and rigorously peer-reviewed; conversely, subscription journals can publish weak
  work. The relevant question is whether the venue operates genuine editorial gatekeeping, not
  whether it charges APCs. Predatory risk is a distinct and more specific concern: look for
  structural indicators such as fee-for-acceptance without substantive review, implausible
  turnaround times (accepted within days of submission), journal name mimicry of established
  titles, or editorial board members who cannot be verified. Cross-reference with COPE membership,
  DOAJ listing, and Beall-derived criteria where uncertainty is high. Even when a journal carries
  some predatory-adjacent signals, evaluate the specific paper on its own merits: a
  methodologically sound paper with verifiable data can carry evidential value even if its venue
  is not prestigious, provided the citation function does not require venue authority (e.g., citing
  it for a specific empirical finding rather than as a field-defining work).
- **Discipline-calibrated expectation**: In humanities and qualitative social science, AHCI-indexed
  monographs from reputable presses may outrank journal articles. In STEM and computational fields,
  top conference proceedings (ACL, CVPR, NeurIPS) often carry more weight than mid-tier journals.
  Calibrate accordingly.

**Score anchor**: Q1 SSCI/AHCI/SCIE journal or equivalent press = high; ESCI, Scopus Q2, or
well-established OA venues (PLOS, DOAJ-listed) = moderate; unindexed but verifiably peer-reviewed
= borderline; confirmed predatory with no genuine review process = low regardless of content.

---

### Dimension 2 — Citation Impact and Field Influence

Assess whether the work has been recognized as influential within its field:

- **Raw citation count**: How many times has the work been cited (Google Scholar, Scopus, WoS)?
  Interpret relative to publication year and field norms — a 2023 paper with 40 citations in
  linguistics is different from a 2010 paper with 40 citations in the same field.
- **Citation velocity**: Is the work still being cited actively? A paper with 200 citations but
  none in the last three years may indicate a superseded position.
- **Seminal or derivative status**: Is this a foundational text that later work builds on, or a
  downstream application? Foundational works warrant higher weighting for theoretical grounding;
  derivative works are more useful for methodological comparison.
- **Author authority**: What is the h-index of the first or corresponding author in the relevant
  field? This is secondary but can signal whether the work comes from an established research
  program. Avoid over-reliance — h-index conflates career length with productivity.
- **Self-citation rate**: High self-citation (>30% of the paper's citation list drawn from the
  same author group) can signal insularity; check whether the theoretical scope is artificially
  narrowed.

**Score anchor**: High citation count with sustained velocity and seminal status = high; moderate
citation but recently published in strong venue = moderate; low citation in weak venue = low.

---

### Dimension 3 — Methodological Rigor

This dimension is discipline-sensitive. The goal is not to prefer quantitative over qualitative
methods, but to assess whether the chosen method is appropriate, transparently reported, and
executed soundly. Key sub-criteria:

**For empirical quantitative studies**:
- Is the research design appropriate to the stated question (experimental, quasi-experimental,
  observational, corpus-based, computational)?
- Is the sample size justified and adequate for the inferential claims made?
- Are statistical methods appropriate and correctly applied (parametric/non-parametric alignment
  with data distribution, multiple comparison correction, effect size reporting)?
- Are operationalizations of constructs valid and reliably measured? Is inter-rater reliability
  reported where applicable?
- Are potential confounds acknowledged and, where possible, controlled?

**For qualitative and interpretive studies**:
- Is the interpretive framework explicitly stated and consistently applied?
- Is the data selection process transparent (corpus construction, archival selection, case
  selection rationale)?
- Are claims constrained to what the data supports, or does the interpretation overreach?
- Is positionality addressed where relevant?

**For theoretical / conceptual papers**:
- Is the theoretical contribution clearly delimited (what claim is being made and against which
  alternatives)?
- Is the argument logically valid — do conclusions follow from premises?
- Are key distinctions drawn with sufficient precision to be testable or generative?
- Is the theoretical scope bounded, or does the paper drift into unfalsifiable generalization?

**For reviews and meta-analyses**:
- Is the search strategy reproducible (databases, search strings, date ranges)?
- Are inclusion/exclusion criteria explicit and consistently applied?
- Is the quality assessment of included studies reported (e.g., AMSTAR, CASP-equivalent, or
  domain-appropriate tool)?
- In meta-analysis: are heterogeneity, publication bias, and effect-size pooling method addressed?

**Score anchor**: Transparent, appropriate, and well-executed method = high; minor gaps = moderate;
design fundamentally mismatched to claims, or operationalization untraceable = low.

---

### Dimension 4 — Theoretical and Argumentative Contribution

Assess the intellectual substance of the work's claims:

- **Novelty**: Does the paper offer a new theoretical construct, an empirical finding that revises
  prior understanding, a methodological advancement, or a synthesis that reframes an existing debate?
  Or does it merely apply established frameworks to a new dataset without generative insight?
- **Clarity of contribution**: Is the main claim stated explicitly enough to be evaluated, cited,
  and built upon? A paper whose contribution cannot be paraphrased in one sentence is difficult to
  use as evidence.
- **Scope calibration**: Does the paper make claims proportionate to its evidence? Overclaiming
  (e.g., sweeping generalizations from a small sample) and underclaiming (excessive hedging that
  neutralizes the contribution) are both deficiencies.
- **Engagement with alternatives**: Does the paper acknowledge competing explanations or frameworks
  and explain why its position is preferred? Papers that ignore prior contradictory evidence are
  weaker as citation sources.

---

### Dimension 5 — Relevance and Fit to the Research Context

This dimension is relative to the user's stated purpose:

- **Topical alignment**: How directly does the paper address the research question or phenomenon
  at issue? A highly authoritative paper on a tangential topic is less useful than a moderately
  authoritative paper at the core.
- **Temporal fit**: Is the paper sufficiently recent for the claim it is being used to support?
  Seminal theoretical texts retain relevance indefinitely; empirical statistics, technology
  descriptions, and policy analyses have shelf lives.
- **Disciplinary register**: Does the paper's framing, vocabulary, and methodological assumptions
  align with the disciplinary conventions of the target manuscript? Importing concepts from a
  different discipline without translation can introduce terminological instability.
- **Citation function**: Identify the intended role of this source — background context, theoretical
  anchor, empirical evidence, methodological precedent, or counterposition. Different citation
  functions require different levels of authority.

---

### Dimension 6 — Reference Integrity and Scholarly Positioning

Assess the quality of the paper's own scholarship, which reflects on its trustworthiness as a
secondary source:

- **Citation accuracy and relevance**: Does the paper cite sources that actually support the
  claims they are attached to? Misattributed citations — claims attached to papers that do not
  contain the attributed finding — are a reliability flag.
- **Adequacy of literature coverage**: Does the paper engage with the core literature in its
  field, or does it omit major prior work (which may signal advocacy rather than scholarship)?
- **Balance of primary sources**: Overreliance on grey literature, secondary sources, or
  self-citation weakens scholarly standing.
- **Interpretation fairness**: Where prior work is contested, does the paper represent opposing
  positions accurately, or does it construct strawmen?

---

## Synthesizing the Assessment

After evaluating the applicable dimensions, produce a synthesized judgment that:

1. States a composite quality tier — **High**, **Moderate**, **Limited**, or **Unsuitable** — with
   a one-sentence rationale that names the decisive factors. Do not average mechanically; weigh
   dimensions according to the intended citation function and the user's research context.

2. Identifies the **strongest dimension** (what makes this paper worth considering at all) and the
   **most critical limitation** (the main reason for caution or exclusion).

3. Gives a **recommended citation role** if the source is not outright unsuitable: e.g., "suitable
   as a methodological precedent but not as primary empirical evidence for X"; "appropriate for
   theoretical framing given its seminal status, though the empirical data is dated."

4. If the source is borderline, offer a **conditional use note**: what additional verification or
   qualification would be needed to justify inclusion.

---

## Calibration Notes

- Do not penalize a source for being qualitative, theoretical, or non-experimental unless the
  claimed citation function explicitly requires quantitative evidence.
- Do not penalize humanities monographs for low citation counts relative to STEM benchmarks.
- Open access status is not a deficiency. Evaluate the venue's editorial practices, not its
  funding model. A diamond OA journal with strong indexing and genuine peer review outranks a
  subscription journal with lax standards.
- A paper published in a journal with some predatory-adjacent characteristics is not automatically
  disqualified. If the paper itself presents verifiable data, a coherent method, and claims
  proportionate to evidence, it retains evidential value for the right citation function. The
  concern shifts from "exclude" to "use with explicit venue caveat."
- Preprints (arXiv, SSRN, PsyArXiv) require explicit flagging: note peer-review status, whether
  a published version exists, and whether the field conventionally accepts preprint citation.
- A paper from a prestigious venue with weak argumentation is not automatically high-quality.
  Venue authority is one dimension, not a proxy for all dimensions.
- In auto mode, only surface a quality concern to the user when it materially affects whether
  and how the source should be cited. Routine quality metadata (e.g., confirmed Q1 indexing,
  strong citation record) need not be narrated — it is already encoded in the decision to
  recommend the source.

---

## Output Format

Write the assessment as connected prose, not a bulleted scorecard. Group related observations,
lead with the most evaluatively significant finding, and end with the composite judgment and
recommended use. Length should match the complexity of the evaluation: a clearly strong or clearly
weak source may need only two paragraphs; a borderline case with mixed signals warrants more.
Use the dimension names as conceptual anchors in the prose, but do not treat them as mandatory
section headers.
