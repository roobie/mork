# Design

Read at e56d85e (main), with the unmerged branches task/pitch, task/doll-proportions and task/keys-stop.
Nothing was built or run; every figure is from the files and from `git log`.

## Problem

The friction as stated: about 2.9k lines of shell have grown into a test harness, and shell-shaped bugs
followed. Both halves hold, but not as stated, and the difference decides the answer.

### Inventory

3016 lines in 38 files under `scripts/`, 14 under `mise-tasks/` and `.githooks/pre-commit`, plus
`.github/workflows/ci.yml` (125). Commits are `git log --follow` per file; "fix" is how many of those carry
fix, bug, race, wrong, broke or stale in their message.

| Job | Files (lines, commits, fix) | What it actually does |
|---|---|---|
| Build | build.sh (185, 27, 6), zig-cc*.sh, zig-ar.sh, zig-dlltool.sh (41), header.sh (64, 9, 5), deps.sh (20), vendor.sh (24), glibc-floor.sh (23), content.sh (8), fixtures.sh (95, 6, 5) | Glue: compiler lines, a cache key, a header diff. Two harness pieces sit inside it: the checkout-moved check around the build (calls the stamp twice) and a `sed` over cargo's JSON messages to find the world-test binary. |
| Check | check.sh (16), lint-c.sh (59), ui-analyze.sh (32), mise-tasks/check, .githooks/pre-commit | Glue: run linters under a budget. |
| Measurement law | stamp.sh (330, 16, 4), budget.sh (231, 8, 1), stamp-test.sh (324, 10, 3), test.sh's judgement (about 50 of its 102) | State and judgement: reads `/proc/stat`, `/proc/<pid>/stat`, `/proc/locks`, sysfs governors, `top`, a throwaway git index; writes a line-per-part record; parses it back with awk in three scripts; decides pass, fail or void; walks the process tree to tell who holds a flock. |
| Suite runner | test.sh (102, 19, 6), budget.sh's steps | Ordered steps with timing, two budgets, a trap that judges on exit, a quiet-host wait loop. |
| Process layer | env.sh (173, 22, 3): server_start, server_log_*, window_client (Xvfb), display_refresh_hz | Process supervision: start a server, poll its log for the port, own the EXIT trap, start, wait and reap Xvfb, time limits through `timeout`. Its other half (paths, variants, identities) is plain configuration. |
| Scenarios | client-test.sh (209, 28, 4), window-ui.sh (168, 14, 1), window-smoke.sh (37, 10, 2), ui-screen.sh (64, 7, 3), ui-test.sh (22), play.sh (36, 12, 3), world.sh (25), bench.sh (25); in flight: window-play.sh (56, keys-stop), pitch.sh (46, pitch), doll-grounded.sh (11, doll-proportions) | Tests: start servers and clients, wait for lines, kill at a moment, assert on exit codes and log lines, count sessions. |
| Frame runs | frames.sh (173, 11, 2), frame.sh, frame-unsynced.sh, crowd.sh, dig.sh, doll-close.sh (54 together) | Measurement: a supervised visit, then 26 required report lines, percentile bounds parsed from text with awk and compared in awk, a refresh rate parsed from xrandr. |
| Bundle and deploy | deploy.sh (107, 10, 1), bundle-run.sh (63, 15, 0), bundle.sh (40, 19, 1) | Mostly glue (ssh, tar), with process-tree killing (`kill_tree`, because `timeout` moves its child to its own process group) and status capture across a pipe. |
| CI | ci-shots.sh (16), ci.yml | Glue. |
| Setup | mise-tasks/setup, doctor, prerequisites.sh, prerequisites.tsv (about 200) | Glue over a table. |

By weight: about 1.8k lines (measurement law, suite runner, process layer, scenarios, frame runs, bundle-run)
are harness, about 1.2k are glue. The harness files carry most of the churn: client-test 28 commits, env 22,
test 19, stamp 16, bundle-run 15, window-ui 14, against build's 27 as the one glue file in that range.

### Evidence

Sorted by whether the language caused it. Most of the evidence the friction cites is not shell's.

**Not shell's (the same design in Rust has the same bug)**

