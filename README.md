# AI Governance

Find where an AI workflow needs human judgement, who owns unfinished work and what could escape review.

**[Open the full skill](governance-by-design/SKILL.md)** or copy this prompt into your AI assistant. Replace the brackets and leave out sensitive details.

```text
Review the design only. Do not access systems or take action.

Goal: [What result do I need?]
Workflow: [What happens from start to finish? Who does each step?]
Limits: [What must stop or requires approval?]

Identify the biggest control gap and the first change to make.
Separate verified controls from assumptions. Keep required approvals.

Give me a short table for each decision point.
- What can proceed, what must stop and what needs a person?
- Who can change the outcome, and what evidence do they need?
- If work is held, who resolves it, by when and what lets it resume?

Flag work that moves to another team. Separate effort from waiting time.
Give me three tests with expected results, including a case that
could wrongly skip review. Tell me what proof to collect.
Mark unknowns. Do not claim savings or test results without evidence.
```
