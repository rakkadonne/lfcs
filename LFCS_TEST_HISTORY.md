# LFCS Test History (Append-Only)

**Purpose:** Detailed, durable record of every assessment attempt, including every question's score and execution profile. This file is intentionally separate from the compact progress snapshot. Preserve old attempts; append new records rather than rewriting history.

**Rules:** Follow the grading and assessment modes in `LFCS_MASTER_SYLLABUS.md`. Do not fabricate time, resource use, evidence, or independence. If the learner cannot remember a field, record `not reported`. If system evidence is missing, mark the result `unverified`.

## Index

| Attempt ID | Date | Type | Mode | Total score | Key outcome | Progress snapshot updated? |
|---|---|---|---|---:|---|---|
| BASELINE-01 | 2026-12-16 | Baseline | Open-reference | 60.4 / 100 avg. (provisional) | 5 questions; sampled gaps diagnosed; no mastery awarded | Yes |
| D01-MASTER-01 | 2026-12-20 | Daily master test | Open-reference | 70.8 / 100 avg. (provisional) | 6 questions; storage/text strongest; shared permissions and integrated troubleshooting need retest; no mastery awarded | Yes |

## How to append an attempt

Copy the template below for each daily, weekly, baseline, retest, or final simulation. Give each attempt a unique ID such as `BASELINE-01`, `D01-MASTER-01`, `W01-TEST-01`, `RETEST-E11-02`, or `FINAL-SIM-01`. Every question needs its own permanent ID and a separate score/profile. Preserve the original task prompt or a faithful summary so future attempts can be compared fairly.

---

## On-demand Targeted Practical Tests (TPTs)

A TPT is learner-triggered and may be taken at any time. Its scope is one or more selected objective IDs, domains, and/or recorded weaknesses. It follows the same multi-question practical format, assessment modes, per-question rubric, and execution-profile requirements as other practical tests. Use attempt IDs such as `TPT-001` and question IDs such as `TPT-001-Q01`. Record the selected scope clearly in the attempt metadata and append the complete attempt here. Also add a compact result entry to `LFCS_PROGRESS.md` and update relevant objective statuses and weaknesses only when supported by evidence. A TPT supplements scheduled daily and weekly tests; it does not replace them by default.

## Attempt template

### Attempt metadata

- **Attempt ID:**
- **Date:**
- **Type:** baseline / daily master test / targeted practical test (TPT) / weekly test / retest / final simulation
- **Study day / week:**
- **Assessment mode:** Open-reference / Documentation-only / Closed-help
- **Lab distro/version:**
- **Start time / end time / total elapsed:** (learner-reported)
- **Planned duration:**
- **Allowed resources:**
- **Actual resource summary:** man pages/local docs; internet; AI/human help; hints
- **Overall score:** `__ / __`
- **Objective/domain coverage:**
- **Safety flags:**
- **Evidence status:** verified / partially verified / unverified
- **Summary:** what went well, most important gap, and plan change if any

### Question record (duplicate once per question)

#### Question metadata
- **Question ID:** (permanent, e.g. `D03-Q02`)
- **Attempt ID:**
- **Scenario title:**
- **Difficulty:** D1 / D2 / D3 / D4
- **Objective IDs:**
- **Task prompt / required end state:**
- **Constraints and safety boundaries:**
- **Time budget:**
- **Allowed resources:**
- **Required evidence:**

#### Result and rubric
- **Task score:** `__ / 100` (or declared alternate max)
- **Correctness / required end state:** `__ / 40`
- **Reliability and persistence:** `__ / 20`
- **Troubleshooting and method:** `__ / 20`
- **Explanation and verification:** `__ / 20`
- **Safety flag:** none / caution / critical
- **Result:** pass / partial / fail / unverified
- **Grader rationale:** cite observed evidence; explain deductions and credit
- **System-state evidence:** relevant output/config/state; redact secrets
- **Persistence check:** not applicable / passed / failed / not tested
- **Functional/security verification:** what was checked and result

#### Execution profile (track separately; not automatically deducted from task score)
- **Elapsed time:** learner-reported; exact or approximate
- **Man pages used:** pages/commands and minutes, or none/not reported
- **Other local docs / `--help`:** details and minutes
- **Internet used:** yes/no/not reported
- **Internet searches/pages and minutes:** list or not reported
- **AI/human help:** none / hint / partial solution / substantial help; details and timing
- **Independent completion:** yes / partial / no
- **Command/approach summary:** enough to understand method, not necessarily a full transcript
- **Mistakes and recovery:** symptoms, false starts, recovery and root cause
- **Evidence supplied by learner:** output, configuration, screenshots, test results, or self-report
- **What remains unverified:**
- **Comparison with prior attempt:** faster/slower; more/less help; better/worse verification; changed errors
- **Next retest:** objective, changed scenario, target difficulty, timing/resource policy, due trigger

#### Question disposition
- **Objective status change:** none / NS→DG / DG→IP / IP→RV / etc.
- **Reason for status change:**
- **Review interval / trigger:**
- **Notes for next LLM:**

