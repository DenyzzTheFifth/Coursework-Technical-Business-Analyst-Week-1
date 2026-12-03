
# Phase 2 – Task 3: Prioritisation of Unmet Jobs

## 1. Stakeholder Feedback and Discovery Scope

Following Priya's feedback and further analysis of the available
datasets, the JTBD rankings have been revised to place greater
emphasis on measurable operational problems rather than favouring
customer self-service by default.

All eight JTBD statements have been retained.

Duplicated work and follow-up accountability remain independent
operational pain points, regardless of whether the proposed
portal can fully address them.

Following clarification from senior leadership, the
smart_recovery_portal_events.csv dataset has been excluded
from this week's discovery analysis and will instead be
considered next week.

No portal-event metrics have been used in the revised
prioritisation or financial assumptions.

The subsequent financial opportunity ranking will assess
12-month ROI, implementation effort and P&L impact separately.

## 2. Data Sources and Preparation

Four datasets have been used to support this analysis.

| Dataset | Original records | Records after deduplication | Purpose |
|---|---:|---:|---|
| delinquent_accounts_export.csv | 3,246 | 3,214 | Account characteristics, statuses and potential self-service eligibility |
| recovery_activity_tracker.csv | 9,890 | 9,809 | Operational inefficiencies, activity durations and follow-up documentation |
| stakeholder_interview_notes.csv | 126 | 126 | Stakeholder pain points, JTBD development and evidence frequency |
| finance_assumptions.csv | 13 | 13 | Financial assumptions, capacity valuation and scenario modelling |

### Data Preparation

- Removed 32 exact duplicate account records.
- Removed 81 exact duplicate activity records.
- Standardised inconsistent account-status formatting.
- Standardised self-service candidate values (Y/Yes and N/No).
- Standardised inconsistent activity date formats.
- Identified 102 unique observation texts within the 126
  stakeholder interview records.
- Counted identical interview quotations only once when
  assessing evidence frequency.

The recovery activity tracker covers 1 January to 7 March 2026,
spanning three calendar months but not a complete quarter.

The available account file is named
delinquent_accounts_export.csv. Its equivalence to the
_sample version referenced by Priya remains unconfirmed.

## 3. Prioritisation Methodology

Each JTBD is assessed against three equally weighted criteria.

- High = 3 points.
- Medium = 2 points.
- Low = 1 point.

The maximum achievable score is 9.

### Frequency of Evidence

- High: Four or more distinct relevant interview observations.
- Medium: Two or three distinct relevant observations.
- Low: One relevant observation.

Repeated identical quotations are counted only once.

Evidence counts represent manually selected, relevant interview
observations rather than an exhaustive automated classification.
An observation may support more than one JTBD.

### Business Impact

- High: Potentially significant impact on debt recovery,
  operational capacity, costs or operational risk.
- Medium: Meaningful but less directly evidenced or more
  limited business impact.
- Low: Limited expected business impact.

### Portal Relevance

- High: Directly relates to a core customer or representative
  journey within the agreed discovery scope.
- Medium: Indirectly supports the journey through management,
  operational oversight or performance measurement.
- Low: Primarily concerns activities outside the core journey.

High portal relevance does not mean that the underlying problem
must be solved through the portal.

### Tie-Breaking Criteria

Where total scores are equal, priority is determined by:

1. Strength and materiality of quantitative evidence.
2. Direct relevance to the agreed recovery journey.
3. Potential contribution to measurable business outcomes.

Compliance and appropriate customer safeguarding are mandatory
considerations regardless of prioritisation scores.

## 4. Revised JTBD Rankings

| Rank | JTBD | Actor | Evidence Count | Frequency | Business Impact | Portal Relevance | Score |
|---:|---|---|---:|---|---|---|---:|
| 1 | JTBD-02 – Avoiding duplicated work | Representative | 8 | High | High | High | 9/9 |
| 2 | JTBD-03 – Maintaining follow-up accountability | Representative | 4 | High | High | High | 9/9 |
| 3 | JTBD-07 – Resolving outstanding debt independently | Customer | 7 | High | High | High | 9/9 |
| 4 | JTBD-04 – Identifying stalled accounts | Operations Manager | 8 | High | High | Medium | 8/9 |
| 5 | JTBD-06 – Handling escalated self-service cases | Representative | 3 | Medium | High | High | 8/9 |
| 6 | JTBD-08 – Measuring the impact of self-service on workload | Operations Manager | 5 | High | High | Medium | 8/9 |
| 7 | JTBD-01 – Accessing previously communicated information | Customer | 3 | Medium | Medium | High | 7/9 |
| 8 | JTBD-05 – Forecasting recovery revenue reliably | Finance Business Partner | 5 | High | High | Low | 7/9 |

