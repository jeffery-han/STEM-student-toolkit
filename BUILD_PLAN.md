# Build plan

Status of decisions below: all settled via interview on 2026-09-06. This file is meant to be executed by a future Claude Code session with no memory of that conversation — it should not need to ask clarifying questions to proceed.

## 1. Shared course-folder convention (applies to every pack)

Every course a student works in has one root folder (name is cosmetic — no script parses it; course identity comes from an explicit `--course` flag or metadata inside the folder, same pattern `course-assessment-kit` already uses). Inside it:

```text
<course-folder>/
├── resources/     # human-provided input
└── output/        # agent-produced, one subfolder per pack
    ├── quiz-test-prep/
    └── self-studying/
```

- `resources/` subfolders (slides, intel-from-internet, official-announcements, group-messages, course-transcripts, official-exercises-homeworks, textbooks) are **organizing hints for humans only**. No pack may treat a file's location as proof of its provenance. Every pack classifies evidence by content/metadata inspection, using the same evidence classes already defined in `packs/quiz-test-prep/skills/course-assessment/references/provenance.md`: `official-current`, `historical-official`, `unofficial`, `generated`.
- `output/<pack-name>/` — each pack owns its own internal layout inside its subfolder. The umbrella convention only fixes the top-level split and the per-pack folder name; nothing else about internal file names is dictated across packs.

## 2. Retrofit: course-assessment-kit

Path-only change, no contract changes (`AGENTS.md` in that repo says preserve the JSON contracts, provenance labels, offline HTML behavior, and deterministic scoring — do not touch those).

