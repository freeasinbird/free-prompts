# 2026-12-04 08:57 Split the Gemini payload across two rule files

Moved the Gemini tail out of `system/gemini/AGENTS.md` into an Antigravity
rule file, `system/gemini/rules/gemini-specifics.md`, so the next shared-core
edit fits under the 24,000-byte cap. The owner assigned the work in #90, whose
body holds the contract and the planning findings. This revises the one-file
choice in `2026-11-20-1526-gemini-system-payload.md`, which held only while the
payload fit one file and named this split as the next step.

## Decisions

- **Chose to move the tail out and keep the core whole in one file.** The core
  file drops from 23,992 to 22,489 bytes, leaving 1,511 spare for core edits.
  Cutting the core itself across two files would leave about 16,000 spare, but
  `scripts/check-payloads.sh` would have to join the pieces before comparing
  cores, and Antigravity documents no load order, so the core's sections could
  load out of order. Shortening the core was ruled out: #90's non-goals keep
  every core rule's meaning, and #71 records that no trim can be checked until
  an eval set exists. The smaller move met the 1,000-byte figure, so the larger
  one waits until the core no longer fits one file.
- **Chose a rules-directory file over a second standalone file such as
  `~/.gemini/GEMINI.md`.** Antigravity caps each rule file on its own, and the
  rules directory takes any number of files, each marked always-on by its own
  frontmatter. `~/.gemini/AGENTS.md` keeps its existing link on every machine.
  The rule file needs YAML frontmatter with `trigger: always_on`; Antigravity
  silently discards a rule file whose trigger is missing or invalid, so
  `scripts/check-payloads.sh` now fails a Gemini rule file without it.
- **Opened the tail with a line that names the core.** With no documented load
  order, the tail can't point "above". It says "the core" means the Global
  Working Principles file loaded from `~/.gemini/AGENTS.md`.
- **Restored the facts PR #89 cut from the tail.** The tail bullets return to
  their wording at `b05e4f7`. The end marker's "not in the other system
  payloads" did not return; the marker is now `<!-- END SHARED -->`, since
  nothing follows it in that file.

## Evidence

- `agy` 1.5.24 loads both files whole, including a symlinked rule file in
  `~/.gemini/config/rules/`. With both worktree files linked,
  `agy --mode plan -p` from an empty directory quoted, byte for byte, the
  first sentence of the core, the last core bullet, the tail's core-naming
  sentence, and the last tail bullet. It reported both rules in full text and none as a
  path-with-description pointer.
- The always-on rules budget is an estimate, not a count. About 24,700 bytes
  across both files is about 6,200 tokens at 4 bytes each, against the
  20,000-token budget that global and always-on rules share. Antigravity
  documents no way to read the real count.
- The core says "a tool-specific rule below" twice, in the delegation rule.
  For Gemini, that rule now sits in the rule file, and only the observed load
  order makes "below" true: the 1.5.24 run listed the core before the tail.
  Fixing the wording is a shared-core edit for all three payloads, outside
  #90's scope.
- A machine that pulls without re-running `scripts/link-system-prompts.sh`
  has the core and no tail, and nothing warns about it.

Revisit when the core file nears 24,000 bytes, or when Antigravity changes its
rule paths, frontmatter keys, size limit, or symlink handling.
