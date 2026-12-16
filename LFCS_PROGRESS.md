# LFCS Progress Snapshot

**Purpose:** Current state and next actions only. Keep this file compact enough to provide to a new LLM session. Detailed attempt-level records belong in `LFCS_TEST_HISTORY.md`; goals and grading rules belong in `LFCS_MASTER_SYLLABUS.md`.
**Source of truth for:** current statuses, recent results, and next actions.  
**Detailed test history:** `LFCS_TEST_HISTORY.md` and Git history. Do not duplicate full transcripts here.

> For a new LLM session, provide this file together with `LFCS_MASTER_SYLLABUS.md`. The LLM must continue from `Next session`, not restart the plan. Update this file after each study session and commit the changes.

## References and Plans

### Current operating rules

- Read `LFCS_MASTER_SYLLABUS.md` before changing the plan or grading.
- Append assessment details to `LFCS_TEST_HISTORY.md`; never overwrite past attempts.
- Six-week first-pass target; flexible if evidence says more or less time is needed; extend or accelerate based on demonstrated mastery.
- Default: 5 focused hours/day, 6 days/week; breaks excluded.
- Complete the full current official LFCS objective set; no silent omissions.
- The daily structure is normally three 60-minute lesson cycles, a separate 75-minute multi-question practical master test, and 45 minutes of review/handoff (300 focused minutes total; breaks excluded).
- This LFCS_PROGRESS.md file tracks daily master tests, on-demand Targeted Practical Tests (TPTs), weekly tests, and other formal assessments. Do not track every assignment provided at the end of each lesson.
- Track the assessment question separately, including score, elapsed time, documentation/search use, assistance, independence, evidence, and errors.
- Weekly cumulative practical test on the sixth study day.
- The learner may request an on-demand Targeted Practical Test (TPT) at any time, scoped to selected objective IDs, domains, and/or recorded weaknesses. It uses the daily master test format and grading rules, is logged in this file and in test history, and does not replace scheduled tests by default.
- Grade task result and execution profile separately.
- Thoroughly analyse and critically evaluate all test results without overlooking any detail, providing a clear, comprehensive and evidence-based assessment. Verify the accuracy of the findings and present well-founded conclusions and recommendations.

### Objective status legend

- `NS` — Not started
- `DG` — Diagnosed, but not yet sufficiently practiced
- `IP` — In progress
- `RV` — Review/retest required
- `M` — Mastered according to the mastery gate in the master syllabus

Do not infer mastery from familiarity or one guided success. Every objective must eventually be accounted for.

### Update rules

- Preserve the prior state in Git; edit this file to show the latest current state.
- Do not put long command transcripts or detailed question histories here.
- Do not mark `M` without mastery evidence as defined in the master syllabus.
- If an objective regresses, set it to `RV`, retain the previous mastery evidence, and schedule a changed-scenario retest.
- If this file conflicts with the attempt log, inspect the relevant attempt IDs and resolve the discrepancy transparently.
- When a session ends, the LLM should state which files changed and list the Git commit suggestion; it must not claim it committed to Git.


## 1. Current state

| Field | Value |
|---|---|
| Plan version | Initial consolidated version |
| Study phase | Baseline complete; targeted remediation pending |
| Study day | 0 (baseline assessment; curriculum Day 1 not yet started) |
| Week | 0 of 6 target weeks |
| Focused study time completed | 95 min baseline assessment (learner-reported; five tasks) |
| Lab distribution/version | Debian GNU/Linux 13 (trixie); Rocky Linux 10.2 (Red Quartz) |
| Lab type / access | Two VMs; SSH access; internet available; snapshots/rollback on both VMs |
| Last session date | 2026-12-16 (baseline results submitted) |
| Last weekly test | Not taken |
| Latest integrated simulation | Not taken |
| Overall readiness | Not assessed; baseline indicates substantial gaps; no mastery claims |
| Last updated | 2026-12-16 |

## 2. Current plan and exact next action