### Ranking Changes

- JTBD-02 ranks first due to direct quantitative evidence
  of duplicated activities and associated handling time.
- JTBD-03 ranks second due to measurable weaknesses in
  follow-up documentation and accountability.
- JTBD-07 ranks third because eligibility does not
  guarantee adoption or successful independent resolution.
- JTBD-04 ranks fourth due to quantitative evidence of
  account-status and next-action visibility problems.
- JTBD-06 ranks fifth following the exclusion of portal
  event data. Its supporting evidence is qualitative.
- JTBD-08 remains important for evaluating operational benefits.
- JTBD-01 has limited quantitative evidence of repeat
  contact specifically caused by forgotten information.
- JTBD-05 remains essential to investment approval but has
  lower direct relevance to the core recovery journey.

## 5. Evidence Traceability

| JTBD | Supporting Interview Note IDs | Count |
|---|---|---:|
| JTBD-02 | SN-011, SN-027, SN-028, SN-038, SN-063, SN-087, SN-094, SN-111 | 8 |
| JTBD-03 | SN-007, SN-011, SN-040, SN-053 | 4 |
| JTBD-07 | SN-001, SN-005, SN-017, SN-065, SN-081, SN-082, SN-099 | 7 |
| JTBD-04 | SN-015, SN-049, SN-056, SN-080, SN-085, SN-088, SN-112, SN-122 | 8 |
| JTBD-06 | SN-036, SN-044, SN-108 | 3 |
| JTBD-08 | SN-026, SN-031, SN-043, SN-071, SN-095 | 5 |
| JTBD-01 | SN-002, SN-036, SN-047 | 3 |
| JTBD-05 | SN-012, SN-048, SN-070, SN-073, SN-123 | 5 |

### Duplicate Interview Observations

The following observations contain identical wording and
have not been counted as independent supporting evidence:

- SN-105 duplicates SN-040.
- SN-118 duplicates SN-053.
- SN-103 duplicates SN-081.
- SN-109 duplicates SN-005.
- SN-104 duplicates SN-044.
- SN-107 duplicates SN-085.
- SN-126 duplicates SN-112.
- SN-124 duplicates SN-026.

### Quantitative Evidence and Limitations

| JTBD | Quantitative Evidence or Limitation |
|---|---|
| JTBD-02 | 2,001 activities flagged as duplicate checks, accounting for 13,674 minutes. |
| JTBD-03 | 632 accounts awaiting follow-up; 190 promise-to-pay outcomes without a next follow-up date. |
| JTBD-07 | 1,239 of 3,214 accounts meet the proposed conservative screening criteria. Actual uptake is unknown. |
| JTBD-04 | 1,260 activities with unclear next actions; 69 accounts with missing statuses. These do not directly measure stalled accounts. |
| JTBD-06 | Interview evidence of incomplete handovers and lost case history. Self-service routing rates are not established. |
| JTBD-08 | Interview evidence of workload displacement concerns. No matched before-and-after workload measurements. |
| JTBD-01 | Interview evidence of repeated customer contact. Frequency attributable to forgotten information is unknown. |
| JTBD-05 | Evidence of inconsistent statuses and unreliable activity information. Financial forecasting error is not quantified. |

## 6. Top Three Priority Justifications

### Priority 1: JTBD-02 – Avoiding Duplicated Work

#### Why It Matters Now

Analysis of recovery_activity_tracker.csv identified:

- 2,001 activities flagged as duplicate checks.
- 20.4% of all 9,809 recorded activities.
- 1,045 spreadsheet reconciliation activities.
- 956 status-check activities.
- 13,674 minutes (227.9 hours) associated with these activities.
- 19.9% of total recorded activity time.

These findings demonstrate that a substantial proportion
of recorded representative capacity is associated with
potentially duplicated work.

#### Supporting Evidence

