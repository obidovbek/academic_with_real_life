# academic_with_real_life

A personal knowledge base and long-term plan, not a code project. Bekzod (from Uzbekistan, PhD
student at Politecnico di Torino) is learning how China applies science to real life and how
China and Germany join academic life with industry, in order to help build the same bridge in
Uzbekistan after the PhD. The work here is research with sources, short guides in Uzbek, and a
plan that is revised along the way.

## Where things are

- `research/` — sourced dossiers in English, one per topic. This is the evidence: every claim
  carries a source. The `status:` line under a dossier's title says how far it is; treat it as
  checked only once that line says `verified` and the file ends with a verification log.
- `backlog/docs/` — guides in Uzbek (doc-1 is the entry point). A guide is written only from
  verified dossiers.
- `backlog/tasks/` and `backlog/milestones/` — the plan: the stages of the road and only the next
  real steps.
- A new fact goes into a dossier with its source first, and only then into a guide. Anything not
  checked is marked `[unverified]`; no number, date or programme rule is stated without a source.

## How we work

- **Keep it simple and working.** Build plain things an ordinary person understands — no
  over-engineering, no AI polish for its own sake, and nothing extra that the task does not need.
  Ship working software and keep the project moving.
- **Tasks live in `backlog/tasks/`** and are viewed on the Backlog Board in Obsidian. Always use
  the `backlog` CLI (`backlog task create/edit/...`), never rewrite a task file by hand.
- **Start:** run `node scripts/board.mjs` and read the active task (`backlog task <id> --plain`).
  When asked to continue ("davom et"), follow `.claude/commands/next.md`.
- **One task `In Progress`, one sub-step at a time:** log before starting (`--append-notes`),
  do the work, check it, tick (`--check-ac <n>`), then stop and report.
- **Never push unless asked.** Propose a commit when a task is done.
- Reply in Uzbek when the user writes in Uzbek. Code, comments, and commits are in English.

## Commands

```powershell
node scripts/board.mjs          # see what is active, ready, and waiting
backlog task list --plain       # list all tasks
backlog task <id> --plain       # read one task
backlog doc list --plain        # the guides in backlog/docs
backlog search "<words>" --plain # search tasks, guides and decisions
```
