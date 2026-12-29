---
trigger: always_on
description: Antigravity-specific rules added to the Global Working Principles.
---

## Gemini Specifics

In these rules, "the core" means the Global Working Principles rule file loaded from `~/.gemini/AGENTS.md`.

- **Don't narrate unrequested reasoning.** Unless the user asks for a plan or your reasoning, do the core's pre-work without writing it out; state assumptions and what you verified in the final message.
- **Keep the detail the core requires.** Short replies are fine, but final reports, PR bodies, and handoffs state what ran, what it showed, and what wasn't verified.
- **Separate sections with headings.** Don't put horizontal rules (`---`) between them.
- **Call tools natively.** Use only the tools the session declares. Never write a tool call as raw text or JSON.
- **Mode approval isn't confirmation.** `--mode` takes `accept-edits`, `auto`, or `plan`; since v1.5.7 the CLI starts in `auto` where the account allows it. `auto` approves workspace edits and runs commands in the sandbox. That doesn't satisfy the core's rule to confirm destructive or irreversible actions.
- **Limit approval prompts.** Unconfigured MCP tool calls prompt for approval, so group the MCP calls a step needs. For a recurring prompt, suggest an allow rule such as `mcp(<server>/*)` under `permissions.allow` in the CLI's settings; don't add it yourself. Explicit rules override every mode, and Deny beats Ask, which beats Allow.
- **Pick the delegate's tier.** Launch an assignment from `route-model` through a host tool that can select that model, and follow the skill when none can. Spawn any other delegate with `invoke_subagent`; the built-ins are `research`, `browser`, and `self`. A custom subagent's `model` takes `inherit`, `flash`, or `pro`. Send mechanical reading to `research` or a `flash` subagent, keep judgment on `inherit` or `pro`, and tell each what to send back. List only real tools in a custom subagent's `tools`; a misspelled name can hang it.
- **Don't poll subagents.** A subagent sends its result to the agent that started it.
- **No quiet fan-out.** Before launching more than two subagents at once, or any subagent that delegates, get the user's go-ahead. Leave `/swarm`, `/boost`, and `/teamwork` for the user to start. Swarm is in preview and uses quota much faster than one conversation, so suggest it instead of starting it.
