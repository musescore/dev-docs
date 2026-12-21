# Open questions

Unresolved questions from the references and the research notes. Accepted decisions are not listed. When a question is settled, remove it here and record the outcome in [decisions](decisions.md) or in the research note it came from.

Ideas that later became decisions (replacing actions, typed commands, availability, aliases, return values) are not repeated. One idea is still open as a direction: commands are the main shared API for MCP, extensions, and other projects. See [ideas](ideas.md). The questions below are the unresolved parts of that direction.

## Events

From [Events and notifications](../research/events-and-notifications.md).

- Is the scheme `event://` or `notification://`? The thread preferred `event://`. The hook sketch used `notification://`.
- Do extensions see events as they are, or only through wrappers?
- Is "one handler for a command, many for an event" the rule, or only a working distinction?

At this stage MCP is not sent a notification or an event that state has changed. That is a decision. See [decisions](decisions.md). The scheme questions above are about events inside the system, not about pushing a state change to MCP.

The same thread left getters as commands. That is now the decision for MCP: state is returned by a command call, and the scheme stays `command://`, because an action can return state in its response. See [decisions](decisions.md). What remains under Resources is whether any of those commands are also exposed as MCP resources.

## Resources and getters

From [Resources and getters](../research/resources-and-getters.md).

- Which of the state commands, if any, are also exposed as MCP resources? For MCP, the read itself is a command under `command://`. That is a decision. See [decisions](decisions.md). A plain snapshot (selection, note input, score info) was the resource case in the earlier note. Analytics with arguments, such as `get_rms(track, from, to)`, may still be a tool only. A resource is probably allowed to be computed.
- Is a resource a concept in the system, with a `resourceDispatcher`, or only a mark applied when a command is exposed through MCP? It is not a new URI scheme for requesting state.
- Once the engine boundary is drawn, how much of today's `Notification` and `Channel` surface becomes events, and how much of today's service API becomes commands?

## State the model reads

From [State over MCP](../research/state-over-mcp.md). How state comes back over MCP is decided: a command call, scheme `command://`. See [decisions](decisions.md). Still open:

- Which flows define the first grouped reads, and what does each aggregate contain? One tool per property was set aside in the thread. A project session was the example, and its fields were not listed. That grouping is not a decision.
- Which of those reads are also exposed as resources, for a host that will attach them?

## Engine boundary

From [Engine boundary](../research/engine-boundary.md).

- What is this surface called: gateway, port, facade, API, or a command/query/event bus? Gateway matches "the outside of the engine", including a possible process boundary, and it is the easiest name to misread. Port and facade are the familiar alternatives. API collides with the plugin and extension APIs.
- Does each module own this surface, or is it a separate module? One controller for the whole engine was rejected. A gateway module per side (engine, UI, MCP, extensions, XTZ), connected to the others, is still open.
- How far does "inside the engine, call the service" reach when two engine modules talk, and when is that call actually a cross-layer call?

## Preconditions

From [Command preconditions](../research/command-preconditions.md). This is not the `Availability` flag. That flag says who may see a command. These questions are about whether a visible command is allowed for the current selection. A failed MCP call returns a detailed description of why. That is a decision. See [decisions](decisions.md). Still open is where that text is kept, and what the error carries besides the description.

- Do common preconditions go on the command declaration, with text, so one place can build the MCP error and derive `enabled`? Or does the declaration stay as it is, and every handler must return a specific reason instead of bare `NotAllowed`?
- If preconditions are declared, how coarse are they? "Element selected" and "text selected" are in scope. The full rules now in `SomeModuleCommandState` may stay out.
- Does a declared precondition replace the state controller for `enabled`, or only supply the error text when a handler rejects the call?
- Besides the prose, what does the error carry: a stable code, a precondition id, or both?

## Long-running commands, dialogs, and MCP tasks

From [Long-running commands, dialogs, and MCP tasks](../research/long-running-commands-dialogs-and-mcp-tasks.md). A successful MCP response currently means the command finished, and the next command waits for that finish. The state check reports unmet preconditions before the handler starts. That is a separate question from whether a started command has finished. Still open:

- What is the maximum time an MCP client will wait for a command response?
- Which long-running operations, such as Audacity destructive effects or data generation, will hit that limit first?
- Should long-running work use MCP Tasks, start/check commands, or both for different clients? MCP Tasks depend on the client, or harness. Start/check commands stay ordinary command calls.
- If start/check commands are used, what does the start response contain, and how is the polling interval chosen?
- How does a later command fail while earlier work is still running, and what description does it return?
- Which dialogs may MCP open, and which commands should stay unavailable to MCP?
- Should "open this tool" be a command per dialog, a generic open-dialog command, or a separate MCP surface? A dedicated command, such as "open the graphic equalizer", was preferred over menu navigation.
- If a command waits for a user answer, should MCP keep blocking, or should that become a task with `input_required`?
