# One issue: zero items must cost zero

This is a worked example, not a record of an actual run. It uses an existing
cart test runner and a second reviewer, without an orchestrator.

**Owner decision:** Zero is valid. For a unit price of seven, quantities
zero, one and two must total zero, seven and fourteen respectively. Missing
quantities retain their existing default. Do not change input validation.

**RED:** The implementer adds the zero case and runs it against the unchanged
checkout. It reports “expected 0, got 7.” The reviewer can recover that
revision, including the test, inputs and selection, from version history.

**GREEN:** The implementation defaulted every false-like quantity to one.
The implementer narrows the default to missing quantities. The three cases
now report 0, 7 and 14. The pre-existing missing-quantity check still passes.

## What if the session was interrupted?

Before relying on the result, compare the protected check and its inputs
with the failing revision.

- **Unchanged:** proceed to independent judgment.
- **Edited to expect seven:** reject the result. Preserve the evidence and
  restore the agreed oracle before trying the implementation again.
- **Original unavailable:** stop. “Cannot establish whether the zero case
  changed. The implementer must recover the failing revision and selection.”
  Do not dispatch another planner or Judge. If recovery is impossible,
  establish a fresh RED against a known pre-fix baseline before new work.

## Independent judgment and acceptance

The reviewer checks the agreed examples against the actual change, verifies
that no fixture or selection changed, and reruns the cart suite on the
candidate. As a negative control, the reviewer runs the same zero case on
the pre-fix implementation in a separate copy: it still produces seven.
This rules out a check that passes regardless of the change.

An illustrative handoff (replace the revision labels with real identifiers):

> **Decision:** Accept candidate B for the zero-quantity rule?
> At failing revision A, zero cost 7. At B it costs 0; one and two still
> cost 7 and 14. Missing quantity still defaults to one. Replay on A and B
> with the project's cart suite, for example
> `python -m unittest -v tests.test_cart`. Confirm the zero case ran.
> The checkout screen was not assessed. No validation change is included.

If the owner asks about negative quantities, that is a question, not
approval. If they explicitly accept B, deliver B only. If they instead
require zero to remove the item, amend the intent and revisit the affected
examples. Passing the old check cannot settle the new decision.

**Example closeout after acceptance:** One pricing defect corrected,
witnessed by the zero case failing at A and passing at B. One review,
no rework; elapsed time, review minutes and token spend unknown. Keep the
zero case. No new project-wide rule is justified by this incident alone.

[Back to the method](../README.md)
