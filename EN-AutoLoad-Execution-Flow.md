# How AutoLoad and regular C# scripts start

Manager and Full Client run C# scripts in the corresponding character session. These internal methods handle AutoLoad selection, file preparation, and command execution. Acceptance means processing can start. The execution result arrives when processing finishes.

| Internal method | Purpose | Inputs | Output | Calls |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | Collects the current AutoLoad control state. | Character profile and current AutoLoad action. | File inventory, selected path, state, message, and action generation. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | Selects an existing AutoLoad file and persists a profile change. | Filename and permission to select the default. | True for an accepted choice, including the already selected file. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | Requests load, reload, or unload. | Action, startup flag, and optional completion callback. | Whether the request was accepted. The callback receives the outcome and message. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | Reads saved source or reuses text from a verified file version. | Full file path and cancellation token. | Source text and a file version stamp when the filesystem provides one. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | Finds procedures, checks dependencies, and prepares execution. | Source, paths, session parameters, and optional procedure name. | Discovered procedures and a reusable launch snapshot when available. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | Refreshes regular script procedures after a read or edit. | File path, optional editor text, and request generation. | Refreshed procedures or a file-read error. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | Parses a chat command. An explicit `UO.Method(...)` call skips selected AutoLoad lookup. | Command text and optional launch request. | Whether the command was accepted or handled. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | Binds preparation to the current AutoLoad selection. | Action generation, session token, and optional parent token. | A preparation cancellation source linked to the supplied tokens. | `CancellationTokenSource.CreateLinkedTokenSource` |

A saved file is read again when its identity or change time differs. Dependencies are checked separately. Changing the AutoLoad selection cancels obsolete preparation while an already running script keeps its code snapshot. Explicitly unloading or reloading AutoLoad stops procedures from the selected file.

[AutoLoad launch rules](EN-AutoLoad-and-Macros#autoload-launch-rules) · [How engine commands run](EN-Runtime-Call-Flow)