---

## Attempts


---

## BASELINE-01 — Baseline practical assessment

### Attempt metadata
- **Attempt ID:** BASELINE-01
- **Date:** 2026-12-16
- **Type:** Baseline
- **Study day / week:** Setup / Day 0
- **Assessment mode:** Open-reference
- **Lab distro/version:** Debian GNU/Linux 13 (trixie); Rocky Linux 10.2 (Red Quartz)
- **Lab access:** Two VMs, SSH access, internet available, snapshots/rollback available on both (reported before assessment)
- **Total elapsed:** 95 minutes, learner-reported (Q01 10m + Q02 25m + Q03 20m + Q04 15m + Q05 25m). Nominal planned duration was 75 minutes.
- **Allowed resources:** Man pages, local docs, internet (Open-reference)
- **Actual resource summary:** Man pages reported for all five questions. Internet search explicitly reported in Q04 to identify Cockpit on port 9090. No AI/human assistance reported. Exact search terms/time not reported.
- **Overall score:** Provisional arithmetic mean **60.4 / 100** across five diagnostic task scores; not an LFCS exam score.
- **Objective/domain coverage:** E01–E08, E10–E11; U01–U06; S01–S08, S13; N01–N07; O01–O05, O15.
- **Safety flags:** Caution only: stopped `cockpit.socket` during investigation and restarted it later. No evidence of SSH, firewall, or storage changes.
- **Evidence status:** Partially verified from pasted command output; persistence/reboot behavior and some required end-state checks were not demonstrated.
- **Summary:** Useful shell, systemd, network and storage command discovery; significant gaps in shared-directory inheritance, storage metadata/inodes/fstab, DNS diagnosis, process resource usage, and package ownership lookup. No objective is mastered from this baseline.

### BASELINE-01-Q01 — Log creation, filtering, backup, link and permissions
- **Difficulty / objective IDs:** D1–D2; E01–E08, E10–E11
- **Learner result:** Complete; learner-reported 10 minutes; man pages used; self-rated intermediate with some effort.
- **Task score:** **78 / 100**
- **Rubric:** Correctness 32/40; reliability/persistence 14/20; troubleshooting/method 17/20; explanation/verification 15/20.
- **Rationale:** Created a five-line log with multiple levels, filtered the error line, wrote `wc -l` output to a count file, copied a backup, created a symbolic link, and set `user.log` to mode 640. Displayed source, backup, link target content, and filtered/count output. The count was present as `1 user-error.log` but not separately reported as a numeric answer. Other generated files retained default permissions; the required permission target appears to apply specifically to `user.log`. The hard-link attempt failed because the name already existed; the symbolic link remained valid. Backup content matched visually, but no `cmp`/hash check.
- **Execution profile:** 10 minutes; man pages (`echo`, `grep`, `ln`) reported; no internet/AI/human help reported. Independent completion: yes, with some effort.
- **Evidence supplied:** Command transcript, `ls -l`, `cat`, `wc` output, and explanation of `echo -e`, redirection and octal permissions.
- **What remains unverified:** Exact count reporting in required format; systematic verification of every artifact; backup comparison beyond displayed matching content.
- **Next retest:** Changed log levels/filename; require a pipeline or equivalent that clearly reports matching lines and count, then verify mode, link, and backup with explicit evidence.

### BASELINE-01-Q02 — Users, group and shared workspace
- **Difficulty / objective IDs:** D2; U01–U06
- **Learner result:** Partial; learner-reported 25 minutes; man pages used.
- **Task score:** **52 / 100**
- **Rubric:** Correctness 24/40; reliability/persistence 8/20; troubleshooting/method 12/20; explanation/verification 8/20.
- **Rationale:** Created group `baseline-test` (GID 2001) and two users (UIDs 2011/2012) with that primary group. Created `/var/baseline-test`, assigned group ownership, and set directory mode 770. Initial file creation worked, but cross-user append was denied until ownership/modes were adjusted. Final shown files were root-owned, group `baseline-test`, mode 660; second user successfully appended to the first file after corrections. The requested inheritance behavior was not configured or verified; directory listing did not show setgid (`s`) and no child-directory test was provided. The learner conflated sticky bit with group inheritance; sticky bit and setgid serve different purposes. Account lookup attempts used invalid `getent` database names; `getent group baseline-test` and `/etc/passwd` grep gave partial evidence.
- **Execution profile:** 25 minutes; man pages (`chmod`) reported; no internet/AI/human help reported. Independent completion: partial. Multiple typos/invalid commands and permission/ownership iterations; recovery eventually allowed shared file writing.
- **Evidence supplied:** `groupadd`, `useradd`, `chown`, `chmod`, `su`, file-write/append tests, `getent`, and final listing/output.
- **What remains unverified:** New child directories inherit group ownership; intended shared-directory delete semantics; final effective access from both users across files and subdirectories.
- **Next retest:** Set up a fresh shared tree and verify group inheritance, file creation, directory creation, write access and deletion behavior as two users. Explain setgid vs sticky bit vs default ACL.

