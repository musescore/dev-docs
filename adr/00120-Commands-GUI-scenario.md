# 00120 Commands: GUI scenario

Date: 2026-12-30
Tags: commands, gui, api, mcp, dialogs, dispatch
Maintainers: Igor Korsukov

## Status: Accepted

## Context

ADR 00119 split the result of a command from the text shown to a person. A method returns a `RetCode`. The command controller turns that code into a `Ret` with text written for API and MCP. GUI forms its own text from the code. When the command can continue after the user agrees, GUI calls the same command again with the confirmation argument.

That decision leaves open where the GUI text and the confirmation scenario live. A menu item, a toolbar button, and a shortcut only dispatch the command. They do not wait for the result and they do not know the codes of every module. Putting the scenario into each of those call sites would copy the same question into many places.

Appshell is the shell that owns menus. A scenario there would have to know the codes and the confirmation arguments of notation, playback, project, and every other module. That knowledge belongs with the module that declares the command.

The command controller is the wrong place for the dialog. ADR 00119 already requires the controller to return the API text and not to call `interactive()`. A controller that asked the user would again make API and MCP wait for a question they cannot answer.

Availability already says for whom a command is declared: UI, API, or both. That flag describes who may call the command. It does not describe how this call should be handled. `AddNoteCommand` is available to API. The GUI item is an alias such as `AddNoteC_ToNextChordCommand`, which redirects to `AddNoteCommand`. The same target command is therefore reached from a menu item and from MCP. The handler of that command still has to behave as an API handler.

The current GUI path also hides the result. `NotationCommandController::doAddNote` calls `canAddNote`, and on `NoteInputRemovesMeasureRepeat` it opens `askToContinue` and returns `Ok` while the question is still open. `ClearOnlineSoundsCacheCommand` opens its own warning and returns `Ok` before the cache is cleared. MCP and any other API caller then receive success for an action that has not happened, or that is waiting for a person.

## Decision

A dispatch carries a request type. The request type is `UI` or `API`. It says how this call is handled. It is not the availability of the command, and it is not the identity of the caller.

`API` is the default. A request that does not name a request type is an API request. MCP, extensions, and a command that dispatches another command all use `API` unless they set the request type explicitly.

The dispatcher can register a handler for a command and a request type. The API handler is required. It is the handler that exists today: it checks the confirmation argument, performs the action, and returns the API `Ret`. The UI handler is optional.

On dispatch the dispatcher looks up the handler for the requested command and the request type. When that handler is registered, it is called. When the request type is `UI` and no UI handler is registered, the dispatcher calls the API handler. A command with no special GUI scenario therefore needs no UI registration.

Each module that has GUI scenarios owns a GUI command scenario. The scenario registers UI handlers for the commands of that module. A UI handler dispatches the same command with request type `API`, reads the result, and decides what the user should see. The scenario writes the GUI text from the code. It does not show the API command text. When the code is a confirmation condition and the user agrees, the scenario dispatches the same command again with request type `API` and the confirmation argument set. When the user declines, the scenario returns `global/cancel`.

The API handler does not read the request type. Confirmation stays an argument of the command, as ADR 00119 requires.

GUI entry points that represent a person dispatch with request type `UI`: menu, toolbar, and shortcut. A direct GUI call that is not a command, such as palette apply, stays outside this decision and still forms its own text from the method code.

An alias is redirected before the handler is chosen. The redirect keeps the request type. The UI handler is registered on the target command, because that is the command that has the API handler and the confirmation argument. A retry dispatches that target command. It does not dispatch the alias again: redirect replaces the parameters with the fixed parameters of the alias, and a confirmation argument added to the alias would be lost.

The dispatcher checks command state for the command that was requested, as ADR 00116 requires. For a UI request that check happens before the UI handler. A coarse refusal is returned to the UI handler's caller. The scenario handles the codes that the API handler returns after the command is allowed to run, including a confirmation condition.

This decision places the GUI half of ADR 00119. The command controller stays free of dialogs. The confirmation case of ADR 00117 moves out of the command handler: the API call returns the confirmation code, and the UI handler is the place that asks and then retries.

## Consequences

