---
name: sprint-close
description: "Closeout: reconcile sprint changes with documentation in dependent subsystems, then produce a reviewed handoff and PR. Use when a sprint plan ends or reaches its usage stop line and needs a verified close-out."
argument-hint: "<U-ID, e.g. U1> [plan path; default: the plan the sprint belongs to]"
---

# Sprint Close

**Outcome:** Leave the sprint's active change record and affected subsystem
documentation consistent with verified work for reviewers and the next sprint.

**Done:** Every step and applicable gate has run or is named as blocked,
affected documents are reconciled or recorded as unresolved, and the handoff
and PR reflect that state.

Run this at the end of each sprint of a sprint-based plan under
`docs/plans/`, for example Open-Secure-ESC's
`docs/plans/2026-11-22-001-feat-70a-nacelle64-esc-sprint-plan.md`. Also run
it when a sprint reaches the plan's usage stop line (about 70 % of the usage
window), even if the sprint is not finished. The repo's `AGENTS.md` (or
`CLAUDE.md`) governs every step.

## Tier and model routing

Choose a tier before step 1 and state it in the handoff:

- **Lean tier** (default when the sprint changed only docs, work records or
  generated files, or when the usage window is nearly spent): steps 1, 2 and
  4 run in their narrowest form (step 4 records "none" unless a lesson is
  plain), step 3 asks for a quick review, and steps 5 and 6 run in full.
- **Full tier** (any code, design or CI change, or a theme's last sprint):
  every step at the scope set below.

Both tiers run every step; the tier only sets each step's depth. Run the
mechanical work (the scope snapshot, index regeneration, lint and the
gates, commit and push) on a smaller model (Sonnet or Haiku) subagent when
the harness offers one, and keep judgment steps (reviews, the lesson, the
handoff) on the session model. If the repository's plan defines a weekly
usage window (for example Serenity-UAV `docs/SPRINT_GOVERNANCE.md`, where
usage resets Saturday and usually runs out by Monday), start close-out early
enough in the window to finish it; a sprint may span several sessions, and
an unfinished sprint still closes out through one handoff.

The six steps run in a fixed order. Scope the close-out to the sprint's
changed files and the documentation in dependent subsystems that those
changes could make stale. Do not audit unrelated subsystems.

Tell the user when close-out starts and report substantial delays or blockers.
Continue through the ordered steps in the same turn when possible, and report
only completed steps as complete.

When the sprint is the last of its theme, run `theme-close` after this
skill; it refreshes READMEs and writes the theme recap.

## Inputs

- **U-ID** (required): the sprint's unit, for example `U1`.
- **Plan path** (optional): defaults to the plan in `docs/plans/` whose
  Implementation Units contain the U-ID. If more than one plan matches, ask.

Before step 1, read `references/subsystem-doc-scrub.md` and take one
dependency-aware snapshot of the sprint's scope:

1. List the files this sprint changed: `git diff --name-only <base>...HEAD`
   plus staged, unstaged, and untracked changes. `<base>` is the branch point
   from `main`.
2. Classify every changed file by role:
   - **docs**: documentation and work records, in any format;
   - **code**: software, tests, scripts, build files and CI;
   - **design**: CAD/EDA sources, design data and fabrication outputs;
   - **other**: any file not covered above, with its role identified.
   Use repository conventions rather than assuming a file extension determines
   its role.
3. Identify the touched subsystem or subsystems, then add active documents
   in dependent subsystems when the sprint's changes could have superseded
   or shifted their claims, status, interfaces, or procedures. Include those
   documents even when they are unchanged. Exclude unrelated subsystems.
4. Mark generated documents and their source files so later steps update
   the source and regenerate the output instead of editing the output.
5. Pass this snapshot to every step below. Do not rebuild the scope per step.

## Steps

Run every step. If a step cannot run, record why in the handoff (step 5)
and go on. Never skip a step to save tokens. Use its narrowest scope.

1. **`/ce-doc-review`** in `mode:non-interactive`:
   - Review the plan and each active, changed or dependency-affected document
     in the "docs" group. Follow the repository's rules for generated files.
     The plan is always in the review set, even when no work status changed.
   - Apply only the `safe_auto` fixes.
   - Carry the remaining findings to step 5.
2. **`/ce-compound-refresh`** in `mode:non-interactive`:
   - Give it a scope hint: the touched and dependency-affected modules or
     directories.
   - Refresh only the `docs/solutions/` learnings that those paths make stale.
3. **`/ce-code-review`** on the current branch:
   - If the "code" and "design" groups are empty, ask for a quick review.
   - If either group or the "other" group has files, run the full review.
   - The review is report-only. Fix real findings in the sprint, or carry
     them to step 5.
4. **`/ce-compound`** in `mode:non-interactive depth:lightweight`:
   - Add the sprint's one hard-won lesson to `docs/solutions/` (`AGENTS.md`
     §4.1), with frontmatter `applies_when`.
   - If the sprint taught nothing new, record "none" in the handoff and
     write no file.
