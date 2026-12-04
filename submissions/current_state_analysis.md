
# Phase 3 – Task 2: Current-State Analysis

## Overview

The current debt recovery process relies heavily on manual
worklists, fragmented information and individual representative
judgement.

Nine pain points have been identified and annotated directly
on the As-Is BPMN process map.

The most significant recurring problems relate to duplicated
work, follow-up accountability and poor account visibility.

## Pain-Point Evidence

| ID | Pain Point | Evidence Source | Business Impact | Related JTBD |
|---|---|---|---|---|
| PP01 | Duplicate status checks | SN-063; activity tracker | Reduced representative capacity | JTBD-02 |
| PP02 | Spreadsheet reconciliation | SN-111; activity tracker; Gareth | Administrative workload and inconsistent records | JTBD-02 |
| PP03 | Missed or delayed follow-ups | SN-040, SN-053; account export; Gareth | Delayed repayments and potential recovery losses | JTBD-03 |
| PP04 | Manual promise-to-pay tracking | SN-007; activity tracker | Customer commitments may be overlooked | JTBD-03 |
| PP05 | Poor management visibility | SN-049; activity tracker; account export | Reactive intervention and unresolved backlog | JTBD-04 |
| PP06 | Repeated customer contact | SN-002, SN-011 | Customer frustration and additional workload | JTBD-01 |
| PP07 | Informal case allocation | Gareth's feedback, 3 December 2026 | Unowned cases and delayed contact | JTBD-03, JTBD-04 |
| PP08 | Fragile account closure | Gareth's feedback; SN-111 | Inconsistent account statuses and potential rework | JTBD-02, JTBD-04 |
| PP09 | Specialist hand-off risk | SN-054, SN-069; account export | Inappropriate case handling and safeguarding risk | JTBD-06 |

## Stakeholder Experience Comparison

### Customer

The current process is repetitive, inconsistent and potentially
frustrating. Customers may receive duplicated communications,
have to repeat their circumstances and contact the bank again
to clarify previously agreed information.

- Limited independence when resolving straightforward debts.
- Repeated or inconsistent communication.
- Potential delays in resolving outstanding accounts.
- Difficulty maintaining continuity between representatives.

Supporting evidence: SN-002, SN-011, SN-036 and SN-017.

The customer experience is inferred from stakeholder observations
rather than direct customer testimony.

### Collections Representative

The current process is labour-intensive and fragmented.
Representatives must repeatedly check different systems,
reconcile conflicting information and manually track
customer commitments.

- Significant time spent checking and reconciling records.
- Reliance on personal trackers and individual judgement.
- Unclear ownership when accounts change hands.
- Risk of missing outstanding commitments.
- Manual re-keying required to confirm case closure.

The activity tracker contains 2,001 flagged duplicate checks,
accounting for 227.9 hours of recorded activity time.

Some checks are necessary safeguards against inconsistent
records and must not automatically be classified as waste.

Supporting evidence: SN-063, SN-111, SN-040 and Gareth's
feedback on 3 December 2026.

### Team Leader / Operations Manager

The current process provides limited visibility and forces
managers to operate reactively rather than proactively.

Managers struggle to distinguish progressing accounts from
stalled cases and may only identify problems after significant
delays have occurred.

- Limited visibility of account progression.
- Difficulty identifying unowned or stalled cases.
- Inconsistent account-status information.
- Reactive and delayed backlog reviews.
- Difficulty measuring operational performance reliably.

The activity tracker contains 1,260 activities with unclear
next actions, while the account export contains 69 accounts
with missing current statuses.

These figures demonstrate visibility and documentation
problems but do not directly quantify the unresolved backlog.

Supporting evidence: SN-049, SN-080, SN-085 and Gareth's
feedback on 3 December 2026.

## Comparison Summary

| Stakeholder | Current Experience | Primary Unmet Need |
|---|---|---|
| Customer | Repetitive, frustrating and inconsistent | Clear communication and independent resolution where appropriate |
| Representative | Manual, fragmented and time-consuming | Reliable information and clear follow-up ownership |
| Manager | Reactive, uncertain and difficult to monitor | Accurate visibility of account progression and workload |

## Quantitative Baseline

| Metric | Sample Result |
|---|---:|
| Recorded activities | 9,809 |
| Flagged duplicate checks | 2,001 |
| Flagged duplicate-check rate | 20.4% |
| Flagged status-check hours | 72.4 |
| Flagged spreadsheet-reconciliation hours | 155.5 |
| Total flagged activity hours | 227.9 |
| Associated capacity value at £22/hour | £5,013.80 |
| Accounts awaiting follow-up | 632 |
| Promise-to-pay outcomes without a follow-up date | 190 |
| Missing follow-up date rate among promises | 16.0% |
| Activities with unclear next actions | 1,260 |
| Accounts with missing current statuses | 69 |

## Evidence Limitations

- All quantitative findings are sample-based.
- The activity tracker covers 1 January to 7 March 2026.
- Flagged duplicate checks are not necessarily avoidable.
- The activity tracker lacks a dedicated activity-reason
  or notes field.
- Missing follow-up dates do not prove that follow-ups
  were missed.
- The actual size and duration of the unresolved backlog
  have not been established.
- Hardship and vulnerability fields are absent from the
  account export.
- The estimated 15% revenue loss remains an unvalidated
  hypothesis and is excluded from financial modelling.
- Portal-event data is excluded from this week's analysis.

## Conclusion

The current process is affected by fragmented information,
manual reconciliation, unclear ownership and inconsistent
follow-up practices.

These problems increase representative workload, create
customer friction and restrict management oversight.

The findings reinforce the three highest-priority JTBDs:

1. JTBD-02 – Avoiding duplicated work.
2. JTBD-03 – Maintaining follow-up accountability.
3. JTBD-07 – Resolving outstanding debt independently.

The next stage should identify improvement opportunities
that address these underlying problems while retaining
necessary verification checks, specialist hand-offs
and appropriate human judgement.


## Data Quality and Traceability Review

Following Priya's feedback on 3 December 2026:

- Confirmed nine unique pain-point IDs (PP01–PP09).
- The revised BPMN contains ten annotations because PP06
  appears from both customer and representative perspectives.
- No pain points have been merged, removed or renumbered.
- Neither reviewed BPMN file contains PP10.
- All existing PP, JTBD and opportunity references are retained.

### PP05 Numerical Correction

- Source: recovery_activity_tracker.csv
- Original records: 9,890
- Exact duplicate records removed: 81
- Deduplicated records: 9,809
- Records where outcome_code = next_action_unclear: 1,260
- Percentage: 12.8%

The previously reported figure of 3,200,989 could not
be reproduced. Its origin remains unverified.

It is classified as an unsupported figure and must not
be used in financial modelling or opportunity ranking.