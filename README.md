# Medical Diagnostic Workflow

An AI-powered iterative medical diagnostic system built on [Claude Code](https://claude.ai/claude-code). It uses multi-model convergence — identical prompts sent to three different LLMs — to produce validated differential diagnoses and personalized treatment protocols for any medical condition.

## What This Is

A prompt architecture that turns Claude Code into a medical diagnostic pipeline. No `main.py`, no build step. The engine is a set of structured prompts, a diagnostic template, and orchestration instructions that Claude Code follows to run a formal multi-step workflow.

**Key design decisions:**
- **Two-round iterative diagnosis**: Initial differential, then discriminating questions to the patient, then a fresh independent analysis incorporating the answers
- **Anti-anchoring**: Round 2 models never see Round 1 conclusions. Independent convergence is the validation signal.
- **Tri-model convergence**: Same prompt to gpt-5.3-codex + gpt-5.4 + gemini-3.1-pro-preview. Agreement across different model architectures (especially cross-provider) is a much stronger signal than any single model's confidence.
- **Human-in-the-loop**: The workflow pauses after Round 1 to ask the patient discriminating questions. Patient answers become new clinical data for Round 2.
- **Condition-adaptive output**: The final guide's structure matches the condition type — rehab program, medication framework, monitoring protocol, lifestyle plan, or referral pathway.

## How It Works

```
User describes symptoms
        |
        v
Pre-flight: Orchestrator checks for sufficient clinical detail
        |  (asks clarifying questions if needed)
        v
Step 1: Tri-model initial diagnostic
        |  (3 independent differential diagnoses)
        v
Step 2: Convergence analysis + discriminating questions
        |  (Claude merges findings, identifies key questions)
        |
        +--→ RED FLAG? → Emergency early exit (seek professional care)
        |
        v
  PAUSE — Patient answers questions
        |
        v
Step 3: Tri-model validated diagnostic (anti-anchored)
        |  (fresh analysis with patient answers, NO Round 1 conclusions)
        v
Step 4: Tri-model protocol generation
        |  (treatment/management plan from validated diagnosis)
        v
Step 5: Final synthesis
        |  (merge 6 model outputs into one actionable guide)
        v
Output: Comprehensive diagnostic + treatment guide
```

### What "Anti-Anchoring" Means

In Round 2 (Step 3), the models receive the original clinical data plus the patient's new answers, but they do **not** see what the Round 1 models concluded. This forces each model to reason independently from raw data. When three models independently reach the same diagnosis without seeing each other's prior work, that's strong validation.

### What "Convergence" Means

| Signal | Meaning |
|--------|---------|
| All 3 models agree (same top diagnosis, similar probabilities) | Very high confidence |
| 2 agree, 1 differs | High confidence in majority; investigate the outlier |
| All 3 diverge | Genuine diagnostic uncertainty — present all perspectives |
| Cross-provider agreement (Codex + Gemini) | Stronger signal than same-provider agreement |

## Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed and authenticated
- [Codex CLI](https://github.com/openai/codex) installed and authenticated
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) installed and authenticated
- All three CLIs must be runnable from the same machine

## Setup

1. Clone this repo
2. Install [Claude Code](https://claude.ai/claude-code), [Codex CLI](https://github.com/openai/codex), and [Gemini CLI](https://github.com/google-gemini/gemini-cli)
3. (Optional) Copy the medical history template:
   ```bash
   cp context/medical-history.example.md context/medical-history.md
   ```
   Fill in your medical history. This file is gitignored — your data stays local. The workflow runs fine without it, but having medical context improves diagnostic accuracy.

## Usage

Open Claude Code in this directory and describe your symptoms:

```
"I've had recurring pain in my right knee for 3 weeks, worse going downstairs,
no swelling, started after increasing my running mileage"
```

The orchestrator will check if you've provided enough clinical detail. If not, it asks clarifying questions about:
- Location, character, and severity
- Timeline (onset, duration, progression)
- Aggravating and relieving factors
- Relevant medical history
- Any self-treatment attempted

Once it has enough detail, it runs the 5-step pipeline automatically, pausing only at Step 2 to ask discriminating questions.

### Condition Types

The workflow handles any medical condition. The output structure adapts:

| Condition Type | Output Focus |
|---------------|-------------|
| Musculoskeletal/rehab | Phased exercise program, pain monitoring, loading progressions, return-to-activity |
| Medication-related | Information framework for prescriber discussion, monitoring parameters, interactions |
| Chronic monitoring | Tracking metrics, trigger thresholds, escalation pathways, review schedule |
| Lifestyle modification | Behavioral targets, habit formation, progression criteria, relapse prevention |
| Acute condition | Immediate management, warning signs, timeline, escalation criteria |
| Referral pathway | Specialist routing, test requests, preparation checklist |

## Directory Structure

```
CLAUDE.md                              # Orchestrator instructions (domain-specific)
workflow.md                            # Step definitions with YAML frontmatter
reference/
  diagnostic-prompt-template.md        # Fillable diagnostic prompt with {{PLACEHOLDERS}}
  prompting-guide.md                   # Best practices for medical diagnostic prompting
context/
  medical-history.md                   # Your medical history (gitignored)
  medical-history.example.md           # Template
outputs/
  runs/                                # Run directories (gitignored)
  finals/                              # Final guides (gitignored)
  run-log.jsonl                        # Append-only run history (gitignored)
```

### Output Files (Per Run)

Each run creates a timestamped directory under `outputs/runs/`:

```
outputs/runs/YYYYMMDD_HHMMSS_condition-name/
├── manifest.json                      # Execution manifest (steps, status, timing)
├── step-1/                            # Tri-model initial diagnostics
│   ├── response-5.3-codex.md
│   ├── response-5.4.md
│   └── response-gemini-3.1-pro.md
├── step-2/                            # Convergence analysis + patient Q&A
│   ├── analysis-and-questions.md
│   └── patient-answers.md
├── step-3/                            # Tri-model validated diagnostics
├── step-4/                            # Tri-model treatment protocols
└── step-5/
    └── final-guide.md                 # The deliverable
```

Final guides are also copied to `outputs/finals/` for easy access.

## The Diagnostic Prompt Template

The core of the system is `reference/diagnostic-prompt-template.md` — a structured clinical prompt with placeholders:

- `{{PATIENT_DEMOGRAPHICS}}` — age, sex, activity level
- `{{CHIEF_COMPLAINT}}` — primary symptom
- `{{HISTORY_OF_PRESENT_ILLNESS}}` — onset, duration, progression
- `{{AGGRAVATING_FACTORS}}` / `{{RELIEVING_FACTORS}}`
- `{{PERTINENT_NEGATIVES}}` — explicitly absent symptoms (diagnostic data, not omission)
- `{{PRIOR_TREATMENT}}` — what's been tried
- `{{MEDICAL_HISTORY}}` — prior conditions, medications, allergies
- `{{ADDITIONAL_PATIENT_ANSWERS}}` — populated in Round 2 only

The template requires models to produce:
- Ranked differential with numeric probability ranges
- Bidirectional evidence (for AND against each diagnosis)
- Differentials grouped by mechanism
- Discriminating features for top candidates
- Base-rate reasoning
- Red flags with specific criteria

## Customization

### Adapting the Template

Edit `reference/diagnostic-prompt-template.md` to add fields relevant to your use case. The placeholder syntax (`{{NAME}}`) is what the orchestrator looks for when filling the template.

### Changing Models

Edit the frontmatter in `workflow.md`:

```yaml
default_codex_models: [gpt-5.3-codex, gpt-5.4]
default_gemini_model: gemini-3.1-pro-preview
```

### Updating the Prompting Guide

`reference/prompting-guide.md` documents the rationale behind the template design. Update it when models change significantly or when the template proves inadequate for a class of conditions.

## Privacy

**What stays on your machine:**
- `context/medical-history.md` (your medical history) is gitignored
- Workflow outputs (differential diagnoses, treatment protocols, patient answers) are gitignored
- No patient data exists in any tracked file — tracked files contain only the engine (prompts, templates, orchestration logic)

**What leaves your machine:**
- During each run, your clinical details are sent to three external model providers (OpenAI Codex, Google Gemini) as part of the diagnostic prompts. This is inherent to how the workflow operates — the models need your symptoms to produce diagnoses. Review each provider's data handling policies if this is a concern.

## Limitations

- This is not a substitute for professional medical care. It produces structured analysis to help technically literate patients have better-informed conversations with their providers.
- Output quality depends on the completeness of the clinical description you provide. The pre-flight intake helps, but garbage in = garbage out.
- Model medical knowledge has a training cutoff. Cross-model convergence partially mitigates individual model blind spots, but all models share some common training biases.
- The workflow requires three different CLI tools (Claude Code, Codex CLI, Gemini CLI) with active subscriptions/authentication.

## License

MIT
