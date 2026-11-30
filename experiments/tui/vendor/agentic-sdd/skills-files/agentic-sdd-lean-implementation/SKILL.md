---
name: agentic-sdd-lean-implementation
description: "Keep implementation small and reuse-first when writing or changing code inside an already-approved batch or direct fix and the diff risks over-engineering."
---

# Agentic SDD Lean Implementation

Keep authorized work small and reuse-first. This skill shapes only how code
is written inside it; it never widens, narrows or renegotiates authorization.

## Scope

Apply only after scope is settled by the approved `spec.md`/`tasks.md` or a
direct-fix request. Never re-negotiate scope, never edit `spec.md`,
`plan.md` or `tasks.md`, and never change an approval gate or batch boundary.

## Read before cutting

Read the code the change touches. List every caller, test, fixture, config
and export the change must reach before choosing the smallest change. For a
bug fix, grep every caller of the touched function and fix the root cause
once, not each symptom.

## Reuse ladder

Take the first option that fully satisfies the approved task:

1. It may not need to exist: skip what the approved task does not name.
2. An existing helper, component or pattern in this repo.
3. The standard library or a platform feature.
4. An already-installed dependency.
5. The minimum new code that works.

No new dependency for a few lines. No options, wrappers, config or "for
later" code beyond the approved scope.

## Never trim

Validation at trust boundaries. Error handling that prevents data loss.
Security. Accessibility. Any test `tasks.md` requires. Keep handling for
unstated bad input at boundaries — garbage numbers, malformed rows, empty
or null bodies — because a leaner diff drops exactly this.

## Higher-risk paths

For authentication, money, parsing or ingesting external data, and
production infrastructure, apply only the reuse steps above: no shortcuts,
no shrinking of the handling these paths carry.

## Tests

New non-trivial logic — a branch, a loop, a parser, money or security —
leaves one small focused test that fails when it breaks.

## Shortcuts

A deliberate shortcut with a known limit gets one comment line in the form
`shortcut: <limit>, <upgrade path>` so a later batch can find it.

## Report

End the batch or fix report with one or two lines: what was skipped or not
checked, and any known risk the reviewer should weigh.

## Non-goals

No review, audit, debt or gain commands; no intensity levels; no claims
about any specific model.

Inspired by the [Ponytail](https://github.com/DietrichGebert/ponytail) project; written fresh for Agentic SDD, not copied.