### BASELINE-01-Q03 — Storage inventory and persistent mounts
- **Difficulty / objective IDs:** D1–D2; S01–S08, S13
- **Learner result:** Partial; learner-reported 20 minutes; man pages used.
- **Task score:** **46 / 100**
- **Rubric:** Correctness 21/40; reliability/persistence 7/20; troubleshooting/method 10/20; explanation/verification 8/20.
- **Rationale:** Used `lsblk`, `df -h`, and `du` on Debian and Rocky. Correctly distinguished `du` directory usage from `df` filesystem capacity in practice, and recognized `/etc/fstab` as the persistent-mount configuration file. Did not provide filesystem types, UUIDs/labels, inode capacity, or a concrete safe fstab validation/recovery workflow. `du` output contained expected permission errors and transient `/proc` races; suppressing stderr hid these but did not add missing metadata. Rocky output showed LVM root and separate `/boot`, but filesystem metadata was not captured.
- **Execution profile:** 20 minutes; man pages reported; no internet/AI/human help reported. Independent completion: partial.
- **Evidence supplied:** `lsblk`, `df -h`, `du` output on both VMs and written self-assessment.
- **What remains unverified:** Filesystem types/UUIDs, inode capacity, mount source/options, full block-device metadata, fstab syntax validation and recovery plan.
- **Next retest:** Read-only inventory requiring filesystem type/UUID, mount source, free blocks and free inodes; explain how to validate fstab and recover from a bad entry without actually risking boot.

### BASELINE-01-Q04 — Network configuration and diagnosis
- **Difficulty / objective IDs:** D2–D3; N01–N07
- **Learner result:** Partial to complete; learner-reported 15 minutes; man pages and an internet search reported.
- **Task score:** **70 / 100**
- **Rubric:** Correctness 30/40; reliability/persistence 14/20; troubleshooting/method 13/20; explanation/verification 13/20.
- **Rationale:** Collected interface addresses, routes, resolver configuration, listening sockets, SSH status and logs on both distros. Identified the distro-specific service name difference (`ssh` on Debian vs `sshd` on Rocky). `nslookup debian` timed out against configured resolvers, while `ping debian` on Debian resolved via local host mapping to 127.0.1.1; this does not demonstrate public DNS resolution. Rocky had no `nslookup` command; public hostname resolution was not successfully tested. Ping to a peer IP worked on one path, while a forced interface/source path failed; the evidence is insufficient to conclude routing is the only cause. Correctly identified Cockpit at TCP 9090 and tested its listener by stopping `cockpit.socket`; Q05 later shows it was started again. SSH attempt to peer reached authentication but failed credentials, so it is not a network reachability failure.
- **Execution profile:** 15 minutes; man pages reported and internet search to identify Cockpit on port 9090; exact query/time not reported. No AI/human help reported. Independent completion: partial-to-strong for evidence collection.
- **Evidence supplied:** `ip a`, `ip route`, `/etc/resolv.conf`, `ss -tulpn`, `systemctl status ssh/sshd`, `journalctl`, `ping`, `curl`, and SSH attempt output.
- **What remains unverified:** Public DNS resolution, resolver reachability/health, successful name-to-address result, and a complete layered diagnosis separating DNS, routing, and listener issues.
- **Next retest:** Test a known public hostname using system name-service tools; compare with direct IP reachability; inspect resolver, route and listener separately. Avoid changing network configuration without rollback.

### BASELINE-01-Q05 — Services, process usage and packages
- **Difficulty / objective IDs:** D2–D3; O01–O05, O15
- **Learner result:** Partial; learner-reported 25 minutes; man pages used.
- **Task score:** **56 / 100**
- **Rubric:** Correctness 23/40; reliability/persistence 10/20; troubleshooting/method 11/20; explanation/verification 12/20.
- **Rationale:** Compared active/running with enabled/disabled using `systemctl status`, inspected service logs, and found process information with `ps aux | grep ssh`. Recognized `apt` on Debian and `dnf` on Rocky from prior knowledge, but no systematic distro/package-manager discovery workflow was demonstrated. No actual executable-to-package ownership query was completed. DNF help output exposed `provides`, but it was not used. Resource consumption for a target process was not successfully reported. The learner articulated a sensible general recovery method: inspect the unit/configuration and logs before restart.
- **Execution profile:** 25 minutes; man pages (`ps`, `pgrep`) and `apt --help`/`dnf --help` reported; no internet/AI/human help reported in this question. Independent completion: partial. `lsmem` was tried with an invalid argument; service/package exploration continued.
- **Evidence supplied:** `systemctl status`, `journalctl`, `ps`, package-manager help output, and recovery reasoning.
- **What remains unverified:** Process CPU/memory/resource use, package manager identification independent of prior knowledge, package owning an executable, service config validation and any required restart verification.
- **Next retest:** Inspect a running PID's CPU/memory and parent/service relationship; identify package tools from distro/package database evidence; query package ownership for a known executable on both Debian and Rocky without installing anything.