**Current phase:** Baseline diagnosed; begin targeted remediation before advancing by calendar.

**Completed:** `BASELINE-01` (five questions across all five domains, Open-reference mode). Total learner-reported task time: 95 minutes. Detailed scoring, evidence, and execution profiles are in `LFCS_TEST_HISTORY.md`.

**Next session plan (Day 1):**
1. Start with a short lesson cycle on shared directory permissions: setgid versus sticky bit, group ownership, umask, default permissions, and verification. Re-test the Q02 outcome in a changed scenario.
2. Run a focused storage inspection cycle: `lsblk -f`, `blkid`, `findmnt`, `df -hT`, `df -i`, `du`, and safe `/etc/fstab` reading/validation concepts. No destructive storage changes.
3. Add short retrieval/practice on `ps`/`top`/`free` and package ownership/provider lookup across Debian (`dpkg-query`/`dpkg -S`, `apt-file` when available) and Rocky (`rpm -qf`, `dnf provides`). Verify current commands on the actual distro; don't install packages just for the baseline.
4. Practice DNS diagnosis using `getent hosts`, `resolvectl` where applicable, `getent ahosts`, `curl` to a known public hostname, and a layered check of resolver, route, and connectivity. Avoid changing VM networking without a rollback plan.
5. Include short exercises for `grep`/`wc` output handling and exact result verification, then a separate cumulative practical master test as prescribed by the syllabus.
6. Revisit all P1 weaknesses in changed scenarios. Keep objective statuses at `DG` until practical remediation and later retention evidence justify `IP` or `M`.

Do not treat the six-week target as a deadline that overrides mastery evidence. Continue with multiple short lesson cycles, a separate daily cumulative practical master test, and end-of-session progress/history updates.

## 3. Current environment and assessment preferences

| Field | Current value |
|---|---|
| Host OS / terminal | Not recorded |
| Linux lab distro/version | Not recorded |
| VM/hypervisor | Not recorded |
| Snapshot/rollback available | Yes, both VMs |
| Assessment mode for next test | Declare before test; default to Open-reference unless learner chooses otherwise |
| Internet use tracking | Learner-reported; record what was searched and time |
| Man/local documentation tracking | Record resources and time; do not automatically penalize |
| Timing source | Learner-reported unless reliable evidence is supplied |
| Help policy | Log all hints, AI/human help and when used |
| Current daily test duration | 75 min default |
| Weekly test | Sixth study day, cumulative practical |

## 4. Recent assessment summary

Keep only the latest result and trend summary here. Full question-by-question data belongs in `LFCS_TEST_HISTORY.md`.

Include TPT attempts in this same assessment summary, identifying the type as `Targeted Practical Test (TPT)` and recording its selected scope in the main finding or notes. This makes targeted tests visible alongside daily master and weekly tests without storing full transcripts here.

Use the assessment summary above to record each TPT result. Keep this compact index for quick visibility; detailed question scores, execution profiles, evidence, and mistakes belong in `LFCS_TEST_HISTORY.md`.

A TPT can be requested on any day. It supplements, and does not replace, the scheduled daily master test or weekly test by default. Update objective statuses and the weakness register only when the test provides sufficient evidence.

For each new test, summarize:
- overall score and score by domain/objective where available;
- number of tasks completed independently;
- tasks needing hints/help;
- man-page/local-doc use and time;
- internet/AI/human assistance and time;
- important safety flags;
- trend versus previous comparable attempts;
- objectives due for retest.

### Daily Master Test record
| Assessment ID | Date | Type / mode | Score | Time | Independence/resource trend | Main finding |
|---|---|---|---:|---:|---|---|
| BASELINE-01 | 2026-12-16 | Baseline / Open-reference | 60.4 / 100 avg. (provisional rubric) | 95 min total | Man pages; no internet/AI reported for Q01-Q03/Q05; internet search reported in Q04 | Strong command discovery effort; permission inheritance, storage metadata, DNS diagnosis, process resource usage, and package ownership need remediation |

