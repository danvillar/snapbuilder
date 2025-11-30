# SnapBuilder Spec v1

## 1. Purpose

SnapBuilder is an adaptive learning engine that breaks down real-world competencies into:

- **Snaps** (competencies)
- **SnapChunks** (sub-skills)
- **NanoLoops** (atomic drills)
- **Permutations** (scenario variations, each with its own NanoLoops)

This spec defines the core data model and terminology for the SnapBuilder MVP.

---

## 2. Core Entities

### 2.1 Snap

**Definition:** A single, field-relevant competency (e.g., “Explain the purpose of blowdown in a boiler system”).

**Key fields:**
- `snap_id` (string; hierarchical, e.g. `3.2.2.3.P1.S01`)
- `title` (string)
- `description` (string; what the learner can do)
- `chapter_ref` (string; e.g. `"3.2.2.3"`)
- `source_lines` (string or array; AWT/manual line refs)
- `tags` (string[]; e.g. `["boiler", "blowdown", "cycles"]`)
- `chunks` (SnapChunk[])

---

### 2.2 SnapChunk

**Definition:** A sub-skill or lens on the Snap (e.g., conceptual definition, calculation, scenario, integration).

**Key fields:**
- `chunk_id` (string; unique within Snap)
- `snap_id` (string; FK to Snap)
- `chunk_type` (enum; see below)
- `title` (string)
- `instructions` (string; for learner)
- `source_lines` (string or array)
- `nano_loops` (NanoLoop[])
- `permutations` (Permutation[])

**Allowed `chunk_type` values:**
- `ConceptIntro`
- `ScenarioClassify`
- `QuickCalc`
- `FieldDecision`
- `TroubleshootCue`
- `DiagramInterpretation`
- `TableExtraction`
- `RealWorldConnection`
- `MemoryDrill`
- `IntegrationSynthesis`   ← fine-tuning #1
- `MicroCase`              ← fine-tuning #5

---

### 2.3 NanoLoop

**Definition:** The smallest interactive drill; one prompt, one learner response, one evaluation loop.

**Key fields:**
- `nano_id` (string; unique within chunk)
- `chunk_id` (string; FK)
- `prompt` (string)
- `nano_type` (enum; e.g. `"Core" | "WhyItMatters" | "ReverseLoop"`)
- `expected_answer` (ExpectedAnswerModel)
- `difficulty` (int; 1–5)
- `order` (int; sequencing within chunk)
- `metadata` (JSON; optional, e.g., hints, UI preferences)

**Special NanoLoop “families”:**
- `WhyItMatters`     ← fine-tuning #2
- `ReverseLoop`      ← fine-tuning #3

These are just values of `nano_type` with specific instructional intent.

---

### 2.4 Permutation

**Definition:** A parameterized scenario variant of a SnapChunk, with its own NanoLoops.

**Key fields:**
- `perm_id` (string)
- `chunk_id` (string; FK)
- `label` (string; e.g., `"LP boiler, 15 psig, low condensate"`)
- `parameters` (JSON; e.g., `{ "pressure": "LP", "cond_return_pct": 30 }`)
- `nano_loops` (NanoLoop[])  // NanoLoops adapted to this scenario

Permutations support **multi-step scenario reasoning** (fine-tuning #4).

---

### 2.5 ExpectedAnswerModel (EAM)

**Definition:** The semantic rubric for evaluating open-ended answers.

**Key fields:**
- `core_concepts` (CoreConcept[])
- `optional_concepts` (CoreConcept[])
- `misconceptions` (Misconception[])
- `min_score_to_pass` (float; 0–1)
- `example_good_answers` (string[])
- `example_borderline_answers` (string[])
- `example_bad_answers` (string[])

#### CoreConcept
- `id` (string)
- `description` (string)
- `weight` (float; 0–1)

#### Misconception
- `id` (string)
- `description` (string)
- `severity` (int; 1–5)

The evaluator uses this structure to decide pass/partial/fail and drive adaptation.

---

## 3. Evaluation & Adaptation

### 3.1 EvaluationResult

**Definition:** Output from SnapEvaluator for a single NanoLoop attempt.

Fields:
- `nano_id`
- `score` (0–1)
- `status` (`"pass" | "partial" | "fail"`)
- `hit_concepts` (string[] core_concept IDs)
- `missing_concepts` (string[])
- `misconceptions_detected` (string[] misconception IDs)
- `feedback` (string; learner-facing)
- `attempt_number` (int)
- `timestamp`

### 3.2 Adaptation Logic (MVP)

- If `status = "pass"` → next NanoLoop (or next Chunk on completion)
- If `status = "partial"`:
  - show hint or SnapWisdom snippet
  - optionally re-ask or downgrade difficulty
- If `status = "fail"`:
  - show easier NanoLoop (simpler wording / fewer required concepts)
  - or switch to a Permutation that isolates the missing concept

---

## 4. SnapID Convention

**Format:**  
`CH.SECTION.SUBSECTION.PARAGRAPH.SNAPINDEX`

Examples:
- `3.2.2.3.P1.S01`  →  Chapter 3, section 2.2.3, paragraph 1, Snap 1
- `3.2.2.1.P2.S01`  →  Makeup water, paragraph 2, Snap 1
- `3.2.2.3.P3.S01`  →  Blowdown, paragraph 3, Snap 1

This gives traceability to the source manual and exam mapping.

---

## 5. Chunk Types by Intent

- **ConceptIntro** – core definition and principles  
- **ScenarioClassify** – classify equipment/conditions (e.g., LP vs MP vs HP)  
- **QuickCalc** – calculations (cycles, blowdown rate, etc.)  
- **FieldDecision** – “what would you do?” in a given situation  
- **TroubleshootCue** – “what does this symptom imply?”  
- **DiagramInterpretation** – read and explain a diagram  
- **TableExtraction** – read and extract from tables / steam charts  
- **RealWorldConnection** – link theory to plant reality  
- **MemoryDrill** – rapid recall loops  
- **IntegrationSynthesis** – combine 2–4 concepts in an explanation  
- **MicroCase** – mini-scenario (multi-step, exam-style reasoning)

---

## 6. NanoLoop Types

- `Core` – main concept checks  
- `WhyItMatters` – consequence/relevance questions  
- `ReverseLoop` – symptoms → causes → impacts  
- `CheckCalc` – numeric answer with tolerance  
- `CheckChoice` – MCQ / structured where needed (MVP can skip this)

---

## 7. Example Flow (Makeup → Feedwater → Blowdown)

1. Snap: “Describe the function of makeup water”  
2. Snap: “Describe the function of feedwater”  
3. Snap: “Describe the purpose of blowdown”  
4. Snap: “Explain relationship between feedwater rate & blowdown”  
5. Snap: “Why minimize makeup and control blowdown: integration”

Each populated with SnapChunks, NanoLoops, and EAMs per this spec.
