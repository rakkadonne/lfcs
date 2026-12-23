# LFCS Progress Snapshot

**Purpose:** Current state and next actions only. Detailed attempt-level records belong in `LFCS_TEST_HISTORY.md`; goals and grading rules belong in `LFCS_MASTER_SYLLABUS.md`.
**Source of truth for:** current statuses, recent results, and next actions.  
**Detailed test history:** `LFCS_TEST_HISTORY.md` and Git history. Do not duplicate full transcripts here.

> For a new LLM session, provide this file together with `LFCS_MASTER_SYLLABUS.md`. Continue from **Next session**, not restart the plan. Update this file after each study session and commit the changes.

## References and plans

### Current operating rules

- Read `LFCS_MASTER_SYLLABUS.md` before changing the plan or grading.
- Append assessment details to `LFCS_TEST_HISTORY.md`; never overwrite past attempts.
- Six-week first-pass target; flexible according to evidence. Mastery, not calendar dates, determines progression.
- Default plan: 5 focused hours/day, 6 days/week; breaks excluded.
- Complete the full current official LFCS objective set; do not silently omit objectives.
- Normal daily structure: three 60-minute lesson cycles, a separate 75-minute multi-question practical master test, and 45 minutes of review/handoff (300 focused minutes total; breaks excluded). If actual time differs, record it honestly.
- This file tracks daily master tests, on-demand Targeted Practical Tests (TPTs), weekly tests, and other formal assessments. Do not track every end-of-lesson assignment here.
- Track each formal assessment question separately in test history: score, elapsed time, documentation/search use, assistance, independence, evidence, and errors.
- Weekly cumulative practical test on the sixth study day.
- A TPT may be requested at any time, scoped to objective IDs, domains, and/or recorded weaknesses. It supplements and does not replace scheduled tests by default.
- Grade task result and execution profile separately.
- Critically evaluate test results using the submitted evidence. Distinguish observed facts, learner reports, and inferences.

### Objective status legend

- `NS` — Not started
- `DG` — Diagnosed, but not yet sufficiently practiced
- `IP` — In progress
- `RV` — Review/retest required
- `M` — Mastered according to the mastery gate in the master syllabus

Do not infer mastery from familiarity or one guided success. Every objective must eventually be accounted for.

### Update rules

- Preserve prior states in Git; edit this file to show the latest state.
- Do not put long command transcripts or detailed question histories here.
- Do not mark `M` without mastery evidence defined in the master syllabus.
- If an objective regresses, set it to `RV`, retain prior mastery evidence, and schedule a changed-scenario retest.
- If this file conflicts with the attempt log, inspect the relevant attempt IDs and resolve the discrepancy transparently.
- At session end, state which files changed and provide a suggested Git commit message; never claim to have committed.

## 1. Current state

| Field | Value |
|---|---|
| Plan version | Initial consolidated version; no plan change recorded |
| Study phase | Current syllabus first-pass: E01–E05 taught; cumulative practical assessment completed; proceed to E06 |
| Study day | Not reliably consolidated across sessions; last dated prior entry was Day 1 (2026-12-20) |
| Week | Week 1 of 6 target weeks |
| Focused study time completed | Prior total not consolidated; 2026-12-23 master test: 55 min reported; lesson-cycle time not reported |
| Lab distribution/version | Debian GNU/Linux 13 (trixie); Rocky Linux 10.2 |
| Lab type / access | Two VMs; SSH access; internet available; snapshots/rollback on both VMs |
| Last session date | 2026-12-23 |
| Last daily master test | E01-E05-MASTER-2026-12-23, provisional 74/100 |
| Last weekly test | Not taken |
| Latest integrated simulation | DAY1-MASTER-01 included an integrated troubleshooting task; no full integrated simulation yet |
| Overall readiness | Not assessed; diagnostic evidence shows meaningful gaps; no mastery claims |
| Last updated | 2026-12-23 |

## 2. Current plan and exact next action

**Current phase:** First-pass learning is underway against the current E01–E15 syllabus. Continue in objective order; do not repeat a full retest of E01–E05 now. Keep the specific weaknesses below in normal lesson practice and spaced review.

**Completed on 2026-12-23:** A cumulative practical master test covering E01–E05, with added emphasis on E04–E05. Provisional score 74/100 in 55 minutes. Per-question evidence and detailed grading should be appended to `LFCS_TEST_HISTORY.md`; the existing history is append-only.

