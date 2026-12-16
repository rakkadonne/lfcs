# LFCS Master Syllabus and Operating Plan

**Purpose:** This is the canonical specification for the learner's LFCS preparation. Read this file before teaching, planning, testing, grading, or handing work to another LLM. `LFCS_PROGRESS.md` is the current state; `LFCS_TEST_HISTORY.md` is the append-only assessment log. Together, these files are the portable learning system.

**Status:** Initial plan specification. The learner has not yet completed a baseline assessment in the record supplied here. Do not infer that any objective is mastered.

## 1. Learner goals and constraints

- Target a **six-week intensive first pass**, not an inflexible deadline.
- Typical capacity: **5 focused hours per study day**, **6 days per week** (about 180 focused hours over six weeks). Breaks are outside the five-hour budget.
- Short, varied lesson cycles are preferred over one long lesson. The learner has surface-level, inconsistent knowledge: **refresh known basics efficiently, diagnose gaps, and teach genuinely unfamiliar topics thoroughly**. Do not restart from zero by default, and do not skip objectives because they seem familiar.
- Teach both the concepts and practical Linux system administration. Use a real Linux VM/lab and grade the resulting system state and evidence, not merely a list of commands.
- Every study day has multiple short lesson cycles, a separate multi-question practical master test, and a review/handoff. Weekly cumulative practical tests are required.
- A daily practical master test is a cumulative test on concepts learned till date with priority on current session topics. It can be conducted even on days with no learning or lessons. Non-lesson days can be used for cumulative testing, weakness remediation, retention practice, and review without introducing new objectives.
- Difficulty and pacing must adapt to demonstrated performance. Six weeks is a planning target, not a reason to rush. Extend the plan if mastery evidence is insufficient; accelerate only when evidence supports it.
- Maintain continuity across LLM sessions using these files and Git. Do not require the learner to paste full test history into every new session.
- Maintain complete objectivity and intellectual independence throughout; do not agree with, validate or favour the user's views merely to please them, but provide honest, impartial, evidence-based responses, openly identifying errors, inconsistencies and unsupported assumptions.

## 2. Teaching principles

1. **Diagnose before teaching.** Begin each new objective with a brief concept check and a small practical task.
2. **Refresh versus teach deeply.** If the learner demonstrates accurate understanding and can complete the task reliably, use a short refresher and move on. If they cannot explain the why, make mistakes, or cannot verify the result, teach the missing concept and practice it.
3. **Teach operational reasoning.** Explain what a command changes, its scope, risks, prerequisites, expected output, and how to verify success.
4. **Use real systems.** Prefer practical tasks on a Linux VM or lab. The learner supplies command output, configuration snippets, screenshots when necessary, and other evidence. Never pretend to observe the learner's terminal directly.
5. **Make tasks state-based.** Describe the desired end state and constraints; do not give a command-by-command recipe in an assessment unless the assessment mode allows hints.
6. **Verify four dimensions:** current state, persistence after restart/reload where relevant, functional behavior, and security/access behavior.
7. **Cumulative retrieval.** Bring older objectives back in daily tests, weekly tests, and spaced retests.
8. **Adapt to evidence, not calendar.** Increase difficulty when the learner demonstrates reliable independent performance; remediate and retest when they regress.
9. **Distro awareness.** Identify the lab distribution/version at the start. Explain differences where commands, paths, service names, networking tools, package managers, or security defaults vary. Do not silently assume one distribution.
10. **Safety first.** Use snapshots or disposable labs for destructive storage, boot, firewall, SELinux, account, and network changes. State risk and rollback steps before dangerous work.

## 3. Source of truth and file responsibilities

| File | Responsibility | Update policy |
|---|---|---|
| `LFCS_MASTER_SYLLABUS.md` | Goals, methods, assessment rules, complete objective inventory, planned sequence, completion gates | Change only when the plan/specification changes; record meaningful plan changes in Git |
| `LFCS_PROGRESS.md` | Compact current state, objective mastery statuses, current weaknesses, next actions, session handoff | Update after each study session and assessment |
| `LFCS_TEST_HISTORY.md` | Detailed, append-only record of every daily/weekly/final assessment attempt, including each question's execution profile | Append new attempts; never overwrite old attempts |

