# Check Commit Messages in CI

Chose a pull-request CI check over prose alone. The owner asked for it after a
commit with a `feat:` subject reached review. Nothing in this repository's
`AGENTS.md` ruled the prefix out, and lint didn't read commit messages.

Copied the checker and its fixtures unchanged from free-skills, at `caade83`,
so both repositories enforce one policy and a diff shows any drift. Its
reasons, and the options it rejected, are in that repository's
`devlog/2026-08-16-2129-commit-message-policy.md`.

The workflow runs the fixtures in the same job as the check, so requiring its
one context covers both. The job is named `commit-messages`, because a bare
`check` would be unclear in the list of required checks. The ruleset doesn't
require it until the owner adds it.

Branch names keep their Conventional Commits types. Those are a separate
naming rule, and the check reads only commit messages. It doesn't require
the decision-note link that the Commits section asks for.

Revisit when free-skills changes its checker.