**Next session — continue with E06 (text processing):**

1. Learn the remaining E06 coverage at LFCS practical depth: `cut`, `sort`, `uniq`, `wc`, `tr`, `paste`, `join`, `sed`, and `awk`, including pipelines, exact output, and safe file handling.
2. Keep today’s observed gaps in the normal E06/E04/E05 practice where relevant: choose `find` scope and time predicates precisely (`-mtime` rounds in whole 24-hour periods, so `-mtime +7` generally selects files at least 8 days old; use minute-based age predicates when a strict 7-day boundary matters); distinguish `mtime`, `ctime`, and birth time; build regexes against the actual record structure; and verify generated evidence files, counts, and unchanged source files.
3. Do not schedule another immediate E01–E05 retest. Use one changed-scenario retention check later, only if needed, while continuing the syllabus sequence.

The six-week target is not a deadline that overrides mastery evidence. Continue with multiple short lesson cycles, a separate daily cumulative practical master test, and end-of-session progress/history updates.

## 3. Current environment and assessment preferences

| Field | Current value |
|---|---|
| Host OS / terminal | Not recorded |
| Linux lab distro/version | Debian GNU/Linux 13 (trixie); Rocky Linux 10.2 |
| VM/hypervisor | Not recorded |
| Snapshot/rollback available | Yes, both VMs |
| Assessment mode for next formal test | Declare before test; default Open-reference unless learner chooses otherwise |
| Internet use tracking | Learner-reported; record what was searched and time |
| Man/local documentation tracking | Record resources and time; do not automatically penalize |
| Timing source | Learner-reported unless reliable evidence is supplied |
| Help policy | Log all hints, AI/human help, and when used |
| Daily master test duration | 75 min default |
| Weekly test | Sixth study day, cumulative practical |

## 4. Recent assessment summary

This is a compact index. Full question-by-question data, command evidence, execution profiles, mistakes, and detailed rationale belong in `LFCS_TEST_HISTORY.md`.

### Daily Master Test record

| Assessment ID | Date | Type / mode | Score | Time | Independence/resource trend | Main finding |
|---|---|---|---:|---:|---|---|
| BASELINE-01 | 2026-12-16 | Baseline / Open-reference | 60.4 / 100 average (provisional) | 95 min total | Man pages reported; internet search reported for Q04; no AI/human help reported | Initial diagnostic: permission inheritance, storage evidence, DNS, process resources, and package ownership needed remediation |
| DAY1-MASTER-01 | 2026-12-20 | Daily cumulative practical / Open-reference | 70.8 / 100 average (provisional coaching rubric) | 59 min reported | Open-reference; commands and evidence submitted by learner; detailed resource-use timing not fully recorded | Storage and basic text handling strongest; shared-directory delete protection and integrated troubleshooting remain weak; Debian curl package lookup incomplete |
| E01-E05-MASTER-2026-12-23 | 2026-12-23 | Cumulative practical / Open-reference | 74 / 100 provisional | 55 min reported | Commands and explanations submitted by learner; detailed resource/search timing not fully reported | Stronger on direct grep patterns and command discovery; gaps in `find -mtime` scope, `ctime` semantics, regex against timestamped records, and artifact/count/source verification |

**DAY1-MASTER-01 per-question provisional scores:** Q1 shared permissions 55; Q2 storage 90; Q3 process/package 65; Q4 DNS 75; Q5 text processing 85; Q6 integrated troubleshooting 55. Arithmetic mean = 70.8/100. These are diagnostic coaching estimates, not an LFCS exam score or readiness prediction.

**E01-E05-MASTER-2026-12-23 per-question provisional scores:** Q01 3/5; Q02 4/7; Q03 8/8; Q04 7/8; Q05 5/8; Q06 8/8; Q07 4/6; Q08 8/10; Q09 2/7; Q10 8/8; Q11 8/10; Q12 5/10; Q13 4/5. Total 74/100, 55 minutes reported. Detailed evidence and grading rationale belong in `LFCS_TEST_HISTORY.md`.

### On-demand Targeted Practical Test (TPT) record

| TPT ID / date | Selected objectives, domains, or weaknesses | Score | Main finding | Follow-up / retest |
|---|---|---:|---|---|
| None yet | — | — | No TPT requested yet | — |

