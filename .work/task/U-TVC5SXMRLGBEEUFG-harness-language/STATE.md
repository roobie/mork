---
phase: execute
parent: U-BG2G5L2AFA3Y5FQD
owner:
  - BR
  - claude
created: 2026-12-09
success_criteria:
  - DESIGN.md holds the friction's evidence from this repo's history (git log, records, CI runs), its root cause, 2-4 options with their cost and what each removes, and one recommendation
  - a Fable review of DESIGN.md's findings and recommendation is answered in it
  - the owner's call is on a dert sheet and recorded; follow-up work is backlog items or units
---

# task/harness-language

## Purpose
Stack retrospective, friction 3: about 2.9k lines of shell have grown into a test harness (scenarios, frames_run, server_start, ci-shots, the stamp, the quiet-host wait), and shell-shaped bugs followed (the stamp's racy index, a lost exec bit, a build that saw its checkout change). Judge whether, which part and into what (Rust in tools/, Janet via chirp, or staying shell with rules) the harness should move.

## Scope
In: every script under scripts/, mise-tasks/ and .githooks/, and ci.yml's calls into them; their history and the records about them; the recommendation and its migration order.
Out: making the change (follow-up units, once the owner calls it); the suite's lead time (task/suite-lead-time); the measurement rules themselves (D-4DCUEZRCVRYPM5K4, D-APOFYGVUKEGASUON), which any harness must keep.

## Context & constraints
Read-only investigation: nothing built or run, as rob1 is loaded; evidence from git log, the records and the files. The build toolchain is D-25NNWIRHCCKJBMSL's (small scripts, no build system); the stamp's contract is D-APOFYGVUKEGASUON, D-RD4M4XKIL3AKTVZI and D-SD7M4DRPYS7VCG7N; the suite's judgement is D-4DCUEZRCVRYPM5K4 and D-SC4FSQVV67QKFLLA. task/pitch, task/doll-proportions and task/keys-stop edit the scripts in flight.


## Next
<!-- The cursor of the unit being worked: what is about to happen, and for a held unit the reason first.
     Rewrite it freely. A unit with open children keeps none: its present is its children. -->
DESIGN.md is written: inventory, evidence, root cause, four options, one recommendation (the harness, not the glue, into a workspace-free Rust crate tools/harness, the measurement law first). Next: a Fable review of DESIGN.md, answered in it; then the owner's call on a dert sheet; then the follow-ups as backlog items or units.

## Evidence
<!-- Proof against success_criteria: test runs, commits, measurements. -->
- Criterion 1: DESIGN.md, read at e56d85e and the open branches (pitch, doll-proportions, keys-stop); no build or CI run, by the brief.

## Harvest
<!-- Candidates found along the way. Finalize promotes or drops every unchecked item:
     - [ ] decision: …   → record decision
     - [ ] learning: …   → record learning
     - [ ] backlog: …    → record backlog
     - [ ] process: …    → retrospective (change the process, or drop it)
-->
- [ ] decision (if the owner takes it): harness code (supervising processes, parsing structured data, judging a result) lives in one Rust crate, tools/harness, that depends on nothing in the workspace; glue that runs tools in a line stays shell
- [ ] backlog: check refuses a file under scripts/, mise-tasks/ or .githooks/ that is neither executable nor a sourced library with `# shellcheck shell=` (shellcheck skips a non-executable script silently; 3b633af)
- [ ] backlog (if taken): migration steps 1-5 of DESIGN.md, each its own unit; step 1 absorbs B-IDEIVQTQMJ7AFTIP, step 3 absorbs B-MAD5VM4UTP2MHXDP and B-J4DBWMZU4UB7D243, step 4 B-AHDLGENGYCIIONZC
- [ ] learning: most of the cited "shell bugs" were not the language's (the racy index is git's stat cache, the moved checkout was the check working); the shell-shaped ones are process ownership, pipelines and text-parsed records
- perf: no performance surface in an investigation; the recommendation's cost to the suite's lead time (the harness crate's build) is unmeasured and is step 1's to measure, and moving stamp-test's cases to unit tests gives back most of its 3-6 s of the suite budget

## Log
- 2026-12-09 initialized
- 2026-12-09 phase initialize → execute
- 2026-12-09 DESIGN.md written: recommendation is the harness core to a Rust crate, glue stays shell, measurement law first