5. **`/ce-handoff create <U-ID>`**, saved per the Handoff rule below. The
   handoff states:
   - what changed and the exit-gate result;
   - which subsystems and dependent documents were reviewed or updated;
   - every open finding from steps 1–3;
   - every `UNVERIFIED` item added, with its owning work-record reference;
   - the budgets (mass in lbm, loss in W, clearance in in (mm));
   - the next sprint's first read (its plan section and files, with line
     ranges);
   - `supersedes:` set to the sprint's previous handoff, if any;
   - the tier used and a `Usage:` line (model or models and session count;
     `unknown` if not known).
6. **`/ce-commit-push-pr`**, after the gates and the close-out record
   below are done:
   - Commit on the session's development branch.
   - Push, and update the open PR for the branch (or open a draft PR if none
     is open).
   - Never push to `main`.

## Handoff rule

Every sprint handoff shall be saved in the repo that owns the plan, at
`docs/handoffs/<YYYY-MM-DD>-<U-ID>-<slug>.md`. For example:
`docs/handoffs/2026-11-22-U1-setup-and-baseline.md`.

- Do not save it to the `ce-handoff` managed store under `/tmp`. Cloud
  containers are reclaimed after the session, so a `/tmp` handoff never
  reaches the next sprint.
- Create `docs/handoffs/` if it does not exist.
- Keep the `ce-handoff/v1` frontmatter. The frontmatter `title:` counts as
  the top-level heading for `markdownlint` MD025, so start the body at `##`,
  not `#`.
- Commit the handoff in step 6 with the sprint's other changes. An
  uncommitted handoff is lost with the container.
- If a handoff with the same name exists, add `-2`, `-3` and so on. Never
  overwrite a handoff.
- **Correcting a dated entry.** When a later sprint finds that a dated handoff
  (or another dated record, such as a merged PR description) carries a wrong
  label, value or status, either correct the entry itself or keep its text
  unchanged. If you keep it, you shall add an unambiguous correction directly
  beside it, so a future reference cannot accept the wrong value. The
  correction:
  - starts with `CORRECTED <YYYY-MM-DD>`, in bold;
  - states the wrong value and the correct one;
  - says the dated text is kept as a record and is not to be cited as
    current;
  - names where the record was fixed (file, handoff or PR).

  For example: `CORRECTED 2026-11-28: this label is wrong. The
  invalid-envelope callout is a Note, not a WARNING.`
- The next sprint resumes with
  `/ce-handoff resume docs/handoffs/<file>.md`.

## Gates before step 6

Run each gate on changed and dependency-affected files in the snapshot:

- `markdownlint-cli2` on Markdown documents in the snapshot, with the repo's
  own config.
  If CI does not pin the linter version, say so in the handoff.
- If the repo has `tools/precommit_doc_wording.py`, stage the changed docs
  first, then run it. It takes no arguments and checks staged `*.md` files
  only, so an unstaged doc is not checked (Open-Secure-ESC
  `docs/solutions/developer-experience/doc-wording-check-reads-staged-files-only.md`).
- For each touched board, run ERC/DRC per the plan's Verification Contract.
  Document every remaining violation by rule and reason.
- Run the repo's review checklist on the diff (Open-Secure-ESC:
  `AGENTS.md` §5).
- **Standoff audit** (owner rule, Serenity-UAV 2026-11-30, applies to every
  sprint and theme). For each keep-out, buffer, clearance or spacing margin the
  sprint added or changed (in CAD, tool constants, optimiser inputs or briefs),
  confirm it states its basis: a running clearance, a wall rule, a print
  tolerance, or a best-estimate thermal or other physical need labelled
  ESTIMATE or ASSUMED. A reserve for unfinished design must be dated, and
  retired once that design exists. Remove any spacing with no basis, or list it
  in the handoff as an open finding. Worked example: Serenity-UAV
  `docs/THEME_N_DECISION_BRIEFS.md`, Brief K and its standoff audit.

- If the repo has `tools/check_plan_status.py` (Serenity-UAV), run it: each
  plan sprint section shall carry one `Current status` line, with older
  status lines under `History`.

If a gate fails, fix the cause and re-run that gate. Never disable a check to
pass it.

## Close-out record (after the gates, before step 6)

Update the plan's owning work record according to the repository's source-of-
truth rules. If the record is generated, update its source and regenerate it;
do not hand-edit generated output. If the repo maintains the index directly:

- check the line if the sprint's exit gate passed;
- otherwise leave it open, with a dated note naming the blocker.

Record the detail (what closed and why) in the plan's handoff and the relevant
current-state documentation first, then update the index. If a gate result
changes the handoff, update the handoff before step 6.