- SN-063: Representatives must check three different
  spreadsheets to establish previous customer contact.
- SN-038: Avoiding checks on whether work has already
  been completed is identified as a major operational win.
- SN-087: Representatives spend time searching for
  information that should already be available.
- SN-111: Account-status updates require manual re-keying
  into spreadsheets.

The recovery activity tracker provides quantitative
corroboration of these stakeholder concerns.

#### Financial Implications

FA-01 in finance_assumptions.csv establishes a blended
representative hourly cost of £22.

Associated staff capacity value:

227.9 hours × £22 = £5,013.80

Approximately £5,014 in representative capacity is
associated with flagged duplicate checks during the
January–March 2026 sample.

The exact observation period is 1 January to 7 March 2026.

This is not an annualised figure, a full-quarter estimate
or a guaranteed cash saving.

Some flagged checks may be operationally necessary and
must not be removed without further investigation.

#### Influence on Phase 1 Scope

Phase 1 should investigate opportunities to:

- Reduce unnecessary repeated checks.
- Improve access to previous customer contact history.
- Reduce manual reconciliation.
- Preserve necessary compliance and verification checks.
- Release representative capacity for complex recovery cases.

This need should remain a priority even if customer
self-service does not directly resolve it.

#### Success Measures

- Duplicate-check frequency.
- Time spent on manual reconciliation.
- Representative hours released.
- Frequency of duplicated customer contact.

#### Confidence

- High: Recorded activity volumes and durations.
- Medium: Proportion of duplicated work that can be eliminated.
- Low: Direct financial savings until benefit realisation
  is established.

---

### Priority 2: JTBD-03 – Maintaining Follow-up Accountability

#### Why It Matters Now

Analysis of the account export and activity tracker identified:

- 632 accounts awaiting follow-up.
- 19.7% of the 3,214 sampled accounts.
- 1,186 activities with a promise-to-pay outcome.
- 190 promise-to-pay activities without a next follow-up date.
- 16.0% of promise-to-pay activities lack a follow-up date.
- 1,260 activities with an unclear next action.
- 12.8% of all recorded activities have an unclear next action.

These findings indicate weaknesses in recording and
communicating outstanding customer commitments.

#### Supporting Evidence

- SN-007: Cases remain in awaiting-callback status because
  promised dates were not recorded.
- SN-011: Fragmented records result in repeated customer
  contact despite existing callback commitments.
- SN-040: An estimated 20% of follow-ups are lost between
  shifts due to unclear ownership.
- SN-053: Cases remain in pending-callback status because
  callback dates are not enforced.

FA-06 provides an indicative missed or delayed follow-up
rate of 14%.

Neither the 14% nor 20% estimate can be conclusively
validated using the available datasets.

Missing dates and awaiting-follow-up statuses indicate
documentation gaps but do not prove a follow-up was missed.

#### Influence on Phase 1 Scope

Phase 1 should investigate opportunities to:

- Establish clear ownership of outstanding cases.
- Improve the recording of follow-up commitments.
- Maintain continuity between representatives and shifts.
- Identify overdue or outstanding customer commitments.
- Reduce avoidable delays in recovery activities.

This remains an independent process improvement opportunity,
regardless of the level of customer self-service adoption.

#### Success Measures

- Follow-up date completeness.
- Overdue follow-up frequency.
- Scheduled-to-completed follow-up rate, once measurable.
- Time between customer commitments and follow-up actions.
- Recovery outcomes associated with timely follow-ups.

#### Confidence

- High: Recorded documentation gaps.
- Medium: Potential impact on debt recovery.
- Low: Exact missed-follow-up rate and financial uplift.

---

### Priority 3: JTBD-07 – Resolving Outstanding Debt Independently

#### Why It Matters Now

The account export identifies 2,490 of 3,214 accounts
(77.5%) as potential self-service candidates.

However, this flag alone does not provide sufficient
evidence of operational suitability.

Some candidate accounts also have specialist or legal-watch
statuses, requiring further consideration.

Applying a proposed conservative screening approach
reduces the candidate group to 1,239 accounts (38.6%).

This indicates a potentially substantial opportunity,
but the proportion depends on the eligibility criteria.

#### Supporting Evidence

- SN-005: Some customers actively want to manage their
  debts independently.
- SN-017: Customers are unaware of existing online
  payment options.
