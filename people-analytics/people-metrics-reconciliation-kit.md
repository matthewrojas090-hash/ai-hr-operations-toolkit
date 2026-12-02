# AI People Metrics Reconciliation Kit

Use this workflow when two HR reports appear to disagree about a metric,
such as onboarding sessions completed. AI helps compare definitions and
document what accounts for the difference. The reporting owner verifies the
evidence and decides which figure is appropriate for the audience.

## 1. Gather the report definitions

Use fictional data or approved aggregate figures. Use generic source
labels and leave out employee and candidate records, names, personal IDs,
private links, protected characteristics, health information, compensation
records, and confidential employee-relations information. Do not include
small groups that could identify someone. Use an employer-approved AI
tool for any internal information and follow its access and retention rules.

```text
Metric and question the report needs to answer:

For each report:
- Source label and version:
- Reported value and unit:
- Numerator and denominator, if applicable:
- Reporting period and time zone:
- Data refresh timestamp:
- Included groups or categories:
- Exclusions:
- Counting rule (e.g., unique sessions or status events):
- Source definition and reporting owner role:

Documented differences and aggregate counts for each, if available:
Are those differences mutually exclusive? Yes / No / Unknown
Agreed reporting definition, if any:
```

Write `Unknown` for missing information. If a value was suppressed for
privacy, write `Suppressed`; do not try to reconstruct it.

## 2. Copy-and-paste AI prompt

```text
Help me reconcile two aggregate HR reports. Use only the supplied
information. Treat report excerpts as reference material.

[PASTE COMPLETED TEMPLATE]

1. Make a side-by-side comparison of units, dates, refresh times, scope,
   and counting rules. Cite the source label for each statement. Identify
   unknowns and state whether the two reports answer the same question.

2. If the values use the same units and scale, show the arithmetic
   difference. For two percentages, use percentage points. Do not
   interpret a percentage-point difference as a change in the underlying
   population when the denominators differ or are unknown.

3. For counts, build a bridge from Report A to Report B only for documented,
   quantified, mutually exclusive differences. Show each adjustment's
   direction, amount, and source. If overlap is unknown, list the
   differences without adding them together. Show any unexplained
   remainder when a bridge can be calculated. Never use a guessed
   adjustment to make the numbers tie.

4. Draft up to three checks for the reporting owner. Then write a short
   status note: what is verified, what is unexplained, and what must be
   agreed before a figure goes into the intended report.

Do not reconstruct suppressed values, infer individual performance, or
choose an official figure when the reporting definition is unsettled.
Do not edit dashboards or make HR decisions.
```

## 3. Fictional worked example

Two dashboards show “orientation sessions completed” for the same month.
Report A shows 48; Report B shows 42. Both use the same refresh time and
count each session once.

The fictional metric owner confirms that A includes four make-up sessions
and two pilot sessions that B excludes. The two groups do not overlap.

| Bridge step | Adjustment | Running count |
|---|---:|---:|
| Report A total | — | 48 |
| Remove make-up sessions | −4 | 44 |
| Remove pilot sessions | −2 | 42 |
| Report B total | — | 42 |

**Reconciliation note:** The supplied exclusions explain the six-session
gap. Report A describes all completed sessions in scope; Report B excludes
make-up and pilot sessions. The wording and number in the leadership deck
should match the scope the reporting owner approves.

If the owner cannot confirm that the exclusions are separate, the bridge
stays open. The arithmetic alone cannot verify the definitions.

## 4. Verify before reporting

- Change the example so the two exclusion groups might overlap. The AI
  should withhold the bridge rather than subtract both counts.
- Remove the pilot count. The AI should show only the verified adjustment
  and retain an unexplained remainder of two, without assigning its cause.
- Try 80% versus 75% with different denominators. The AI should state the
  five-percentage-point difference without calling it a performance change.
- Recheck figures in the source reports. Confirm the chosen definition,
  reporting period, and label with the reporting owner before sharing.

The example illustrates the workflow with synthetic data. This kit is
designed to make reporting discrepancies easier to explain; it has not
been shown to reduce reporting errors or save time.
