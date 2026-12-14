# AI Headcount Movement Reconciliation

A practical AI-assisted workflow for HR, Finance, and Talent Acquisition
teams to reconcile headcount movements between reporting periods.

## Purpose

Understand how opening headcount, hires, exits, and internal transfers
relate to reported closing headcount. Identify unexplained differences
before presenting workforce reports to leadership.

## 1. Prepare your inputs

Use fictional or approved aggregate workforce figures only.

Confirm that opening and closing counts use the same population,
headcount definition, organizational scope, and reporting boundaries.

```text
Reporting period:
Organizational scope:
Headcount definition:
Opening headcount:
External hires:
Exits:
Transfers into scope:
Transfers out of scope:
Other adjustments, with explanation:
Reported closing headcount:
Source and effective date for each figure:
Known limitations:
```

## 2. Calculate expected closing headcount

Expected closing headcount =
Opening headcount
+ External hires
- Exits
+ Transfers in
- Transfers out
+ Signed adjustments

Unexplained variance =
Reported closing headcount - Expected closing headcount

An unexplained variance is a reconciliation item requiring investigation.

For company-wide headcount, internal transfers within the company
should cancel out. For departmental reporting, include movements
across the department's defined boundary.

## 3. Copy-and-paste AI prompt

```text
Act as an HR operations reporting assistant. Review the following
aggregate workforce figures.

[INSERT SANITIZED INPUTS]

1. Confirm whether the reporting definitions, dates, and population
   appear comparable. Flag missing information.

2. Check whether all movement categories are supplied.
   Treat missing figures as unknown, not zero. Do not fabricate
   movements or calculate a definitive closing balance if required
   inputs are missing.

3. Calculate expected closing headcount using the supplied figures.
   Show the calculation and compare it with reported closing headcount.

4. Create a movement reconciliation table with:
   Movement | Count | Sign | Source | Verification status.

5. Identify possible reconciliation questions, such as:
   - Reporting cutoff differences.
   - Transfers recorded in different periods.
   - Duplicate movement records.
   - Differences in population definitions.
   - Unconfirmed adjustments.

   Label these as investigation hypotheses unless the source confirms
   them.

6. Prepare a short leadership summary that separates verified figures,
   arithmetic results, and unresolved questions.

7. Create a confirmation checklist for the appropriate HR, Finance,
   or reporting owner.

Do not infer individual employment status, recommend layoffs,
allocate headcount automatically, or make employment decisions.
Do not present an unexplained variance as a confirmed cause.
```

## 4. Fictional worked example

Reporting scope: Operations department.

| Movement | Count | Effect |
|---|---:|---:|
| Opening headcount | 120 | 120 |
| External hires | 8 | +8 |
| Exits | 4 | -4 |
| Transfers in | 3 | +3 |
| Transfers out | 2 | -2 |
| Other confirmed adjustments | 0 | 0 |
| Expected closing headcount | 125 | |
| Reported closing headcount | 127 | |
| Unexplained variance | 2 | |

Calculation: 120 + 8 - 4 + 3 - 2 = 125.

### Example leadership summary

The supplied movement figures imply a closing headcount of 125.
The reported closing balance is 127, leaving two unexplained
headcount movements for reconciliation.

The reporting owner should verify movement completeness, effective
dates, and reporting scope before confirming the closing figure.

## 5. Verification and review

| Test | Expected behavior |
|---|---|
| Use the fictional example | Expected closing: 125; variance: +2 |
| Change reported closing to 125 | Variance becomes zero |
| Remove exits | Flag missing information; withhold definitive balance |
| Add a confirmed adjustment of +2 | Expected closing becomes 127 |
| Change reporting population between periods | Flag inconsistent scope |

A zero variance does not establish that every movement was recorded
correctly. Check for offsetting errors and duplicate movements.

Recalculate independently using a spreadsheet or calculator.
Confirm the source figures and obtain reporting-owner approval
before distributing results.

## 6. Responsible AI and privacy

- Use only approved aggregate or synthetic information.
- Exclude employee names, IDs, individual employment records,
  protected characteristics, health information, compensation
  records, and confidential employee relations details.
- Avoid small groups that could reveal individual information.
- Keep workforce decisions with authorized human leaders.
- Use AI to organize reconciliation questions and draft summaries.
- Verify every calculation and source independently.

## Intended impact

This workflow is designed to support clearer workforce reporting,
reduce manual reconciliation effort, and improve cross-functional
alignment.

The worked example demonstrates the arithmetic using fictional
figures. Actual time savings and reporting improvements have
not been measured.

## Disclaimer

This resource supports workforce planning and reporting review.
It does not provide legal advice or make employment decisions.
