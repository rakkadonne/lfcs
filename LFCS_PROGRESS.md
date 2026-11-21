# LFCS Progress Snapshot

**Purpose:** Current state and next actions only. Keep this file compact enough to provide to a new LLM session. Detailed attempt-level records belong in `LFCS_TEST_HISTORY.md`; goals and grading rules belong in `LFCS_MASTER_SYLLABUS.md`.

**Last updated:** 2026-11-21  
**Plan version:** Initial portable plan  
**Overall status:** Setup / baseline not yet recorded  
**Target:** Six-week intensive first pass; extend or accelerate based on demonstrated mastery  
**Study budget:** 5 focused hours/day, normally 6 days/week  
**Lab OS/distro/version:** Not yet recorded  
**Last completed session:** None recorded  
**Last weekly test:** None recorded  
**Latest cumulative practical simulation:** None recorded

## 1. Current operating rules

- Read `LFCS_MASTER_SYLLABUS.md` before changing the plan or grading.
- Append assessment details to `LFCS_TEST_HISTORY.md`; never overwrite past attempts.
- The daily structure is normally three 60-minute lesson cycles, a separate 75-minute multi-question practical master test, and 45 minutes of review/handoff (300 focused minutes total; breaks excluded).
- Weekly cumulative practical test on the sixth study day.
- Short cycles should switch topics when useful. Refresh strong basics briefly; teach weak/unfamiliar topics thoroughly.
- Grade task result and execution profile separately. Man-page use is not automatically penalized.
- Do not mark a task/objective passed without evidence; use `unverified` when evidence is insufficient.

## 2. Objective status legend

- `NS` — Not started
- `DG` — Diagnosed, but not yet sufficiently practiced
- `IP` — In progress
- `RV` — Review/retest required
- `M` — Mastered according to the mastery gate in the master syllabus

Do not infer mastery from familiarity or one guided success. Every objective must eventually be accounted for.

## 3. Objective status register

Initial state is `NS` for all objectives. Change status only when supported by assessment evidence. Add concise evidence/attempt references in the Evidence column; full records stay in test history.

| ID | Status | Evidence / last attempt | Next review / note |
|---|---|---|---|
| E01 | NS | — | — |
| E02 | NS | — | — |
| E03 | NS | — | — |
| E04 | NS | — | — |
| E05 | NS | — | — |
| E06 | NS | — | — |
| E07 | NS | — | — |
| E08 | NS | — | — |
| E09 | NS | — | — |
| E10 | NS | — | — |
| E11 | NS | — | — |
| E12 | NS | — | — |
| E13 | NS | — | — |
| E14 | NS | — | — |
| E15 | NS | — | — |
| U01 | NS | — | — |
| U02 | NS | — | — |
| U03 | NS | — | — |
| U04 | NS | — | — |
| U05 | NS | — | — |
| U06 | NS | — | — |
| U07 | NS | — | — |
| U08 | NS | — | — |
| U09 | NS | — | — |
| S01 | NS | — | — |
| S02 | NS | — | — |
| S03 | NS | — | — |
| S04 | NS | — | — |
| S05 | NS | — | — |
| S06 | NS | — | — |
| S07 | NS | — | — |
| S08 | NS | — | — |
| S09 | NS | — | — |
| S10 | NS | — | — |
| S11 | NS | — | — |
| S12 | NS | — | — |
| S13 | NS | — | — |
| N01 | NS | — | — |
| N02 | NS | — | — |
| N03 | NS | — | — |
| N04 | NS | — | — |
| N05 | NS | — | — |
| N06 | NS | — | — |
| N07 | NS | — | — |
| N08 | NS | — | — |
| N09 | NS | — | — |
| N10 | NS | — | — |
| N11 | NS | — | — |
| N12 | NS | — | — |
| N13 | NS | — | — |
| O01 | NS | — | — |
| O02 | NS | — | — |
| O03 | NS | — | — |
| O04 | NS | — | — |
| O05 | NS | — | — |
| O06 | NS | — | — |
| O07 | NS | — | — |
| O08 | NS | — | — |
| O09 | NS | — | — |
| O10 | NS | — | — |
| O11 | NS | — | — |
| O12 | NS | — | — |
| O13 | NS | — | — |
| O14 | NS | — | — |
| O15 | NS | — | — |