### Cross-question interpretation and disposition
- **Provisional scores:** Q01 78; Q02 52; Q03 46; Q04 70; Q05 56. Arithmetic mean: 60.4/100. This is a diagnostic estimate, not an official exam score.
- **Time:** 95 minutes total, exceeding the nominal 75-minute target; record as actual time, not a score penalty by itself.
- **Strongest demonstrated areas:** Basic shell/file operations and redirection; gathering state with `ip`, `ss`, `systemctl`, `journalctl`, `lsblk`, `df`, and `du`; adapting between Debian and Rocky service/package naming.
- **Highest-priority gaps:** Shared-directory permission model (setgid/sticky/default ACL); storage metadata/inodes/fstab safety; DNS/name-service resolution and layered troubleshooting; process resource inspection; package ownership/provider lookup.
- **Status rule:** Mark sampled objectives `DG` (diagnosed), not `M`. Objectives not sampled remain `NS`. The diagnostic does not satisfy the syllabus mastery gate.
- **Next session:** Multiple short lesson cycles on shared permissions, storage inspection, DNS diagnosis, process usage, and package ownership; then a separate cumulative practical master test and progress/history update.
---

## D01-MASTER-01 — Day 1 cumulative practical master test

### Attempt metadata
- **Attempt ID:** D01-MASTER-01
- **Date:** 2026-12-20
- **Type:** Daily master test
- **Study day / week:** Day 1 / Week 1
- **Assessment mode:** Open-reference
- **Lab distro/version:** Debian GNU/Linux 13 (trixie); Rocky Linux 10.2 (Red Quartz), where specified in the task evidence
- **Start time / end time / total elapsed:** Exact start/end not reported. Learner-reported task times total 59 minutes (Q1 9m + Q2 15m + Q3 7m + Q4 8m + Q5 2m + Q6 18m).
- **Planned duration:** 75 minutes
- **Allowed resources:** Open-reference; man pages/local docs and internet allowed
- **Actual resource summary:** Exact resource use during this test not reported; do not infer from prior lesson activity.
- **Overall score:** Provisional arithmetic mean **70.8 / 100** across six task scores; not an official LFCS score or readiness prediction.
- **Objective/domain coverage:** Shared permissions; storage inspection; process/resource and package ownership investigation; DNS; text processing; integrated troubleshooting.
- **Safety flags:** Caution: do not disable `fs.protected_regular` globally as a generic fix. Sticky bit concerns deletion/rename in shared directories; it is not a general explanation for ordinary append failure.
- **Evidence status:** Partially verified from learner-pasted terminal output and reported task summaries. Some conclusions and state/persistence checks remain unverified.
- **Summary:** Storage inspection and basic text processing were strongest. Shared-directory delete protection and integrated troubleshooting were the largest gaps. Total reported time was within the planned limit. No objective promoted to mastered from this single open-reference test.

### D01-MASTER-01-Q01 — Shared directory permissions and deletion behavior

#### Question metadata
- **Question ID:** D01-MASTER-01-Q01
- **Attempt ID:** D01-MASTER-01
- **Scenario title:** Shared group workspace with collaboration and delete protection
- **Difficulty:** D2
- **Objective IDs:** U01–U06; related shared-permission objectives
- **Task prompt / required end state:** Configure and verify shared group collaboration and intended delete/rename restrictions; test behavior as two ordinary users.
- **Constraints and safety boundaries:** Prefer a minimal, local fix. Do not disable global security safeguards without evidence and a clear requirement.
- **Time budget:** Part of 75-minute test; task time reported as 9 minutes
- **Allowed resources:** Open-reference
- **Required evidence:** Directory ownership/mode, ACL/default ACL, created-file mode, and actual create/write/delete behavior as both users.

#### Result and rubric
- **Task score:** **55 / 100**
- **Correctness / required end state:** Partial; set group ownership, mode `2770`, ACL entries and `umask 006`; created a file with mode `660`.
- **Reliability and persistence:** Group collaboration worked for the tested file; complete delete-protection and persistence verification not demonstrated.
- **Troubleshooting and method:** Used practical permission setup, but the resulting behavior showed the delete restriction was missing.
- **Explanation and verification:** Second user appended successfully, then deleted the file. The successful deletion is direct evidence that the intended delete protection was not in place.
- **Safety flag:** Caution
- **Result:** Partial
- **Grader rationale:** Setgid supports group inheritance; `2770` does not include the sticky bit. Default ACLs and actual resulting permissions should be verified rather than inferred from configuration.
- **System-state evidence:** Learner reported group `baseline-test`, directory mode `2770`, ACL/default ACL setup, `umask 006`, created file mode `660`, successful append by user two, and subsequent deletion.
- **Persistence check:** Not tested in the reported test.
- **Functional/security verification:** Cross-user append passed; delete-protection requirement failed.

