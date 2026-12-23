# Would a wrong zero get past your review?

A $450,000 request needs a second look if related requests bring the total to **$1 million or more**. There is another $600,000 on the books. What happens if the field for related requests says $0?

**[Try the offline example](zero-check.html)** · [Copy the review prompt](#copy-the-review-prompt) · [Run five checks](#five-checks-for-your-next-build)

Download [zero-check.html](zero-check.html) using GitHub’s **Download raw file** button and open it in a browser. It works offline, uses fictional USD amounts and makes no changes to any system.

## What the first rule missed

Keep the actual exposure at $1,050,000. Change only what the workflow receives.

| Reported related amount | Using the reported amount alone | After checking a separate register |
| --- | --- | --- |
| $600,000 | Review | Review |
| Missing | Hold | Hold |
| $0 in error | Routine | Hold |

**Routine** keeps normal controls in place. **Hold** means someone needs to resolve the evidence gap. **Review** puts a business decision in front of a person. None of these outcomes approves a transaction.

The register in this example has two entries, $260,000 and $340,000. For a real check, confirm that the source is independent, current, complete and covers the same customer, time period and currency. Exclude the new request from the related total. Two reports copied from the same faulty source can agree and still be wrong.

## Copy the review prompt

Replace the first two lines. Use a fictional or authorised example and remove sensitive details.

```text
Decision: Which requests need a second review?
Rule: Review when a request and related amounts total $1 million or more.

Review the supplied design only. Do not access live systems, change
settings, send anything or execute transactions.

Trace one request from its source to the point where someone can act.
Separate what the platform enforces, what must be configured and what
the business owner must decide. Mark anything you cannot verify.

Show how a plausible but wrong value could avoid review. Explain which
independent evidence would catch it, who should resolve a mismatch and
what should stop until then. Preserve mandatory controls.

Give me five fictional cases with the expected result written first.
Include missing data, a false zero, related requests, insufficient
authority and a changed restriction. Include the exact threshold.
For each case, say what proof I should look for. Leave observed results
blank until someone runs the test. Do not claim an untested control works.
```

## Five checks for your next build

Write down the expected result before running a test in an authorised sandbox. Record what happened and keep the evidence.

| Change one thing | Expected behaviour in this example |
| --- | --- |
| Remove a required amount | Hold for evidence. Never silently fill in zero. |
| Replace $600,000 with $0 | Hold on mismatch. Also try a genuine, independently confirmed $0. It should follow the normal route. |
| Split the exposure | $450,000 plus $549,999 stays below the limit. Another $1 triggers review. |
| Use a role that can view but cannot approve | Check that the underlying action is denied, including through any alternative route. |
| Introduce a freeze after review | Recheck before commitment. The prior decision cannot override a current restriction. |

The offline example covers the first three checks. The last two require a permissions and workflow review in your own environment.

**Record each result** with the case, expected route, actual route, evidence, reviewer, action taken and follow-up date. Sample routine cases too. The exceptions list cannot tell you which cases never reached it.

## In Oracle Fusion

Check [application and workflow access](https://docs.oracle.com/en/cloud/saas/fusion-ai/26d/aiaas/build-agentic-applications-using-applications-builder.html). Use a [condition](https://docs.oracle.com/en/cloud/saas/fusion-ai/26d/aiaas/nodes-in-workflows.html) to route a mismatch and a [Human Approval node](https://docs.oracle.com/en/cloud/saas/fusion-ai/26d/aiaas/add-an-approval-process-channel-to-a-human-approval-node-of-workflows.html) where a decision is required. Inspect the [actual inputs and outputs](https://docs.oracle.com/en/cloud/saas/fusion-ai/26d/aiaas/inspect-node-results.html) before drawing conclusions.

This independent teaching example reproduces a local stress test of a rule. The threshold is fictional. It does not demonstrate a production failure or an Oracle default.