### Assessment interpretation and trend

- Baseline average: 60.4/100 over five tasks in 95 minutes.
- E01–E05 cumulative practical on 2026-12-23: provisional 74/100 in 55 minutes; coaching rubric, not a live-exam prediction.
- Today’s main gaps: `find` was run against the wrong tree and used `-mtime 7` rather than an older-than-seven-days predicate; `ctime` was confused with creation time; a severity regex ignored the timestamp prefix; output files/counts and source-file integrity were not fully verified.
- Day 1 cumulative practical: 70.8/100 over six tasks in 59 minutes, learner-reported.
- 2026-12-23 E01–E05 cumulative practical: 74/100 over 13 questions in 55 minutes, learner-reported.
- The 2026-12-23 score is 13.6 points above the 2026-12-16 baseline average, but the assessments differ in task mix and rubric context; do not treat this as a standardized improvement or readiness prediction.
- Stronger evidence: storage inspection (90) and text processing (85) in the Day 1 test.
- Most urgent gaps: shared-directory deletion semantics (55), integrated troubleshooting (55), and Debian executable/package ownership lookup (part of Q3, not completed).
- Q4 DNS (75) showed basic layered investigation but needs a more explicit comparison between configured resolution and connectivity.
- No objectives are mastered. Immediate practice success must be followed by independent changed-scenario and spaced-retention evidence.

## 5. Progress overview records

### Daily session record

| Day / date | Focused minutes | Cycle objective IDs | Daily test ID / score | Main improvement | Weaknesses carried forward | Next action |
|---|---:|---|---|---|---|---|
| Baseline / 2026-12-16 | 95 assessment minutes | E01–E08,E10–E11; U01–U06; S01–S08,S13; N01–N07; O01–O05,O15 | BASELINE-01 / avg. 60.4 | Useful command discovery and cross-distro evidence collection | Shared permissions, storage metadata, DNS, process resources, package ownership | Day 1 remediation cycles and cumulative test |
| Day 1 / 2026-12-20 | Not fully consolidated; see history | Shared permissions; storage inspection; process/package ownership; DNS; text processing; integrated troubleshooting | DAY1-MASTER-01 / avg. 70.8 | Improved command selection for storage/text tasks; demonstrated shared-group collaboration with setgid in guided practice | Sticky-bit behavior; Debian curl ownership; process-resource output interpretation; DNS layering; integrated diagnosis | Independent changed-scenario retests, then next syllabus cycles and cumulative test |
| 2026-12-23 | 55 min test time; lesson time not reported | E01–E05; emphasis on E04–E05 | E01-E05-MASTER-2026-12-23 / 74 provisional | Correctly handled many grep patterns, fixed-string search, exit statuses, command discovery, and basic `find` depth | `find` scope/time predicate; `ctime` vs birth time; regex must match actual log structure; verify all artifacts/counts and source integrity | Continue E06 lesson cycles; fold weaknesses into practice and schedule no immediate retest |

### Weekly review record

| Week | Weekly test ID / score | Domain findings | Objectives remediated | Retests due | Plan adjustment |
|---|---|---|---|---|---|
| 1 | Not taken | — | — | Shared permissions, storage retention, DNS, process/package lookup, integrated troubleshooting | Continue remediation; no calendar-driven advancement |
| 2 | Not taken | — | — | — | — |
| 3 | Not taken | — | — | — | — |
| 4 | Not taken | — | — | — | — |
| 5 | Not taken | — | — | — | — |
| 6 | Not taken | — | — | — | — |

## 6. Objective status register

Status reflects current evidence, not mere exposure. The day’s guided practice does not establish mastery. The prior baseline diagnostic evidence is retained in test history.