#### Execution profile
- **Elapsed time:** 9 minutes, learner-reported
- **Man pages used:** Not reported for this test
- **Other local docs / `--help`:** Not reported
- **Internet used:** Not reported
- **Internet searches/pages and minutes:** Not reported
- **AI/human help:** Not reported for the formal test; do not infer from lesson activity
- **Independent completion:** Partial; functional collaboration was achieved, but the full required end state was not.
- **Command/approach summary:** Set group ownership, `chmod 2770`, ACL/default ACL entries and `umask 006`; created a mode-660 file; tested append and deletion as another user.
- **Mistakes and recovery:** Omitted sticky bit from the final directory mode. Sticky bit and setgid were previously conflated; they solve different problems.
- **Evidence supplied by learner:** Command outputs and summary reported in the session.
- **What remains unverified:** Exact final ACL output, child-directory inheritance, rename/save behavior, and persistence.
- **Comparison with prior attempt:** Earlier baseline shared-workspace task scored 52/100; this attempt improved group collaboration and file creation, but delete protection still failed.
- **Next retest:** Fresh shared tree; independently verify setgid, sticky bit, ACL/default ACL, new-file mode, append, create, delete and rename as two ordinary users.

#### Question disposition
- **Objective status change:** No mastery promotion; retain in progress/remediation.
- **Reason for status change:** One open-reference attempt is insufficient and a required security behavior failed.
- **Review interval / trigger:** Retest at the start of the next session with a changed scenario.
- **Notes for next LLM:** Do not recommend disabling `fs.protected_regular` globally. Diagnose the exact operation and error. Sticky bit affects delete/rename controls in a shared directory.

### D01-MASTER-01-Q02 — Storage inspection and persistent mounts

#### Question metadata
- **Question ID:** D01-MASTER-01-Q02
- **Attempt ID:** D01-MASTER-01
- **Scenario title:** Identify target filesystem capacity and validate mount configuration
- **Difficulty:** D2
- **Objective IDs:** S01–S08, S13
- **Task prompt / required end state:** Identify the filesystem behind a target path, assess block/inode capacity and directory usage, and inspect persistent mount configuration safely.
- **Constraints and safety boundaries:** Read-only inspection; do not risk a mount or boot change.
- **Time budget:** Part of 75-minute test; task time reported as 15 minutes
- **Allowed resources:** Open-reference
- **Required evidence:** Filesystem type/source, capacity and inode use, directory usage, fstab validation output.

#### Result and rubric
- **Task score:** **90 / 100**
- **Correctness / required end state:** Strong. Used `lsblk -f`, `findmnt -T /var/log`, `df -i /dev/sda1`, `df /dev/sda1`, `du -xhd1 /var/log | sort -h`, inspected `/etc/fstab`, and ran `sudo findmnt --verify --verbose`.
- **Reliability and persistence:** Read-only checks completed; persistent mount configuration was inspected but no reboot/persistence test was needed or reported.
- **Troubleshooting and method:** Correctly inspected block space, inode use, path mount, directory sizes and fstab consistency.
- **Explanation and verification:** Root filesystem reported as `/dev/sda1`, ext4, about 19% block space used and 9% inodes used. `/var/log/journal` was 33M and `/var/log/installer` 16M.
- **Safety flag:** None reported
- **Result:** Pass with minor improvement needed
- **Grader rationale:** `findmnt --verify --verbose` reported zero parse errors and zero errors, with a CD-ROM warning: `udf,iso9660` did not match on-disk `iso9660`. Entry was `noauto`; learner treated it as a warning rather than evidence of a current root filesystem failure.
- **System-state evidence:** Commands and values listed above were learner-reported.
- **Persistence check:** Not applicable to read-only inventory; no fstab change made.
- **Functional/security verification:** Read-only inspection succeeded; CD-ROM warning remains a follow-up item.

#### Execution profile
- **Elapsed time:** 15 minutes, learner-reported
- **Man pages used:** Not reported for this test
- **Other local docs / `--help`:** Not reported
- **Internet used:** Not reported
- **Internet searches/pages and minutes:** Not reported
- **AI/human help:** Not reported for the formal test
- **Independent completion:** Not reported explicitly
- **Command/approach summary:** `lsblk -f`; `findmnt -T /var/log`; `df -i /dev/sda1`; `df /dev/sda1`; `du -xhd1 /var/log | sort -h`; fstab inspection; `sudo findmnt --verify --verbose`.
- **Mistakes and recovery:** No major failure reported. Improve by targeting the path directly with `df -hT /var/log` and `df -i /var/log`.
- **Evidence supplied by learner:** Command output and summary from the session.
- **What remains unverified:** Full output of all commands and any future behavior of the CD-ROM fstab entry.
- **Comparison with prior attempt:** Baseline storage task scored 46/100; this attempt showed substantial improvement in filesystem metadata, inode capacity and fstab validation.
- **Next retest:** Short changed-path inventory reporting mount point, source, filesystem type, block usage, inode usage, and interpretation of a verification warning.

#### Question disposition
- **Objective status change:** No mastery promotion; retain for spaced verification.
- **Reason for status change:** Strong open-reference performance, but no independent retention retest yet.
- **Review interval / trigger:** Spaced retest after remediation priorities.
- **Notes for next LLM:** Prefer `df -hT /path` and `df -i /path` for path-specific capacity questions.

