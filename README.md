# Literature Quality Evaluator
n[中文版](README_CN.md)

A skill for Claude that evaluates the authority, credibility, and scholarly value of academic literature sources across multiple dimensions. Designed for researchers working across disciplines — humanities, social sciences, STEM, and computational/interdisciplinary fields.

## What It Does

Given a paper, book chapter, conference proceeding, preprint, or monograph, this skill produces a synthesized quality assessment across six dimensions:

1. **Publication Source Authority** — venue indexing (WoS, Scopus), peer review rigor, predatory risk, discipline-calibrated expectations (e.g., monographs in humanities, top conferences in CS).
2. **Citation Impact and Field Influence** — raw citation count contextualized by year and field norms, citation velocity, seminal vs. derivative status, author authority.
3. **Methodological Rigor** — discipline-sensitive evaluation covering quantitative, qualitative, theoretical, and review/meta-analysis methodologies without privileging any paradigm.
4. **Theoretical and Argumentative Contribution** — novelty, clarity of contribution, scope calibration, engagement with competing frameworks.
5. **Relevance and Fit** — topical alignment, temporal fit, disciplinary register, and intended citation function relative to the researcher's project.
6. **Reference Integrity** — citation accuracy, literature coverage adequacy, source balance, and interpretive fairness within the evaluated work itself.

Each assessment concludes with a composite quality tier (High / Moderate / Limited / Unsuitable), the strongest dimension, the most critical limitation, and a recommended citation role.

## Operating Modes

- **Auto mode**: silently evaluates sources during literature search and citation recommendation tasks, surfacing only material caveats that affect usability.
- **Explicit mode**: produces full evaluative prose when the user directly asks "is this a good source?", "should I cite this?", or "rate this paper."

## Installation

Copy `SKILL.md` into your Claude skills directory, or install via the superpowers skill manager:

```
/skill install chpebo/literature-quality-evaluator
```

## Calibration

The skill avoids common evaluation biases: it does not penalize qualitative or theoretical work, does not treat open access as a deficiency, contextualizes citation counts by field norms, and evaluates predatory-adjacent venues on a per-paper basis rather than blanket exclusion. Preprints are flagged with peer-review status rather than automatically downgraded.

## License

MIT