### On-demand Targeted Practical Test (TPT) record

| TPT ID / date | Selected objectives, domains, or weaknesses | Score | Main finding | Follow-up / retest |
|---|---|---:|---|---|
| None yet | — | — | No targeted test requested yet | — |

## 5. Progress Overview Records

### Daily session record (compact)

Add one line per completed study day. Do not put full transcripts here.

| Day / date | Focused minutes | Cycle objective IDs | Daily test ID / score | Main improvement | Weaknesses carried forward | Next action |
|---|---:|---|---|---|---|---|
| Baseline / 2026-12-16 | 95 | E01–E08,E10–E11; U01–U06; S01–S08,S13; N01–N07; O01–O05,O15 | BASELINE-01 / avg. 61 | Useful command discovery and cross-distro evidence collection | Shared permissions, storage metadata, DNS, process usage, package ownership | Day 1 remediation cycles + cumulative master test |

### Weekly review record

| Week | Weekly test ID / score | Domain findings | Objectives remediated | Retests due | Plan adjustment |
|---|---|---|---|---|---|
| 1 | Not taken | — | — | — | — |
| 2 | Not taken | — | — | — | — |
| 3 | Not taken | — | — | — | — |
| 4 | Not taken | — | — | — | — |
| 5 | Not taken | — | — | — | — |
| 6 | Not taken | — | — | — | — |


## 6. Objective status register

### Objective dashboard

Initial state is `NS` for all objectives. Change status only when supported by assessment evidence. Add concise evidence/attempt references in the Evidence column; full records stay in test history.

| ID | Status | Evidence / last attempt | Next review / note |
|---|---|---|---|
| E01 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E02 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E03 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E04 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E05 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E06 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E07 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E08 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E09 | NS | — | — |
| E10 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E11 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| E12 | NS | — | — |
| E13 | NS | — | — |
| E14 | NS | — | — |
| E15 | NS | — | — |
| U01 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| U02 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| U03 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| U04 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| U05 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| U06 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| U07 | NS | — | — |
| U08 | NS | — | — |
| U09 | NS | — | — |
| S01 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S02 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S03 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S04 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S05 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S06 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S07 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S08 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| S09 | NS | — | — |
| S10 | NS | — | — |
| S11 | NS | — | — |
| S12 | NS | — | — |
| S13 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N01 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N02 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N03 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N04 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N05 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N06 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N07 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| N08 | NS | — | — |
| N09 | NS | — | — |
| N10 | NS | — | — |
| N11 | NS | — | — |
| N12 | NS | — | — |
| N13 | NS | — | — |
| O01 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| O02 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| O03 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| O04 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| O05 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |
| O06 | NS | — | — |
| O07 | NS | — | — |
| O08 | NS | — | — |
| O09 | NS | — | — |
| O10 | NS | — | — |
| O11 | NS | — | — |
| O12 | NS | — | — |
| O13 | NS | — | — |
| O14 | NS | — | — |
| O15 | DG | BASELINE-01 diagnostic; see history | Remediate and retest in changed scenario; not mastered |

### Domain dashboard

Update after a meaningful assessment. Scores are not substitutes for objective evidence.

| Domain | Latest test score | Objectives mastered / applicable | Critical gaps? | Notes |
|---|---:|---:|---|---|
| Essential Commands | 78 / 100 (E01–E08, E10–E11 sample) | 0 / 15 | Yes | Basic file/redirection workflow; verify output/count and permissions on all required artifacts. |
| Users and Groups | 52 / 100 (U01–U06 sample) | 0 / 9 | Yes | Can create users/group; shared-directory inheritance and permissions not yet reliable. |
| Storage | 46 / 100 (S01–S08, S13 sample) | 0 / 13 | Yes | Knows `lsblk`, `df`, `du`; missing filesystem/UUID/inode evidence and fstab validation workflow. |
| Networking | 70 / 100 (N01–N07 sample) | 0 / 13 | Yes | Good interface/route/socket/service evidence; DNS resolution and layered diagnosis need practice. |
| Operations and Deployment | 56 / 100 (O01–O05, O15 sample) | 0 / 15 | Yes | Can inspect systemd and identify apt/dnf; process resource usage and package ownership lookup incomplete. |

