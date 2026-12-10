---
name: diagnosing-bugs
description: Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/failing/slow.
---

# Diagnosing Bugs

Find and fix the cause of the reported symptom, with proof. Read `GLOSSARY.md` and ADRs for the area if they exist.

## Done when

For a confirmed defect. If diagnosis ends in intended behaviour, a missing feature or a config/usage error (see *Scale to the bug*), the deliverable is that explanation and criteria 2–5 do not apply.

1. **Red loop first.** One command, run *before any change to production or fix code* (writing the repro itself — test, replay script, throwaway harness — comes first), reproduces the user's exact symptom (not a nearby failure). It is red-capable, deterministic (flaky bugs: a pinned, high reproduction rate), takes seconds and runs without a human (when only a person can trigger the bug, a human driven through `scripts/hitl-loop.template.sh` is the allowed exception). Show it and its output, redacted.
2. **Cause, not symptom site.** You can name the cause, and you checked the other callers and paths through the faulty code, not only the one in the report.
3. **Regression test** at a seam that exercises the real bug pattern fails before the fix and passes after. If no such seam exists, say so: that is a finding about the architecture.
4. **Re-run** the original scenario: green, and the affected existing tests plus any verification the repo's rules require still pass (not the full suite by default).
5. **Clean.** Tagged debug logs (`[DEBUG-<id>]`) and throwaway harnesses are removed; the confirmed cause is stated in the report or commit message.

## Easy to get wrong

- No loop, no theory. Forming a hypothesis from reading code before the red command exists is the failure this skill prevents. If you cannot build a loop, stop, list what you tried, and ask for environment access, a redacted artifact (HAR, log dump, core dump) or permission for temporary instrumentation.
- Before probing, write 2–5 ranked, falsifiable hypotheses ("if X is the cause, changing Y makes it disappear"). Share the list if the user is present; do not block on it.
- One variable per probe. Prefer a debugger or REPL over logs; never log everything and grep. If logging is the only option, give every temporary line a unique `[DEBUG-<id>]` tag so it can be found and removed.
- Performance regressions: measure a baseline first, then bisect (commits, inputs, config). Logs rarely locate a slowdown.
- A repro with many moving parts: cut inputs, callers and config one at a time until every remaining element is load-bearing.
- If you forced red by mutating code or a fixture, diff against a pristine copy to prove the mutation landed.
- Redact secrets in everything you show (`<REDACTED>`); build loops against env vars. If the redacted output is not enough to diagnose, say so and ask.

## Scale to the bug

- Stack trace that points at an obvious defect: still a red-capable loop first (a test where a real seam exists; otherwise the repro command), but skip the hypothesis list and minimisation.
- Not a bug (intended behaviour, missing feature, config or usage error): say so instead of "fixing" it.
- A human must click to reproduce: drive them with `scripts/hitl-loop.template.sh`.

Ways to build and tighten a loop (test seams, HTTP/CLI replay, headless browser, captured traces, fuzzing, bisection, differential runs, raising a flake's reproduction rate): `references/feedback-loops.md`.