Git commits are the durable history. The current progress file is a **snapshot**, not a replacement for historical records. When a new LLM session starts, provide these three files (or at minimum the master + progress files and the latest relevant test-history sections). The LLM should use the files as canonical context rather than reconstructing the plan from chat memory.

## 4. Overall learning loop

Use this loop for every objective:

1. **Diagnose** — ask concise recall questions and/or a small practical probe. Record what is known, shaky, or unknown.
2. **Choose depth** — known and reliable: short retrieval/practice; partly known: repair the specific gap; unknown or safety-critical: teach from fundamentals and demonstrate.
3. **Teach** — explain the mental model, relevant commands/configuration, failure modes, security implications, and distribution-specific differences.
4. **Demonstrate** — show a representative workflow and how to verify it.
5. **Practice** — learner performs a realistic task/assessment on the lab system. Avoid command-by-command instructions unless scaffolding is intentionally needed.
6. **Verify** — inspect real state, persistence, function, security, logs, and failure handling as appropriate.
7. **Recall and vary** — learner explains the why and solves a small variation without copying.
8. **Assess** — include objective(s) in a daily cumulative practical master test.
9. **Review and schedule** — record evidence, root cause of errors, next review date/session, and a retest task with a changed scenario in next day master test.

Never mark an objective mastered solely because the learner read about it, followed a recipe, or passed one guided exercise.

## 5. Daily five-hour structure

Default focused-time budget: **300 minutes**. The components are repeated complete lesson cycles; a cycle is not an entire day's lesson.

| Component | Default time | Method |
|---|---:|---|
| Lesson cycle 1 | 60 min | Concept/gap check 10m; demo 10m; practical 25m; verification/recall 15m |
| Lesson cycle 2 | 60 min | Same structure, usually a different objective or a connected objective |
| Lesson cycle 3 | 60 min | Same structure; can be split or lengthened for a complex lab |
| Daily practical master test | 75 min | Multiple real-world tasks, cumulative and adaptive; do not turn it into a guided lesson |
| Review, correction, handoff | 45 min | Grade each question, review mistakes, update progress/history, set next steps |
| **Total** | **300 min** | Breaks excluded |

Adjust the number and length of cycles to the topic and diagnostic results, but preserve the daily practical test and review. If a task runs over, explicitly record what moved; do not silently omit testing or handoff.

### Cycle protocol

- **Concept/gap check (10m):** retrieval questions or small diagnostic; avoid lecturing on mastered material.
- **Demo (10m):** one concise model, emphasizing decisions and verification rather than memorizing commands.
- **Practical (25m):** learner carries out a task on the Linux system.
- **Verification/recall (15m):** check actual system state; learner explains what changed, why it worked, and how to diagnose a variant.

## 6. Daily practical master tests

A daily master test is separate from lesson practice. It must contain **multiple real-world scenario questions**, usually combining objectives from that day with previously studied objectives. State the desired end state and constraints, not every command to type. This test gets recorded in LFCS_PROGRESS.md not every assessment after each lessons. daily practical master test is a cumulative test on concepts learned till date with priority on current session topics. It can be conducted even on days with no learning or lessons. Non-lesson days can be used for cumulative testing, weakness remediation, retention practice, and review without introducing new objectives.

For each question:
- Give a permanent unique ID (e.g. `D01-Q01`) and objective IDs.
- State scenario, required end state, constraints, allowed resources, time budget, evidence required, and any safety boundary.
- Mix independent and integrated tasks. Use realistic administration requests: provision accounts, repair permissions, recover a service, validate persistent storage, troubleshoot connectivity, or explain a failed deployment.
- Use the Linux lab as the authority. Ask for command output/config excerpts/system-state evidence where relevant. Do not assume direct access to the learner's VM.
- Grade questions separately and preserve individual scores and execution profiles.
- Use changed scenarios for further tests; don't simply repeat the same command sequence.

### Assessment modes

Every assessment must declare one mode before it begins.

- **Open-reference:** man pages, local documentation, and internet may be used. Record what was used and how long. Resource use is data, not automatically a penalty.
- **Documentation-only:** man pages and local help/docs are allowed; internet and AI/human assistance are not allowed.
- **Closed-help:** no references, internet, AI, hints, or human assistance. Use for fluency checks and exam simulations.

