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
DESIGN.md is written and the Fable review is answered in its Review section (all findings accepted, H3 and M2 amended). Next: the owner's three calls (Review, Calls for the owner) on a dert sheet, then the follow-ups as backlog items or units.

## Evidence
<!-- Proof against success_criteria: test runs, commits, measurements. -->
- Criterion 1: DESIGN.md, read at e56d85e and the open branches (pitch, doll-proportions, keys-stop); no build or CI run, by the brief.
- Criterion 2: the Fable review's 4 high, 5 medium, 6 low findings and 7 corrections answered in DESIGN.md's Review, body amended to match.

## Harvest
<!-- Candidates found along the way. Finalize promotes or drops every unchecked item:
     - [ ] decision: …   → record decision
     - [ ] learning: …   → record learning
     - [ ] backlog: …    → record backlog
     - [ ] process: …    → retrospective (change the process, or drop it)
-->
- [ ] decision (if the owner takes it): harness code (supervising processes, parsing structured data, judging a result) lives in one Rust crate, tools/harness, that depends on nothing in the workspace, runs in a checkout as a dev tool through `cargo run -p` (env.sh's `harness`) and ships in bundles as a release binary build.sh builds; glue that runs tools in a line stays shell
- [ ] decision: one shell for the scripts, bash with `set -euo pipefail`
- [ ] backlog: the glue's gates: bash with pipefail everywhere, and check's mode gate over git's recorded mode (script 100755 with `#!`, library 100644 with `# shellcheck shell=bash`, prerequisites.tsv as data); 3b633af, L-MVCDRJGC2CP2SOMY
- [ ] backlog (if taken): DESIGN.md's steps 1-3, each its own unit, after suite-lead-time's O1 and the pitch, doll-proportions and keys-stop merges; step 1 absorbs B-IDEIVQTQMJ7AFTIP, step 2 B-MAD5VM4UTP2MHXDP and B-AHDLGENGYCIIONZC; step 1's exit criterion is a measured cold and warm build of the crate against a stated ceiling
- [ ] backlog: the stamp as JSON rather than line-per-part text, after step 1
- [ ] learning: most of the cited "shell bugs" were not the language's (the racy index is git's stat cache, the moved checkout was build.sh's check working, the twin helpers were two units editing an unowned file); the shell-shaped ones are process ownership, signals, pipelines, file modes and text-parsed records
- perf: no performance surface in an investigation; the recommendation's cost to the suite's lead time (the harness crate's build) is unmeasured and is step 1's to measure, and moving stamp-test's cases to unit tests gives back most of its 3-6 s of the suite budget

## Log
- 2026-12-09 initialized
- 2026-12-09 phase initialize → execute
- 2026-12-09 DESIGN.md written: recommendation is the harness core to a Rust crate, glue stays shell, measurement law first
- 2026-12-09 Fable review answered in DESIGN.md's Review; three steps, one build site with suite-lead-time's O1, libc for signals, bash with pipefail and a mode gate for the glue; three owner calls written
- 2026-12-09 One build site aligned with suite-lead-time's amended O1 (256fb0c): the harness is dev through cargo run -p in a checkout, release from build.sh only for bundles