* A menu item, a toolbar button, and a shortcut can keep dispatching a command. The GUI scenario of the module owns the question and the retry.
* Appshell does not learn the result codes of other modules.
* The command controller keeps one API behaviour. It does not branch on who called the command.
* A command that needs no GUI question needs no UI handler. The dispatcher falls back to the API handler.
* API and MCP keep receiving the API `Ret`, including the confirmation code and the argument to set on the next call. They do not wait for a dialog.
* A confirmation warning is still a failed first API call. The action runs on the later API call with the confirmation argument. The UI handler is what makes those two calls for a person.
* The UI handler is asynchronous, because it waits for the dialog. The dispatcher already supports an asynchronous handler.
* GUI entry points have to dispatch with request type `UI`. A GUI call that stays on the default request type skips the scenario and receives the API result.
* A command dispatched from another command uses request type `API`, so a nested call does not open a second dialog. The outer UI handler remains responsible for the person.
* Aliases keep working for menus and shortcuts. The scenario is written once, on the target command.
* Handlers that currently open a confirmation dialog and return `Ok` have to move that dialog into the module scenario, and the API handler has to return the confirmation code until the argument is set.
* The dispatcher stores handlers by command and request type. Unregistering a client removes both.

## Alternatives

Put the GUI text and the confirmation scenario at each GUI call site. Not taken. A button or a menu item only dispatches. The same command is reached from a menu, a toolbar, a shortcut, and a QML model, and each of those would need the codes of the module.

Put one GUI scenario in appshell and call commands through it. Not taken. That scenario would grow with every module and would know the codes and the confirmation arguments of all of them.

Pass the request type into the command controller and let the controller ask the user for `UI` and return the API text for `API`. Not taken. The controller would own the dialog, and every handler that can ask would branch on the request type. The API protocol of a confirmation code and a confirmation argument is still required. The UI handler can use that protocol without a second behaviour inside the controller.

Use `Availability` as the request type. Not taken. Availability says who may call the command. A command available to both UI and API is called from both, and the call still needs its own request type.

Register only an API handler, and let a shared dispatcher hook translate every failed UI call. Not taken as the module scenario. A hook can route a failure to the module, but the retry, the GUI text, and the confirmation argument are specific to the command. The module UI handler is that scenario, and it reuses the API handler by dispatching with request type `API`.

Let the UI handler call the controller method directly. Not taken. The command path already checks state, parses arguments, and returns the API `Ret`. Dispatching the same command with request type `API` keeps one execution path.

## Implementation

The request carries the request type. The default is `API`:

```cpp
enum class RequestType {
    API,
    UI
};

struct Request
{
    CallId callId = 0;
    Command command;
    Params params;
    Command alias;
    RequestType type = RequestType::API;
};
```

Registration names the request type. The current `onRequest` remains the API registration:

```cpp
dispatcher()->onRequest<AddNoteCommand>(this, [this](const AddNoteCommand& command) {
    return addNote(command);
});

dispatcher()->onRequest(this, RequestType::UI, AddNoteCommand::id,
    [this](const Request& request, const OnResponse& onResponse) {
        onUiAddNote(request, onResponse);
    });
```

Dispatch chooses the handler, then falls back to API:

```cpp
auto callback = find(request.command, request.type);
if (!callback && request.type == RequestType::UI) {
    callback = find(request.command, RequestType::API);
}
```

A GUI entry point sets the request type:

```cpp
Request request = make_request(command, params);
request.type = RequestType::UI;
commandDispatcher()->dispatch(request);
```

The module scenario sends the API command, and on the confirmation code asks the user and retries:

```cpp
void NotationUiCommandScenario::onUiAddNote(const Request& request, const OnResponse& onResponse)
{
    dispatcher()->dispatch(apiRequest(request)).onResolve(this, [this, request, onResponse](const Response& response) {
        if (response.ret.code() != NoteInputRemovesMeasureRepeatCode) {
            onResponse(response);
            return;
        }

        askToRemoveMeasureRepeat().onResolve(this, [this, request, response, onResponse](bool confirmed) {
            if (!confirmed) {
                onResponse(make_response(request, make_ret(CancelCode)));
                return;
            }

            Request retry = apiRequest(request);
            retry.params.set("confirm", Val(true));
            dispatcher()->dispatch(retry).onResolve(this, [onResponse](const Response& retryResponse) {
                onResponse(retryResponse);
            });
        });
    });
}
```

`apiRequest` copies the command and the parameters and sets the request type to `API`. The argument name `confirm` is an example. The scenario uses the argument of that command.

The API handler stays as ADR 00119 describes. It returns the confirmation code until that argument is set, and it does not open a dialog:

```cpp
if (code == NoteInputRemovesMeasureRepeatCode && !command.confirm) {
    return Ret(code, "Note input will remove a measure repeat. Call the command again with confirm=true to continue.");
}
```

A menu item that sends `command://notation/add-note/next-chord/c` with request type `UI` is redirected to `AddNoteCommand` with the note and the mode filled in, and with the request type still `UI`. The UI handler of `AddNoteCommand` then runs. The names above are the shape of the registration. The dispatcher keeps its existing callback forms and adds the request type to the lookup.