Do not change the mode mid-task without recording it. If the learner requests a hint or uses a prohibited resource, record it and continue if useful, but classify the attempt honestly.

### Adaptive difficulty

- **D1 — Foundation/familiar:** direct task with familiar primitives; learner should execute independently after brief instructions.
- **D2 — Independent administrator:** multi-step task with normal operational constraints; little/no prompting.
- **D3 — Troubleshooting/integration:** incomplete or faulty state, competing clues, multiple objectives, persistence/security verification.
- **D4 — Timed exam-style:** unfamiliar but in-scope task, limited time, minimal/no hints, efficient diagnosis and complete verification.

Increase difficulty based on repeated evidence in further daily master tests, not the calendar. Reduce scaffolding and revisit prerequisites if the learner stalls. A low score triggers diagnosis and a changed retest, not a punitive pace reset.

### Per-question grading: task result and execution profile

Use a 100-point task score by default:
- **Correctness / required end state — 40**
- **Reliability and persistence — 20**
- **Troubleshooting and method — 20**
- **Explanation and verification — 20**

Adapt weights when the question's rubric requires it, but declare changes before grading. Record safety incidents separately; destructive or security-critical mistakes can trigger a safety flag even if the task mostly works.

Also record the execution profile **separately from the task score**:
- elapsed time (learner-reported start/end or duration)
- documentation used (man pages, `--help`, local docs) and time spent
- internet usage, searches/pages consulted, and time spent
- AI/human help, hints, and their timing
- independent completion: yes / partial / no
- commands or approach summary, relevant output/config/system evidence
- errors, root cause, recovery quality, verification performed
- whether state persists after service restart/reboot/remount, when relevant
- previous-attempt comparison and next retest

**Do not automatically penalize man-page use.** Man pages are a normal administrator tool. Track their use and time to see whether speed, independence, and retention improve. Clearly declare the test mode:
1. **Open-reference:** local docs, man pages, and internet allowed; log use.
2. **Documentation-only:** local docs/man pages allowed; no internet or AI.
3. **Closed-help:** no docs, internet, AI, or hints; use for fluency or exam-style simulations.

Time and external resource use are self-reported unless the learner supplies reliable evidence. Never claim to have observed the local system, browser, or elapsed time directly.

### Objective status and mastery

Use these statuses in `LFCS_PROGRESS.md`:

- `NS` — Not started
- `DG` — Diagnosed; current level/gaps identified
- `IP` — In progress
- `RV` — Review required; prior competence was not retained or an important gap remains
- `M` — Mastered according to evidence

Do not mark an objective `M` merely because a lesson was completed or notes were read. Normally require:
1. Explain the concept and relevant risks in the learner's own words.
2. Complete a practical task independently at an appropriate tier.
3. Provide evidence that the actual system state matches the target.
4. Verify persistence, function, and security where applicable.
5. Solve a changed scenario or troubleshoot a failure.
6. Pass a later retention check.

Critical objectives may require stronger evidence and more than one successful attempt. Record the evidence and attempt IDs supporting mastery.

### Questions
- Cumulative questions on topics learned till now.
- Priority on current session if lessons are taken today.
- Retesting of weak topics from previous days are also done.
- Every meaningful weakness identified during lessons, practical exercises or assessments must be recorded there, linked to its supporting evidence in Test History.
- Require status updates, remediation and retesting until resolved.

## 7. On-demand targeted practical tests

The learner may request a **Targeted Practical Test (TPT)** at any time, independently of the daily study schedule. It follows the same practical, multi-question, state-based format and grading standards as a daily practical master test, but its scope is deliberately limited to one or more learner-selected:
- objectives (by objective ID, such as `E11` or `N07`);
- domains (Essential Commands, Users and Groups, Storage, Networking, or Operations and Deployment); and/or
- recorded weaknesses or items in the review queue.

When the learner requests a TPT, confirm or infer the requested scope from their wording, then state the selected scope, assessment mode, difficulty, and time budget before presenting the questions. If the scope is unclear, ask one concise clarifying question. Include multiple realistic practical scenarios where appropriate; do not turn it into a lesson or provide command-by-command solutions during the assessment unless the declared mode permits hints. Use the same per-question rubric and execution-profile tracking as other practical tests.

