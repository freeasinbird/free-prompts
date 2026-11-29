# Authorize `gh` PRs From Linked T3 Threads

Chose a standing authorization in every SHARED core over pairing the linked
environment with full access. The agent recommended that after the owner asked
about full access's downsides. The owner then asked for the rule in these
payloads, for every agent type. T3 Code refuses `pull_request_create` in a
thread that a linked environment started. All 13 refused threads checked went
on to run `gh pr create`, and the reported detours read as a recurring
failure.

Full access would fix the tool call, but it could also let anyone holding the
link's token start full-access agents on the host. T3's fence limits its own
tools, and agents run as the host user, so the authorization adds no
capability. It does remove a prose barrier: a holder of the restricted link
can ask for a PR, and the agent is told to open it. The PR still waits for a
human merge.

The rule sits beside "Stop only when blocked" because it's an exception to
that rule. It covers one refusal and one outcome: pushing the task branch and
opening its PR. It doesn't authorize merging, rerunning CI, or any other
action the link refuses. `link_pull_request` stays allowed for such threads.

It's in the core, though it names one host, because it reads the same for
every agent that host runs. Rejected three copies in the tails, which could
drift, and a hand edit to one linked file, which would miss the other agents.

These payloads are public, so anyone who adopts them adopts this
authorization too. Someone who wants the fence to hold should delete the rule.

Revisit when T3 allows `pull_request_create` in linked threads, or when the
link gets its own forge credentials.