## 4. Domain dashboard

Update after a meaningful assessment. Scores are not substitutes for objective evidence.

| Domain | Latest test score | Objectives mastered / applicable | Critical gaps? | Notes |
|---|---:|---:|---|---|
| Essential Commands | — | 0 / 15 | Unknown | Baseline pending |
| Users and Groups | — | 0 / 9 | Unknown | Baseline pending |
| Storage | — | 0 / 13 | Unknown | Baseline pending |
| Networking | — | 0 / 13 | Unknown | Baseline pending |
| Operations and Deployment | — | 0 / 15 | Unknown | Baseline pending |

## 5. Weakness register and retest queue

Use one row per weakness. Keep it actionable and link it to history attempt/question IDs.

| Priority | Objective(s) | Observed gap / root cause | Remediation | Retest scenario ID | Due / trigger | State |
|---|---|---|---|---|---|---|
| — | — | Baseline not yet run | Run baseline assessment | BASELINE | First study session | Open |

Priority guidance: `P0` safety/critical; `P1` blocks independent administration; `P2` reliability/efficiency; `P3` polish/optional depth.

## 6. Recent session ledger

Keep only the latest 5–10 sessions here; Git and test history retain the full record.

| Session | Date | Focus/objective IDs | Lesson cycles completed | Daily/weekly test | Result / key learning | Next action |
|---|---|---|---:|---|---|---|
| — | — | — | — | Baseline pending | No learning session recorded yet | Establish lab details and run baseline |

## 7. Current plan and exact next action

**Current phase:** Setup and baseline.

**Before/at the first study session:**
1. Confirm Linux distro/version, VM access, whether snapshots are available, and which tools/services can be safely used.
2. Run a baseline diagnostic across all five domains. It should sample objectives rather than try to teach everything in one sitting.
3. Use the diagnostic to classify objectives `DG`, `IP`, or `RV`; do not assign `M` until mastery evidence is obtained.
4. Build/confirm the granular six-week matrix mapping each objective to lesson cycles, practical labs, grading checks, daily test-bank questions and weekly tests. The objective inventory in the master syllabus is the coverage authority.
5. Begin Day 1 with the highest-value gaps while retaining the planned full coverage.

**Next session plan:** Read master syllabus; confirm lab environment; conduct baseline; append every baseline question and result to `LFCS_TEST_HISTORY.md`; update this file.

## 8. Current environment and assessment preferences

| Field | Current value |
|---|---|
| Host OS / terminal | Not recorded |
| Linux lab distro/version | Not recorded |
| VM/hypervisor | Not recorded |
| Snapshot/rollback available | Not recorded |
| Assessment mode for next test | Declare before test; default to Open-reference unless learner chooses otherwise |
| Internet use tracking | Learner-reported; record what was searched and time |
| Man/local documentation tracking | Record resources and time; do not automatically penalize |
| Timing source | Learner-reported unless reliable evidence is supplied |
| Help policy | Log all hints, AI/human help and when used |
| Current daily test duration | 75 min default |
| Weekly test | Sixth study day, cumulative practical |

## 9. Update checklist after each session

- [ ] Each daily/weekly test question has an individual score and execution profile in test history.
- [ ] Objective statuses and evidence references are updated.
- [ ] Weaknesses have root causes, remediation, and retest triggers.
- [ ] Review queue includes changed-scenario retests and spaced retention checks.
- [ ] Current session ledger and exact next action are updated.
- [ ] Any unverified claims or missing evidence are explicitly marked.
- [ ] A Git commit is made or suggested.
