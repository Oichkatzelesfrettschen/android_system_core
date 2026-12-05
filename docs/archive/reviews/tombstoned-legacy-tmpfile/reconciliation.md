# Reconciliation: android_system_core #4, round 1

Head under review: 9c345d0c7cc2. Reviewers: codex (gpt-daybreak-blue-latest, high), agy (gemini-4-hydrogen-high); owner choice 2026-12-05. Fix commit: f318784 (one commit on top of the head).

| # | Finding (reviewers) | Disposition | Evidence |
|---|---|---|---|
| 1 | EEXIST on the O_EXCL named temporary reaches PLOG(FATAL) (codex, agy) | Fixed: up to 64 successive serials before the fatal log | device, tuna kernel 3.4, SELinux permissive: with .temporary_<pid>_2 planted, the second crash wrote tombstone_08 and tombstone_08.pb and tombstoned kept its pid |
| 2 | Partial proto/text commit pairs artifacts of different crashes (codex, agy) | Fixed: proto and text commit as one generation; a partial commit unlinks both final names; a queue with no proto path keeps its text | source; the partial branch is not exercised on the device |
| 3 | Startup sweep reads names through a second path lookup and unlinks any .temporary_ prefix (codex, agy) | Fixed: the scan opens dir_fd_ itself and unlinks only .temporary_<digits>_<digits> | device: .temporary_99999_0 removed, .temporary_junk kept |
| 4 | Sweep of a concurrent instance's files (codex) | Boundary: the init file defines one tombstoned service; the grammar check narrows the sweep | init rc |
| 5 | discard() ignores unlinkat failure; readdir error unchecked (codex, agy) | Fixed: PLOG(WARNING) before clearing ownership; errno checked after readdir | source |
| 6 | rename_tombstone_fd ignores artifact.dir_fd (codex, agy) | Fixed: the named path renames from the artifact's own directory | source |
| 7 | Comments overstate scope and evidence (codex, agy) | Fixed: both triggers named with evidence class; "tombstone or ANR trace" | diff |
| 8 | Enforcing SELinux and the ANR queue untested (codex) | Boundary, residual risk: tombstoned.te grants rename on tombstone_data_file (create_file_perms) but not on anr_data_file, so the ANR fallback needs a companion sepolicy change on an enforcing device | system/sepolicy private/tombstoned.te:19 |
| 9 | Regression tests and PR evidence (codex, agy) | Boundary: debuggerd_test not run; PR body now names the device run and its limits | PR body |
| 10 | snapuserd execveat / memfd_create on kernels before 3.17-3.19 (codex, agy conjecture) | Boundary: separate topic, hypothesis | |

Device run of the first fix build (job 759) aborted at startup: fdsan reported that fdopendir received a descriptor still owned by a unique_fd. Fixed in the same commit by releasing the descriptor before fdopendir and closing it on failure (job 760, binary 3c7897c2); the device run above used that build.

Advisor: the commit body now records the device run and its limits; the sepolicy gap is a named residual risk.
