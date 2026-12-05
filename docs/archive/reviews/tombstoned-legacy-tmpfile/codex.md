# Review: android_system_core PR 4 at `9c345d0c`

Verdict: the fallback works on the measured kernel, and the retained logs prove that it executed. Two failure paths remain serious enough to fix before merge: name collisions abort `tombstoned`, and a partial proto/text commit can pair artifacts from different crashes.

## Ranked findings

1. **SERIOUS — `[proved]` A stale-name collision aborts `tombstoned`.**  
   [tombstoned.cpp:188](debuggerd/tombstoned/tombstoned.cpp:188) increments the serial once and calls `openat(..., O_CREAT|O_EXCL)`. `EEXIST` reaches `PLOG(FATAL)` at line 197. A failed startup cleanup followed by PID reuse therefore restores the original service-wide failure. Retry `EEXIST` with successive serials and add a stale-name regression test.

2. **SERIOUS — `[computed]` A partial proto/text commit can publish mismatched crashes.**  
   [tombstoned.cpp:537](debuggerd/tombstoned/tombstoned.cpp:537) ignores the proto rename result and then independently commits text at line 545. If proto rename succeeds and text rename fails, the new `.pb` replaces its predecessor while the named-path `renameat()` preserves the old text tombstone. The retained `agy.md` review first identified this case; the source trace confirms it. Treat the pair as one generation and remove both final names on a partial commit, with injected rename-failure coverage.

3. **MEDIUM — `[computed; occurrence hypothesis]` Startup cleanup has broader ownership than its claim.**  
   [tombstoned.cpp:280](debuggerd/tombstoned/tombstoned.cpp:280) deletes every entry beginning `.temporary_`; it neither validates the `<pid>_<serial>` grammar nor establishes that the creating process is dead. A concurrent peer loses its active source name and later receives `ENOENT` from `renameat()`. The init file defines one normal service, so concurrent occurrence remains a hypothesis. Enforce singleton ownership or encode and validate an instance identity before sweeping.

4. **MEDIUM — `[measured]` Device validation does not qualify the deployed SELinux domain.**  
   Retained `logcat-stream.txt:35930-35962` proves `.temporary_3921_0` receives `append` and `rename`, followed by `tombstone_00`. The same records show `permissive=1` and `scontext=u:r:init:s0`, caused by the bind-mounted test route. The test proves fallback execution but leaves enforcing `u:r:tombstoned:s0` behavior and `/data/anr` untested. Validate a normally labelled binary under enforcing SELinux for both queues.

5. **MEDIUM — `[proved]` Cleanup failures lose their diagnostic and retry state.**  
   [tombstoned.cpp:91](debuggerd/tombstoned/tombstoned.cpp:91) ignores `unlinkat()` failure and clears `temp_name` regardless. The destructor therefore only attempts the unlink; it does not guarantee it. Log the failure before clearing ownership. The startup sweep also omits a terminal `readdir()` error check.

6. **LOW — `[proved]` The startup scan and deletion can address different directories.**  
   [tombstoned.cpp:282](debuggerd/tombstoned/tombstoned.cpp:282) reopens `dir_path_`, while line 290 deletes through the earlier `dir_fd_`. Directory replacement between those lookups makes the scan names come from one directory and deletion target another. Use `dup(dir_fd_)` plus `fdopendir()`.

7. **LOW — `[proved]` The stored directory association is not enforced at commit.**  
   [tombstoned.cpp:192](debuggerd/tombstoned/tombstoned.cpp:192) records `artifact.dir_fd`, but [rename_tombstone_fd():481](debuggerd/tombstoned/tombstoned.cpp:481) uses the caller’s descriptor for both source and destination. Current call tracing maps creation and completion through the same queue, so current behavior holds. Assert equality or use `artifact.dir_fd` for the source to preserve the invariant across later refactors.

