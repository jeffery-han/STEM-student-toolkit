# STEM Student Toolkit

A collection of Claude Code / Codex skill packs and templates for university students. Each pack is its own independent repo, pulled in here as a git submodule so it can still be installed and versioned standalone.

## Packs

| Pack | Status | Repo |
|---|---|---|
| Quiz / Test-prep | Active | [quiz-prep-skills](https://github.com/jeffery-han/quiz-prep-skills) — `quiz-prep` (mock-first loop: sources → past-paper intel → light primer → answer-free cold mock → grading → retrain every mistake) and `rednote` (小红书 exam recollections, labelled unofficial). This is the workflow used day to day. |
| Quiz / Test-prep (question bank) | Active | [course-assessment-kit](https://github.com/jeffery-han/course-assessment-kit) — JSON question bank, validator and offline quiz builder; use when a structured bank is wanted |
| Course Registration | Planned | — prereq checking, bidding/timetable planning |
| Self-studying | Active | [self-study-kit](https://github.com/jeffery-han/self-study-kit) — source-grounded beginner notes and review pages, Markdown or offline HTML with formulas |
| Projects | Planned | — assignment/project tracking, proposal and report scaffolding |

## Using a pack

Each pack keeps its own install instructions in its README (clone + symlink into `~/.claude/skills`, or the Codex `$skill-installer`). See `packs/<name>/README.md`.

Course inputs belong in `resources/`. `quiz-prep` writes one folder per assessment under `quizzes/<assessment>/`; the question-bank and self-study kits write to `output/quiz-test-prep/` and `output/self-studying/`. Folder names are organizing hints, not proof of source provenance. Existing course files are not moved automatically.

## Clone with submodules

```bash
git clone --recurse-submodules https://github.com/jeffery-han/STEM-student-toolkit.git
# or, if already cloned:
git submodule update --init --recursive
```

## Adding a new pack

1. Build it as its own standalone repo (own README, LICENSE, `skills/<name>/SKILL.md`) — see `packs/quiz-test-prep` for the pattern.
2. `git submodule add <repo-url> packs/<pack-name>`
3. Add a row to the table above.

## License

MIT
