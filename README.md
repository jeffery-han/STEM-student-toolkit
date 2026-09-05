# STEM Student Toolkit

A collection of Claude Code / Codex skill packs and templates for university students. Each pack is its own independent repo, pulled in here as a git submodule so it can still be installed and versioned standalone.

## Packs

| Pack | Status | Repo |
|---|---|---|
| Quiz / Test-prep | Active | [course-assessment-kit](https://github.com/jeffery-han/course-assessment-kit) — build source-grounded practice exams from course materials and past papers |
| Course Registration | Planned | — prereq checking, bidding/timetable planning |
| Self-studying | Planned | — spaced repetition, syllabus-driven study plans, notes distillation |
| Projects | Planned | — assignment/project tracking, proposal and report scaffolding |

## Using a pack

Each pack keeps its own install instructions in its README (clone + symlink into `~/.claude/skills`, or the Codex `$skill-installer`). See `packs/<name>/README.md`.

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
