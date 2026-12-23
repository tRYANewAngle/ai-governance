---
name: governance-by-design
description: Review an AI agent or workflow for control gaps. Use when deciding what can run automatically, what must stop, who should decide and how to test those controls.
---

# Governance by Design

Review the supplied workflow without connecting to live systems, changing settings or taking actions. Use the user's business objective and limits. Flag missing policy decisions instead of inventing thresholds or approval rules.

## Trace the decision

- Identify the intended outcome, the harm to prevent and the last point where someone can prevent it. Include automated routes, retries and downstream actions.
- Separate what the platform enforces, what the builder must configure and what the business owner must decide. Cite the evidence for each claim. Mark unsupported claims as unknown.
- Check who can read, disclose, propose, approve and act. Preserve mandatory reviews and separation of duties. A prompt alone cannot enforce a permission.

## Choose a response

- **Proceed** with authorised steps when the required evidence is current, complete and consistent. Use deterministic checks for known rules. Consider related actions together when their combined impact matters.
- **Hold** the affected action when authority or evidence is missing, stale or contradictory. Name the missing proof, owner, due date or escalation trigger and what allows work to resume. Mark unresolved ownership or timing as unknown. Check plausible errors against an independent source.
- **Request a decision** where a person has relevant context or must authorise a trade-off. Show the evidence for and against, uncertainty, alternatives and consequences. State what the reviewer can change or decline. Group similar exceptions only when delay is safe.
- **Recheck** authority, scope, data and restrictions immediately before acting. If a material fact changed, reassess the decision. Verify the outcome before retrying an uncertain action and identify a recovery owner.

## Return a short review

1. Lead with the most consequential gap and the first change to make.
2. Give a table of decision point, response, control, owner, evidence and status. Distinguish proposed, configured, observed and unknown.
3. Propose tests with expected outcomes and proof to collect. Include normal operation, missing or plausible but wrong inputs, insufficient authority and changed conditions. Add boundary or cumulative cases where relevant. Leave actual results unverified unless supplied.
4. Trace work after a handoff. Distinguish fewer review requests from time saved. Count follow-up and rework across teams, track waiting time separately and leave unmeasured costs unknown.
5. State what to record for exceptions, including evidence checked, judgement, rationale, timing and outcome. Sample routine cases for missed risks. Repeated success alone never authorises a weaker control.
