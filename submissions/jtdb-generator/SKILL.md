---
name: jtbd-generator
description: Convert a single stakeholder comment or observation into one concise, evidence-linked, solution-agnostic Jobs-to-be-Done (JTBD) statement. Use when asked to create a JTBD from stakeholder evidence.
---

# Jobs-to-be-Done Generator

## Purpose

Identify the underlying job a stakeholder needs to accomplish, rather than the feature, tool or solution they request. Produce a statement that remains valid even if the technology changes.

## Inputs

- Required: one stakeholder comment, quote or observation.
- Optional: stakeholder name and role, evidence ID or source, and relevant business context.

## Workflow

1. Preserve the original evidence and its reference exactly as supplied.
2. Identify the actor whose need is being described. Distinguish the person reporting the issue from the person experiencing it.
3. Identify the situation that triggers the need.
4. Identify the underlying job the actor wants to accomplish. Separate symptoms and requested features from the actual need.
5. Identify the desired outcome and its connection to the evidence.
6. Write one concise, first-person JTBD statement using the format below.
7. Check the statement against the quality criteria before returning it.

## Statement format

**When** [triggering situation], **I want to** [underlying job], **so that** [desired outcome].

## Rules and quality checks

- Describe a need, not a feature, tool or implementation.
- Make the situation specific, the job actionable and the outcome meaningful.
- Use plain language and one primary job per statement.
- Remain faithful to the evidence. Do not invent causes, metrics, targets or benefits.
- Preserve any provided note ID and quote; do not invent missing references.
- If the comment describes another person's needs, identify the actual actor and label the statement as inferred rather than directly reported by that actor.
- If details are missing, use the strongest supported interpretation and flag material assumptions separately. Ask for clarification only if a useful statement cannot be produced.
- Ensure the statement would still hold if the proposed technology changed.
- Do not propose solutions, prioritise jobs, write user stories or create acceptance criteria unless explicitly requested.
- Process one comment per statement; if several comments are supplied, process them individually unless synthesis is requested.

## Output format

Return the following in Markdown:

### JTBD – [Short job title]

- **Stakeholder / actor:** [Role or name, if known]
- **Evidence source:** [Note ID or source; otherwise Not provided]
- **Original comment:** [Verbatim comment or observation]
- **Theme:** [Concise underlying problem category]
- **JTBD statement:** When [situation], I want to [job], so that [outcome].
- **Rationale:** [One sentence explaining the link between evidence and underlying need.]
- **Assumptions:** [Include only if a material inference needs to be flagged.]

## Example

Input (illustrative):
- Stakeholder: Collections representative
- Comment: "I need a dashboard because I keep checking different spreadsheets to see whether a customer has already been contacted."

Output:

### JTBD – Establish previous contact

- **Stakeholder / actor:** Collections representative
- **Evidence source:** Not provided
- **Original comment:** "I need a dashboard because I keep checking different spreadsheets to see whether a customer has already been contacted."
- **Theme:** Duplicated work and manual administration
- **JTBD statement:** When preparing to contact a customer, I want to establish whether they have already been contacted, so that I can avoid repeating work.
- **Rationale:** The dashboard is a requested solution; the underlying need is to establish previous contact without repeated checks.