- SN-065: Customers may pay more readily when they
  understand what they owe and their available options.
- SN-082: Self-service may be suitable for straightforward
  cases, provided eligibility is appropriately defined.
- SN-099: An estimated 40% of customers may want to
  resolve their debts independently.

The estimated 40% customer demand remains unvalidated.

#### Influence on Phase 1 Scope

Phase 1 should investigate opportunities to:

- Enable suitable customers to manage straightforward debts
  independently.
- Establish appropriate account eligibility criteria.
- Preserve access to human support.
- Identify cases requiring specialist intervention.
- Avoid inappropriate automation of vulnerable or
  complex customer cases.

#### Success Measures

- Eligible account share.
- Self-service uptake among eligible customers.
- Independent journey completion rate.
- Representative routing frequency.
- Actual repayment and account resolution outcomes.
- Net change in representative workload.

These are proposed success measures, not established
performance results.

#### Confidence

- High: Calculated sample account counts.
- Medium: Proposed eligibility screening criteria.
- Low: Customer adoption, successful independent resolution
  and subsequent financial uplift.

## 7. Proposed Definition of a Straightforward Account

The following screening criteria are proposed assumptions
rather than confirmed Legacy Trust eligibility policies.

An account should initially:

- Be flagged as a self-service candidate.
- Have no recorded risk flag.
- Be in early-stage delinquency.
- Not have a legal-watch status.
- Not have a specialist-review status.
- Have a recorded current account status.

Early-stage delinquency corresponds to 5–29 days past due
within the supplied account export.

The criteria must be agreed with Operations and Compliance
before being adopted as formal eligibility rules.

### Cumulative Eligibility Screening

| Screening Step | Accounts | Percentage of Sample |
|---|---:|---:|
| All unique accounts | 3,214 | 100.0% |
| Flagged as self-service candidates | 2,490 | 77.5% |
| Also exclude risk-flagged accounts | 2,487 | 77.4% |
| Also restrict to early-stage delinquency | 1,579 | 49.1% |
| Also exclude legal-watch accounts | 1,428 | 44.4% |
| Also exclude specialist-review accounts | 1,273 | 39.6% |
| Also exclude missing account statuses | 1,239 | 38.6% |

### Baseline Calculation

1,239 / 3,214 × 100 = 38.550093%

Rounded to one decimal place, the correct result is 38.6%.

The previously communicated figure of 38.5% was a rounding
error rather than a change in the underlying calculation.

## 8. Eligibility Sensitivity Analysis

Each filter is changed independently while all other
screening criteria remain unchanged.

| Scenario | Eligible Accounts | Percentage |
|---|---:|---:|
| Conservative baseline | 1,239 | 38.6% |
| Remove candidate flag requirement | 1,250 | 38.9% |
| Remove risk restriction | 1,239 | 38.6% |
| Allow early and mid-stage delinquency | 1,928 | 60.0% |
| Remove delinquency-stage restriction entirely | 1,931 | 60.1% |
| Allow legal-watch accounts | 1,390 | 43.2% |
| Allow specialist-review accounts | 1,394 | 43.4% |
| Allow missing account statuses | 1,273 | 39.6% |

### Interpretation

- The delinquency-stage restriction has the greatest
  influence on estimated eligibility.
- Including mid-stage accounts increases the candidate
  share from 38.6% to 60.0%.
- Removing the risk restriction has no effect on the
  final candidate count because other filters already
  exclude these accounts within this sample.
- The risk restriction remains a proposed safeguarding
  measure despite being redundant in this sample.

The conservative screening result is close to the 38%
straightforward-case assumption provided in FA-03.

However, the screening criteria were developed with prior
knowledge of the finance assumption. This similarity
cannot be treated as independent validation.

Furthermore, FA-03 estimates a proportion of cases,
whereas the screening analysis measures a proportion
of sampled accounts.

The sensitivity scenarios illustrate how assumptions
affect eligibility and do not recommend admitting
legal-watch or specialist-review accounts to self-service.

## 9. Specialist Hand-offs and Data Limitations

### Specialist Hand-off Marker

Cases involving the following circumstances should be
assessed for appropriate specialist or representative-led
support:

- Hardship.
- Customer vulnerability.
- Legal proceedings.
- Balance disputes.
- Complaints.
- Regulatory forbearance.
- Other specialist requirements.

