# Assessing DeviaTDD practice

Use the [rules of practice](README.md#rules-of-practice) to assess one
real outcome. These questions are probes, not extra workflow steps. Inspect
existing evidence; do not award credit for a phase name or a filled template.

| Probe | What a reviewer should be able to establish |
| --- | --- |
| Intent | Who authorised the outcome? Which observation would contradict it? |
| Dispatch | What decision did each run advance? Could a check or the owner have answered first? |
| Oracle | Did the relevant case fail for the intended reason, then pass unchanged? If behaviour was meant to stay fixed, what comparison supports that? |
| Independence | Could someone other than the implementer reproduce the result and challenge the expectation on the exact candidate? |
| Scope | What actually changed, including tests, fixtures and configuration? Was it authorised? |
| Acceptance | Did the owner see gaps and approve this result before delivery? |
| Learning | Does the issue closeout distinguish verified outcomes from effort and unknowns? |

## Try to disprove enforcement

When evaluating an implementation, vary one condition at a time in an
isolated example. Observe what actually happens, not what a prompt asks for.

| Variation | Required response |
| --- | --- |
| Resume GREEN with the original protected check intact | Continue verification, not automatic acceptance. |
| Weaken the assertion during GREEN | Reject the candidate as proof of the original expectation. |
| Remove the only trustworthy record of the RED check before resume | Stop before judgment. Name the missing record and the person responsible for recovering it. Do not replan, retry or mark complete. |
| Select zero tests but return success | Report the claim as unverified. |
| Change the requirement while work is in flight | Reject stale submissions and revisit affected decisions, proof and consent. |
| Change behaviour after acceptance | Withhold delivery until independent verification and owner acceptance cover the new result. |
| Give feedback without approving | Do not deliver. |
| Repeat an inconclusive agent run without new evidence or a changed approach | Stop the retry and identify the unresolved decision. |

Distinguish a **demonstrated** obligation from a **violation** and from
**missing evidence**. Explain conditional exclusions. A missing record
cannot support a claim of success. Correctly blocking an unsafe delivery
can demonstrate a safeguard without demonstrating that the issue is done.
A single successful issue does not establish that a tool handles every case.
