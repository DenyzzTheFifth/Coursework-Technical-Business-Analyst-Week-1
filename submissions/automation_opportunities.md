
# Phase 3 – Task 3: Candidate Automation Opportunities

## 1. Overview

Following the As-Is process mapping and pain-point analysis,
eight candidate automation opportunities have been identified.

Each opportunity is traceable to at least one process pain
point and one Jobs-to-be-Done statement.

Opportunities have been assessed according to whether the
underlying activity is:

- High-volume or frequently repeated.
- Repeatable and standardised.
- Rules-driven.
- Relatively low-risk when appropriate safeguards are applied.
- Capable of being completed without unnecessary human judgement.

Not all opportunities require customer-facing functionality.
Internal process automation and representative-assisted
automation are also considered.

## 2. Candidate Automation Opportunities

| ID | Candidate | Type | Pain Point It Fixes | JTBD It Serves | Why It Suits Automation | Blockers and Safeguards |
|---|---|---|---|---|---|---|
| AO-01 | Self-service account information | Customer self-service | PP01, PP06 – Repeated checks and customer contact | JTBD-01, JTBD-07 | Customers repeatedly need access to balances, account information and previously agreed next steps. Retrieving accurate information does not normally require human judgement. | Requires reliable account information, identity verification and appropriate access controls. |
| AO-02 | Online promise-to-pay capture | Customer self-service | PP03, PP04 – Missed follow-ups and manual promise tracking | JTBD-03, JTBD-07 | Promise dates and amounts are structured, repeatable information that can be captured using predefined rules. | Requires validation of commitments, clear follow-up ownership and appropriate specialist exclusions. |
| AO-03 | Standard repayment plan selection | Customer self-service | PP06 – Repeated customer contact | JTBD-07 | Suitable customers could select from predefined repayment options without repeatedly contacting a representative. | Requires approved affordability and eligibility rules. Complex or non-standard arrangements remain representative-led. |
| AO-04 | Independent online payments | Customer self-service | PP06 – Unnecessary customer contact | JTBD-07 | Payments are structured transactions that suitable customers can already undertake online. Improving access could reduce unnecessary representative involvement. | Requires secure payment handling, accurate balances and reliable payment confirmation. Existing functionality must be assessed before proposing new development. |
| AO-05 | Automated follow-up reminders | Assisted automation | PP03, PP04 – Delayed follow-ups and unenforced commitments | JTBD-03 | Follow-up dates and outstanding commitments can trigger reminders using predefined rules. | Requires accurate dates, communication permissions, appropriate contact-frequency rules and specialist exclusions. |
| AO-06 | Account-status synchronisation | Internal automation | PP01, PP02, PP08 – Duplicate checks, reconciliation and fragile account closure | JTBD-02, JTBD-04 | Repeated status updates and manual re-keying follow predictable information-handling patterns. | Requires an agreed authoritative data source, reconciliation rules and retention of necessary verification checks. |
| AO-07 | Case ownership and overdue worklists | Internal automation | PP03, PP05, PP07 – Unclear ownership, poor visibility and informal allocation | JTBD-03, JTBD-04 | Outstanding dates, ownership and account statuses can be assessed against defined allocation and review rules. | Requires agreed ownership responsibilities and escalation thresholds. Complex allocation decisions remain human-led. |
| AO-08 | Structured case hand-offs | Assisted automation | PP06, PP09 – Repeated communication and specialist hand-off risk | JTBD-06 | Existing case information and completed actions can be transferred in a consistent format without manual re-entry. | Representatives retain responsibility for identifying specialist needs and determining appropriate referral routes. |

## 3. Supporting Evidence

### AO-01 – Self-Service Account Information

- SN-002: Customers repeatedly contact the bank because
  they do not remember information from previous calls.
- SN-065: Customers may pay more readily when they
  understand what they owe and their available options.
- The tracker contains 1,390 status-check activities,
  including 956 flagged duplicate checks.

Providing reliable information could reduce unnecessary
customer contact and representative checks.

However, the number of status checks that customer-facing
information could directly eliminate is not established.

### AO-02 – Online Promise-to-Pay Capture

- 1,186 recorded activities have a promise-to-pay outcome.
- 190 of these lack a recorded next follow-up date (16.0%).
- SN-007: Cases remain in awaiting-callback status because
  promised dates were not recorded.
