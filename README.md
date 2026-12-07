# Cohort Definition Evaluation Harness

# An evaluation harness for AI-generated cohort definitions. An LLM proposes cohort logic (inclusion/exclusion criteria, code sets, SQL) from a study prompt; this harness scores the proposal against a golden standard and reports where it hallucinates codes, misses exclusions, or invents implausible thresholds.

# What it evaluates

# Five core rubric dimensions (pass/fail each): population correctness, exclusion completeness, temporal logic, code logic, no hallucinated content. Later additions: completeness, ambiguity handling, unsupported assumptions, reproducibility/traceability.

# Planned structure

# `golden-set/` — versioned evaluation cases (synthetic healthcare examples only)

# `rubric.md` — anchored rubric with examples

# `harness/` — Python evaluation code (rules + LLM judge)

# `results/` — per-dimension results, judge-vs-human agreement, annotated failure cases

# Data and privacy

# All cases use synthetic or public healthcare examples only. No employer data, code, or proprietary code sets.

# Status

# In progress — started Dec 2026. Weeks 1–2: golden set, failure taxonomy, project brief. Target: publishable by Week 16, when the repo runs from documented instructions, the rubric is understandable without extra explanation, and results include failures and disagreements, not only successes.
