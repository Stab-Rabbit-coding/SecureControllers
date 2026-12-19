---
name: theme-close
description: "Close a theme of a multi-sprint plan: verify the exit gates and burndown, run the full check suite, check and regenerate the dimensioned drawings, refresh every affected README, write the lessons-learned recap, and hand off. Use when a theme's last sprint has closed, or the owner asks for a theme recap."
argument-hint: "<theme letter or name, e.g. N> [plan path; default: the plan that defines the theme]"
---

# Theme Close

**Outcome:** The theme's record (plan, work records, dimensioned drawings,
READMEs, specifications) matches verified work, the theme's lessons are written down once, and the next
theme starts from one handoff.

**Done:** Every step below has run or is named as blocked in the recap; the
recap, drawing updates, README updates and plan status are committed on one PR; the owner has
the open decisions in one list.

A theme is a group of sprints in a plan under `docs/plans/` (for example
Serenity-UAV `docs/plans/2026-11-07-001-feat-rev-u-completion-execution-plan.md`
§6, Theme N). Run `sprint-close` for the theme's last sprint first; this skill
starts where that one ends. The repo's `AGENTS.md` (root and subfolder) governs
every step. The worked example is Serenity-UAV's Theme N close-out
(`docs/THEME_N_LESSONS_LEARNED_2026-12-15.md`, PRs #330 and #331).

The theme may close **partly**: if any exit gate is still blocked, run every
step anyway, title the recap "(in progress)", and name the blockers. Only the
owner declares a theme closed.

## Tier, model routing and window

Use the **full tier**: a theme close is never lean. Run mechanical work (the
scope snapshot, regeneration, lint, the check suite, commit and push) on a
smaller model (Sonnet or Haiku) subagent when the harness offers one; keep the
reviews, the recap and README prose on the session model. If the repo defines
a weekly usage window (Serenity-UAV `docs/SPRINT_GOVERNANCE.md` §1: reset
Saturday, usually spent by Monday), start a theme close early in the window.
It usually takes more than one session; hand over between sessions with one
`ce-handoff` that `supersedes:` the last one.

## Inputs

- **Theme** (required): its letter or name.
- **Plan path** (optional): defaults to the plan whose §6 (or equivalent)
  defines the theme. If more than one plan matches, ask.

Before step 1, take one scope snapshot and pass it to every step:

1. The theme's sprints, their exit criteria, and their `-n` closure targets,
   from the plan.
2. Every commit and PR of the theme: `git log` over `main` since the theme's
   start date, filtered to the theme's paths, plus merged PR heads
   (`refs/pull/<n>/head`) when a squash hid the commits.
3. The theme's handoffs (`docs/handoffs/`, `docs/plans/*handoff*`) in
   `supersedes:` order.
4. Every directory the theme touched, and the `README.md`, `AGENTS.md`,
   `WBS.md`/`TODO.md` and specification files in those directories and their
   parents up to the root.
5. Every drawing set the repo keeps (Serenity-UAV: `docs/drawings/`), with
   the script that generates each one and the source commit in its title
   block or index.

## Steps

Run every step. If a step cannot run, record why in the recap and go on.

1. **Exit gates.** For each sprint, read its one `Current status` line (run
   `tools/check_plan_status.py` if the repo has it). List each exit criterion
   as met (with evidence: file, PR, command), blocked (with the blocking item
   ID and owner), or unknown. Do not mark a gate met from a handoff alone;
   check the work record or rerun the check.
2. **Burndown.** Run the repo's burndown tool against the plan baseline (for
   Serenity-UAV, `tools/wbs_burndown.py --baseline <baseline JSON>`). Report
   `closed+` by item identity against each `-n` target, plus items opened and
   net open change, each as its own figure. `closed+` is the measure of the
   target; do not compare a raw closed count to it. If the tool rejects the
   baseline, fix the baseline (regenerate it from the plan commit) before
   reporting.
3. **Full check suite.** Run every CI check step locally (Serenity-UAV: each
   `run:` line of the `index-check` job in `.github/workflows/ci.yml`), the
   whole `pytest` suite, flake8, and the theme's domain checks named in the
   plan (for Theme N: assembly check, datum drift, nacelle dependencies, joint
   register, BOM/mesh sync). Record pass/fail counts. A failure that predates
   the theme is named with its owning theme, not fixed here.
4. **Specification roll-up.** Reconcile the current-specification records the
   theme changed (mass ledger, BOM, joint register, envelopes) against the
   work records; every changed figure cites its source and carries US units
   with metric in parentheses. Label unmeasured figures ESTIMATE or ASSUMED.
