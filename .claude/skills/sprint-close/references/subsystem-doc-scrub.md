# Dependency-Aware Subsystem Documentation Scrub

Use this procedure to reconcile documentation affected by a sprint without
turning sprint close into a repository-wide documentation audit.

## Build the affected-document set

Start from the sprint's changed files and identify their owning subsystem or
subsystems from the repository's instructions and ownership records. Read the
root instructions and the owning subsystem's instructions before judging
current claims.

Follow dependencies outward from each touched subsystem through its stated
interfaces, consumers, work-item dependencies, and links to other subsystem
records. Add a document only when the sprint's actual changes could have made
one of its claims, statuses, interfaces, or procedures stale. Search for terms
and identifiers tied to each changed fact to find dependent documentation that
is not linked directly. Continue along a dependency chain only while the
changed facts could affect another document. Do not include unrelated
subsystems merely because they share a repository.

Pass one list of changed files and affected documents to every close-out step.
For each document, record whether it is maintained, generated, or historical:

- **Maintained and current:** compare it with the authoritative evidence and
  update it only when the sprint changed a fact it owns or repeats.
- **Generated:** find its source and generator, update the source, regenerate
  the output, and verify that the generated result is current. Do not hand-edit
  generated output.
- **Historical or superseded:** preserve its record of the earlier state. Mark
  it as historical or superseded only when readers could mistake it for current
  guidance, and repair current links or indexes that point to it as authority.

## Reconcile claims and work status

Follow the repository's declared source-of-truth and conflict rules. Separate
an adopted decision from an implemented design, generated artifact, built
hardware, and verified result. Do not present one state as another.

Update the owning work record when the sprint changes task status. Close work
as superseded only when the new decision makes the old task inapplicable; do
not mark unfinished work complete. Keep all still-applicable follow-on work
open. If a summary is generated from that record, regenerate it with the
repository's normal tool.

When evidence conflicts or does not establish a claim, do not guess. Preserve
the unresolved state, identify the conflicting sources and owner, and carry
the item into the sprint handoff or the repository's work tracker.

## Concluding that nothing depends on a change

Do not accept "no dependents" on assertion alone. Search the repository's
documents for each changed fact's terms and identifiers (names, values, part
or interface designators) and read the ownership notes. Conclude "no
dependent documents" only when the search finds none outside the changed
files and history, and record the search terms in the handoff.

## Verify the scrub

Check the resulting active claims against their authoritative sources, and
search for the old names, values, statuses, or interfaces that the sprint
changed. Inspect each remaining match to confirm it is historical or otherwise
still valid. Check links and citations, run the repository's documentation and
generated-file checks, and record any check that could not run.

The handoff names the touched subsystems, the dependent documents reviewed,
which sources or generated files changed, unresolved conflicts or findings,
and verification results. It does not claim that an unchecked or unresolved
document is synchronized.