These neighbouring processes should be represented as
hand-offs rather than mapped in detail during discovery.

### Data Limitations

The account export does not contain dedicated hardship
or vulnerability fields.

A negative risk flag does not establish that a customer
is not vulnerable.

In total, 1,062 accounts (33.0%) have at least one
of the following characteristics:

- A recorded risk flag.
- A legal-watch status.
- A specialist-review status.

These accounts should be excluded from the proposed
initial independent self-service cohort and reviewed
or routed as appropriate.

However, this does not establish that all 1,062 accounts
require hardship or vulnerability support.

Additional eligibility checks must take place before
customers are permitted to resolve debts independently.

## 10. Representative Hand-offs and Workload Displacement

Although portal-event data has been excluded, stakeholder
interviews continue to support the importance of effective
representative hand-offs.

### Supporting Evidence

- SN-036: Customers repeat their situation when transferred
  between departments.
- SN-044: Account reclassification can result in the loss
  of historical information.
- SN-108: Representatives may reject self-service if
  unsupported cases return without sufficient context.
- SN-054: Hardship, vulnerability and regulatory
  forbearance require human judgement.
- SN-095: Managers need visibility of whether self-service
  actually reduces workload.
- SN-026: Existing processes do not reliably track how
  frequently cases return.

SN-054, SN-095 and SN-026 provide additional context for
safeguarding and workload measurement rather than being
added to the existing JTBD-06 evidence frequency count.

### Implications

- Self-service cannot be assumed to eliminate all
  representative involvement.
- Incomplete hand-offs could create additional rework.
- Reduced initial contact does not necessarily mean
  reduced end-to-end workload.
- Representatives must receive sufficient case context
  when handling escalated cases.

### Outstanding Measurements

The four datasets do not establish:

- Actual self-service uptake.
- Self-service completion rates.
- Representative routing rates.
- Workload generated by unsuccessful self-service journeys.
- Net representative capacity released through self-service.

These metrics will not be treated as established
financial modelling inputs.

JTBD-06 remains a direct consideration for safe hand-offs,
while JTBD-08 remains necessary for measuring whether
operational benefits are realised.

## 11. Financial Modelling Assumptions

The finance assumptions file provides the following
inputs for subsequent opportunity assessment.

| ID | Assumption | Value | Source Confidence | Treatment |
|---|---|---|---|---|
| FA-01 | Representative hourly cost | £22 | High | Use as supplied |
| FA-02 | Working days per month | 21 | High | Use as supplied |
| FA-03 | Straightforward-case share | 38% | Medium | Validate against agreed eligibility criteria |
| FA-04 | Current straightforward-case handling time | 18 minutes | Medium | Validate against operational evidence |
| FA-05 | Target straightforward-case handling time | 10 minutes | Medium | Target, not achieved performance |
| FA-06 | Missed or delayed follow-up rate | 14% | Medium | Indicative estimate requiring validation |
| FA-07 | Recovery uplift from payment-plan selection | 4% | Low | Scenario modelling only |
| FA-08 | Recovery uplift from promise-to-pay capture | 2.5% | Low | Scenario modelling only |
| FA-09 | Monthly recovery baseline | £8 million | Medium | Use as supplied |
| FA-10 | Low-complexity implementation cost | £45,000 | Medium | Starter scenario estimate |
| FA-11 | Medium-complexity implementation cost | £85,000 | Medium | Starter scenario estimate |
| FA-12 | High-complexity implementation cost | Not provided | Not rated | Requires a sourced estimate |
| FA-13 | Self-service uptake | Not provided | Not rated | Requires a sourced estimate |

### Outstanding Financial Claims

The following claims remain unvalidated:

- Estimated 15% revenue loss from existing inefficiencies.
- Estimated £500,000 lost recovery attributed to
  spreadsheet workarounds (SN-096).
- Estimated 5% additional recovery through timely
  customer contact (SN-033).
- Estimated 40% customer preference for independent
  debt resolution (SN-099).
- Estimated 20% missed follow-ups between shifts (SN-040).

These figures should not be presented as established
financial benefits.

### Financial Modelling Principles

