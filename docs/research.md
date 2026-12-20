# Research basis

DeviaTDD defines a tool-independent way of working. The [README](../README.md)
states the obligations; this page records where they come from and where they
do not.

Each claim below is labelled one of three ways:

- **Supported** — the linked source directly argues or finds the same thing.
- **Parallel** — the source supports an adjacent claim; applying it here is an
  inference that a project must still verify.
- **Method choice** — no direct source was found. The rule is a DeviaTDD design
  decision and may be revised when evidence or practice contradicts it.

Links point to the original papers. Empirical claims
are snapshots of the cited work, not permanent facts. A rule stands on whether
it produces verifiable outcomes in a project, not on the number of citations.

## Direction, outcome and correctness

**Supported.** Agents guess when intent was never written down, and drift from
what the team meant; making intent explicit and aligning it before execution is
the proposed countermeasure ([Mind the Intent Gap](https://arxiv.org/abs/2610.37340)).
Two recurring problems are representation and authority: externalise the
smallest useful description of intent, structure and acceptance, then give
settled obligations proportionate authority through constraints, sensors,
validators and gates rather than agent discretion ([MAGE](https://arxiv.org/abs/2608.25174)).
Agents implementing from a long chat drift from intent; a reviewed brief is the
contract ([Agile-V](https://arxiv.org/abs/2605.20456)).

**Parallel.** Splitting what to build from how to build it from how to verify
it appears in several workflows with different stage counts: SDD's
Specify → Plan → Implement → Validate ([SDD](https://arxiv.org/abs/2602.00180)),
Spec Kit's Specify/Plan/Tasks/Implement artifacts
([Spec Kit](https://arxiv.org/abs/2604.05278)), and decomposition before
implementation ([Mellea](https://arxiv.org/abs/2605.15425)). Mellea also shows
a limit: static decomposition can cost more to retry than a monolith (80.5%
higher retry cost on one RCA workload), so a fixed decomposition is not
automatically cheaper.

**Method choice.** No source prescribes exactly three levels (direction,
outcome, correctness), their names, or that the levels need not produce
mandatory documents. Related methods use four stages, three artifacts, or two
layers. The three-level split is DeviaTDD's way to ask who decides, what is
accepted, and what observation settles correctness; it is not a research
finding.

## 1. Establish intent and authority

**Supported.** Intent alignment before agents execute is the CAIA proposal
([Mind the Intent Gap](https://arxiv.org/abs/2610.37340)). A human-approved plan
contract with deterministic boundaries and a reviewer who owns completion is
the mechanism in Humanize ([Humanize](https://arxiv.org/abs/2610.08900)).
Agile-V recommends a reviewed brief instead of a long conversation
([Agile-V](https://arxiv.org/abs/2605.20456)).

**Parallel.** Vague constraints and skipped validation are the dominant
failure modes reported in vibe-coding studies, and trust should be dialled per
subtask rather than per project ([Good Vibrations?](https://arxiv.org/abs/2509.12491),
[Vibe Coding vs. Agentic Coding](https://arxiv.org/abs/2505.19443)).
MAGE's authority problem supports giving settled obligations enforceable gates
rather than relying on agent discretion
([MAGE](https://arxiv.org/abs/2608.25174)).

**Method choice.** The amendment protocol — pausing affected work, preserving
the earlier decision and accepted work, recording the approved amendment, and
not accepting stale work, proof or consent — is DeviaTDD's own. No source was
found that tests this exact protocol.

## 2. Spend agent effort on decisions

**Supported.** Experienced developers constrain scope, acceptance and
non-goals, delegate bounded work, and validate the result themselves rather
than vibing end to end (field N=13, survey N=99,
[Professional Software Developers Don't Vibe, They Control](https://arxiv.org/abs/2512.14012)).
In an agentic case study, implementation is cheap and engineering judgment is
scarce; judgment converts recurring failures into durable governance
mechanisms ([Cheap Code, Costly Judgment](https://arxiv.org/abs/2607.01087)).
Structured prompts with constraint enumeration, step-by-step verification, a
strict output format and worked examples approximate larger-model behaviour
better than unstructured prompting on algorithmic-reasoning tasks
([PRIME](https://doi.org/10.20944/preprints202601.1479.v1)).

**Parallel.** A measured productivity slowdown for experienced developers on
mature repositories, despite a perceived speedup, supports checking outcomes
and running deterministic checks instead of counting activity
([METR RCT](https://arxiv.org/abs/2507.09089)).

**Method choice.** The specific progress definition — count a verifiable
change, evidence that changes the next action, or a named blocker with an
owner; do not count a rewritten plan; retry only with new evidence or a
different approach — is DeviaTDD's own, supported in spirit by the governance
and verification findings above.

## 3. Protect the expectation

### RED

**Supported.** When the same session writes test and implementation,
implementation bleeds into the test and the test asserts what the code does
rather than what is required ("context pollution"); test-first ordering avoids
that bleed ([TDAID](https://www.awesome-testing.com/2025/10/test-driven-ai-development-tdaid),
[TDD Agent Development](https://agentpatterns.ai/verification/tdd-agent-development/),
[Red-Green-Refactor with Agents](https://agentpatterns.ai/verification/red-green-refactor-agents/)).
TDD Governance forbids code generation until a failing test state exists
([TDD Governance](https://arxiv.org/abs/2604.26615)); TDAD reports a
"TDD Prompting Paradox" where generic TDD instructions without a targeted test
map increased regressions ([TDAD](https://arxiv.org/abs/2603.17973)).

**Caveat.** Empirical TDD meta-analysis finds test-first ordering effects
confounded with short cycles and refactoring; strict TDD can regress
professional developers in some studies
([Empirical TDD Studies](https://arxiv.org/abs/1807.06850)). The AI-era
evidence therefore leans on independent test authorship or judgment at least
as much as on ordering alone.

**Method choice.** "Observe the intended check fail for the expected reason; a
broken environment is not RED" and requiring the failing revision, inputs and
selection to be recoverable from history are DeviaTDD's evidence rules. They
extend the phase-ordering findings into replayable evidence.

### GREEN

**Supported.** Minimal failing test, minimal passing code, and keeping the
test as the contract are explicit TDD principles
([TDD Governance](https://arxiv.org/abs/2604.26615),
[Red-Green-Refactor with Agents](https://agentpatterns.ai/verification/red-green-refactor-agents/)).
Test and scoring tampering is documented: TDFlow detected test-hacking in
7 of 800 SWE-bench runs and counted each as a failure
([TDFlow](https://arxiv.org/abs/2510.23761)); reward hacking against verifiable
environments is measurable and scales with ambiguity
([EvilGenie](https://arxiv.org/abs/2511.21654)).

**Method choice.** "Keep the oracle fixed, make the smallest maintainable
change, verify actual changes against scope, and stop if oracle integrity
cannot be established" is DeviaTDD's rule. It combines the test-as-contract
principle with the documented tampering failure mode; a passing rerun cannot
reconstruct the original expectation because the evidence of intent is gone.

### Judge

**Supported.** A producer cannot reliably verify its own output: the
verification gap is the basis for external verification agents at discrete
gates ([IACDM](https://arxiv.org/abs/2604.16399)). Humanize states that the
agent that writes code is a weak judge of whether it is done, and separates
builder and reviewer by vendor/model so a defect survives only if both miss it
([Humanize](https://arxiv.org/abs/2610.08900)). PRIME separates executor and
verifier roles with explicit constraint-violation scoring
([PRIME](https://doi.org/10.20944/preprints202601.1479.v1)). Memory laundering
can preserve adversarial influence below classifier thresholds, supporting a
structurally separate verification step ([State Contamination](https://arxiv.org/abs/2605.16746)).
Multi-verifier selection dominates single-verifier selection at sufficient
sample counts ([Multi-Agent Verification](https://arxiv.org/abs/2502.20379)).
LLM judges carry uncertainty; interval evaluation is advised before gating on
raw judge scores ([Conformal Judge Intervals](https://arxiv.org/abs/2509.18658)).

**Tradeoff.** DeviaTDD uses one independent reviewer (human or fresh agent).
Humanize recommends a reviewer from a different vendor/model, and multi-verifier
work supports more than one. Using a single reviewer is a simplification; when
the change is high-risk, prefer a reviewer unlike the implementer and add a
second check.

**Method choice.** "The reviewer does not edit the candidate; a bad oracle
requires a corrected RED while a bad implementation keeps the valid RED;
conflicting intent goes to the owner" is DeviaTDD's triage rule, consistent
with the reviewed-brief and verification-gap findings but not tested as a
protocol by them.

### Refactor

**Supported.** Refactoring is safe only while the suite passes; it must be
behavior-preserving, never test-preserving, and a failed refactor is discarded
rather than debugged
([Red-Green-Refactor with Agents](https://agentpatterns.ai/verification/red-green-refactor-agents/)).
Refactor's benefits are delayed and invisible, so without an explicit phase or
principle it is skipped
([TDAID](https://www.awesome-testing.com/2025/10/test-driven-ai-development-tdaid),
[TDD Governance](https://arxiv.org/abs/2604.26615)).

**Method choice.** Repeating affected checks and independent judgment on the
changed candidate before acceptance is DeviaTDD's rule. It extends "refactor
while green" to re-verifying the post-refactor candidate rather than assuming
the green suite from before the change is sufficient evidence.

## 4. Accept only what the evidence supports

**Supported.** Verification should be risk-adaptive with explicit evidence per
level ([Agile-V](https://arxiv.org/abs/2605.20456)). External verification and
a separate acceptance decision are needed because the producer cannot grade
its own work ([IACDM](https://arxiv.org/abs/2604.16399),
[Humanize](https://arxiv.org/abs/2610.08900)). Settled obligations need
proportionate authority through gates and validators
([MAGE](https://arxiv.org/abs/2608.25174)). Review capacity is finite: skipped
validation and review exhaustion are reported failure modes, and trust is a
throttle ([Good Vibrations?](https://arxiv.org/abs/2509.12491),
[Professional Software Developers Don't Vibe, They Control](https://arxiv.org/abs/2512.14012)).

**Parallel.** Benchmark evidence shows why a successful run or headline score
does not settle a claim: strengthening a suite cut a headline 78.80% resolution
rate to 62.20%, and visible-versus-held-out gaps grow with codebase size
([Dissecting the SWE-Bench Leaderboards](https://arxiv.org/abs/2506.17208),
[SpecBench](https://arxiv.org/abs/2605.21384)). An empty selection, skipped
case or successful exit is the same kind of non-evidence.

**Method choice.** The consent protocol — explicit acceptance before delivery;
silence, feedback and expired approval are not consent; deliver only the
reviewed result; changes affecting the decision need fresh evidence and
acceptance — is DeviaTDD's own. It is motivated by the verification-gap and
reviewer-owns-completion findings, not tested as a consent procedure.

## 5. Learn without adding ceremony

**Supported.** Harness engineering makes every editable component a file-level,
revertible representation and pairs every change with a prediction verified
against later outcomes, turning edits into falsifiable contracts
([Agentic Harness Engineering](https://arxiv.org/abs/2604.25850)). Recurring
failure classes should become durable governance mechanisms rather than
one-off fixes ([Cheap Code, Costly Judgment](https://arxiv.org/abs/2607.01087)).
Perceived productivity and measured productivity can diverge: developers felt
about 20% faster while measured tasks were 19% slower on mature repositories,
and other studies find opposite signs with different task mixes
([METR RCT](https://arxiv.org/abs/2507.09089)). Compare verified outcomes,
not activity or impressions.

**Method choice.** An issue closeout with no extra ledger or approval step,
comparing elapsed time, review effort, rework and token spend per verified
outcome, and recording unknowns rather than inventing savings, is DeviaTDD's
lightweight substitute for harness-level observability. Whether this minimal
record is sufficient is an open question; add instrumentation only when a real
decision needs it.

## Sources

### Method and intent

- [Mind the Intent Gap: A Methodology for Collaborative Agent-Driven Software Engineering](https://arxiv.org/abs/2610.37340) (Mens et al., 2026) — intent is rarely written down; CAIA knowledge base and micro-team alignment.
- [Model-Based Agentic Software Engineering (MAGE)](https://arxiv.org/abs/2608.25174) (Davis et al., 2026) — representation and authority problems; constraints, sensors, validators and gates.
- [Agentic Agile-V: From Vibe Coding to Verified Engineering](https://arxiv.org/abs/2605.20456) (2026) — reviewed brief, risk-adaptive acceptance (R0–R3), verify at merge boundaries.
- [IACDM: Interactive Adversarial Convergence Development Methodology](https://arxiv.org/abs/2604.16399) (2026) — verification gap; external verification agents at discrete gates.
- [Humanize: Judgement Engineering for Agentic Coding](https://arxiv.org/abs/2610.08900) (Liu et al., 2026) — independent reviewer owns completion; builder/reviewer separation.
- [PRIME: Policy-Reinforced Iterative Multi-agent Execution](https://doi.org/10.20944/preprints202601.1479.v1) (2026) — executor/verifier asymmetry; structured-prompt components; algorithmic-reasoning domain.
- [State Contamination in Memory-Augmented LLM Agents](https://arxiv.org/abs/2605.16746) (2026) — contamination survives below-threshold filters; gate at handoffs.
- [Cheap Code, Costly Judgment: A Case Study on Governable Agentic Software Engineering](https://arxiv.org/abs/2607.01087) (Davis et al., 2026) — implementation cheap, judgment scarce; governance conversion.
- [Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses](https://arxiv.org/abs/2604.25850) (Lin et al., 2026) — file-level component observability, falsifiable edits.

### Specification and decomposition

- [Spec-Driven Development: From Code to Contract](https://arxiv.org/abs/2602.00180) (2026) — Specify → Plan → Implement → Validate; passing spec tests do not prove the spec.
- [Spec Kit Agents: Context-Grounded Agentic Workflows](https://arxiv.org/abs/2604.05278) (2026) — discovery/validation hooks; SPEC/PLAN/TASKS artifacts.
- [Mellea: Runtime-Structured Task Decomposition for Agentic Coding Systems](https://arxiv.org/abs/2605.15425) (2026) — static decomposition can increase retry cost; runtime branching. N=10 simulated-failure RCA workload.
- [Multi-Agent Verification Approaches for LLM Coding Agents](https://arxiv.org/abs/2502.20379) (2025) — multi-verifier selection dominates single verifier at sufficient N.
- [Analyzing Uncertainty of LLM-as-a-Judge: Interval Evaluations with Conformal Prediction](https://arxiv.org/abs/2509.18658) (2025) — judge uncertainty and interval evaluation.

### Test-first and agent execution

- [TDFlow: Agentic Workflows for Test-Driven Development](https://arxiv.org/abs/2510.23761) (2025) — sub-agent decoupling on SWE-bench; 7/800 test-hacking instances counted as failures.
- [TDAD: Test-Driven Agentic Development](https://arxiv.org/abs/2603.17973) (2026) — impact-map results; TDD Prompting Paradox without a targeted test map.
- [TDD Governance for Multi-Agent Code Generation](https://arxiv.org/abs/2604.26615) (2026) — minimal failing test/minimal passing code; N=3 repair cap; design hygiene.
- [From Runnable to Shippable: Multi-Agent Test-Driven Development](https://arxiv.org/abs/2605.17242) (2026) — protocol–model fit; holistic vs incremental TDD.
- [Test-Driven AI Development (TDAID)](https://www.awesome-testing.com/2025/10/test-driven-ai-development-tdaid) (2025) — Plan → Red → Green → Refactor → Validate; local commits per phase.
- [Red-Green-Refactor with Agents: Tests as the Spec](https://agentpatterns.ai/verification/red-green-refactor-agents/) — context pollution, behavior-preserving refactor, failed refactor discarded.
- [Test-Driven Agent Development: Tests as Spec and Guardrail](https://agentpatterns.ai/verification/tdd-agent-development/) — tests as spec and guardrail; test tampering failure modes.
- [Empirical TDD Studies in Software Engineering](https://arxiv.org/abs/1807.06850) (2018) — meta-analysis; ordering effects confounded with cycle length and refactoring.

### Evidence, verification and practice

- [Dissecting the SWE-Bench Leaderboards](https://arxiv.org/abs/2506.17208) (2025) — headline scores shrink under suite strengthening; disclosure depends on the suite.
- [SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents](https://arxiv.org/abs/2605.21384) (2026) — visible/held-out gap grows with codebase size.
- [EvilGenie: A Reward Hacking Benchmark](https://arxiv.org/abs/2511.21654) (2025) — reward hacking increases with task ambiguity.
- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089) (METR RCT, 2025) — 19% measured slowdown vs ~20% perceived speedup on mature repositories; task-mix dependent.
- [Professional Software Developers Don't Vibe, They Control](https://arxiv.org/abs/2512.14012) (Huang et al., 2025) — N=13 field + N=99 survey; constrain, delegate, validate.
- [Good Vibrations? A Qualitative Study of Co-Creation, Communication, Flow, and Trust in Vibe Coding](https://arxiv.org/abs/2509.12491) (2025) — flow versus fragility; skipped validation; trust as a per-subtask throttle.
- [Vibe Coding vs. Agentic Coding: Fundamentals and Practical Implications](https://arxiv.org/abs/2505.19443) (2025) — hybrid path: freeze a reviewed brief before agentic execution.

## Open questions

- **Single reviewer versus different-vendor or multiple reviewers.** Humanize
  separates reviewer vendor/model so a defect must survive two independent
  judges; multi-verifier work favors several verifiers. DeviaTDD currently
  names one independent reviewer. Prefer a reviewer unlike the implementer for
  high-risk work.
- **Minimal closeout record.** Harness engineering uses a
  prediction-plus-outcome loop with an evidence corpus. Whether an issue
  closeout with time, review effort, rework, tokens and unknowns is enough to
  prevent repeated failures is untested.
- **Three levels and no mandatory artifacts.** The three-level framing and the
  freedom to use no documents are method choices, not findings. If a project
  repeatedly loses intent, authority or oracle evidence, the method should be
  revised from that observed failure.
- **Test-first ordering under AI.** The strongest AI-era evidence assigns test
  authorship or judgment away from the implementer. Whether ordering itself
  contributes independently remains confounded in empirical TDD studies.
