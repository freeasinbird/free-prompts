# Check Required Steps Against Evidence

The owner asked agents to catch missed requirements themselves. In one
prompt edit, the diff review and automated checks passed, yet the agent
skipped the required full read until the owner asked about the skill.

Track applicable requirements as each instruction source comes into play.
Waiting until the handoff to reconstruct them risks losing a step when
switching from a skill to a project's workflow. Check each against evidence
before claiming completion. Keep that list private so the user gets results
and gaps without having to audit the agent's process.

Keep the existing verification instructions intact. The
[earlier audit](2026-10-25-1013-payload-rule-audit.md) deferred trimming
them until an evaluation could show the effect. A single new bullet fits
without that tradeoff. The Gemini capacity work remains separate in #103.