- Distinguish released capacity from actual cash savings.
- Do not assume reduced workload results in reduced headcount.
- Distinguish recovered debt from incremental revenue or profit.
- Avoid double counting operational and recovery benefits.
- Do not automatically add the 4% and 2.5% recovery
  uplift assumptions.
- Distinguish eligibility, customer uptake and successful
  independent resolution.
- Account for potential representative rework and exceptions.
- Test uncertain assumptions through sensitivity analysis.
- Do not extrapolate sample results across the entire
  portfolio without establishing representativeness.

## 12. Conclusion

The three highest-priority unmet jobs are:

1. JTBD-02 – Avoiding duplicated work.
2. JTBD-03 – Maintaining follow-up accountability.
3. JTBD-07 – Resolving outstanding debt independently.

These priorities address three complementary business needs:

- Reducing unnecessary operational activity.
- Improving continuity and accountability in debt recovery.
- Reducing avoidable demand on representatives.

The ranking is based on stakeholder evidence, quantitative
operational findings and relevance to the agreed
Smart-Recovery discovery scope.

The prioritisation remains qualitative and represents
potential business value rather than demonstrated
financial returns.

All eight JTBD statements remain valid.

The next stage will translate these prioritised needs
into improvement opportunities and assess them against
12-month ROI, implementation effort and P&L impact.




## 13. Final Stakeholder Feedback and Discovery Decisions

Following consultation with Priya, Amina, Gareth and Daniel
on 3 December 2026, all eight JTBD statements and their
revised rankings have been retained.

Stakeholder feedback has informed the following analytical
decisions and assumptions for subsequent discovery work.

### Priya – Product and Delivery

- Retain transparent scoring criteria and evidence counts.
- Maintain traceability from pain point to opportunity
  and subsequent ROI ranking.
- Do not assume that every operational pain point must
  be addressed through the customer-facing portal.
- Retain 38.6% as the correctly rounded early-stage
  eligibility ceiling.
- Retain the risk filter as a safeguard, despite it
  having no additional effect on the final sample.
- Exclude smart_recovery_portal_events.csv from this
  week's discovery work, following senior guidance.
- Record the account export filename discrepancy as
  unverified until equivalence can be established.

### Amina – Operations Leadership

- Present all operational findings as sample-based
  rather than portfolio-wide performance metrics.
- Use early-stage accounts as the base-case screening
  population, with an eligibility ceiling of 38.6%.
- Include suitable mid-stage accounts as an upside
  scenario, with an eligibility ceiling of 60.0%.
- Investigate why mid-stage accounts may be suitable,
  rather than relying solely on their screening results.
- Include a downside eligibility scenario to account
  for additional exclusions and safeguarding checks.
- Treat hardship and vulnerability as specialist
  hand-offs rather than mapping their internal processes.
- Retain hardship and vulnerability as exclusion
  criteria despite the absence of dedicated data fields.

### Gareth – Team Leaders and Representatives

- Do not classify every flagged duplicate check as
  unnecessary work.
- Investigate whether repeated checks result from
  inconsistent records, necessary verification or
  avoidable administrative duplication.
- Distinguish genuinely removable work from safeguards
  that must be retained or appropriately replaced.
- Investigate follow-up ownership failures during
  representative handovers and use of personal trackers.
- Corroborate stakeholder feedback using available
  account, activity and interview evidence.
- Mark the point where representatives identify hardship
  or vulnerability and hand the case to a specialist team.
- Test mid-stage eligibility criteria against the
  account sample before seeking operational validation.

The activity tracker does not contain a dedicated
notes or activity-reason column. Activity types, source
systems, outcome codes and interview observations will
therefore be used to investigate the purpose of checks.

### Daniel – Finance

- The estimated 15% revenue loss is Daniel's working
  estimate rather than an evidenced financial baseline.
- Treat the 15% figure as a hypothesis and contextual
  information only.
- Anchor financial modelling in account and activity
  data and traceable finance assumptions.
- Separate hard cash savings, non-cash capacity
  improvements and incremental debt recovery.
- Do not classify released capacity as cash savings
  unless staffing expenditure genuinely decreases.
- Include only traceable incremental recovery benefits
  in the recovery-related financial return.
- Confirm the appropriate accounting treatment before
  presenting recovered debt as profit.
- Treat FA-07 and FA-08 as potentially overlapping
  recovery uplift assumptions.
