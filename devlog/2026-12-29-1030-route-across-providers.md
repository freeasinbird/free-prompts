# 2026-12-29 10:30 Route issue work by skill, and permit cross-provider review

The owner asked why Freeside implementation ran on Astra when `route-model`
prefers Opus, and why Astra reviewed its own work. Freeside's sprint thread
had quoted this repository's Codex rule that "any delegated implementation"
runs at the main thread's model. The 2026-08-02 note named that case as its
revisit condition: delegated implementation has become routine.

## Decisions

- **`route-model` picks for issue planners, implementers in their own
  threads, and independent reviewers.** The session-model rule now covers
  only delegates working inside one thread's task. The skill owns the
  preferences, so the payloads name it instead of repeating them.
- **Claude, Codex, and Gemini may each review any change, private
  repositories included.** The owner approved this on 2026-12-29. The shared
  workflow treats silence as no permission, and only free-skills had granted
  it. A project can still forbid it.
- **The rule and the permission sit in the shared core.** Putting them in
  the tails would have repeated them three times. The Gemini core had 8 bytes
  left under its 24,000-byte cap, so the delegation bullet lost its cost
  reasoning and a repeat of the main-thread rule above it.
- **The Codex tail drops its pinned frontier name.** It still named
  `gpt-6.1-sol` after the main model became Astra. The cheapest tier stays
  pinned for the reasons in the 2026-08-02 note.

Revisit when `route-model` is renamed or retired, or if a provider's terms
for private code change.
