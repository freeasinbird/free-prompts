# 2026-12-04 08:05 No-comment rule and the Gemini cap

Replaced the shared core's "comment for the why" rule with a rule to write no
code comments. The owner decided the rule on 2026-12-03; #88 holds its reasons
and the draft wording. This note records what the change cost.

## Decisions

- **Chose to fit the Gemini payload by shortening it over splitting it.** The
  owner set this default in #88. The rule adds 694 bytes to the core, and
  `system/gemini/AGENTS.md` had 100 spare. The Gemini tail gave up 602 bytes
  to cover the rest. Splitting the payload across two rule files, which the
  2026-11-20 note names, stays open for the next core edit.
- **Cut facts and reasons from the Gemini tail, and kept every rule.** These
  went:

  - The `--mode` value list, and that the CLI starts in `auto` since v1.5.7.
  - That explicit permission rules override every mode, the Deny, Ask, Allow
    order, and the `permissions.allow` settings key.
  - The built-in subagent list (`research`, `browser`, `self`) and the
    `model` value list.
  - That a misspelled name in `tools` can hang a subagent.
  - That Swarm is in preview and uses quota faster than one conversation.
  - "Not in the other system payloads" in the end-of-core marker. The marker
    now differs from the other two files; `scripts/check-payloads.sh` matches
    only its prefix.

  The rest of the saving is rewording that keeps each bullet's rule.

- **Tightened the owner's draft from 1,253 to 966 bytes without dropping a
  rule.** The larger changes:

  - The six example directives became two, lint suppressions and shebangs.
  - "Don't suppress a check to move on" shrank to "Name any new suppression
    in the handoff". Hard Constraints already forbid weakening a check.
  - "Three things survive" became "Exceptions:". A reviewer read "keep only"
    as an order to delete every other comment, against "leave the rest".

- **Dropped the old "type annotations outside of the scope of your change"
  clause.** "Stay focused" in the same core already sends out-of-scope edits
  to the report.
- **Left both chat payloads unchanged.** Neither carried a code-comment rule.
  A chat reply has no tests, commit bodies, or issues to move a comment's
  content into, and the ChatGPT payload has no spare characters.
- **Kept four of the owner's phrases that independent reviews questioned.**
  They are the owner's to change:

  - "Unfinished work: an issue" tells the agent to file an issue. The reviewer
    read that against the constraint on posting to a platform the request
    didn't imply.
  - "One package or module doc" permits a docstring on every file in a
    language where a module is a file.
  - "What project conventions require" doesn't say whether an unwritten habit
    counts as a convention.
  - "Directives a tool reads" doesn't plainly cover a docstring a program
    reads at run time, such as a command's help text.

## Evidence

- `system/gemini/AGENTS.md` is 23,992 of 24,000 bytes. The next core addition
  fails `npm run lint` unless it removes as many bytes as it adds.
- The tail's bullets went from 2,015 to 1,447 bytes. What is left is rules
  with little supporting detail, so another cut there drops a rule.
- The Codex tail's "Scale tests to the change" tells Codex not to write tests
  that mirror the implementation for a small, reversible change. A test that
  holds a rule or an intent isn't that kind of test, so the two rules don't
  conflict, but both apply to a small change.

Revisit when the next core edit needs room, when the owner settles any of the
four questioned phrases, or when a session deletes a comment a tool reads.
