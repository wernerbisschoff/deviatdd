# DeviaTDD

**Human-directed, agent-executed, evidence-driven software engineering.**

A human decides what should change. An implementer demonstrates the problem
and fixes it. Someone independent tries to disprove the result. The human
decides whether the evidence justifies delivery.

This README defines the method. You can practise it with a colleague, an
agent and your project's existing checks. No installation is required.
[BuildBard](https://github.com/wernerbisschoff/buildbard) is the reference
implementation project, not the definition of compliance. Your project
supplies its own constraints, risks and verification commands.
The method's obligations and their primary sources are recorded in the
[research basis](docs/research.md).

Looking for the old CLI? See the [preserved implementation](https://github.com/wernerbisschoff/deviatdd/tree/5b4e0fa912be886393595c25646bfa6f022ca0d0).

## Start with one outcome

Suppose a cart charges for one item when the buyer selects zero. Ask the
owner: should zero remove the item, cost nothing, or be rejected? No amount
of agent work can settle that decision. Once the owner says “zero is valid
and costs nothing,” there is a testable outcome.

Use three levels of decision, not three mandatory sets of documents:

| Level | Question | When to use it |
| --- | --- | --- |
| Macro — direction | What should the system allow, and who decides? | Resolve shared contracts, trust boundaries or consequential trade-offs before dependent work. |
| Meso — outcome | What can the owner accept independently? | Start here for a known change. Define one issue, its scope, examples, risks and checks. |
| Micro — correctness | What observation would distinguish success from failure? | Start with one falsifiable task. Split when outcomes, authority or rollback differ. |

For the cart, a single issue and task suffice if the quantity policy is
already settled. A change to the shared checkout contract needs agreement
from its owners first.

*Research: intent, representation and reviewed-brief evidence in [Mind the Intent Gap](https://arxiv.org/abs/2610.37340), [MAGE](https://arxiv.org/abs/2608.25174) and [Agile-V](https://arxiv.org/abs/2605.20456). The three-level naming is a DeviaTDD choice — see the [research basis](docs/research.md).*

## Rules of practice

These obligations apply to the project being changed. A tool's own passing
tests cannot establish that the user's software works.

Each rule has a [research basis](docs/research.md) that cites primary sources,
notes where evidence is adjacent rather than direct, and marks choices that
are DeviaTDD's own.

### 1. Establish intent and authority

Identify the owner, agreed outcome, protected boundaries and how failure
will be recognised. Get explicit agreement on consequential decisions.
If intent changes, pause affected work. Preserve the earlier decision and
accepted work, record the approved amendment, and resume at the earliest
affected decision. Do not accept stale work, proof or consent. If the impact
is unclear, stop and ask the owner.

*Research: [Mind the Intent Gap](https://arxiv.org/abs/2610.37340), [Humanize](https://arxiv.org/abs/2610.08900), [MAGE](https://arxiv.org/abs/2608.25174), [Agile-V](https://arxiv.org/abs/2605.20456). The amendment protocol is a DeviaTDD choice.*

### 2. Spend agent effort on decisions

Before dispatch, name the blocker, the result that would change the next
action and an independent way to check it. Run deterministic checks first.
Ask the human directly when authority or preference is missing.

Count progress only for a verifiable change, evidence that changes the next
action (including a failed experiment that rules something out), or a
specific blocker with a next owner. A rewritten plan alone does not count.
Retry only with new evidence or a different approach.

*Research: constrain–delegate–validate in [Professional Developers Don't Vibe, They Control](https://arxiv.org/abs/2512.14012); governance conversion in [Cheap Code, Costly Judgment](https://arxiv.org/abs/2607.01087); structured prompts in [PRIME](https://doi.org/10.20944/preprints202601.1479.v1).*

### 3. Protect the expectation

For changed behaviour, use **RED → GREEN → independent judgment → optional
refactoring**:

1. **RED:** Observe the intended check fail for the expected reason before
   changing the implementation. A broken environment is not RED.
2. **GREEN:** Keep the test oracle — the check and inputs that decide what
   counts as correct — fixed. Make the smallest maintainable change that
   satisfies it. Verify actual changes against scope, including after resume.
   If oracle integrity cannot be established, stop and identify the missing
   evidence. A passing rerun cannot reconstruct the original expectation.
3. **Judge:** An independent reviewer, human or fresh agent, starts from
   the agreed intent, inspects the actual change and reproduces the result
   without editing the candidate. Challenge the check itself. A bad oracle
   requires a corrected RED; a bad implementation keeps the valid RED.
   Conflicting intent goes to the owner.
4. **Refactor:** Simplify where useful. Repeat affected checks and independent
   judgment on the changed candidate before acceptance.

*Research: RED — context pollution and test-first ordering ([TDAID](https://www.awesome-testing.com/2025/10/test-driven-ai-development-tdaid), [TDD Agent Development](https://agentpatterns.ai/verification/tdd-agent-development/), [TDD Governance](https://arxiv.org/abs/2604.26615)); GREEN — test tampering ([TDFlow](https://arxiv.org/abs/2510.23761), [EvilGenie](https://arxiv.org/abs/2511.21654)); Judge — verification gap and independent review ([IACDM](https://arxiv.org/abs/2604.16399), [Humanize](https://arxiv.org/abs/2610.08900), [PRIME](https://doi.org/10.20944/preprints202601.1479.v1)); Refactor — [Red-Green-Refactor with Agents](https://agentpatterns.ai/verification/red-green-refactor-agents/). Empirical TDD studies find ordering effects confounded with cycle length and refactoring — see the [research basis](docs/research.md).*

Do not fabricate RED for work that should preserve behaviour. For a pure
refactor compare behaviour before and after. For documentation, follow the
instructions against the named version. For test pruning, show that a
surviving check still detects each distinct fault.

### 4. Accept only what the evidence supports

Tie each claim to the applicable intent, exact candidate, replay procedure,
expected and observed results, and remaining uncertainty. Check that the
intended cases actually ran. An empty selection, skipped case, stale result
or successful exit alone does not prove the claim.

Assess the whole issue, including interactions between tasks. Review
high-risk or poorly specified changes directly even when checks pass.
Present the owner with the decision, evidence, relevant context and gaps.
Obtain explicit acceptance before delivery. Silence, feedback and expired
approval are not consent. Deliver only the reviewed result; changes affecting
the decision require fresh evidence and acceptance.

*Research: risk-adaptive acceptance in [Agile-V](https://arxiv.org/abs/2605.20456); the verification gap in [IACDM](https://arxiv.org/abs/2604.16399); review exhaustion and trust throttling in [Good Vibrations?](https://arxiv.org/abs/2509.12491) and [Professional Developers Don't Vibe, They Control](https://arxiv.org/abs/2512.14012); benchmark gaming in [Dissecting the SWE-Bench Leaderboards](https://arxiv.org/abs/2506.17208) and [SpecBench](https://arxiv.org/abs/2605.21384). The consent protocol is a DeviaTDD choice.*

### 5. Learn without adding ceremony

Use the existing issue closeout to say what changed and how you know.
Compare elapsed time, review effort, rework and token spend per verified
outcome, including failed attempts. Mark unknowns; do not invent savings.
No extra ledger or approval step is needed.

For recurring or costly failures, propose a preventive check or replace
stale guidance. Show the fault it prevents. Project owners decide changes
to their rules. Sometimes there is nothing durable to add.

*Research: file-level observability and falsifiable edits in [Agentic Harness Engineering](https://arxiv.org/abs/2604.25850); governance conversion in [Cheap Code, Costly Judgment](https://arxiv.org/abs/2607.01087); measured versus perceived productivity in the [METR RCT](https://arxiv.org/abs/2507.09089).*

## Apply the method

- [Worked example: the zero-quantity defect and an interrupted fix](examples/cart.md)
- [Assess a workflow against the method](conformance.md)
- [Research basis and references](docs/research.md)
- [Propose an improvement](CONTRIBUTING.md) · [MIT license](LICENSE)
