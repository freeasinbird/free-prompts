# Opt Out of Native PR Stacks in the Shared Core

Chose one rule in every SHARED core over a copy in each tool's tail. It tells
agents to pass `stack: false` when T3 Code's `pull_request_create` targets
another PR's branch, unless the user asks for a native GitHub stack. The
contract and plan are in #102.

It's in the core, though it names one host, because it reads the same for
every agent that host runs. `2026-11-28-1635-linked-pr-fallback.md` made the
same choice for the rule beside it. The new rule comes after that one, not
before it, because that rule calls itself an exception to "the rule above",
"Stop only when blocked".

Dependent PRs are still allowed, and they keep their feature-branch base. Only
the native stack registration is turned off.

## Evidence

- `land-approved-prs` handed back the PR that #102 cites on 2026-12-24. GitHub
  refused the ordinary merge because the PR was part of a native stack.
- #102 reports that the agent that opened the PR above it passed only a
  feature-branch `base`, and T3 Code registered the stack by default. This
  work confirmed that the tool offers `stack: false`, described as "don't join
  the base PR's stack". It didn't open a dependent PR to test the option.

## Cost

The rule takes 228 bytes and leaves 34 of 24,000 in `system/gemini/AGENTS.md`.
That meets the condition in `2026-12-04-0857-split-gemini-payload.md` to
revisit the split when the core file nears its cap. The rule still fits, so no
core rule was cut for it, and making room is separate work.

Follow-up: #103

Revisit when T3 Code stops registering native stacks by default, or when
`land-approved-prs` can merge them.
