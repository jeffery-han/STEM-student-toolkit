# STEM Student Toolkit

A collection of Claude Code / Codex skill packs and templates for university students. Each pack is its own independent repo, pulled in here as a git submodule so it can still be installed and versioned standalone.

## Packs

| Pack | Status | Repo |
|---|---|---|
| Quiz / Test-prep | Active | [course-assessment-kit](https://github.com/jeffery-han/course-assessment-kit) — build source-grounded practice exams from course materials and past papers |
| Course Registration | Planned | — prereq checking, bidding/timetable planning |
| Self-studying | Local v1 ready; remote pending | `self-study-kit` — source-grounded beginner notes and review pages, Markdown or offline HTML with formulas |
| Projects | Planned | — assignment/project tracking, proposal and report scaffolding |

## Using a pack

Each pack keeps its own install instructions in its README (clone + symlink into `~/.claude/skills`, or the Codex `$skill-installer`). See `packs/<name>/README.md`.

The self-study pack is currently an independent local repository at `.local/self-study-kit/`; it is not included in a fresh clone of this umbrella repository yet. See `BUILD_PLAN.md` for verified work and the remote/submodule handoff. Its README provides installation from the local checkout. Self-studying will be marked Active only after its remote and submodule checkout are verified.

Course inputs belong in `resources/`; generated files belong in `output/quiz-test-prep/` or `output/self-studying/`. Folder names are organizing hints, not proof of source provenance. Existing course files are not moved automatically.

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
