---
name: medical-diagnostic
description: Iterative multi-model medical diagnostic and treatment protocol for any condition
schedule: null
human_in_loop: when_needed
default_codex_models: [gpt-5.3-codex, gpt-5.4]
default_gemini_model: gemini-3.1-pro-preview
---

# Medical Diagnostic & Treatment Protocol

Iterative diagnostic workflow for any medical condition. Uses tri-model convergence (two Codex models + Gemini 3.1 Pro) across two rounds (with human input between them) to produce a validated diagnosis, then generates a condition-appropriate treatment/management protocol.

The output adapts to the condition: rehab program, medication management plan, monitoring protocol, lifestyle modification plan, referral pathway, or combination.

## Reference Documents

The prompting strategy and diagnostic prompt template are pre-built and stored in `reference/`:

- `reference/prompting-guide.md` — Best practices for medical diagnostic prompting with LLMs. Documents the rationale behind the template design. Update when models change significantly.
- `reference/diagnostic-prompt-template.md` — Fillable diagnostic prompt template with placeholders. The orchestrator populates this with patient-specific data at runtime.

These were developed once via research and iteration. They are NOT re-derived each run.

## Inputs
- Symptom description and clinical details (provided by user at runtime)
- Any known medical history from `context/medical-history.md` (optional, gitignored)

## Pre-flight: Clinical Intake

Before starting Step 1, the orchestrator checks whether the user's trigger provides enough clinical detail to fill the diagnostic prompt template. If the description is minimal (e.g., "recurring headaches"), the orchestrator asks clarifying questions BEFORE entering the workflow:

- Location, character, and severity of symptoms
- Timeline (onset, duration, frequency, progression)
- Aggravating and relieving factors
- Relevant medical history not already in `context/medical-history.md`
- Any self-treatment attempted and its effects

This is NOT a formal workflow step — it's an orchestrator pre-check. Once sufficient detail exists, proceed to Step 1.

## Steps

### Step 1: Initial Diagnostic
- agent: codex
- parallel_group: null
- tri_model: true
- depends_on: []
- output: step-1/
- human_in_loop: false

The orchestrator fills `reference/diagnostic-prompt-template.md` with the patient's clinical details (from the intake and `context/medical-history.md` if it exists), leaving the `{{ADDITIONAL_PATIENT_ANSWERS}}` section empty for this first round. The filled template is sent identically to all three models (gpt-5.3-codex, gpt-5.4, gemini-3.1-pro-preview).

### Step 2: Convergence Analysis & Discriminating Questions
- agent: claude
- parallel_group: null
- tri_model: false
- depends_on: [1]
- output: step-2/
- human_in_loop: true

This step produces two artifacts:
- `step-2/analysis-and-questions.md` — the convergence analysis and discriminating questions (referenced via `{step-2-analysis}`)
- `step-2/patient-answers.md` — the patient's responses (referenced via `{step-2}` in downstream steps)

Analyze all three model outputs from Step 1 ({step-1}). Perform convergence analysis:

**Where all three models converge** (same diagnosis, similar probability ranges): flag as very high-confidence findings.
**Where two models converge but one diverges**: flag as high-confidence with the majority; investigate the outlier for unique insights.
**Where all three diverge** (different top diagnoses, different probability weighting, conflicting evidence assessment): these are the most valuable — they reveal genuine diagnostic uncertainty. Cross-provider divergence (Codex vs Gemini) is especially worth investigating.

**RED FLAG CHECK** (independent — do NOT rely solely on model identification): Review the original symptom description AND all three model outputs for any urgent/emergency criteria. Screen for: signs of stroke, cardiac event, sepsis, compartment syndrome, cauda equina, anaphylaxis, acute abdomen, pulmonary embolism, or any condition where delayed professional evaluation poses serious risk. If ANY red flags are present — whether the models flagged them or not — present these PROMINENTLY at the top before any questions. Advise the patient to seek immediate professional evaluation.

**EMERGENCY EARLY EXIT**: If red flags indicate the patient should seek immediate professional care, the orchestrator should: (1) present the red-flag findings prominently, (2) save the Step 2 analysis as the final output, (3) update the manifest status to `"completed_early_exit"`, (4) copy the analysis to `outputs/finals/` with a `-red-flag` suffix, and (5) halt the workflow. Do not proceed to Steps 3-5 for emergencies.

Then extract the **highest-leverage discriminating questions** — the patient answers that would most shift the differential. For each question:
- State the question in plain language
- Explain WHY this question matters (which diagnoses it distinguishes between)
- What each possible answer would suggest

Present these to the patient clearly. Include a summary of current diagnostic confidence so the patient understands where things stand.

Output format — the document should have two clearly separated sections:
1. **Analysis Summary**: convergence findings, red flag check, diagnostic confidence
2. **Questions for Patient**: numbered list of discriminating questions

PAUSE here and wait for the patient's answers before proceeding. The orchestrator saves the patient's response as `step-2/patient-answers.md` and that becomes the `{step-2}` reference for subsequent steps.

### Step 3: Validated Diagnostic
- agent: codex
- parallel_group: null
- tri_model: true
- depends_on: [2]
- output: step-3/
- anti_anchor: true
- human_in_loop: false

