# Medical Diagnostic Prompting Guide

Best practices for prompting LLMs for clinical differential diagnosis. This document is the output of one-time research — it informs the diagnostic prompt template and should be updated when models change significantly.

Last updated: 2026-02-08

## Prompt Structure for Diagnostic Reasoning

### Front-load clinical data

Place all clinical facts before any instructions. Models weight early tokens more heavily in reasoning chains. Order:

1. **Demographics and baseline** — age, sex, activity level, relevant comorbidities
2. **Chief complaint** — the primary symptom in one sentence
3. **History of present illness** — onset, duration, frequency, progression, character, severity, location
4. **Aggravating and relieving factors** — what makes it worse/better
5. **Pertinent negatives** — explicitly state absent symptoms (absence is diagnostic data; omission is ambiguous)
6. **Prior treatment and response** — what's been tried, what worked/didn't
7. **Relevant medical history** — prior conditions, surgeries, medications, allergies, family history

### Explicit negatives over omission

"No fever, no swelling, no numbness" is far more useful than simply not mentioning these. Models cannot distinguish "not asked" from "not present" when symptoms are omitted. Always include pertinent negatives for the symptom cluster.

## Constraining Against Generic Output

LLMs default to hedge-heavy, disclaimer-laden medical responses. Effective constraints:

- **Require probability ranges** — "assign a probability range (e.g., 40-60%) to each differential" forces commitment over hedging
- **Require evidence for AND against** — bidirectional evidence prevents anchoring on a single diagnosis
- **Specify output format** — a structured table (Diagnosis | Probability | Evidence For | Evidence Against) constrains against narrative wandering
- **Frame the audience** — "technically literate patient who wants actionable analysis" signals to skip boilerplate disclaimers and generic "see a doctor" advice
- **Ban vague qualifiers** — "Do not use 'possibly', 'might', or 'could' without an accompanying probability estimate"

## Eliciting Probability-Weighted Differentials

- Request a **ranked differential** with explicit probability ranges, not just a list
- Ask for **calibrated confidence** — "If you listed 10 conditions at 30-50% probability, roughly 3-5 should be correct"
- Require **discriminating features** — for each differential, what single finding would most raise or lower its probability
- Request **clustering** — group differentials by mechanism (structural, inflammatory, neurological, etc.) to reveal blind spots

## Separating Diagnostic vs. Protocol Prompting

These are fundamentally different cognitive modes:

| Diagnostic Mode | Protocol Mode |
|----------------|---------------|
| Analytical, open-ended | Prescriptive, structured |
| Explores possibilities | Commits to a plan |
| Values uncertainty | Values specificity |
| Weighted probabilities | Concrete parameters |
| "What could this be?" | "What should we do?" |

Never combine these in a single prompt. Diagnostic prompts should complete before protocol prompts begin. Mixing them causes the model to prematurely narrow toward treatable conditions rather than the most likely ones.

## Iterative Diagnostic Refinement

The highest-value pattern for LLM-assisted diagnosis:

1. **Round 1**: Broad diagnostic prompt with all available clinical data → produces initial differential
2. **Identify discriminating questions**: What patient-reportable information would most shift the differential? Focus on questions that distinguish between the top 2-3 candidates.
3. **Collect patient answers**: These answers are new clinical data
4. **Round 2 (anti-anchored)**: Fresh diagnostic prompt incorporating ALL clinical data (original + new answers) but WITHOUT Round 1 conclusions. The model must reason independently from raw data.
5. **Convergence check**: Agreement between Round 1 and Round 2 (especially across different models) = high confidence. Disagreement = genuine uncertainty worth flagging.

Anti-anchoring is critical. If Round 2 sees Round 1's differential, it will confirm rather than independently evaluate. The independent fresh analysis is the validation mechanism.

## Multi-Model Convergence for Diagnosis

Running identical prompts on different model architectures extracts signal from noise:

- **Convergence** (same top diagnosis, similar probabilities): high confidence — different reasoning processes reached the same conclusion
- **Divergence** (different top diagnosis or significantly different weighting): genuine diagnostic uncertainty — present all perspectives
- **Partial convergence** (same top 3, different ordering): moderate confidence — the differential is solid but the ranking is uncertain

Cherry-pick the strongest elements from each model's output when synthesizing. One model may identify a differential the other missed; one may provide better evidence reasoning.

## Known Pitfalls

- **Anchoring on dramatic diagnoses**: Models over-weight rare serious conditions. Counterbalance by requiring base-rate reasoning.
- **Recency bias from training data**: Models may over-represent conditions prominent in recent medical literature. Cross-model comparison partially mitigates this.
- **Confirmation bias in iterative rounds**: Anti-anchoring (excluding prior conclusions) is the primary defense.
- **Generic treatment recommendations**: Protocol prompts must demand concrete parameters (doses, reps, durations, thresholds) — not "consider physical therapy."