- FA-08: Finance estimates a potential 2.5% recovery uplift
  from online promise-to-pay capture, with low confidence.

Structured promise capture could improve the completeness
of customer commitments and support reliable follow-up.

A promise to pay must not be recorded as a completed
payment or confirmed recovery.

### AO-03 – Standard Repayment Plan Selection

- The activity tracker contains 1,393 manual plan-note
  activities.
- SN-065: Customers may pay more readily when their
  outstanding balances and options are clear.
- FA-07: Finance estimates a potential 4% recovery uplift
  from payment-plan selection, with low confidence.

Standard repayment options may be appropriate for eligible
customers, provided affordability and suitability rules
are approved.

The number of manual plan-note activities does not establish
the proportion of customers suitable for independent
repayment plan selection.

### AO-04 – Independent Online Payments

- SN-017: Many customers are unaware that they can
  already pay online.
- SN-005: Some customers want to manage their debts
  independently.
- SN-099: Stakeholder evidence suggests demand for
  independent debt resolution.

The opportunity may involve improving access to existing
payment functionality rather than building a new payment
system.

Actual online payment adoption and additional recovery
volumes are currently unknown.

### AO-05 – Automated Follow-Up Reminders

- The activity tracker contains 1,411 SMS reminder
  activities, accounting for 4,242 minutes (70.7 hours).
- 632 sampled accounts are awaiting follow-up.
- SN-053: Callback dates are not enforced.
- Gareth confirmed that follow-up dates are often held
  in personal trackers without an enforced deadline.

Reminders and notifications could reduce reliance on
individual representative memory.

However, reminders alone will not resolve unclear case
ownership or guarantee successful customer contact.

### AO-06 – Account-Status Synchronisation

- 956 flagged status checks account for 72.4 hours.
- 1,045 flagged spreadsheet reconciliations account
  for 155.5 hours.
- Combined associated capacity: 227.9 hours.
- Associated capacity value: £5,013.80 at £22 per hour
  using FA-01.
- SN-063: Representatives check multiple spreadsheets
  to establish previous customer contact.
- SN-111: Status updates require manual re-keying.
- Gareth confirmed that payment settlement must be
  manually re-keyed from the legacy database into
  the spreadsheet.

Reducing inconsistent records could remove the underlying
reason for some repeated checks.

Necessary safeguards must be retained or appropriately
replaced.

The £5,013.80 represents sample-based associated capacity,
not confirmed cash savings or fully removable workload.

### AO-07 – Case Ownership and Overdue Worklists

- 1,260 recorded activities have an unclear next action.
- 632 accounts are awaiting follow-up.
- 69 sampled accounts lack a recorded current status.
- SN-040: Follow-ups are lost between shifts due to
  unclear ownership.
- SN-049: Managers cannot reliably distinguish
  progressing cases from stalled cases.
- Gareth confirmed that daily spreadsheet allocation
  is informal and management reviews are reactive.

Rules-driven worklists could improve ownership visibility
and identify cases requiring attention.

Managers should retain discretion over complex cases,
workload allocation and unusual exceptions.

### AO-08 – Structured Case Hand-Offs

- The activity tracker contains 1,412 escalation activities.
- SN-036: Customers repeat their circumstances when
  transferred between departments.
- SN-108: Representatives may reject self-service if
  unsupported cases return without sufficient context.
- SN-054: Hardship, vulnerability and regulatory
  forbearance require human judgement.

Transferring existing case information in a standardised
format could reduce repetitive questioning and rework.

The decision to refer a customer to specialist support
must remain human-led where judgement is required.

Escalation activity volume does not establish future
self-service routing rates.

## 4. Activities That Should Remain Representative-Led

| Activity | Reason for Retaining Human Involvement |
|---|---|
| Identifying hardship and vulnerability | Customer circumstances require sensitive assessment and appropriate judgement. |
| Complex affordability assessments | Individual financial circumstances cannot safely be assessed using simple screening rules alone. |
| Negotiating non-standard repayment arrangements | Requires flexibility, discretion and consideration of customer circumstances. |
| Resolving disputed balances or conflicting records | Incorrect information could result in inappropriate recovery activity. |
| Reviewing broken promises to pay | Requires consideration of the reasons for missed commitments and potential changes in circumstances. |
| Managing complaints and legal escalations | Requires appropriate specialist expertise and regulatory judgement. |
| Reviewing unusual or high-risk accounts | Standard automation rules may not adequately account for exceptional circumstances. |
| Supporting customers unable or unwilling to use self-service | Customers must retain access to appropriate human support. |

