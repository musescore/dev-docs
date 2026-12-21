# 00117 Commands: Dialogs

Date: 2026-12-21
Tags: commands, dialogs, mcp
Maintainers: Igor Korsukov

## Status: Accepted

## Context

A command can open a dialog. The caller waits for the command result. That caller may be a menu item, a shortcut, an extension, or MCP. The meaning of the result depends on why the dialog appeared.

There are three situations:

1. The dialog asks the user to act: a question, a confirmation, or a choice.
2. The command does its work and then shows a dialog.
3. Showing the dialog is the action of the command.

This is the behaviour of command execution. MCP uses the same commands and waits for the same result. It does not get a separate dialog rule.

Availability can hide a command from MCP. If a permitted command opens a dialog, MCP does not see the dialog. It waits for the command result, as any other caller does.

## Decision

The three situations have different behaviour. The handler follows that behaviour for every caller.

### 1. The dialog asks the user to act

Showing the dialog is part of executing the command. The handler waits until the dialog is closed, finishes the action, and only then returns the command result.

Such commands should preferably not be offered to MCP. That is a choice of availability. The execution rule stays the same.

Examples:

- Confirm a destructive action, then carry it out.
- Ask the user to choose a file, then import it.
- Ask whether to continue, then apply the change.
- Open the print dialog, then print.

### 2. The command does its work and then shows a dialog

Showing the dialog is the result of the command. After the dialog is opened, the handler returns the command result. It does not wait for the dialog to close.

Examples:

- Run a check, then show a dialog with the outcome.
- Analyse the current selection, then show the analysis view.

### 3. Showing the dialog is the action of the command

The command shows the dialog and returns the command result. Opening the dialog is the completed action.

Examples:

- Open the mixer.
- Open settings.
- Open the export dialog.
- Open an effect so the user can adjust it.

## Consequences

* A command result means different things for these three cases. In case 1 it means the user answered and the action finished. In cases 2 and 3 it means the dialog is open.
* Every caller receives that same result: UI, shortcuts, extensions, and MCP.
* Case 1 keeps the call open for as long as the user leaves the dialog open. For MCP that wait is one reason to keep such commands unavailable.
* Cases 2 and 3 return as soon as the dialog is shown. The user can keep working in the dialog after the caller has already received success.
* A command that both needs a user answer and later shows a result follows case 1 until the action is finished. The later result dialog follows case 2.
* Availability remains the way to hide a command from MCP. See ADR 00107.

## Alternatives

Return success as soon as any dialog is shown. Not taken. In case 1 the action is not finished until the user answers.

Wait for every dialog to close before returning. Not taken. In cases 2 and 3 the requested action is already done when the dialog is open. Showing an analysis view, or opening a tool for the user, needs that earlier return.

Give MCP its own dialog behaviour, or menu-navigation commands. Not taken. MCP calls the same commands. A dedicated open command is enough for case 3.

## Implementation

The handler chooses the return point from the role of the dialog.

Case 1 waits:

```cpp
interactive()->question(title, text).onResolve(this, [apply, resolve](const IInteractive::Result& res) {
    if (res.isAccepted()) {
        apply();
        resolve(make_ok());
        return;
    }
    resolve(make_ret(Ret::Code::Cancel));
});
```

Cases 2 and 3 return after the dialog has been shown:

```cpp
interactive()->open("app://mixer");
return make_ok();
```

A handler of case 1 waits, finishes the action, and then returns. It does not return `Ok` at the moment the dialog opens.

A case 1 command that is currently available to MCP is a candidate to lose that availability.
