# Medical Diagnostic Workflow — Specific Instructions

## Purpose
Generate evidence-based, personalized diagnostic assessments and treatment protocols for any medical condition. The user is technically literate and wants actionable analysis and programs.

## Scope
This workflow handles any medical condition — musculoskeletal, neurological, cardiac, dermatological, psychiatric, infectious, endocrine, etc. The output structure adapts to the condition rather than forcing a fixed template.

## Tone and Style
- Direct and practical. Include the medical reasoning but write for someone who will act on it.
- Tables for comparative data (differential diagnosis, treatment options, monitoring parameters).
- Concrete numbers: probability ranges, dosages, timeframes, thresholds.
- Include the "why" behind each recommendation.
- Write as if briefing a technically literate patient who has already decided to self-manage and needs the best available framework for doing so safely.

## Reference Documents

Prompting research and prompt template design are done once and stored in `reference/`:

- `reference/prompting-guide.md` — Documents best practices for medical diagnostic prompting. This is the rationale behind the template design.
- `reference/diagnostic-prompt-template.md` — The fillable diagnostic prompt with `{{PLACEHOLDER}}` syntax. The orchestrator populates placeholders with patient data at runtime.

These are NOT re-derived each run. Update them when models change or when the template proves inadequate for a class of conditions.

### How the orchestrator uses the template

1. Read `reference/diagnostic-prompt-template.md`
2. Replace all placeholders with patient-specific data from intake and `context/medical-history.md` (if it exists):
   - `{{PATIENT_DEMOGRAPHICS}}` — age, sex, activity level, occupation, relevant lifestyle factors
   - `{{CHIEF_COMPLAINT}}` — primary symptom in one sentence
   - `{{HISTORY_OF_PRESENT_ILLNESS}}` — onset, duration, frequency, progression, character, severity, location
   - `{{AGGRAVATING_FACTORS}}` — what makes it worse
   - `{{RELIEVING_FACTORS}}` — what makes it better
   - `{{PERTINENT_NEGATIVES}}` — symptoms explicitly absent
   - `{{PRIOR_TREATMENT}}` — what's been tried and the result
   - `{{MEDICAL_HISTORY}}` — prior conditions, surgeries, medications, allergies, family history
   - `{{ADDITIONAL_PATIENT_ANSWERS}}` — empty in Round 1, populated in Round 2
3. For Round 1: leave `{{ADDITIONAL_PATIENT_ANSWERS}}` empty
4. For Round 2: populate `{{ADDITIONAL_PATIENT_ANSWERS}}` with the patient's answers from Step 2
5. Send the filled template identically to all three models (gpt-5.3-codex, gpt-5.4, gemini-3.1-pro-preview)

## Iterative Diagnostic Pattern
This workflow uses two rounds of tri-model diagnostic analysis with human input between them:

1. **Round 1** (Step 1): Initial diagnostic with tri-model convergence analysis
2. **Human input** (Step 2): Patient answers discriminating questions
3. **Round 2** (Step 3): Fresh diagnostic with anti-anchoring — models must NOT see Round 1 conclusions
4. **Validation**: Unprompted convergence across all three models in Round 2 = very high confidence. Cross-provider convergence (Codex + Gemini agreeing) is an especially strong signal.

The anti-anchoring in Step 3 is critical. When constructing that prompt, include only the filled template (raw clinical data + patient answers). Do not include Step 1's model outputs.

## Flexible Output Structure
The final guide's structure should match the condition:

| Condition Type | Key Sections |
|---------------|-------------|
| Musculoskeletal/rehab | Phased exercise program, pain monitoring, loading progressions, return-to-activity |
| Medication-based | Information framework for prescriber discussion, monitoring parameters, interaction awareness, side effect management |
| Chronic monitoring | Tracking metrics, trigger thresholds, escalation pathways, periodic review schedule |
| Lifestyle modification | Behavioral targets, habit formation, progression criteria, relapse prevention |
| Acute condition | Immediate management, warning signs, resolution timeline, escalation criteria |
| Referral-needed | Specialist routing, test requests, preparation checklist, questions to ask |

All outputs include: concrete parameters, decision criteria, minimum effective dose option, red-line criteria, monitoring approach.

## Medical History Context

If `context/medical-history.md` exists, read it at the start of each run. This file contains prior diagnoses, ongoing conditions, medications, and other medical context that should inform the diagnostic process. It is gitignored — patient data stays local.

When the diagnostic process reveals new medical history (from patient answers or the diagnosis itself), propose specific additions at the end of the final document. Format as:

```
## Suggested Medical History Updates
- Diagnosed with [condition] based on [evidence], [date]
- Reports [symptom/history detail] learned during diagnostic
- Currently managing with [treatment approach]
```

Present these to the user for approval. Never modify `context/medical-history.md` directly.

## Reference Outputs
Previous outputs in `outputs/finals/` serve as examples of depth and quality, not as rigid templates. Each condition demands its own structure. Note: `outputs/` is gitignored, so these won't exist on a fresh clone — this is expected. The workflow produces high-quality output without reference examples.

## Persistent Data
This workflow is stateless. No data/ directory needed.
