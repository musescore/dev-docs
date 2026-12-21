# 00116 Commands: Dispatcher checks state

Date: 2026-12-21
Tags: commands, dispatch, state, mcp
Maintainers: Igor Korsukov

## Status: Accepted

## Context

A command that cannot run currently fails with a bare code such as `NotAllowed` or `NotSupported`. ADR 00113 requires a failed MCP call to say why: the project is not open, no element is selected. Where that text is stored was left open.

The command system keeps three services apart. `CommandsRegister` holds static command info. `CommandDispatcher` routes a request to a handler. `CommandsState` reports `enabled` and `checked` for UI controls and shortcut filtering. The dispatcher and the state do not depend on each other. A command can always be sent.

`CommandsState` already knows the coarse conditions of a command: whether a project is open, whether there is a selection, whether undo is possible. It answers for a command URI. It does not take parameters.

Handlers are uneven. Notation and playback ask state inside `registerCommand` and then return a bare code. Project, appshell, palette, and instruments call the handler directly. Parameter checks and operation details already live in the handler: `AddClefCommand.type`, `PlayCommand.selection`, `SaveCommand.kind`.

An alias and its target can have different state. `SaveSelectionCommand` requires a selection. `SaveCommand` requires that the project needs save. The dispatcher currently redirects first, then dispatches the target.

## Decision

`CommandDispatcher` checks `CommandsState` before it calls the handler.

The check is coarse. State answers for the command itself, without parameters. It returns a `Ret`. A failed `Ret` carries the code and a description of the condition that failed. The dispatcher returns that result and does not call the handler.

The handler checks parameters and details, and returns its own `Ret` with a description when the request cannot run.

The dispatcher asks state for the command that was requested, before redirect. After redirect it does not check the target command again. Alias-specific conditions then arrive as parameters, and the handler checks them.

`CommandsState` remains the place that decides whether a command is available now. UI keeps reading `enabled` and `checked`. `enabled` follows a successful state `Ret`.

Every module uses this split. A simple module fills coarse state. It does not add a separate resolver.

## Consequences

* UI, shortcuts, MCP, and extensions get the same coarse refusal, with the same description.
* A command can still be sent. The dispatcher returns the state failure instead of calling the handler.
* Coarse conditions live in `CommandsState`. Parameter checks and operation details live in the handler.
* Handlers no longer need to repeat the coarse state check that notation and playback do today.
* MCP learns a coarse reason from state, such as that the project is not open. A parameter failure, such as that no element is selected for `PlayCommand` with `selection=true`, comes from the handler.
* An alias keeps its own state. Dispatch of `SaveSelectionCommand` is judged by that alias, not by `SaveCommand`.
* MCP usually calls the parameterized command. Coarse state of that command lets the call through. The handler then returns the detailed reason.
* The dispatcher now depends on `CommandsState`. That changes the split described in ADR 00005 and ADR 00101, where state was a helper for UI.

## Alternatives

Keep the dispatcher independent, and have each handler ask state first. Not taken. Handlers already disagree about that check, and a module can forget it.

Pass parameters into state, and let the dispatcher reject every precondition. Not taken. State would become a request validator. UI state is keyed by command URI and does not take parameters.

Add a separate condition resolver, used by both state and handlers. Not taken. Every module already has `CommandsState`. A simple module would gain a type with nothing extra to hold.

## Implementation

`CommandState` carries the availability result:

```cpp
struct CommandState {
    Ret ret;
    bool checked = false;

    bool enabled() const { return ret.success(); }
};
```

A module writes the coarse reason on that result:

```cpp
if (!isProjectOpened()) {
    return CommandState(make_ret(Ret::Code::NotAllowed, "no project is open"));
}
return CommandState(make_ok());
```

Dispatch order:

1. Read the request as sent.
2. Ask `CommandsState` for the `Ret` of that command URI.
3. If the `Ret` failed, return it.
4. Apply redirect.
5. Call the handler. The handler checks parameters and details.

A handler failure uses the same shape:

```cpp
return make_ret(Ret::Code::NotAllowed, "no element is selected");
```