### D01-MASTER-01-Q03 — Process resources and package ownership

#### Question metadata
- **Question ID:** D01-MASTER-01-Q03
- **Attempt ID:** D01-MASTER-01
- **Scenario title:** Inspect resource usage and identify the package owning an executable
- **Difficulty:** D2–D3
- **Objective IDs:** O01–O05, O15
- **Task prompt / required end state:** Identify the distro, inspect CPU/memory and relevant process IDs, locate an executable and determine its owning package using the distro's package database.
- **Constraints and safety boundaries:** Read-only inspection; no package installation required.
- **Time budget:** Part of 75-minute test; task time reported as 7 minutes
- **Allowed resources:** Open-reference
- **Required evidence:** Distro/version, resource-sorted process output, relevant PIDs, executable path and package ownership.

#### Result and rubric
- **Task score:** **65 / 100**
- **Correctness / required end state:** Partial. Identified Debian 13 (trixie); on Rocky, `command -v curl` and `type -a curl` located `/usr/bin/curl`; `rpm -qf /usr/bin/curl` returned `curl-8.12.1-4.el10.x86_64`.
- **Reliability and persistence:** Read-only commands used; no persistence check applicable.
- **Troubleshooting and method:** Process listing and SSH PID identification worked. Debian curl package ownership was not demonstrated.
- **Explanation and verification:** `ps aux --sort=-%cpu | head -n 1` showed only the header; `head -n 2` then showed a `kworker` row at 0.5% CPU. Memory sorting showed `systemd-journald` at 0.8%. SSH listener/session PIDs were identified.
- **Safety flag:** None reported
- **Result:** Partial
- **Grader rationale:** Rocky package ownership was correct. Debian package lookup remained incomplete. CPU/memory rankings are transient snapshots and should not be overinterpreted.
- **System-state evidence:** Distro and command output summarized above; Debian curl ownership not supplied.
- **Persistence check:** Not applicable.
- **Functional/security verification:** Package ownership verified for Rocky curl only.

#### Execution profile
- **Elapsed time:** 7 minutes, learner-reported
- **Man pages used:** Not reported for this test
- **Other local docs / `--help`:** Not reported
- **Internet used:** Not reported
- **Internet searches/pages and minutes:** Not reported
- **AI/human help:** Not reported for the formal test
- **Independent completion:** Partial based on missing Debian lookup; full independence not separately reported.
- **Command/approach summary:** `cat /etc/os-release`; `ps aux --sort=-%cpu`; `ps aux --sort=-%mem`; SSH process/PID inspection; Rocky `command -v`, `type -a`, and `rpm -qf`.
- **Mistakes and recovery:** Initial CPU pipeline selected only the header; adjusted to `head -n 2`. Debian curl ownership remained unresolved.
- **Evidence supplied by learner:** Command outputs and summary from the session.
- **What remains unverified:** Debian executable path and owning package; full process hierarchy/resource interpretation.
- **Comparison with prior attempt:** Baseline services/process/package task scored 56/100; improved process inspection and Rocky package ownership, but Debian ownership and resource interpretation remain weak.
- **Next retest:** On Debian, locate curl, identify the owning package, distinguish PATH issues from missing executable/package; interpret a process snapshot.

#### Question disposition
- **Objective status change:** No mastery promotion; retain in progress/remediation.
- **Reason for status change:** Debian package ownership was missing and process-resource evidence was limited.
- **Review interval / trigger:** Next session, independent changed-scenario retest.
- **Notes for next LLM:** Distinguish `command -v`/`type -a` from package ownership queries; check executable path and package database separately.

### D01-MASTER-01-Q04 — Layered DNS diagnosis

#### Question metadata
- **Question ID:** D01-MASTER-01-Q04
- **Attempt ID:** D01-MASTER-01
- **Scenario title:** Compare direct DNS resolution with system name-service behavior
- **Difficulty:** D2–D3
- **Objective IDs:** N01–N07
- **Task prompt / required end state:** Test a known hostname via a direct resolver and system resolver path; separate DNS answers from basic IP reachability.
- **Constraints and safety boundaries:** Read-only diagnostics; do not alter resolver configuration without evidence and rollback.
- **Time budget:** Part of 75-minute test; task time reported as 8 minutes
- **Allowed resources:** Open-reference
- **Required evidence:** Direct and configured resolver results, `getent` result, resolver/NSS configuration and route evidence as needed.

#### Result and rubric
- **Task score:** **75 / 100**
- **Correctness / required end state:** Partial-to-strong. `dig @1.1.1.1 example.com` returned `NOERROR` and A records; `getent hosts example.com` returned an IPv6 result; `ping -c1 1.1.1.1` succeeded with zero packet loss.
- **Reliability and persistence:** Read-only checks; no config changes.
- **Troubleshooting and method:** Correctly tested direct DNS and system name-service behavior, but did not compare the configured resolver with the direct resolver.
- **Explanation and verification:** Results demonstrate direct resolver success, a system lookup result, and reachability to one IP. They do not prove that the configured resolver works or that general internet/service access is healthy.
- **Safety flag:** None reported
- **Result:** Partial
- **Grader rationale:** Missing `dig example.com` comparison, `/etc/resolv.conf` and `/etc/nsswitch.conf` inspection in the test evidence, and route evidence.
- **System-state evidence:** Commands/results summarized above.
- **Persistence check:** Not applicable.
- **Functional/security verification:** Direct resolver and one IP reachability tested; configured resolver path not fully diagnosed.

