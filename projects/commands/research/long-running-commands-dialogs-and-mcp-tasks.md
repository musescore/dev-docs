# Long-running commands, dialogs, and MCP tasks

Status: open. This note records a discussion. It is not an accepted decision.

Date: 21 December 2026

Participants: Dmitry Makarenko, Igor Korsukov

Related:

- [ADR 00113 Commands: State over MCP](../../../adr/00113-Commands-State-over-MCP.md)
- [ADR 00116 Commands: Dispatcher checks state](../../../adr/00116-Commands-Dispatcher-checks-state.md)
- [Detailed command failure reasons](detailed-command-failure-reasons.md)
- [MCP Tasks overview](https://modelcontextprotocol.io/extensions/tasks/overview)

## Question

How does the caller learn that a command succeeded?

Dmitry's example:

1. The MCP client asks the application to generate data.
2. The dispatcher checks that the command is valid, returns success, and starts a generator that runs for seconds or minutes.
3. The client then asks to select and modify the generated data.
4. The dispatcher finds that the data is not ready yet and returns an error.

Can a successful start be separated from a successful finish?

Two related questions followed:

- Audacity has destructive effects that take a long time.
- Should an MCP client be allowed to open dialogs? One case is "show me the histogram of this clip". Another is "open the graphic EQ so I can play with it".

## Current command and MCP behaviour

Every MCP command is asynchronous in the protocol sense: the model sends a request and waits for a response.

In the current MCP controller, that wait lasts until the command promise resolves:

```cpp
async::Promise<Response> promise = commandsDispatcher()->dispatch(toolNameToCommand(name), args);
promise.onResolve(this, [onResult](const Response& response) {
    ToolResult result;
    result.ret = response.ret;
    result.result = response.result;
    onResult(result);
});
```

A handler that returns `Promise<Ret>` keeps the MCP call open until that promise resolves. Project save, publish, and share already work this way.

The state check now being added answers a different question. It says that a command cannot start, and why: no project is open, the required element is not selected. It does not say that a started command has finished.

Igor's current position:

- The handler resolves the operation only when it has finished.
- The client waits for the previous command to finish before issuing the next one.
- The maximum wait time is unknown. Long-running commands have not been designed yet.
- Whoever hits that limit first should solve it.

Dmitry restated the current idea as: success currently means the command finished, and the next command must wait.

## What the state proposal does and does not cover

Dmitry read the state work as a detailed error string and an early return.

Igor corrected the framing. The early return is a failed precondition, not a general execution error. The state proposal answers why a task cannot be started. It does not separate start from finish, and it does not cover a command that is already running.

## Long-running work

MCP Tasks exist for operations that take seconds, minutes, or longer. A server can return a durable task handle instead of blocking. The client polls `tasks/get`, can receive progress, can supply input when the task is `input_required`, and can resume after a disconnect. Task support is an extension. Both client and server must opt in. Host support varies.

Igor's concern is that this depends on the client, or harness, rather than on the model. If the client does not support the extension, or behaves in an unexpected way, the flow may fail.

He offered a command-level alternative that does not need the extension:

- Replace one "do something" command with at least two commands.
- One command starts the work.
- Another command checks whether it has finished.
- The start response tells the model to call the check command, and how often.

His view is that models are capable enough to follow that instruction.

The choice left open:

1. Use MCP Tasks.
2. Use ordinary start and check commands.

No timeout, progress model, or cancellation rule was chosen.

## Dialogs

Dmitry asked whether an MCP client may open dialogs. His histogram case is a sequence:

1. Find the clip.
2. Select the clip.
3. Open the histogram view for the selection.

In that case success should be returned when the dialog is open, before it is closed.

Igor distinguished two situations, and Dmitry added a third.

### A dialog that is part of the action

A choice or a question belongs to command execution. The command waits for the user's answer, finishes, and only then returns to MCP. Such dialogs are best avoided for MCP when possible.

MCP Tasks also treat this as `input_required`. That path was not adopted in the discussion.

### A dialog whose opening is the result

In the histogram example, showing the view is the end of the command. Once the dialog is open, the command can return success.

### A dialog the user wants opened so they can use it

The user cannot find the graphic EQ in the menus and asks the bot to open it. The MCP server should then open the dialog without running the full command.

Igor's preference is a dedicated command, such as "open the graphic equalizer". Menu-navigation commands are the worse option. Dmitry also suggested that dialogs might be exposed separately. That was left as a separate concern.

MCP itself does not forbid dialogs. Availability can hide some commands from MCP. If a permitted command opens a dialog, MCP does not know that a dialog appeared. It waits for the command result, whatever that result is.

## Working picture from the discussion

These points were treated as the current position, not as an ADR:

- A successful MCP response currently means the command finished.
- The next command waits for that finish.
- The state check reports unmet preconditions before the handler starts.
- A dialog that asks the user something is part of execution and delays the result.
- A dialog whose opening is the requested result can return success when it opens.
- Opening a tool for the user to operate is better served by a dedicated open command.
- Long-running work is unsolved. MCP Tasks and start/check command pairs are the two candidates.

## Open questions

The running list is [Open questions](../refs/open-questions.md). This section is the account from the thread.

- What is the maximum time an MCP client will wait for a command response?
- Which long-running operations, such as Audacity destructive effects or data generation, will hit that limit first?
- Should long-running work use MCP Tasks, start/check commands, or both for different clients?
- If start/check commands are used, what does the start response contain, and how is the polling interval chosen?
- How does a later command fail while earlier work is still running, and what description does it return?
- Which dialogs may MCP open, and which commands should stay unavailable to MCP?
- Should "open this tool" be a command per dialog, a generic open-dialog command, or a separate MCP surface?
- If a command waits for a user answer, should MCP keep blocking, or should that become a task with `input_required`?