## 7. Weakness Register and Interpretation of Test Results

### Evidence-backed objective changes

Use one row per improvement. Keep it actionable and link it to history attempt/question IDs.
Use this compact format and add rows only when an objective changes status or meaningful evidence is added.

| Priority | Objective(s) | Observed gap / root cause | Remediation | Due / trigger | State |
|---|---|---|---|---|---|
| P1 | U01–U06 | Shared directory was not configured with setgid/default access; confusion between sticky bit and setgid; file mode/ownership needed repeated corrections. | Teach group collaboration model, setgid directory, umask/default ACL distinctions; verify two-user create/write/delete behavior. | Day 1 changed-scenario retest | Open |
| P1 | S01–S08, S13, E14 | `lsblk`, `df -h`, `du` used, but filesystem type/UUID, inode capacity, and persistent mount validation were not evidenced. | Storage inspection command-selection lab; read `/etc/fstab`, validate safely, explain recovery without modifying mounts. | Day 1–2 retest | Open |
| P1 | N04–N07 | Resolver timeouts observed; public hostname resolution not tested; local `/etc/hosts` name resolution confused with DNS; routing diagnosis needs layered checks. | Compare `getent hosts`, `getent ahosts`, `ip route`, resolver config and `curl` to public hostname; distinguish name-service, route, and listener failures. | Day 1–2 retest | Open |
| P1 | O01 | Process listing attempted, but resource usage was not identified. | Practice `ps` format fields, `top`/`htop` if available, `free`, `pgrep`, and service PID/cgroup inspection. | Day 1 retest | Open |
| P1 | O04 | Recognized `apt` and `dnf` from prior knowledge; no systematic discovery method or executable-to-package lookup completed. | Compare distro markers and package database tools; practice `dpkg-query -S`/`dpkg -S`, `rpm -qf`, `dnf provides`; verify package metadata. | Day 1–2 retest | Open |
| P2 | E05–E06, E10–E11 | Q01 largely succeeded, but output count was written to a file rather than explicitly reported as a clean count; only `user.log` permission was checked/set. | Practice exact filtering/count pipelines and verify every required artifact with `stat`, `readlink`, `cmp`, and `wc`. | Next cumulative test | Open |

Priority guidance: `P0` safety/critical; `P1` blocks independent administration; `P2` reliability/efficiency; `P3` polish/optional depth.

## 8. Update checklist after each session

- [ ] Each daily/weekly test question has an individual score and execution profile in test history.
- [ ] Objective statuses and evidence references are updated.
- [ ] Weaknesses have root causes, remediation, and retest triggers.
- [ ] Review queue includes changed-scenario retests and spaced retention checks.
- [ ] Current session ledger and exact next action are updated.
- [ ] Any unverified claims or missing evidence are explicitly marked.
- [ ] A Git commit is made or suggested.

## 9. BASELINE-01 interpretation

- Assessment mode: Open-reference. Man pages reported for all questions; internet search was explicitly reported in Q04; no AI/human assistance reported. Exact search terms/time were not reported.
- Learner-reported time: Q01 10m, Q02 25m, Q03 20m, Q04 15m, Q05 25m; total 95m (over the nominal 75m plan).
- Provisional scores: Q01 78, Q02 52, Q03 46, Q04 70, Q05 56; arithmetic mean 60.4/100. These are diagnostic rubric estimates, not an LFCS exam score or readiness prediction.
- No objective is mastered by this baseline. Sampled objectives are marked `DG` (diagnosed); untested objectives remain `NS`.
- Safety note: learner stopped `cockpit.socket` during the network/service investigation and later restarted it; observed test was on Rocky and was not an SSH/firewall change. Confirm service state in the next session if needed.