5. **Dimensioned drawings** (owner rule, 2026-12-19: dimensioned drawings
   help keep the work on track; the lack of them hampered the 2026-12-19
   CFD-USA review). Check every drawing set in the snapshot against the
   theme's changes, then bring it up to date. Serenity-UAV keeps the general
   arrangement SUAV-GA-001 (`tools/gen_ga_drawings.py`), the printed-part set
   SUAV-PRT-001 (`tools/gen_part_drawings.py`), and, once that unit lands, PCB
   fabrication drawings; `docs/plans/2026-12-19-002-feat-dimensioned-drawing-package-plan.md`
   holds the drawing rules (R1-R6) and `tools/TOOL_REFERENCE.md` the commands.
   - **Stale check.** For each drawing, compare the source commit in its
     title block or index with the last commit that changed its source
     (STL, SCAD, FreeCAD assembly, KiCad board, or the BOM rows that list it).
     A drawing whose source changed after its source commit is stale.
   - **Coverage check.** Every part or board the theme added has a drawing,
     and no part the theme retired is still drawn. For Serenity-UAV, compare
     the BOM's printed rows with the `PRINTED` tuple in
     `tools/gen_part_drawings.py` and the "BOM rows with no STL yet" list in
     `docs/drawings/parts/SUAV-PRT-001_index.md`.
   - **Dimension check.** Compare the drawings' dimensions (for example
     `SUAV-GA-001_dimensions.json` and `SUAV-PRT-001_index.json`) with the
     specification records from step 4. Fix a mismatch at its source (the
     model or the record), never on the drawing, and list it in the recap.
   - **Update.** Regenerate every stale or incomplete drawing from its
     script at full resolution; never edit a drawing by hand (plan R1). The
     renders are long (Serenity-UAV: about 12 minutes for the GA and about
     75 minutes for the part set on CPU, Blender 4.0 or later), so run them as
     a background mechanical job and use `--only` or a lower `--dpi` for
     trial runs. Then check each new title block: revision, inches with
     millimeters in brackets, and the theme's head as the source commit.
   - If a drawing cannot be regenerated (tool missing, out of memory), keep
     the old one, and name it in the recap as stale with the reason.
   Commit regenerated drawings with the change that made them stale where
   that PR is still open; otherwise as their own PR.
6. **README refresh** (owner rule, 2026-12-15). Update the root `README.md`
   and every `README.md` in the snapshot so that status, specifications and
   images match the current state. Use the `readme-conventions` skill.
   - Status and specifications come from the plan, the work records and the
     specification files, cited, never from memory.
   - Regenerate every image from its current render or source script; do not
     keep a render of a superseded design. Link the drawings from step 5
     where a README describes the parts they show. Name each image's source in its
     alt text or caption.
   - A README in an untouched directory is left alone, but list any you saw
     to be stale in the recap.
7. **Lessons-learned recap.** Write `docs/THEME_<X>_LESSONS_LEARNED_<YYYY-MM-DD>.md`
   with a license line and these sections:
   1. Results at a glance (table: measure, start, now, source), including
      drawings current against drawings kept.
   2. What went well.
   3. What went poorly.
   4. Turnover between sprints and sessions (handoff count, sessions per
      sprint, what each resume had to re-read).
   5. Model and token use: commits per model from `Co-Authored-By` trailers
      and the handoffs' `Usage:` lines. If no telemetry exists, say so and
      label token figures ESTIMATE.
   6. Skills: what helped and what did not, each with evidence.
   7. Actions (table: number, action, owner, type). An action that changes a
      plan, a skill or a rule needs the owner's approval before it is made.
   8. Open and unverified items, including every stale or missing drawing.
   Cite a file, PR or command for every figure. Never fabricate a figure.
8. **Reviews.** Run, in order:
   - `/ce-doc-review mode:non-interactive` on the recap and on the plan's
     theme section; apply fixes the reviewer marks `safe_auto` and any the
     findings show are factual errors.
   - `/ce-code-review` on the branch (quick review if the diff has no
     executable code).
   - `/ce-compound` for the theme's one hard-won lesson.
   - `/ce-compound-refresh` scoped to the theme's paths.
9. **Plan and work records.** Put the theme's outcome in its sprints'
   `Current status` lines (older lines move under `History` verbatim). If the
   theme closed, mark it in the plan's theme table; if not, name the blockers.
   Run the work-record size cap (`tools/check_wbs_size.py` where present); a
   file over the cap needs an owner-approved split.
10. **Handoff and PR.** `/ce-handoff create` into `docs/handoffs/`, with
   `supersedes:`, a first-read list for the next theme, and a `Usage:` line.
   Then `/ce-commit-push-pr`. Keep each work item its own PR where the repo's
   PR size gate requires it (Serenity-UAV `tools/check_pr_size.py`); the
   recap, README refresh and governance changes may go as separate PRs.
11. **Memory.** If the session has project memory, save the theme's outcome,
    the open decisions and any new rule, briefly, in the subject's memory
    file.

## Gates before the PR

- `markdownlint-cli2` with the repo's config on every changed Markdown file.
- `tools/precommit_doc_wording.py` (staged files only) where present.
- The pre-commit hook and every CI check step from step 3.
- ERC/DRC for any board the theme touched, per the plan's Verification
  Contract.

If a gate fails, fix the cause and re-run that gate. Never disable a check to
pass it.

## Report to the owner

End with one short message: the theme's state (closed or in progress, with
blockers), the burndown figure against target, which drawings were
regenerated and which are still stale, the PR links, and the
decisions the owner owes, as one list.