| ID | Status | Evidence / last attempt | Next review / note |
|---|---|---|---|
| E01 | IP | Taught; E01–E05 cumulative practical on 2026-12-23; see history | Continue sequence; use spaced review rather than immediate retest |
| E02 | IP | Taught; E01–E05 cumulative practical on 2026-12-23; see history | Continue sequence; use spaced review rather than immediate retest |
| E03 | IP | Taught; E01–E05 cumulative practical on 2026-12-23; see history | Continue sequence; use spaced review rather than immediate retest |
| E04 | IP | Taught; E01–E05 cumulative practical on 2026-12-23; see history | Reinforce exact `find` scope/time predicates during later practice |
| E05 | IP | Taught; E01–E05 cumulative practical on 2026-12-23; see history | Reinforce regex boundaries against real log structure; no immediate retest |
| E06 | IP | BASELINE-01; DAY1 text-processing cycle and Q5 | Retest exact output/count handling |
| E07 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario |
| E08 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario |
| E09 | NS | — | — |
| E10 | IP | BASELINE-01; DAY1 text-processing cycle and Q5 | Retest exact output/count handling |
| E11 | IP | BASELINE-01; DAY1 text-processing cycle and Q5 | Retest exact output/count handling |
| E12 | NS | — | — |
| E13 | NS | — | — |
| E14 | NS | — | — |
| E15 | NS | — | — |
| U01 | DG | BASELINE-01; DAY1 remediation and DAY1-MASTER-01; see history | Independent changed-scenario retest; no mastery |
| U02 | DG | BASELINE-01; DAY1 remediation and DAY1-MASTER-01; see history | Independent changed-scenario retest; no mastery |
| U03 | DG | BASELINE-01; DAY1 remediation and DAY1-MASTER-01; see history | Independent changed-scenario retest; no mastery |
| U04 | DG | BASELINE-01; DAY1 remediation and DAY1-MASTER-01; see history | Independent changed-scenario retest; no mastery |
| U05 | DG | BASELINE-01; DAY1 remediation and DAY1-MASTER-01; see history | Independent changed-scenario retest; no mastery |
| U06 | DG | BASELINE-01; DAY1 remediation and DAY1-MASTER-01; see history | Independent changed-scenario retest; no mastery |
| U07 | NS | — | — |
| U08 | NS | — | — |
| U09 | NS | — | — |
| S01 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S02 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S03 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S04 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S05 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S06 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S07 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S08 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| S09 | NS | — | — |
| S10 | NS | — | — |
| S11 | NS | — | — |
| S12 | NS | — | — |
| S13 | IP | BASELINE-01; storage cycle and DAY1-MASTER-01 Q2 | Retest with changed path; verify space and inode commands |
| N01 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N02 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N03 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N04 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N05 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N06 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N07 | DG | BASELINE-01; DNS cycle and DAY1-MASTER-01 Q4 | Retest layered DNS/connectivity diagnosis |
| N08 | NS | — | — |
| N09 | NS | — | — |
| N10 | NS | — | — |
| N11 | NS | — | — |
| N12 | NS | — | — |
| N13 | NS | — | — |
| O01 | DG | BASELINE-01; DAY1-MASTER-01 Q3 | Retest resource interpretation and Debian package ownership |
| O02 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario |
| O03 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario |
| O04 | DG | BASELINE-01; DAY1-MASTER-01 Q3 | Retest resource interpretation and Debian package ownership |
| O05 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario |
| O06 | NS | — | — |
| O07 | NS | — | — |
| O08 | NS | — | — |
| O09 | NS | — | — |
| O10 | NS | — | — |
| O11 | NS | — | — |
| O12 | NS | — | — |
| O13 | NS | — | — |
| O14 | NS | — | — |
| O15 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario |

### Domain dashboard

Scores are samples, not mastery counts. Day 1 scores should not be interpreted as standardized equivalents to baseline scores.

| Domain | Latest test score | Objectives mastered / applicable | Critical gaps? | Notes |
|---|---:|---:|---|---|
| Essential Commands | 85 / 100 on text-processing sample (Q5); baseline sample 78 | 0 / 15 | Yes | Basic text commands improved; continue exact-output, file verification, and remaining unsampled objectives. |
| Users and Groups | 55 / 100 on shared-permissions task (Q1); baseline sample 52 | 0 / 9 | Yes | Setgid collaboration worked in guided practice; sticky-bit deletion/rename behavior remains insufficiently demonstrated. |
| Storage | 90 / 100 on Q2; baseline sample 46 | 0 / 13 | Retention check required | Good evidence gathering with filesystem, mount, inode, and usage tools; verify path-specific command choice and retention independently. |
| Networking | 75 / 100 on DNS task (Q4); baseline sample 70 | 0 / 13 | Yes | Resolution and connectivity checks used; sharpen configured-resolver versus direct-resolver and route/connectivity interpretation. |
| Operations and Deployment | 65 / 100 on process/package task (Q3); baseline sample 56 | 0 / 15 | Yes | Rocky package ownership verified; Debian curl lookup incomplete; process ranking/output interpretation needs independent retest. |