#### Execution profile
- **Elapsed time:** 8 minutes, learner-reported
- **Man pages used:** Not reported for this test
- **Other local docs / `--help`:** Not reported
- **Internet used:** Not reported for this formal test
- **Internet searches/pages and minutes:** Not reported
- **AI/human help:** Not reported for the formal test
- **Independent completion:** Not reported explicitly
- **Command/approach summary:** `dig @1.1.1.1 example.com`; `getent hosts example.com`; `ping -c1 1.1.1.1`.
- **Mistakes and recovery:** No failed command reported; diagnostic chain stopped before comparing configured resolver behavior.
- **Evidence supplied by learner:** Command results summarized in the session.
- **What remains unverified:** Configured resolver health, NSS/resolver configuration, route details and full layered diagnosis.
- **Comparison with prior attempt:** Baseline network task scored 70/100; this test more clearly demonstrated a direct DNS answer but still needs a configured-resolver comparison.
- **Next retest:** Compare `dig example.com` with `dig @1.1.1.1 example.com`; inspect `/etc/resolv.conf`, `/etc/nsswitch.conf`, run `getent hosts example.com` and `ip route`; state what each result proves and does not prove.

#### Question disposition
- **Objective status change:** No mastery promotion; retain in progress/remediation.
- **Reason for status change:** Some layers were tested but configured resolver diagnosis remains incomplete.
- **Review interval / trigger:** Next session, independent changed-scenario retest.
- **Notes for next LLM:** Do not treat ping to one IP as proof of DNS health or general internet connectivity.

### D01-MASTER-01-Q05 — Text processing and exact matching

#### Question metadata
- **Question ID:** D01-MASTER-01-Q05
- **Attempt ID:** D01-MASTER-01
- **Scenario title:** Extract usernames and count exact patterns
- **Difficulty:** D1
- **Objective IDs:** E05, E06, E10, E11
- **Task prompt / required end state:** Use field extraction, anchored matching and line counts; explain output differences.
- **Constraints and safety boundaries:** Read-only text processing.
- **Time budget:** Part of 75-minute test; task time reported as 2 minutes
- **Allowed resources:** Open-reference
- **Required evidence:** Command outputs and correct interpretation of patterns/counts.

#### Result and rubric
- **Task score:** **85 / 100**
- **Correctness / required end state:** Strong. `cut -d: -f1 /etc/passwd | head` returned the first ten usernames; `/bin/bash` count was 3; root count was 1; `wc -l` count was 27.
- **Reliability and persistence:** Not applicable to read-only commands.
- **Troubleshooting and method:** Basic `cut`, `grep`, and `wc` usage was correct.
- **Explanation and verification:** `grep '^root'` was used; prefer `grep '^root:' /etc/passwd` for an exact username-field anchor. `wc -l FILE` includes the filename in output, while `wc -l < FILE` prints the count alone.
- **Safety flag:** None
- **Result:** Pass with minor precision improvement
- **Grader rationale:** Counts and main behavior were correct; exact pattern could be more precise.
- **System-state evidence:** `cut -d: -f1 /etc/passwd | head`; `grep '^root'`; `/bin/bash` count 3; root count 1; `wc -l` count 27.
- **Persistence check:** Not applicable.
- **Functional/security verification:** Read-only output checks completed.

#### Execution profile
- **Elapsed time:** 2 minutes, learner-reported
- **Man pages used:** Not reported for this test
- **Other local docs / `--help`:** Not reported
- **Internet used:** Not reported
- **Internet searches/pages and minutes:** Not reported
- **AI/human help:** Not reported for the formal test
- **Independent completion:** Not reported explicitly
- **Command/approach summary:** `cut`, anchored `grep`, `grep -c`, and `wc -l` with and without input redirection.
- **Mistakes and recovery:** No recovery required; improve exact anchor from `^root` to `^root:`.
- **Evidence supplied by learner:** Command outputs and explanations from the session.
- **What remains unverified:** Retention without reference and transfer to changed delimiters/patterns.
- **Comparison with prior attempt:** New focused task; baseline log/text processing was part of Q01 but not directly equivalent.
- **Next retest:** Short changed-input exercise for exact matching, field extraction and output formatting.

#### Question disposition
- **Objective status change:** No mastery promotion; retain for spaced retention.
- **Reason for status change:** Strong result, but one fast open-reference attempt does not meet mastery criteria.
- **Review interval / trigger:** Spaced retest.
- **Notes for next LLM:** Keep the distinction between a filename argument and standard-input redirection explicit.

