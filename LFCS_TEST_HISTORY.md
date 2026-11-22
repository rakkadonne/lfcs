# LFCS Test History (Append-Only)

**Purpose:** Detailed, durable record of every assessment attempt, including every question's score and execution profile. This file is intentionally separate from the compact progress snapshot. Preserve old attempts; append new records rather than rewriting history.

**Rules:** Follow the grading and assessment modes in `LFCS_MASTER_SYLLABUS.md`. Do not fabricate time, resource use, evidence, or independence. If the learner cannot remember a field, record `not reported`. If system evidence is missing, mark the result `unverified`.

## Index

| Attempt ID | Date | Type | Mode | Total score | Key outcome | Progress snapshot updated? |
|---|---|---|---|---:|---|---|
| — | — | — | — | — | No attempts recorded yet | No |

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

_No attempts recorded yet. Append the first baseline assessment here._
