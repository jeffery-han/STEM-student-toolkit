# Build plan

Implementation status (2026-12-05): all packs published and wired in as submodules; see §6. Original status (2026-09-06): local v1 implemented and verified. The self-study repository is at `.local/self-study-kit/` with local commit `9de0eec`; it is intentionally excluded from umbrella tracking until its remote is available. Remote creation, publication, and self-study submodule wiring remain pending; do not mark those complete based on local tests.

Decisions below were settled via interview and the implementation handoff. Scope remains notes distillation only.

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

- [x] Change documented output paths to `output/quiz-test-prep/`. This includes `source-index.json`, `evidence-report.md`, `question-bank.json`, `quiz.html`, `attempt.json`, `weakness-log.json` — same file names, same schemas, new parent path.
- [x] Inspected CLI: there are no hardcoded old paths or default output directories. Retain explicit directory/output arguments; no CLI change needed.
- [x] Update the "Suggested course layout" section of `packs/quiz-test-prep/README.md` to show `output/quiz-test-prep/` instead of a top-level `assessment/` folder, and to show `resources/` per the convention in §1.
- [x] Update `skills/course-assessment/references/workflow.md` step 1 and step 4 wording ("Write `assessment/source-index.json`" etc.) to the new path.
- [x] Re-run `python3 -m unittest discover -s tests -v` and rebuild `examples/sample-bank.json` output to confirm nothing else assumes the old path.
- [x] Commit the path migration in the independent quiz repository and record its new submodule pointer in the umbrella commit. Publication is separate and has not been performed.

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
  "course": "non-empty course name",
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
- `configure [output-dir]` — re-runnable at any time; defaults to `output/self-studying/` from the current course directory. Reads/writes `output/self-studying/config.json`. Walks through whatever settings currently exist in the schema (today: just `format`). Do not pre-build a menu of speculative future settings; add prompts one at a time as new settings are actually decided (e.g. a future weakness-log-integration on/off toggle would slot in the same way).
  - `config.json` v1 schema: `{"format": "md" | "html"}`, default `"md"`.
- `validate-bank <notes-bank.json>` — checks structural completeness: every section has a `topic`, `content`, and `summary`; every example/exercise has a `provenance` value from the allowed set; every `historical`/`adapted` item has a non-empty `source_locator`.
- `build <notes-bank.json> --mode beginner|review|both [--force]` (default mode: `both`) — renders from the validated bank, in the format recorded in `config.json`:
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
│   │   ├── provenance.md   # complete standalone source rules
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

## 5. Verified implementation and remaining handoff

- [x] Independent `self-study-kit` local repository: MIT license, contributor instructions, skill, standalone source rules, schema/workflow references, synthetic source and sample bank, stdlib CLI, and unittest coverage.
- [x] Validation: non-empty course/topic/content/summary and item text; integer order (not bool); example/exercise arrays; valid provenance and historical/adapted locators. Empty sections are allowed for initialization. Stable sorting retains array order for ties.
- [x] Initialization preserves existing content, config defaults to Markdown non-interactively, and configure prompts only for format. Missing config means Markdown; malformed config errors clearly. Output directory is the bank's parent.
- [x] Beginner/review/both modes work in Markdown and HTML. Beginner shows all item labels/locators; review contains topic and summary only plus course title. Original Markdown prose is preserved.
- [x] All target conflicts are checked before any write. `--force` replaces existing generated files; identical shared HTML assets are reused. Hand annotations do not merge into the bank. Output directories/symlinks at file targets are rejected.
- [x] HTML provides the documented basic subset, escapes bank text, skips math in code, and bundles pinned KaTeX 0.18.6 JS/CSS/fonts/license via relative paths. Four math delimiters are supported; unsupported formulas remain visible. See the pack's `assets/THIRD_PARTY.md` for official URLs and archive hash.
- [x] Weakness-log integration remains agent-side authoring guidance, optional and uncertainty-aware, without a new parser contract.
- [x] Quiz: 4 existing tests passed; sample bank validated and sample HTML rebuilt; old output examples absent from package documentation. CLI, JSON contracts, scoring, and templates unchanged.
- [x] Self-study: 9 unittest methods passed, including both formats/all modes, config, validation, ordering, provenance, preservation, conflict preflight, force, escaped HTML, code/math, and template-token preservation. Skill frontmatter validation passed.
- [x] Chrome: inspected Chinese, four math delimiters, source labels, and code. A reload with DevTools Offline reported `offline=true`, viewport 375, no document horizontal overflow, 8 rendered formulas/2 display formulas, loaded fonts, 0 math nodes in code, 0 injected script/image elements, and `STEM_XSS` undefined. Also inspected unsupported-command red text and literal malformed input. These are local-browser checks, not a published-site test.
- [x] User creates the empty `self-study-kit` remote and supplies its URL. No repository or credentials were created on the user's behalf.
- [x] Publish the reviewed local commits (quiz and self-study) and verify the remote refs. The umbrella currently has no configured remote in this checkout; select its actual remote before publishing.
- [x] Add the remote-backed self-study submodule at `packs/self-studying`; verify a fresh recursive checkout and repeat package tests/builds there. Only then mark its README row Active and link the actual remote.

## 6. Status 2026-12-05: sync with the course workspace

The learner's course workspace has since standardised on the `quiz-prep` mock-first loop (`quizzes/<assessment>/` per assessment); `course-assessment` and `self-study` are used only when named. `quiz-prep` and `rednote` live in the standalone `quiz-prep-skills` repository, kept in step with the workspace's `docs/quiz-prep.md` and `docs/html-lessons.md` (rules up to 2026-12-02 ported in its commit `703347a`).

- [x] **Broken fresh clone** (fixed: `3fd125d` pushed): the umbrella records quiz submodule commit `3fd125d`, which is not on the `course-assessment-kit` remote. Push it (or `git submodule update --init` fails for everyone).
- [x] Create the `quiz-prep-skills` remote, push, add it as submodule `packs/quiz-prep`, verify a recursive clone, link it in the README and mark it Active.
- [x] Self-study published (`489bc7c`, adds interactive lesson-page rules) and wired in at `packs/self-studying`.
- [ ] Marketplace listing (Agensi.io offer, 2026-12-05: non-exclusive, free to list): list only published packs; `quiz-prep` + `rednote` first.
- Course Registration: the workspace now does S2 planning by hand in `programme/` (curriculum, timetable, exam clashes, RedNote reviews). Candidate for the next pack once that process repeats; still not scoped.

After the user creates the remote, the continuation is: attach that URL to `.local/self-study-kit`, publish its existing commit, add it as the `packs/self-studying` submodule, verify the remote-backed checkout, then commit the umbrella wiring/status update. Keep the original local repository until the remote and submodule are verified. Do not use a local-only submodule URL as a substitute for publication.
