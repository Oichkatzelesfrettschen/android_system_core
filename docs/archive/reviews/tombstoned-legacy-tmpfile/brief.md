# Brief: android_system_core pull request 4 at 9c345d0c7cc2af24740928f3e36e658f34b9eeca

Read first: <local>/AGENTS.md, then the sections "Comments, commits and pull-request detail" and "Reviews and merges detail" of <local>/reference.md, then any AGENTS.md in the repository. Work read-only: change no file except your report; never commit, push, stash, fetch, or touch a device; spawn no subagents; use no MCP tools. You may run git, grep, rg, shellcheck, sh -n, and compilers for a syntax check in a scratch directory outside every repository. Keep each command under 5 minutes.

Material:
- The working directory is a checkout of the pull request head 9c345d0c7cc2af24740928f3e36e658f34b9eeca (branch fix/tombstoned-legacy-tmpfile).
- The exact pull request diff is pr.diff (from gh pr diff); read it first, since the local base ref may be stale. Read surrounding code in the checkout.
- The pull request body is pr-body.md.

## Claims under review (each is a claim, not a fact; justify or falsify it)

1. A kernel before 3.11 ignores __O_TMPFILE, so open(dir, O_TMPFILE|O_WRONLY) of the tombstone directory fails with EISDIR; the fallback triggers on EISDIR or EOPNOTSUPP only. Status: measured on kernel 3.4.83. Falsifier: another errno the same kernel returns (for example EINVAL from O_DIRECTORY combined with write access, or ENOENT), or an older-kernel path where O_TMPFILE silently opens the directory itself read-write.
2. The fallback creates an exclusive named file (.temporary_<pid>_<n>) with O_CREAT|O_EXCL in the same directory, and rename_tombstone_fd() moves it onto the artifact path with renameat(). Status: source plus measured. Falsifier: a name collision path that loops forever or fails on a stale file, a counter overflow, rename across a directory boundary (tombstones vs anrs), a lost fd-to-name association when the artifact is moved between queues, or a racing reader that sees a partial tombstone at the final name.
3. A CrashArtifact that never commits unlinks its file in its destructor; the queue removes leftovers from a dead tombstoned at startup. Falsifier: a double unlink after a successful rename (deleting the committed tombstone), a move constructor or move assignment that leaves two owners of the name, a startup sweep that deletes real tombstones or files of a live peer, or an unlink with the wrong directory fd.
4. Kernels with O_TMPFILE keep the anonymous-inode path unchanged (linkat through /proc/self/fd). Falsifier: any behavior change on that path in the diff.
5. Device: before the change, tombstoned aborts per crash request; after it, SIGSEGV of sleep 30 writes tombstone_00 and tombstone_00.pb, and a camera HAL crash writes tombstone_01 with a full backtrace. Status: measured with the binary bind-mounted. Falsifier: a reason the measurement would pass without the fallback path.

## Questions to answer

- Defects: code, comments and commit messages, with file:line. Check comments against the workspace comment rules (no provenance, no stock-vendor product names as reasons, evidence class marked).
- Missing cases: error paths, concurrency, ownership and cleanup the change does not cover.
- Conjecture: a related defect the same mechanism predicts elsewhere, with its falsifier and cheapest test.

Report ranked by consequence, every finding tied to a file:line or a command with its output, each marked proved, computed, measured or hypothesis. Print the report as your answer, under 150 lines.