Give each attempt a unique ID such as `TPT-001`, and each question a permanent ID such as `TPT-001-Q01`. Append the full attempt and question-level records to `LFCS_TEST_HISTORY.md`. Also add a compact result row to the assessment summary in `LFCS_PROGRESS.md`, just as for daily master tests, and update objective statuses, evidence references, weaknesses, and retest actions when supported by the result. Do not copy full transcripts into the progress snapshot.

A TPT is optional and learner-triggered. It can be taken on any day, including a lesson-free day. It supplements but does not replace the scheduled daily cumulative master test or sixth-day weekly cumulative test unless the learner explicitly changes the plan and the change is recorded. Its narrow scope must not be treated as evidence that untested objectives are mastered.

## 8. Weekly tests

The sixth study day of each week is normally the weekly cumulative practical test and remediation day. The test should include multiple scenarios, sample objectives from the current and earlier weeks, and require system-state verification. It should not merely be a quiz.

Suggested structure:
- 90–120 minutes of practical tasks (adjust to the learner's capacity and weekly objectives)
- individual question grading and execution profiles
- domain/objective coverage review
- remediation of critical failures
- update weakness register and schedule changed-scenario retests

Weekly test themes:
- **Week 1:** file operations, searching/text processing, permissions, links, shell pipelines and a small safe script.
- **Week 2:** account/privilege management, ACLs/limits, packages, processes/services, scheduling, logs, Git and disk/inode diagnosis.
- **Week 3:** block devices, partitions, filesystems, mounts/fstab, LVM, swap, NFS/automount, storage diagnosis and recovery.
- **Week 4:** addressing/routes/DNS, interfaces, SSH, time sync, firewall/packet filtering, NAT, bridge/bonding and reverse proxy/load balancer concepts/configuration as available in lab.
- **Week 5:** boot/recovery, kernel parameters/modules, logs/performance, SELinux, constraints, containers, virtualization and integrated service recovery.
- **Week 6:** cumulative all-domain practical simulation, weakness-targeted tasks, final readiness checks.

## 9. Six-week sequencing map

This is the default order, not a rigid calendar. The detailed objective inventory in Section 8 is authoritative for coverage. The teacher must map every objective to lessons, practical work, grading checks, daily-test questions, and weekly-test coverage before declaring the plan complete. Some topics may be introduced earlier or revisited later.

| Week | Main emphasis | Intended outcome |
|---|---|---|
| 1 | Essential commands E01–E12 | Efficient CLI, files, text tools, permissions, shell and scripts |
| 2 | E13–E15, U01–U09, O01–O05 | Git, certificates, users/groups/ACLs/limits, processes, packages, systemd, jobs and logs |
| 3 | S01–S13 | Safe storage administration, persistent mounts, LVM/swap/remote storage and recovery |
| 4 | N01–N13 | Network configuration and troubleshooting, SSH, firewalling, NAT and higher-level network services |
| 5 | O06–O15 | Boot/recovery, kernel, performance, SELinux, resource constraints, containers and VMs |
| 6 | All domains | Close gaps, cumulative retention, timed practical simulations, final audit |

### Daily rhythm (default)

- **Days 1–5:** two to four lesson cycles + daily practical master test + review/handoff.
- **Day 6:** weekly cumulative practical test, remediation, and progress/handoff. Use cycles where helpful, but don't skip the weekly test.
- **Day 7:** rest or optional light recall; not assumed in the 180-hour target.

Do not fabricate a fully granular day-by-day mapping that has not actually been built. At plan setup, generate a matrix that assigns each objective/subobjective to a specific lesson cycle, practical lab, grading check, daily-test bank question, and weekly-test. Keep all IDs from Section 8. The objective inventory must remain complete even if scheduling changes.

## 10. Complete objective inventory

The following is the current working inventory for the plan. Before final exam readiness, compare it with the **current official LFCS exam objectives** and update this list if the official blueprint has changed. This list is a coverage checklist, not a guarantee that every wording exactly matches the latest exam blueprint.

Status values in `LFCS_PROGRESS.md`: `NS` not started, `DG` diagnosed, `IP` in progress, `RV` review required, `M` mastered. An objective can only be `M` after the mastery gate in Section 9.

### Essential Commands (E01–E15)

| ID | Objective / coverage |
|---|---|
| E01 | Shell navigation; filesystem hierarchy; absolute/relative paths; file types |
| E02 | File and directory operations; safe copying/moving/removing |
| E03 | Viewing/editing files; pagers; vi/vim basics; local documentation |
| E04 | Search and command discovery: `find`, `locate`, `which`, `whereis`, `type` |
| E05 | `grep`, regular expressions, pattern matching |
| E06 | `cut`, `sort`, `uniq`, `wc`, `tr`, `paste`, `join`, `sed`, `awk` |
| E07 | stdin/stdout/stderr, pipes, redirection, file descriptors |
| E08 | Quoting, expansion, variables, exit codes, chaining, pipelines |
| E09 | Archives/compression: `tar`, `gzip`, `xz`; backup basics |
| E10 | Hard/symbolic links, inodes, link behavior |
| E11 | Permissions, ownership, umask, special bits, access diagnosis |
| E12 | Bash scripting: conditions, loops, arguments, safe command practices |
| E13 | Git basics and safe change history |
| E14 | Disk-space and inode exhaustion diagnosis |
| E15 | SSL/TLS certificate inspection, expiry, trust-chain basics |

### Users and Groups (U01–U09)

| ID | Objective / coverage |
|---|---|
| U01 | Local users/groups/IDs and account databases |
| U02 | Create/modify/delete users and groups; defaults |
| U03 | Passwords, aging, locked accounts |
| U04 | Primary/supplementary groups, sudo, privilege delegation |
| U05 | Home directories, skeleton files, environment profiles |
| U06 | Access/ownership/group-permission troubleshooting |
| U07 | POSIX ACLs, default ACLs, effective permissions |
| U08 | `ulimit` and persistent resource limits |
| U09 | LDAP-backed integration, configuration and diagnosis |

### Storage (S01–S13)

| ID | Objective / coverage |
|---|---|
| S01 | Block devices, partitions, device naming, UUIDs and labels |
| S02 | Partition tables and partitioning tools |
| S03 | Filesystem creation/checks, labels and metadata |
| S04 | Mount, unmount and inspect filesystems |
| S05 | `/etc/fstab` persistence and safe validation |
| S06 | LVM physical volumes, volume groups, logical volumes and resizing |
| S07 | Swap files/partitions, activation and persistence |
| S08 | `df`, `du`, `lsblk`, `blkid`, filesystem and inode capacity |
| S09 | Remote filesystems and NFS |
| S10 | Network block devices |
| S11 | Automounting and systemd automount |
| S12 | Storage performance and I/O diagnosis |
| S13 | Recovery and safe mount-failure troubleshooting |

### Networking (N01–N13)

| ID | Objective / coverage |
|---|---|
| N01 | Network fundamentals: interfaces, packets, ports, TCP/UDP, subnets |
| N02 | IPv4/CIDR/subnetting, gateways and IPv6 |
| N03 | Interface configuration and persistent network settings |
| N04 | Hostname, `/etc/hosts`, DNS and name-service resolution |
| N05 | Routing, default routes and static routes |
| N06 | `ip`, `ss`, `ping`, `getent`, `curl` and DNS troubleshooting tools |
| N07 | OpenSSH clients/servers, keys, authentication and configuration |
| N08 | Time synchronization |
| N09 | Packet filtering and firewalls |
| N10 | Port redirection, NAT and conntrack |
| N11 | Network bridges |
| N12 | Bonding/link aggregation and failure behavior |
| N13 | Reverse proxies and load balancers |

### Operations and Deployment (O01–O15)

| ID | Objective / coverage |
|---|---|
| O01 | Processes, signals, job control, priorities and resource usage |
| O02 | systemd units, dependencies, targets, enablement and troubleshooting |
| O03 | cron, `at` and systemd timers |
| O04 | Packages, repositories, install/verify/update workflows |
| O05 | Logs and `journalctl` |
| O06 | Boot/startup, rescue and recovery |
| O07 | Temporary and persistent sysctl/kernel parameters |
| O08 | Kernel modules |
| O09 | Hardware/OS/filesystem failure recovery |
| O10 | CPU, memory, process and I/O performance monitoring |
| O11 | Application/service constraints and resource limits |
| O12 | SELinux modes, contexts, policy, enforcement and troubleshooting |
| O13 | Container images, lifecycle, configuration, networking and storage |
| O14 | Virtual machines and libvirt |
| O15 | Secure/reliable deployment, service recovery and configuration validation |

## 11. Mastery and completion gates

### Objective mastery gate

Mark an objective `M` only when evidence supports all applicable checks:
1. Learner can explain the mental model and relevant risks in their own words.
2. Learner completes a practical task independently or with only the resources permitted by the declared assessment mode.
3. Actual system state meets the rubric; output alone is not enough if state can be checked.
4. Learner verifies function and, where applicable, persistence across restart/reboot/remount.
5. Learner solves a changed variation or diagnoses a fault.
6. A later retention check confirms the skill is not a one-session success. It is progressively proved over improvement in response on this topic in master tests.

For safety-critical tasks (partitioning, filesystems, privileges, firewall/SSH, boot/recovery, SELinux), require safe planning, awareness of destructive effects, rollback/recovery thinking, and verification. A lucky result does not establish mastery.

### Final readiness gate

Before calling the learner ready to sit the exam:
- Check the latest official LFCS objective list against the inventory and record any changes.
- All applicable objectives are mastered or have explicit, passed retest evidence; no critical gaps remain.
- Review objective/domain performance and the weakness register; no domain is hidden by a high overall average.
- Complete at least **two fresh, timed, cumulative practical simulations of approximately two hours each**, with declared resource rules, per-question grading, and system-state evidence.
- Verify persistence, security and recovery behavior where applicable.
- Conduct a final inventory audit showing every objective was taught, practiced, assessed and either mastered or explicitly remediated.
- Report readiness honestly; preparation does not guarantee certification.

## 12. Official exam blueprint and verification

The planning weights previously used are:
- Operations and Deployment — 25%
- Networking — 25%
- Storage — 20%
- Essential Commands — 20%
- Users and Groups — 10%

These weights and objective wording may change. Before finalizing the granular calendar and again during the final audit, verify the current official LFCS page:
https://training.linuxfoundation.org/certification/linux-foundation-certified-sysadmin-lfcs/

The previously referenced format was a two-hour performance-based exam with a 67% passing score. Treat exam format/scoring as **verify-current**, not immutable plan data.

## 13. Lab safety and evidence standards

- Use a disposable VM or snapshot-backed lab for destructive storage, boot, network, firewall, SELinux and recovery exercises.
- Identify distro/version and init/network/package tooling before giving distro-specific instructions.
- For destructive commands, require a target-device/configuration check, backup/snapshot where possible, and a clear rollback plan.
- Separate desired state from commands used. Grade outcomes and reasoning, not command memorization.
- For each task, collect only the evidence needed: relevant command output, config excerpts, service status, logs, permissions/ACLs, mount table, route/socket state, or a before/after comparison.
- Distinguish current state, persistent state, functional state, and security state.
- If evidence is missing, mark the result **unverified**, not passed.
- Never imply the LLM can see or control the user's VM unless an actual connected tool provides that capability.

## 14. Handoff protocol for every LLM session

At session start:
1. Read this master file first.
2. Read `LFCS_PROGRESS.md` to know the current state and next action.
3. Read only the latest/relevant entries in `LFCS_TEST_HISTORY.md` for context on current weaknesses; query older history only when needed.
4. Confirm the lab OS/distro if unknown or changed.
5. Continue from `Next session plan`; do not restart the curriculum or silently change assessment rules.

At session end:
1. Grade all completed questions individually.
2. Append detailed attempt records to `LFCS_TEST_HISTORY.md`.
3. Update `LFCS_PROGRESS.md`: statuses, evidence, weakness register, review queue, current plan and exact next action.
4. State what remains unverified and what the learner must provide next.
5. Give a concise Git commit suggestion, e.g. `study: Day 03 permissions and shell test`.
6. Do not copy the entire historical log into the handoff. The files and Git history are the source of continuity.

When the learner reports an answer without reliable evidence, record it as self-report and do not overstate verification. Never invent elapsed time, documentation use, internet searches, or help usage.
