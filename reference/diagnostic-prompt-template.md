# Diagnostic Prompt Template

This is the reusable diagnostic prompt. The orchestrator fills in the placeholders and sends it identically to all three models (gpt-5.3-codex, gpt-5.4, gemini-3.1-pro-preview). The same filled template is reused in the validated diagnostic round (with patient answers appended).

---

## Clinical Presentation

**Patient**: {{PATIENT_DEMOGRAPHICS}}
<!-- Age, sex, activity level, occupation, relevant lifestyle factors -->

**Chief Complaint**: {{CHIEF_COMPLAINT}}
<!-- Primary symptom in one sentence -->

**History of Present Illness**:
{{HISTORY_OF_PRESENT_ILLNESS}}
<!-- Onset, duration, frequency, progression, character, severity, location.
     Include: when it started, how it has changed, what it feels like,
     how bad it is (scale if applicable), exact anatomical location. -->

**Aggravating Factors**: {{AGGRAVATING_FACTORS}}
<!-- What makes it worse — specific activities, positions, times of day -->

**Relieving Factors**: {{RELIEVING_FACTORS}}
<!-- What makes it better — rest, ice, medication, position changes -->

**Pertinent Negatives**: {{PERTINENT_NEGATIVES}}
<!-- Symptoms explicitly ABSENT — this is diagnostic data.
     e.g., "No fever, no swelling, no numbness/tingling, no locking/catching,
     no history of trauma, no night pain, no weight loss" -->

**Prior Treatment and Response**: {{PRIOR_TREATMENT}}
<!-- What has been tried (self-treatment, OTC meds, PT, etc.) and the result -->

**Relevant Medical History**: {{MEDICAL_HISTORY}}
<!-- Prior conditions, surgeries, current medications, allergies, family history.
     Include anything from context/medical-history.md that may be relevant. -->

{{ADDITIONAL_PATIENT_ANSWERS}}
<!-- ONLY POPULATED IN ROUND 2: Patient's answers to discriminating questions
     from the convergence analysis step. Left empty for Round 1. -->

---

## Diagnostic Task

Analyze the clinical presentation above and produce a differential diagnosis.

### Requirements

1. **Ranked differential diagnosis table** with columns:
   | Diagnosis | Probability Range | Evidence For | Evidence Against |

2. **Probability ranges must be numeric** (e.g., 35-50%). Assign ranges that reflect genuine calibrated confidence. If you listed 10 conditions at 30-50%, roughly 3-5 should turn out to be correct.

3. **Evidence must be bidirectional** — for each differential, cite specific findings from the clinical presentation that support AND argue against it.

4. **Group differentials by mechanism** (structural, inflammatory, neurological, vascular, infectious, neoplastic, etc.) to ensure coverage across categories.

5. **For each of the top 3 differentials**, identify the single most discriminating feature — the one finding or test result that would most shift its probability up or down.

6. **Include base-rate reasoning** — note if a condition is common or rare in this demographic. Do not over-weight dramatic/rare diagnoses without strong supporting evidence.

7. **If applicable**, suggest specific self-assessment tests or observations the patient could perform at home to help discriminate between top differentials (e.g., specific physical exam maneuvers, symptom tracking, positional tests). Skip this section if not relevant to the condition type.

8. **Red flags**: Identify any findings that warrant urgent professional evaluation, with specific criteria for when to seek immediate care.

### Output Constraints

- Do not hedge with vague qualifiers. Every diagnostic claim must have an accompanying probability estimate.
- Do not include boilerplate disclaimers about seeing a doctor. The audience is a technically literate patient who wants actionable analysis.
- Do not recommend diagnostic tests (imaging, labs) without explaining what each test would confirm or rule out and why it matters for the differential.
- Present genuine uncertainty honestly — if the data is insufficient to distinguish between two diagnoses, say so with the specific information that would resolve it.