## 7. Weakness register and interpretation

Use one row per meaningful gap. Keep it actionable and link it to test-history question IDs.

| Priority | Objective(s) | Observed gap / root cause | Remediation | Due / trigger | State |
|---|---|---|---|---|---|
| P1 | U01–U06 | Q1 scored 55. Setgid/shared-group collaboration was practiced successfully, but the cumulative test did not implement delete protection; file was deleted. Learner previously conflated setgid and sticky-bit roles. | In a fresh directory, verify group inheritance, write access, sticky-bit deletion/rename rules, and two-user behavior. Explain that sticky bit is about unlink/rename, not ordinary file writing. | Later spaced review; not the next session | Open |
| P1 | O04 / Debian package lookup | Rocky `rpm -qf /usr/bin/curl` succeeded, but Debian curl executable ownership lookup remains unresolved/incomplete. | Verify `command -v curl`, resolve actual path, query installed package metadata with `dpkg -S`/`dpkg-query -S`; diagnose a no-match carefully and use `apt-file` only if relevant/available. | Later spaced review; not the next session | Open |
| P1 | O01 | Process-resource identification was only partially evidenced; a `ps ... | head -n 1` command returned the header only before the command was corrected. CPU rankings are transient. | Use `ps aux --sort=-%cpu` and `--sort=-%mem` with sufficient rows, `top`, `free`, and process-specific inspection; explain snapshot limitations. | Later spaced review; not the next session | Open |
| P1 | N04–N07 | DNS test used direct resolver and `getent`; connectivity checks were present, but configured-resolver comparison and the exact layer proved by each command need clearer explanation. | Compare `dig example.com`, `dig @1.1.1.1 example.com` when useful, `getent hosts`/`ahosts`, resolver config, `ip route`, and `curl` to a public hostname. Avoid treating a route as proof of internet access. | Later spaced review; not the next session | Open |
| P1 | E/U/S/N/O integrated diagnosis | Q6 scored 55. Suggested several useful commands, but the evidence sequence, path traversal/ACL checks, root-cause isolation, and post-fix verification were not complete. | In a changed scenario use `namei -l`, `id`, `stat`, `getfacl`, `findmnt -T`, `df -hT`, `df -i`; state hypothesis before fix and verify operation after fix. | Later spaced review; not the next session | Open |
| P2 | S01–S08,S13 | Q2 scored 90 and provided useful storage evidence. Some command choices could be more path-specific (`df -hT /path`, `df -i /path`). `findmnt --verify` produced a CD-ROM filesystem-type warning, not a root filesystem failure. | Retest on a different target path; distinguish capacity, inode exhaustion, filesystem type, mount source/options, and fstab validation warnings. | Spaced storage retention check when scheduled | Monitor |
| P2 | E04–E05 | 2026-12-23 cumulative test: `find` used wrong scope and `-mtime 7` did not mean older than seven days; `ctime` was described as creation time; a regex failed to account for timestamp prefixes; generated artifacts/counts/source integrity were not fully verified. | In normal practice, specify the target tree and time meaning before running `find`; remember ctime is inode-status change time, not creation time; test regex against a sample line; verify expected file count/content and use `diff`/checksums where appropriate. | Integrate into later E04/E05 review; no immediate retest | Open |

Priority guidance: `P0` safety/critical; `P1` blocks independent administration; `P2` reliability/efficiency; `P3` polish/optional depth.

### Technical interpretation notes to retain

- `umask` applies to processes and does not retroactively change existing objects or independently configure later shells.
- Setgid on a directory supports inherited group ownership. The sticky bit restricts who may unlink/rename directory entries; it is not a general write-access mechanism.
- Do not recommend disabling `fs.protected_regular` as a generic workaround. In the observed lab, a create-style open on an existing file returned `EACCES`, while append without `O_CREAT` succeeded; diagnose the exact syscall/operation and kernel safeguard before proposing changes.
- For DNS, `dig` tests DNS directly; `getent` follows the system name-service configuration. A successful ping to an IP tests limited IP reachability, not DNS or general HTTPS access. A route table alone does not prove external connectivity.
- `command -v` only searches the current `PATH`; a missing result does not prove an executable is absent. Package ownership tools require the actual executable path and installed package database evidence.
- `df -hT /path` and `df -i /path` are path-specific and help distinguish byte capacity from inode capacity. `du` describes directory usage, not filesystem free space.
- A transient CPU ranking and a header-only command result are not sufficient evidence of the highest-consuming process.

