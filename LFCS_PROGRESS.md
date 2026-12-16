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
| Study phase | Setup / baseline assessment |
| Study day | 0 |
| Week | 0 of 6 target weeks |
| Focused study time completed | 0 min (update from actual learner-reported time) |
| Lab distribution/version | Not yet recorded |
| Lab type / access | Not yet recorded |
| Last session date | Not started |
| Last weekly test | Not taken |
| Latest integrated simulation | Not taken |
| Overall readiness | Not assessed |
| Last updated | 2026-11-21 |

## 2. Current plan and exact next action

**Current phase:** Setup and baseline.

**Before/at the first study session:**
1. Confirm Linux distro/version, VM access, whether snapshots are available, and which tools/services can be safely used.
2. Run a baseline diagnostic across all five domains. It should sample objectives rather than try to teach everything in one sitting.
3. Use the diagnostic to classify objectives `DG`, `IP`, or `RV`; do not assign `M` until mastery evidence is obtained.
4. Build/confirm the granular six-week matrix mapping each objective to lesson cycles, practical labs, grading checks, daily test-bank questions and weekly tests. The objective inventory in the master syllabus is the coverage authority.
5. Begin Day 1 with the highest-value gaps while retaining the planned full coverage.

**Next session plan:** Read master syllabus; confirm lab environment; conduct baseline; append every baseline question and result to `LFCS_TEST_HISTORY.md`; update this file.

## 3. Current environment and assessment preferences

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
| None yet | — | — | — | — | — | Baseline pending |

### On-demand Targeted Practical Test (TPT) record

| TPT ID / date | Selected objectives, domains, or weaknesses | Score | Main finding | Follow-up / retest |
|---|---|---:|---|---|
| None yet | — | — | No targeted test requested yet | — |

## 5. Progress Overview Records

### Daily session record (compact)

Add one line per completed study day. Do not put full transcripts here.

| Day / date | Focused minutes | Cycle objective IDs | Daily test ID / score | Main improvement | Weaknesses carried forward | Next action |
|---|---:|---|---|---|---|---|
| — | — | — | — | — | — | — |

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

### Domain dashboard

Update after a meaningful assessment. Scores are not substitutes for objective evidence.

| Domain | Latest test score | Objectives mastered / applicable | Critical gaps? | Notes |
|---|---:|---:|---|---|
| Essential Commands | — | 0 / 15 | Unknown | Baseline pending |
| Users and Groups | — | 0 / 9 | Unknown | Baseline pending |
| Storage | — | 0 / 13 | Unknown | Baseline pending |
| Networking | — | 0 / 13 | Unknown | Baseline pending |
| Operations and Deployment | — | 0 / 15 | Unknown | Baseline pending |

## 7. Weakness Register and Interpretation of Test Results

### Evidence-backed objective changes

Use one row per improvement. Keep it actionable and link it to history attempt/question IDs.
Use this compact format and add rows only when an objective changes status or meaningful evidence is added.

| Priority | Objective(s) | Observed gap / root cause | Remediation | Due / trigger | State |
|---|---|---|---|---|---|
| — | — | Baseline not yet run | Run baseline assessment | First study session | Open |

Priority guidance: `P0` safety/critical; `P1` blocks independent administration; `P2` reliability/efficiency; `P3` polish/optional depth.

## 8. Update checklist after each session

- [ ] Each daily/weekly test question has an individual score and execution profile in test history.
- [ ] Objective statuses and evidence references are updated.
- [ ] Weaknesses have root causes, remediation, and retest triggers.
- [ ] Review queue includes changed-scenario retests and spaced retention checks.
- [ ] Current session ledger and exact next action are updated.
- [ ] Any unverified claims or missing evidence are explicitly marked.
- [ ] A Git commit is made or suggested.