Hardship, vulnerability, legal and complaints processes
remain specialist hand-off points.

Their internal workflows are outside the agreed
discovery scope.

Automation may support administrative activities surrounding
these hand-offs, but should not replace necessary human
judgement.

## 5. Self-Service Eligibility Constraints

Customer-facing opportunities must be assessed against
the agreed provisional eligibility scenarios.

| Scenario | Eligibility Ceiling | Basis |
|---|---:|---|
| Downside | 30.8% | Illustrative additional exclusion of 20% of the base-case candidate group |
| Base case | 38.6% | Early-stage accounts meeting proposed screening criteria |
| Upside | 60.0% | Early- and mid-stage accounts meeting proposed screening criteria |

The downside scenario is an analyst-proposed stress test.

The base and upside scenarios represent screening ceilings,
not confirmed suitable populations.

The account export lacks dedicated hardship and vulnerability
fields, meaning actual eligibility may be lower.

Mid-stage suitability requires further operational
validation before being included in the base case.

Eligibility, adoption and successful independent resolution
must be treated as separate measures.

These eligibility scenarios apply to customer-facing
opportunities where relevant. They should not automatically
restrict internal process automation, which may benefit
a broader population.

## 6. Preliminary Opportunity Assessment

| ID | Evidence of Frequency | Repeatability | Rules-Driven Potential | Indicative Risk | Suitability |
|---|---|---|---|---|---|
| AO-01 | Medium | High | High | Low-Medium | Strong candidate |
| AO-02 | High | High | High | Medium | Strong candidate with safeguards |
| AO-03 | High | Medium | Medium | Medium-High | Conditional candidate |
| AO-04 | Not quantified | High | High | Medium | Conditional candidate |
| AO-05 | High | High | High | Medium | Strong candidate with safeguards |
| AO-06 | High | High | Medium-High | Medium | Strong internal candidate |
| AO-07 | High | High | Medium-High | Medium | Strong internal candidate |
| AO-08 | High | High | Medium | Medium-High | Assisted automation only |

These assessments are preliminary analyst judgements.

Frequency reflects available evidence of related activities,
not confirmed automatable transaction volumes.

Risk ratings assume appropriate safeguards are considered,
but do not constitute compliance approval.

## 7. Financial Considerations

The following principles will apply during subsequent
opportunity assessment:

- Distinguish hard cash savings from non-cash capacity.
- Do not assume all flagged duplicate checks can be removed.
- Do not automatically extrapolate sample activity volumes
  across the entire account portfolio.
- Do not count payment promises as recovered cash.
- Avoid double counting benefits across overlapping
  automation opportunities.
- Treat FA-07 and FA-08 as potentially overlapping recovery
  uplift assumptions.
- Apply overlapping recovery benefits sequentially to an
  appropriately defined residual base.
- Conduct sensitivity analysis with and without each
  recovery uplift assumption.
- Include representative rework and exception-handling
  costs where applicable.
- Exclude the unvalidated 15% revenue loss estimate
  from financial calculations.

The portal events dataset remains excluded from this
week's discovery work.

## 8. Success Measures

| Opportunity | Proposed Success Measures |
|---|---|
| AO-01 | Repeat customer contacts, information enquiries and account-information accuracy |
| AO-02 | Promise-to-pay capture completeness and subsequent follow-up completion |
| AO-03 | Suitable repayment plans agreed, adherence rates and incremental recovery |
| AO-04 | Independent payment completion and confirmed recovered amounts |
| AO-05 | Overdue follow-ups, reminder handling time and contact completion |
| AO-06 | Duplicate-check frequency, reconciliation time and inconsistent account statuses |
| AO-07 | Unowned accounts, overdue cases and time taken to identify stalled cases |
| AO-08 | Handover completeness, repeated information requests and representative rework |

## 9. Conclusion

Eight potential automation opportunities have been
identified from the current-state process diagnosis.

The opportunities address customer independence,
representative capacity, follow-up accountability and
management visibility.

Internal automation remains an important consideration
even where a customer-facing portal cannot directly
address the underlying pain point.

The opportunities are discovery candidates rather than
approved product requirements.

The next stage will assess each opportunity against
12-month ROI, implementation effort and P&L impact,
while preserving the necessary operational and
compliance safeguards.
