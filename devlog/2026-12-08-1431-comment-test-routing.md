# 2026-12-08 14:31 Comment-to-test routing

Changed where the shared core sends a removed comment's rule. #98 holds the
contract; this note records why.

## Decisions

- **Chose a type, a lint rule, or a name over a test as the default home for
  a comment's rule.** The old core sent "a rule the code must obey" to "a test
  named for the reason" first, and "why odd-looking code is right" to a test
  first. A test is now reserved for a rule that guards authority, untrusted
  input, a destructive action, credentials, or data integrity. The list
  heading also says a comment may simply be deleted.
- **Rejected keeping the test route for every rule.** Freeside ran comment
  drains under the old wording and got tests that guarded nothing: 126
  `*_claims_test.go` and `*clauses*_test.go` files, 14.2k lines, in about ten
  days. Freeside then amended its own rule to the same shape (deleted or moved
  to a name or the package doc by default, a test only for a gated rule), in
  freeside-ai/freeside #4241. Every project these payloads reach still ran the
  old rule.
- **Revised "Add types, tests, or contracts that make invalid states
  unrepresentable" to name only types and contracts.** A test checks a state;
  it can't make one unrepresentable. The old wording pointed agents at a test
  where a type belongs. Kept "contracts" with its existing meaning (runtime
  checks or design-by-contract assertions) because #98 questioned only the
  test route. A contract also checks a state rather than ruling it out, so
  whether it belongs in that bullet stays open.
- **Left the other routing bullets alone.** "A fact about an external system
  that no test can verify" and the bug-fix regression test under "Understand
  what you're fixing" don't route comment content to a test, so they don't
  conflict with the new rule.
- **Chose one copy of "Scale tests to the change" in the shared core over a
  copy in each tail.** It was Codex-only, so Claude and Gemini had no rule
  against tests that mirror the implementation. The 2026-10-25 audit's XT5
  row kept it for Codex on the Astra guide's evidence that Astra over-tests;
  this moves the rule rather than cutting it, so #71's bar against cuts
  without evals doesn't apply. It sits after "Understand what you're fixing"
  and repeats that a bug fix still earns its regression test.
- **Supersedes one evidence bullet in
  `devlog/2026-12-04-0805-no-comment-rule.md`.** That note said the Codex
  tail's test-scaling rule and the comment rule both applied to a small
  change. Both now live in the core, and the comment rule no longer defaults
  to a test.

## Evidence

- `system/gemini/AGENTS.md` grew from 22,829 to 22,988 bytes for the routing
  edits, and to 23,305 with the test-scaling paragraph.

Revisit when a project shows the guard list is too narrow, such as a drain
that deletes a rule nothing else enforces, or when agents read the list as
"never test".
