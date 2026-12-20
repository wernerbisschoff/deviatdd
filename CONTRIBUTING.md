# Contributing to DeviaTDD

Start with a concrete engineering decision the [method](README.md) gets
wrong or leaves unclear. Show the smallest example that exposes the gap
and the different decision you propose. Tool-specific features belong in
the implementing project.

Keep requirements in the README. When a rule changes, update the relevant
[conformance probe](conformance.md) and walk through the [cart example](examples/cart.md).
Check both a compliant outcome and a counterexample. Ask an independent
reader to apply the rule without assuming a particular tool or file layout.

Check relative links and run `git diff --check` before review. Use
`type(scope): description` for commit subjects, for example
`docs(oracle): clarify recovery when a baseline is missing`.

Follow the [code of conduct](CODE_OF_CONDUCT.md). Report vulnerabilities
[privately](SECURITY.md).