8. **LOW — `[proved]` Comments and change text overstate their evidence and scope.**  
   [tombstoned.cpp:68](debuggerd/tombstoned/tombstoned.cpp:68) attributes named files only to a kernel lacking `O_TMPFILE`, although filesystem `EOPNOTSUPP` takes the same path. Lines 184-187 say the kernel “opens the directory itself”; the VFS rejects the write open, so it returns no directory descriptor. “Tombstone path” also excludes the `trace_*` ANR queue. The workaround comment presents the exact `EISDIR` result as generic documented behavior instead of marking its measured kernel scope. Product names do not appear as code rationale; the PR body’s Galaxy Nexus name and the commit’s `tuna` name occur as measurement platforms, which complies with the rule.

9. **LOW — `[proved]` The pull-request record lacks reproducible evidence locators and regression coverage.**  
   [pr-body.md:9](<pr-body.md:9>) names `m tombstoned` without the invocation environment or retained output. Line 15 says only “private evidence store.” Line 11 records `debuggerd_test` as not run. The diff adds no fallback, collision, destructor, startup-sweep, ANR, or partial-commit test. The commit format and wrapping are sound, but `git log -1` and PR-body line 3 overstate loss as “every” crash and ANR; intercepted requests bypass queue-file creation at [tombstoned.cpp:352](debuggerd/tombstoned/tombstoned.cpp:352).

## Claim audit

1. **`[measured + proved]` Confirmed for the tested 3.4.83 kernel; narrow the generalization.**  
   `/usr/include/asm-generic/fcntl.h:87-92` defines `O_TMPFILE` as `__O_TMPFILE|O_DIRECTORY` specifically to fail on older kernels. Retained `logcat-stream.txt:33402` measures `EISDIR`. Source lines 182-183 prove that only `EISDIR` and `EOPNOTSUPP` trigger fallback. Vendor backports make “every kernel before 3.11” broader than the evidence.

2. **`[proved]` Confirmed on the success path; falsified as unconditional.**  
   Lines 188-194 create an exclusive same-directory file, and lines 479-486 atomically replace the final name. Readers cannot observe a partly written final pathname after a normal completion. `EEXIST` abort and partial pair commit remain uncovered.

3. **`[proved]` Ownership transfer is sound; cleanup guarantee is overstated.**  
   Move operations clear the source name, and successful rename clears the destination name, preventing double unlink. Destructor and startup cleanup attempt deletion; error paths can leave the file behind.

4. **`[proved]` The anonymous commit path is unchanged; process startup is not.**  
   Empty `temp_name` reaches the original unlink-plus-`linkat("/proc/self/fd/...")` sequence at lines 490-507. All kernels now also execute the new startup sweep at line 150.

5. **`[measured]` Confirmed, including direct fallback attribution.**  
   `logcat-stream.txt:35930-35962` records named temporary append, rename, and `tombstone_00`; lines 36566-36613 record the corresponding camera crash and `tombstone_01`. Those events exclude an anonymous-inode explanation. The permissive, bind-mounted execution limits the deployment claim.

## Related conjecture

**`[hypothesis]` Legacy kernels may fail the first-stage `snapuserd` transition through the same unguarded-new-kernel mechanism.**  
[snapuserd_transition.cpp:367](init/snapuserd_transition.cpp:367) calls `SYS_execveat` and makes every error fatal at line 370. A 3.4 kernel without a vendor backport should return `ENOSYS`.

- **Falsifier:** affected legacy targets never enable first-stage `snapuserd`, or their kernels backport `execveat`.
- **Cheapest test:** first inspect the target configuration for first-stage `snapuserd`; if enabled, run an isolated `SYS_execveat` probe and record whether the kernel returns `ENOSYS`.

## Verification boundary

`git rev-parse HEAD` returned the requested commit. `git status --short` and `git diff --check HEAD^ HEAD` produced empty output. The review changed no file, touched no device, and reran neither the Android build nor `debuggerd_test`.