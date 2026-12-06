# Reconciliation: android_system_core pull request 5

Reviewed head: 5c5cac5. Reviewers: codex, agy (owner choice). Advisor last.

1. codex 1 / agy 1, blocking: the path was recorded before restorecon ran or succeeded. Fixed in 05e9d1c: FixupSysPermissions() returns whether the recursive relabel succeeded, and only then is the path recorded.
2. agy 2, blocking: attributes added after the first event and announced by a change uevent kept their label. Fixed in 05e9d1c for entries directly under the device directory: the record holds the entry count of that directory, and a change relabels when the count moved. Boundary: an attribute added inside an existing subdirectory leaves the count unchanged and skips the relabel; genfs labels still apply at creation.
3. codex 2, blocking: parallel coldboot leaves files directly inside a configured root unlabeled, and the original claim said coldboot covers every path. Fixed in 05e9d1c: coldboot relabels are skipped (skip_restorecon_), return false, and leave no record, so the first change after coldboot relabels once as before.
4. codex 3 / agy 3, nit: stale entries after a lost remove or a move. Boundary: one string and a count per stale path; remove still erases. Left as is.
Device: idle ueventd ticks per 20 s 649/754 (stock) -> 58/60 (05e9d1c); scroll interval 18.1/18.2 ms (unchanged).

Build: init_second_stage and init_first_stage at 05e9d1c (job 773), rc 0.
Not run: a cold boot with this init (coldboot path), and a change uevent after a directory gained an entry; both are round-37 checks.