- The racy index (5a2b285, 20be20c): the stamp copied the index without its time, so git's racy-entry check
  trusted a same-size edit. `std::fs::copy` drops the time too; the bug is git's stat-cache rule. Its sibling
  B-IDEIVQTQMJ7AFTIP (the empty-index fallback loses ignored tracked files) is the same kind.
- "A build that saw its checkout change" (suite-stamp's judged run 2): not a bug. build.sh's check
  (D-APOFYGVUKEGASUON) worked: the lead committed into the checkout during the run, and the build refused.
- B-UCR4M424T5FAWCH3 (the quiet wait holds the lock for 40 minutes): a design choice, in any language.

**Shell's, found and fixed**

- The lost exec bit (3b633af, doll-grounded.sh committed 644). Worse than a script that would not run:
  check.sh's shellcheck step lints only files with `-perm -u+x`, so a script without the bit is also never
  linted. It fails silently, the kind L-MVCDRJGC2CP2SOMY warns of.
- A failing command at the head of a pipeline passes without pipefail: glibc-floor.sh passed on an unreadable
  binary (L-MVCDRJGC2CP2SOMY). POSIX sh has no pipefail until POSIX 2024, so every pipeline in a `sh` script
  carries the risk.
- env.sh finds the checkout from `$0`, which under `sh -c` is the shell, so it hashed another path and read
  another build folder (L-VZFRS2LFXK5QTIMU).
- An unwaited Xvfb counted as another process's CPU in the stamp (9da745b): process ownership that the
  shell's `xvfb-run` got wrong, and that window_client now does by hand.
- `timeout` puts its child in a process group of its own, which a hangup misses, so bundle-run.sh grew
  `kill_tree` (9112d1f), and client-test and window-play signal `timeout`'s children with `pkill -P`.
- A log read before the server created it (a781570, 11a5d3c: a stale log named an earlier run's address;
  B-J4DBWMZU4UB7D243: "cannot open" read like a failure). Readiness is by polling a file.

**Shell's, structural (the code is right, and keeping it right takes discipline)**

- One EXIT trap per shell. server_start sets it, and client-test.sh, window-ui.sh, ui-screen.sh and
  window-play.sh each set their own over it; stamp.sh sets two. On 2026-12-09, task/pitch (c4b8323) and
  task/doll-proportions (2ad834e) each added the same `stop_on_exit` helper and the same widening of
  server_start to env.sh, in parallel, which then had to be reconciled. That is the shell asking for a
  supervisor it does not have.
- Starting a server: four ways (B-MAD5VM4UTP2MHXDP: server_start, client-test's start_server, window-ui's
  serve, ui-screen inline), two session-count checks (client-test's stop_server, window-ui's ended), four
  fail-with-the-log helpers (window-ui's and ui-screen's `fail`, frames_fail, and window-play's on keys-stop),
  and six wait-for-a-line loops (server_log_address, the Xvfb display, client-test's doomed client, and on
  the open branches frames_watched_join, pitch_player and window-play's playable wait).
- Return values are globals (server_pid, address, render_path, frames_client_log, log), so every library
  prefixes its names (budget_*, frames_*, window_*) to keep from overwriting a caller's.
- Structured data read as text: cargo's JSON by `sed` (build.sh), content JSON by `sed` (window-play.sh reads
  `"ticks"` and `"tick_hz"`), the stamp's parts by awk and grep in stamp.sh, budget.sh and deploy.sh, the
  client's 26 report lines and its percentile buckets by awk in frames.sh, `/proc/locks` with hand-formatted
  device numbers (budget.sh, with a stated btrfs blind spot).
- 28 `shellcheck disable` lines, most of them SC2086 for word lists passed unquoted on purpose.
- The verdict logic is tested only end to end: stamp-test.sh runs 20 cases through the real stamp, each
  begin and end sampling the machine for a second, and costs 3 to 6 s of the suite's 120 s budget
  (suite-stamp's CI runs 48156282064 and 48159867905).

### Root cause

Shell is right for what it was first: linear glue that runs a compiler, a linter or ssh and stops at the first
failure. It is wrong for four things the harness grew into:

1. **Process supervision.** Several children with lifetimes, readiness by a log line, cleanup on every exit
   path, process groups. Shell has one trap per signal per shell and no ownership, so cleanup is a global
   that each script re-establishes.
2. **Structured data.** The stamp, cargo's and content's JSON and the client's report are records, and the
   harness reads them as text with three tools (sed, awk, grep) whose failure is usually an empty string.
3. **Judgement.** pass, fail and void (budget_judge, stamp verify, frames' gates) is a small decision table.
   In shell it lives in exit codes and `|| die`, tested only by running the machine.
4. **Shared library code across branches.** Without modules, types or local scope, a helper is a prefixed
   global in a sourced file, and two branches growing the same helper do not collide until they merge.

The glue (build, check, setup, CI, the zig wrappers, the header, the fixtures) has none of these, and its bug
history is toolchain bugs, not shell bugs.

## Approach

**Recommendation: move the harness, not the glue, into one Rust crate, `tools/harness` (binary
`mork-harness`), one layer at a time, each layer's shell deleted in the merge that replaces it. The glue
stays shell, under two new gates.**

The crate:

- Depends on nothing in the workspace (not mork-core, not test-support), so it builds in seconds, never waits
  on the core, and an edit to the core never rebuilds it. External crates: none beyond what the lockfile
  already builds with the same features (serde_json, as tools/content takes it), so no second build of a
  shared dependency.
- Lives in the workspace under the workspace lints, checked by the same clippy step.
- Is built by build.sh first (`cargo build --release -p mork-harness`, through the same linker wrappers, so it
  keeps the glibc floor) and shipped in the bundle beside the binaries; env.sh names its path once.
- One subcommand per job: `stamp`, `suite`, the scenarios, `frames`, `bundle-run`. Pure logic (stamp parts,
  verdicts, report parsing, budget arithmetic) is unit-tested in-process; only the readers of `/proc` and
  sysfs keep a test against the real machine.
- One supervisor type: a child process with a guard that kills its process group and reaps it on drop, a
  panic included; a wait-for-line with a deadline that reports what the log said. That replaces the EXIT
  traps, stop_on_exit, kill_tree, the `pkill -P` calls and the six poll loops.

**Migration order.** Each step replaces a whole layer behind the same command-line surface its callers use,
and deletes the shell in the same merge. No step leaves two implementations of one job.

1. **The measurement law first** (stamp.sh, budget.sh's judgement, stamp-test.sh, test.sh's suite_judge).
   It has the most parsing, the densest judgement and a record format three scripts read; its callers use a
   narrow interface (`stamp.sh begin|end|verify|...`), so they switch to `mork-harness stamp ...` by one edit
   each, and the stamp file's format stays as it is, so stamps already taken still verify. stamp-test's 20
   cases become unit tests over a parsed stamp, so the suite also gets most of its 3 to 6 s back. The
   B-IDEIVQTQMJ7AFTIP fix rides with it. build.sh's checkout check calls the new `stamp identity`.
2. **The suite runner** (test.sh, budget.sh's steps and quiet wait): the step list stays a readable table in
   one place; the quiet wait and the lock check move with it, which is where B-UCR4M424T5FAWCH3's change to
   the wait would then land.
3. **The process layer and the scenarios**: env.sh's server_start and window_client become the supervisor;
   client-test.sh, window-ui.sh, window-smoke.sh, ui-screen.sh and (once merged) window-play.sh and pitch.sh
   become scenarios in the crate. B-MAD5VM4UTP2MHXDP is met by construction. This step waits until task/pitch,
   task/doll-proportions and task/keys-stop have merged, since all three edit env.sh and frames.sh.
4. **The frame runs** (frames.sh and its six callers): the report lines and percentile gates become typed
   parses; B-AHDLGENGYCIIONZC (judge every measurement's load) becomes one call to step 1's verdict.
5. **bundle-run**, whose job is process-tree supervision; deploy.sh and bundle.sh stay shell (ssh, tar, cp)
   and call the binary.

What stays shell, for good: build.sh, the zig wrappers, header.sh, deps.sh, vendor.sh, glibc-floor.sh,
content.sh, fixtures.sh, lint-c.sh, ui-analyze.sh, check.sh, ci-shots.sh, deploy.sh, bundle.sh, the mise
tasks and env.sh's paths. The two gates, done first since they are cheap and independent of the migration:

- `check` refuses a file under `scripts/`, `mise-tasks/` or `.githooks/` that is neither executable nor a
  sourced library declaring `# shellcheck shell=`, so no script escapes the lint or the run.
- The rule for where a new script goes, as a decision: a script that supervises more than one process, parses
  structured data or judges a result is harness code and goes in the crate; a script that runs tools in a line
  and stops at the first failure is glue and stays shell.

**Cost.** About 1.8k lines of shell, of which 0.3k is stamp-test, become an estimated 2 to 2.5k lines of Rust
with their tests, over five units. The crate's cold release build is not measured; it must be, in step 1, and
stated against the suite's lead time (task/suite-lead-time's friction): an estimate from its size, with no new
dependency builds, is seconds. No new toolchain, on CI or on Windows.

## Alternatives considered

**A. Stay in shell with stronger rules.** One helper library (one server start, one stop_on_exit, one
wait-for-line), shellspec or bats tests for the libraries, the exec-bit gate, bash with pipefail where pipes
are used. Cost: small, a few hundred lines moved, one test tool pinned in mise. Removes: the duplication and
the lost exec bit. Leaves: the one-trap model, globals as returns, records read as text, verdicts tested only
end to end, and the next branch that grows a helper in parallel. The rules have to be held by review, and
review 2 already found the four server starts after they were written. It treats symptoms; its gate and its
library are worth keeping for the glue that stays, which is why the recommendation takes them.

**B. Janet via chirp.** chirp is a single-maintainer, pre-1.0 Janet distribution (0.13.2) with signed
releases for Linux and Windows, which mise could pin through its GitHub backend, so CI and Windows are not
the obstacle. Janet has structured data, PEGs and `os/spawn`, so it would remove the text parsing. It does not
give types, so the verdict table and the stamp's record stay checked only by tests. It is a seventh language
beside C, Rust, Luau, Jsonnet, JavaScript (the fixtures) and shell, and mork already retired a Janet host
partly for its fluency among modders and LLMs (D-XWZZ4ZLC54CTEBWR); the agents who write most of mork's code
are less fluent in it than in Rust or shell. Rejected: it trades one weak language for a less familiar one
and buys less than Rust does.

**C. All of it in Rust, glue included.** One language for every script. Rejected: build.sh must run before
anything is compiled, and the zig wrappers are called by rustc as linkers; moving them in brings a bootstrap
problem and a build-system crate D-25NNWIRHCCKJBMSL decided against ("small scripts, no generator"). The glue
has no shell-shaped bugs to remove.

**D. Scenarios as nextest tests instead of harness subcommands.** client-test's and window-ui's scenarios
are tests, and nextest already gives a process per test, timeouts and reporting (D-LBWFFPODJ6TRMWGB), which is
the buy-not-build answer for them. Not rejected; left to step 3's design. Against it: each scenario must run
per C variant (linux, asan, windows under wine) against binaries built outside cargo, which nextest knows
nothing of, and the suite's budget counts steps, so the scenarios need their own nextest invocation and
filter. Step 3 weighs a test crate under nextest against harness subcommands; the supervisor type is the same
either way.

## Risks & open questions

- **Bootstrap.** build.sh needs the stamp's identity before it builds anything. Building the harness first is
  cheap only while the crate depends on nothing in the workspace; that is a rule of the crate, to be stated
  in its Cargo.toml.
- **Feature unification.** If the harness takes a shared dependency with other features than the workspace's
  other users, cargo builds it twice. Step 1 checks the lockfile and the build log.
- **Bundle portability.** The bundle today needs only a shell on the target. A harness binary needs the same
  glibc floor as the server; built through the same wrapper, it gets it, and glibc-floor.sh checks it.
- **Windows.** Nothing in the harness runs on Windows today (CI's windows job cross-builds on Linux).
  B-62X67LUUJ2HQHUJN (real Windows in CI) would need the scenarios on Windows: a Rust harness runs there,
  the shell one would need Git Bash and has no `/proc`. That favours the recommendation but is not its reason.
- **In-flight branches.** task/pitch, task/doll-proportions and task/keys-stop edit env.sh, frames.sh and add
  scenarios. Step 1 does not touch those files; step 3 waits for them to merge.
- **The stamp format.** It stays line-per-part text so that old stamps verify and deploy's verify-folder keeps
  working. Whether it should become JSON is a separate call, not part of this move.
- **Open for the owner:** whether to take the recommendation, A instead, or nothing; and whether step 3 tries
  nextest for the scenarios (D) first.