## 8. Update checklist after each session

- [ ] Each formal test question has an individual score and execution profile in test history.
- [ ] Objective statuses and evidence references are updated without claiming mastery prematurely.
- [ ] Weaknesses have root causes, remediation, and retest triggers.
- [ ] Review queue includes changed-scenario retests and spaced retention checks.
- [ ] Current session ledger and exact next action are updated.
- [ ] Unverified claims and missing evidence are explicitly marked.
- [ ] Master syllabus changed only if the plan itself changed.
- [ ] A Git commit is made by the learner or a suggested commit message is provided.

## 9. Baseline interpretation

- Assessment ID: `BASELINE-01`; mode: Open-reference.
- Learner-reported time: Q01 10m, Q02 25m, Q03 20m, Q04 15m, Q05 25m; total 95m (over nominal 75m plan).
- Provisional scores: Q01 78, Q02 52, Q03 46, Q04 70, Q05 56; arithmetic mean 60.4/100. Diagnostic estimates only, not an LFCS exam score or readiness prediction.
- Man pages were reported for all questions; internet search was explicitly reported for Q04; no AI/human assistance reported. Exact search terms and time were not reported.
- No objective was mastered by the baseline. Untested objectives remain `NS`; sampled objectives were marked `DG`.
- Safety note: learner stopped `cockpit.socket` during the network/service investigation and later restarted it; observed test was on Rocky and was not an SSH/firewall change. Confirm service state only if relevant to a later task.

## 10. Day 1 interpretation

- Assessment ID: `DAY1-MASTER-01`; Open-reference; six tasks; learner-reported total 59 minutes.
- Scores: Q1 55, Q2 90, Q3 65, Q4 75, Q5 85, Q6 55; mean 70.8/100, provisional coaching rubric.
- Q1: group collaboration and file creation/write worked in practice, but delete protection was not configured/tested successfully. Sticky-bit behavior is a priority retest.
- Q2: strong storage inspection. Root filesystem was ext4; space usage was about 19% and inode use about 9%. `/var/log/journal` was the largest immediate directory reported (33 MB), followed by `/var/log/installer` (16 MB). `findmnt --verify --verbose` reported zero parse errors and zero errors, with a CD-ROM filesystem-type warning.
- Q3: Debian 13 identified. Process commands needed a correction from header-only output to include rows. Rocky `curl` path and RPM package ownership were verified; Debian curl ownership remains incomplete.
- Q4: direct DNS lookup, `getent`, and IP ping were used. Improve configured resolver comparison and be precise about what each result proves.
- Q5: successfully used `cut`, `grep '^root:'`, `wc -l`, and `grep -c`; count of `/bin/bash` entries was 3 and `/etc/passwd` had 27 lines in the observed VM.
- Q6: useful initial command selection, but root-cause isolation and complete verification need more structure. Use path traversal, identity, ACL/mode, mount, space, and inode evidence before changing state.
- Execution profile: completed within the 75-minute limit; Q5 was fastest (2m) and Q6 longest (18m). Times are learner-reported. Resource/search timings for this assessment were not fully captured.
- No mastery claims. Continue the current syllabus sequence; use changed-scenario and spaced-retention checks later where evidence warrants them.

## 11. Session handoff

**Exact next action:** Start E06 (text processing) lesson cycles and cover the remaining commands at LFCS practical depth. Integrate the E04/E05 weaknesses from the 2026-12-23 test into ordinary practice; do not spend another session retesting the same objectives immediately. Append the 2026-12-23 assessment details to `LFCS_TEST_HISTORY.md` (append-only).

**Suggested Git commit message:** `Update LFCS progress after 2026-12-23 E01-E05 master test`

**Files expected to change at this handoff:**
- `LFCS_PROGRESS.md` — update the current state, latest assessment, current E01–E05 evidence, weaknesses, and next action.
- `LFCS_TEST_HISTORY.md` — append the 2026-12-23 E01–E05 master-test details; 
- `LFCS_MASTER_SYLLABUS.md` — unchanged; no syllabus or grading-rule change was required.