- Apply overlapping benefits sequentially to an
  appropriately defined residual base.
- Conduct sensitivity analysis with and without
  each recovery uplift assumption.
- Include a downside eligibility scenario.

## 14. Revised Operational and Financial Assumptions

### Duplicate Checks

| Activity | Count | Hours | Associated Capacity Value |
|---|---:|---:|---:|
| Spreadsheet reconciliation | 1,045 | 155.5 | £3,421.00 |
| Status checks | 956 | 72.4 | £1,592.80 |
| Total | 2,001 | 227.9 | £5,013.80 |

The capacity valuation uses the £22 blended hourly
representative cost provided in FA-01.

The figures relate to the activity tracker sample
covering 1 January to 7 March 2026.

The total represents capacity associated with flagged
activities, rather than confirmed removable workload.

The proportion of these activities that could safely
be eliminated remains unknown.

### Eligibility Scenarios

| Scenario | Eligibility Estimate | Basis |
|---|---:|---|
| Downside | 30.8% | Illustrative exclusion of a further 20% of the screened base-case cohort |
| Base case | 38.6% | Early-stage accounts meeting provisional screening criteria |
| Upside | 60.0% | Early- and mid-stage accounts meeting provisional screening criteria |

The downside assumption is an analyst-proposed stress
test, not an evidenced eligibility rate.

The base and upside figures are screening ceilings,
not confirmed proportions of suitable customers.

Actual eligibility may fall following additional
safeguarding and suitability checks.

Eligibility must not be confused with customer uptake
or successful independent debt resolution.

### Financial Benefit Treatment

| Benefit | Treatment |
|---|---|
| Reduced staffing expenditure | Hard saving, if evidenced |
| Reduced representative handling time | Non-cash capacity unless expenditure decreases |
| Reduced duplicated work | Capacity opportunity, subject to validation of removable work |
| Increased debt recovery | Traceable incremental recovery benefit |
| Improved customer satisfaction | Non-financial benefit unless independently monetised |

### Recovery Uplift Assumptions

- FA-07: 4% potential uplift from payment-plan selection.
- FA-08: 2.5% potential uplift from promise-to-pay capture.
- FA-09: £8 million monthly recovery baseline.

FA-07 and FA-08 are both low-confidence finance estimates
referencing the same recovery baseline.

The assumptions must not be treated as independent or
automatically added together.

Combined scenarios will apply overlapping benefits
sequentially to a defined residual base, with standalone
and exclusion scenarios used to test sensitivity.

The estimated 15% revenue loss will not be used as
an input to the financial model.

## 15. Outstanding Evidence and Validation Requirements

| Area | Outstanding question | Evidence source |
|---|---|---|
| Duplicate checks | Which activities are genuinely removable? | Activity tracker and interview notes |
| Follow-up ownership | Where do handovers and personal trackers cause breakdowns? | Activity tracker and interview notes |
| Mid-stage eligibility | Which accounts are operationally suitable? | Account export and Gareth's feedback |
| Safeguarding | How are hardship and vulnerability identified? | Current representative workflow |
| Self-service uptake | What proportion of eligible customers would adopt self-service? | Further research and scenario assumptions |
| Recovery uplift | How much incremental recovery can be attributed to each opportunity? | Finance assumptions and subsequent modelling |
| Financial savings | How much released capacity can translate into reduced expenditure? | Finance and operational evidence |
| Data provenance | Is the account export equivalent to the sample referenced in the brief? | AWS S3 folder listing |

## 16. Phase 2 Conclusion

The final priority ranking remains:

1. JTBD-02 – Avoiding duplicated work.
2. JTBD-03 – Maintaining follow-up accountability.
3. JTBD-07 – Resolving outstanding debt independently.
4. JTBD-04 – Identifying stalled accounts.
5. JTBD-06 – Handling escalated self-service cases.
6. JTBD-08 – Measuring the impact of self-service on workload.
7. JTBD-01 – Accessing previously communicated information.
8. JTBD-05 – Forecasting recovery revenue reliably.

Stakeholder feedback supports retaining the current
discovery direction while strengthening the operational
and financial assumptions.

The next phase will investigate the underlying processes,
identify improvement opportunities and establish the
potential value of addressing each prioritised need.

All opportunities must remain traceable to stakeholder
evidence and measurable business outcomes.