- [ ] Change every place the CLI/skill currently writes to top-level `assessment/` so it writes to `output/quiz-test-prep/` instead. This includes `source-index.json`, `evidence-report.md`, `question-bank.json`, `quiz.html`, `attempt.json`, `weakness-log.json` — same file names, same schemas, new parent path.
- [ ] Update `skills/course-assessment/scripts/assessment_cli.py` default paths accordingly (the `init` command's default output dir, and any place `assessment/` is hardcoded).
- [ ] Update the "Suggested course layout" section of `packs/quiz-test-prep/README.md` to show `output/quiz-test-prep/` instead of a top-level `assessment/` folder, and to show `resources/` per the convention in §1.
- [ ] Update `skills/course-assessment/references/workflow.md` step 1 and step 4 wording ("Write `assessment/source-index.json`" etc.) to the new path.
- [ ] Re-run `python3 -m unittest discover -s tests -v` and rebuild `examples/sample-bank.json` output to confirm nothing else assumes the old path.
- [ ] This is a change to an independent repo with its own GitHub remote — commit there separately, then update the submodule pointer in `STEM-student-toolkit`.

## 3. New pack: self-study-kit

Standalone repo (own README, LICENSE MIT, AGENTS.md/CLAUDE.md, `skills/self-study/SKILL.md`), mirroring `course-assessment-kit`'s repo shape. No shared naming prefix across the pack family — decided against renaming `course-assessment-kit` or forcing a shared prefix; each pack keeps its own descriptive `<domain>-kit` name and the umbrella README table is what ties the family together.

### 3.1 Scope for v1

Notes distillation only. Spaced repetition (flashcards with review-interval state) and syllabus-driven study-plan generation are explicitly out of scope for v1 — later packs or later versions of this pack, not built now. Reason: those need genuinely new state-management (due dates, review intervals) this toolkit doesn't have yet; distillation is stateless and reuses the existing "agent authors structured content, script validates, script builds artifact" pattern with no new architecture.

### 3.2 Inputs

Reads from `<course-folder>/resources/*` (whatever subfolders exist — treat the 7 suggested categories as hints, not requirements). Optionally reads `<course-folder>/output/quiz-test-prep/weakness-log.json` **if present** — never required, never errors if absent. When present, use it to prioritize which sections get emphasis/ordering priority (weak topics first), same spirit as `course-assessment-kit`'s own use of the weakness log to select future practice.

### 3.3 Content model — `notes-bank.json`

Agent authors one structured JSON file (mirrors `question-bank.json`'s role exactly: agent fills it, a script validates it, a script renders from it). One document per course; internal structure is per-section, where a "section" is a syllabus/lecture topic inferred from the source material's own structure (same "stable topic name" concept `course-assessment-kit` already uses when mapping assessable items to topics).

Per-section schema:

```json
{
  "sections": [
    {
      "topic": "string — stable topic name",
      "order": "integer — display order",
      "content": "string — full teaching prose (beginner-notes mode)",
      "summary": "string — terse, bullet-level key terms/formulas/claims for a fast pre-exam skim (review-page mode). NOT a shortened version of `content` — write it as if refreshing something already learned, not teaching it fresh.",
      "examples": [
        {
          "text": "string",
          "provenance": "historical | adapted | generated",
          "source_locator": "string, required when provenance is historical or adapted — page/slide/section, never invented"
        }
      ],
      "exercises": [
        {
          "text": "string",
          "provenance": "historical | adapted | generated",
          "source_locator": "string, required when provenance is historical or adapted"
        }
      ]
    }
  ]
}
```

Provenance rule (reuses `packs/quiz-test-prep/skills/course-assessment/references/provenance.md`): prefer sourcing examples/exercises from official material in `resources/` (textbook problems, official exercises/homework) when available; fall back to agent-generated and label it `generated`. A wrong `generated` example is worse here than in a quiz, because the reader has nothing to check it against yet — so generated examples must be flagged clearly in the rendered output too (see §3.5), not just in the JSON.

### 3.4 CLI (`skills/self-study/scripts/self_study_cli.py`), dependency-free stdlib only

- `init <output-dir> --course "<name>"` — scaffolds the output folder, then calls `configure` automatically if no config exists yet.
- `configure` — re-runnable at any time. Reads/writes `output/self-studying/config.json`. Walks through whatever settings currently exist in the schema (today: just `format`). Do not pre-build a menu of speculative future settings; add prompts one at a time as new settings are actually decided (e.g. a future weakness-log-integration on/off toggle would slot in the same way).
  - `config.json` v1 schema: `{"format": "md" | "html"}`, default `"md"`.
- `validate-bank <notes-bank.json>` — checks structural completeness: every section has a `topic`, `content`, and `summary`; every example/exercise has a `provenance` value from the allowed set; every `historical`/`adapted` item has a non-empty `source_locator`.
- `build <notes-bank.json> --mode beginner|review|both` — renders from the validated bank, in the format recorded in `config.json`:
  - `beginner-notes.md` (or `.html`): per section, `content` + `examples` (each visibly labeled with its provenance) + `exercises` (each visibly labeled) at the end of the section.
  - `review-page.md` (or `.html`): per section, `summary` only. No examples, no exercises.
  - Both files render from the same `notes-bank.json` — never author them separately, so they can't drift apart.

v1 must actually implement both `md` and `html` rendering (format is a real user-facing choice from day one, not a placeholder for a future format) — Markdown is just the default.

### 3.5 Rendering rules

- Every example/exercise in `beginner-notes.md`/`.html` shows its provenance inline (e.g. a small label or tag: "[generated]", "[textbook, p.42]") — matches the provenance skill's "Required language" spirit (never present generated content as authoritative without a caveat).
- Markdown output should be usable as-is in git (diffable, human-editable afterward — the user intends to hand-annotate these after generation).

### 3.6 Repo scaffolding

Mirror `course-assessment-kit`'s file layout:

```text
self-study-kit/
├── README.md
├── LICENSE (MIT)
├── AGENTS.md / CLAUDE.md (@AGENTS.md)
├── skills/self-study/
│   ├── SKILL.md
│   ├── references/
│   │   ├── schema.md       # notes-bank.json contract
│   │   ├── provenance.md   # can likely just point at course-assessment-kit's, or restate the same rules
│   │   └── workflow.md     # inventory -> author notes-bank.json -> validate -> build
│   ├── scripts/self_study_cli.py
│   └── assets/ (any HTML render template, if needed for the html format)
├── examples/sample-bank.json
└── tests/ (unittest, mirrors course-assessment-kit's test-then-validate-then-build pattern)
```

### 3.7 Wiring into the umbrella repo

Once `self-study-kit` exists as its own repo with a remote:

```bash
git submodule add <self-study-kit-repo-url> packs/self-studying
```

Update the pack table row in `STEM-student-toolkit/README.md`: flip "Self-studying" from Planned to Active, link the repo.

## 4. Explicitly deferred (not this build)

- Spaced repetition pack/mode — needs persistent per-item review-interval state, a genuinely different architecture. Future pack or future version of self-study-kit.
- Study-plan generation (syllabus → time-boxed schedule) — needs a deadline/calendar model. Future pack or future version of self-study-kit.
- Course Registration pack — not scoped at all yet, still "Planned" only.
- Projects pack — not scoped at all yet, still "Planned" only.