### D01-MASTER-01-Q06 — Integrated troubleshooting

#### Question metadata
- **Question ID:** D01-MASTER-01-Q06
- **Attempt ID:** D01-MASTER-01
- **Scenario title:** Diagnose a path-specific file-access failure
- **Difficulty:** D3
- **Objective IDs:** Integrated permissions, filesystem and troubleshooting objectives
- **Task prompt / required end state:** Build an ordered, evidence-led diagnosis, select a minimal fix, and verify the original operation as the affected user.
- **Constraints and safety boundaries:** Avoid broad permission/security changes without evidence; do not disable global safeguards as a shortcut.
- **Time budget:** Part of 75-minute test; task time reported as 18 minutes
- **Allowed resources:** Open-reference
- **Required evidence:** Exact error/reproduction, path traversal, identity, file/directory modes, ACLs, target filesystem capacity, minimal fix and post-fix verification.

#### Result and rubric
- **Task score:** **55 / 100**
- **Correctness / required end state:** Partial. Proposed `ls -lnd`, `ls -ln`, `id -g`, `umask`, `findmnt`, `df`, and `df -i`; correctly distinguished block-space exhaustion from inode exhaustion.
- **Reliability and persistence:** A complete fix and post-fix verification were not demonstrated in the submitted summary.
- **Troubleshooting and method:** Identified relevant categories, but the workflow needs parent-directory traversal, ACL checks, exact operation/error and a path-specific filesystem check.
- **Explanation and verification:** Reasoning needs to distinguish append/write failures from delete/rename restrictions and special open/create behavior.
- **Safety flag:** Caution
- **Result:** Partial
- **Grader rationale:** Sticky bit affects deletion/rename controls in a directory; it is not a normal cause of ordinary append failure. `fs.protected_regular` affects specific open/create cases and should not be treated as a universal cause or disabled globally.
- **System-state evidence:** Command plan and reasoning were reported; a complete end-to-end fix transcript was not supplied.
- **Persistence check:** Not tested / not reported.
- **Functional/security verification:** Full reproduction, minimal fix and successful retry as affected user not evidenced.

#### Execution profile
- **Elapsed time:** 18 minutes, learner-reported
- **Man pages used:** Not reported for this test
- **Other local docs / `--help`:** Not reported
- **Internet used:** Not reported
- **Internet searches/pages and minutes:** Not reported
- **AI/human help:** Not reported for the formal test
- **Independent completion:** Partial based on incomplete evidence; exact help level not reported.
- **Command/approach summary:** Proposed directory/file listing, identity, umask, mount and capacity checks.
- **Mistakes and recovery:** Diagnosis was not organized into a complete evidence-to-fix-to-verification sequence. Some checks were not path-specific.
- **Evidence supplied by learner:** Troubleshooting plan and reasoning summarized in the session.
- **What remains unverified:** `namei -l`, `id`, `stat`, `getfacl`, `findmnt -T`, `df -hT` and `df -i` against the actual path; reproduced failure; post-fix behavior as affected user.
- **Comparison with prior attempt:** Baseline permissions task and storage/network questions sampled related skills, but this integrated task was not directly equivalent. Current score identifies integrated troubleshooting as a priority gap.
- **Next retest:** In a changed scenario: reproduce exact error; run `namei -l /path/to/file`; inspect `id`, `stat`, `getfacl`; check `findmnt -T /path/to/file`, `df -hT /path/to/file`, `df -i /path/to/file`; apply the smallest justified fix; retry as the affected user and verify state.

#### Question disposition
- **Objective status change:** No mastery promotion; retain in progress/remediation.
- **Reason for status change:** Partial diagnostic plan without complete end-to-end verification.
- **Review interval / trigger:** Next session, before another integrated cumulative test.
- **Notes for next LLM:** Require evidence in order: reproduce → inspect path traversal/identity/mode/ACL/filesystem → minimal fix → retry as affected user → verify. Avoid disabling `fs.protected_regular` globally.

### Cross-question interpretation and disposition
- **Provisional scores:** Q01 55; Q02 90; Q03 65; Q04 75; Q05 85; Q06 55. Arithmetic mean: **70.8 / 100**.
- **Time:** 59 minutes reported across tasks, within the nominal 75-minute limit. Exact start/end times were not reported.
- **Strongest demonstrated areas:** Storage inspection and basic text processing.
- **Highest-priority gaps:** Shared-directory delete protection and permission verification; integrated evidence-led troubleshooting; Debian package ownership; configured-resolver DNS diagnosis; process-resource interpretation.
- **Status rule:** No objective is promoted to `M` from this one open-reference test. Treat the results as progress evidence and schedule independent changed-scenario retests.
- **Next session:** Begin with short independent retests of shared permissions, Debian curl ownership, process-resource interpretation, layered DNS diagnosis and integrated troubleshooting. Then complete a separate cumulative daily master test, review mistakes/root causes, and update `LFCS_PROGRESS.md` plus this history. Leave `LFCS_MASTER_SYLLABUS.md` unchanged unless the plan itself changes.