The orchestrator fills the same `reference/diagnostic-prompt-template.md` with the original patient clinical details AND populates the `{{ADDITIONAL_PATIENT_ANSWERS}}` section with the patient's answers from {step-2}. The filled template is sent identically to all three models.

ANTI-ANCHORING: This step deliberately does NOT reference Step 1's outputs. All three models must reach their own conclusions independently from the original clinical data plus the new patient answers. Unprompted convergence across all three models on this fresh analysis is the validation signal — especially cross-provider convergence between Codex and Gemini.

Produce a complete diagnostic assessment with:
- Updated differential diagnosis with probability ranges
- Working diagnosis with confidence level and calibrated uncertainty
- Remaining uncertainties and what would resolve them
- Red flags that require professional evaluation
- If models diverge significantly, present all perspectives with supporting evidence rather than forcing a single conclusion

### Step 4: Protocol Generation
- agent: codex
- parallel_group: null
- tri_model: true
- depends_on: [2, 3]
- output: step-4/
- human_in_loop: false

Using the validated diagnosis from {step-3}, the patient's own answers from {step-2}, and the patient's context from `context/medical-history.md` (if it exists), generate a treatment/management protocol.

IMPORTANT: Switch from diagnostic mode (analytical, open-ended, exploring possibilities) to protocol mode (rigid template, concrete parameters, actionable instructions).

The protocol structure should ADAPT to the condition type:
- **Musculoskeletal/rehab**: phased exercise program, pain monitoring, loading progressions, return-to-activity criteria
- **Medication-related**: information framework (NOT prescribing — present what to discuss with prescriber), monitoring parameters, interaction awareness, side effect management
- **Chronic condition monitoring**: tracking metrics, trigger thresholds, escalation pathways, periodic review schedule
- **Lifestyle modification**: specific behavioral targets, progression criteria, habit formation structure, relapse prevention
- **Acute condition**: immediate self-management, warning signs, timeline for resolution, when to escalate
- **Referral pathway**: what specialist, what to ask for, what tests to request, what to bring

Regardless of type, all protocols must include:
- Concrete parameters (numbers, not vague descriptions)
- Decision criteria for progression/regression/escalation
- Minimum effective dose option (for when life gets in the way)
- Clear red-line criteria for seeking professional help
- Monitoring approach with specific metrics and timepoints
- Personalization based on patient context (lifestyle, constraints, preferences from `context/medical-history.md`)

### Step 5: Final Synthesis
- agent: claude
- parallel_group: null
- tri_model: false
- depends_on: [2, 3, 4]
- output: step-5/final-guide.md
- human_in_loop: false

Synthesize the validated diagnostic outputs from {step-3} (all three model responses) and the protocol outputs from {step-4} (all three model responses) into one unified, actionable document. Also use the patient's own answers from {step-2} for personalization context and memory update proposals.

You have 6 model outputs plus patient answers to work with:
- Step 3 gpt-5.3-codex diagnostic
- Step 3 gpt-5.4 diagnostic
- Step 3 gemini-3.1-pro diagnostic
- Step 4 gpt-5.3-codex protocol
- Step 4 gpt-5.4 protocol
- Step 4 gemini-3.1-pro protocol

Apply convergence analysis across all six. Where all models agree, present with high confidence. Where the majority agree, present the majority view with the outlier's perspective noted. Where they diverge, investigate and either cherry-pick the better-supported element or present all perspectives with reasoning. Cross-provider agreement (Codex + Gemini) is a stronger signal than same-provider agreement alone.

Also reference the patient's context from `context/medical-history.md` (if it exists) to personalize the final output.

The final document should be:
- Self-contained (reader doesn't need the intermediate outputs)
- Structured with clear sections but flexible format depending on the condition
- Written for a technically literate patient who will act on it
- Actionable immediately — the patient should be able to start following it today
- Include a quick-reference section at the end

Additionally: review the diagnostic process for any medical history that was learned during this run (from patient answers in Step 2 or from the diagnosis itself). Propose specific additions to `context/medical-history.md` in a clearly marked "Suggested Medical History Updates" section at the end, using the format:
- Diagnosed with [condition] based on [evidence], [date]
- Reports [symptom/history detail] learned during diagnostic
- Currently managing with [treatment approach]

Only propose additions that are factual and verified through the diagnostic process — not speculative inferences.

## Final Output
A comprehensive actionable medical guide personalized to the patient's condition and context. Placed in `outputs/finals/` with a descriptive filename matching the condition.

## Runtime Artifacts (Orchestrator-Managed)

These are created by the orchestrator, not by the workflow steps themselves:

- **`outputs/runs/YYYYMMDD_HHMMSS_description/manifest.json`** — execution manifest tracking step status, timestamps, output paths, and convergence ratings
- **`outputs/run-log.jsonl`** — append-only log with one JSON line per completed run (timestamp, description, status, duration, output location)
- **`outputs/finals/`** — final guide copied here after successful completion for easy access

These follow the orchestrator's standard run-management protocol. The workflow steps produce their own outputs within the run directory; the orchestrator handles manifest tracking, final copies, and cleanup.
