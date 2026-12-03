# When to use UO commands

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](EN-Runtime-API-Alphabetical-Index)

## Characters and items

| Command | Situation |
| --- | --- |
| [UO.GetHP](EN-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](EN-UO-Topic-character-Part-2#uo-getmaxhp) | Compare current and maximum health against your threshold before healing or retreating. |
| [UO.FindType](EN-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](EN-UO-Topic-search-Part-2#uo-getfounditems) | Use FindType for a known item graphic. Read GetFoundItems immediately afterward when you need every match from that search. |
| [UO.GetWorldItems](EN-UO-Topic-search-Part-2#uo-getworlditems) | Use GetWorldItems once for a filtered list of loaded items and work with the returned list. |

## Movement and targeting

| Command | Situation |
| --- | --- |
| [UO.MoveXY](EN-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](EN-UO-Topic-movement#uo-movexyz) | Use MoveXY for a known X/Y destination. Use MoveXYZ if the floor or height matters. |
| [UO.GetPathArray3D](EN-UO-Topic-movement#uo-getpatharray3d) | Calculate a route without moving to compare step counts or check whether a destination can be reached. |
| [UO.Follow](EN-UO-Topic-movement#uo-follow) · [UO.FollowState](EN-API-UO-FollowState) · [UO.MoverStop](EN-UO-Topic-movement#uo-moverstop) | Follow moves while other code runs. Use FollowState for status and MoverStop to stop. Verify arrival at the intended coordinates separately. |
| [UO.moveHiddenObstacleRadius](EN-API-UO-moveHiddenObstacleRadius) | Set the radius before moving if recovery needs more room around a server-rejected step. Ordinary walls and doors use regular pathfinding. |
| [UO.WaitTargetObject](EN-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](EN-UO-Topic-targeting#uo-canceltarget) | Use WaitTargetObject to prepare a known object for the next targeting action. CancelTarget clears a cursor after finishing or abandoning that action. |

## Messages, windows and sessions

| Command | Situation |
| --- | --- |
| [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](EN-UO-Topic-speech-chat#uo-uosay) | Use `Print` for script status in the lower-left game view and journal. Use `CharPrint` for text above a visible object. `UOSay` sends speech to the game server. |
| [UO.WaitJournalLine](EN-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](EN-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | If an action should produce a journal line, capture the start time before the action and use `WaitJournalLine`. Choose `WaitJournalLineSystem` to search system lines. A positive timeout in milliseconds bounds the wait, while 0 waits indefinitely. |
| [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](EN-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](EN-UO-Topic-diagnostics-introspection#uo-infotile) | Use `Info` for object details, `InfoColor` for its hue and `InfoTile` for a map tile. Calling without arguments in the graphical client opens target selection. In a script, pass a known serial or coordinates and use the returned text. |
| [UO.WaitForTarget](EN-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](EN-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](EN-UO-Topic-targeting#uo-cancelwaittarget) | After an action requests a target cursor, call `WaitForTarget` with a millisecond limit and check its result before selecting. If a cursor remains after the operation, `CancelTarget` closes it and clears queued targets. `CancelWaitTarget` clears the queue only. |
| [UO.WaitMenu](EN-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](EN-UO-Topic-menus-context-menus#uo-cancelmenu) | To pick a choice in a legacy menu, register the menu caption and option text with `WaitMenu` before opening it. This arms an automatic reply. Use `CancelMenu` to clear the pending menu hook when it is no longer needed. |
| [UO.GetGumpsCount](EN-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](EN-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](EN-UO-Topic-gumps#uo-numgumpbutton) | When a gump opens, get the window count with `GetGumpsCount` and identify the correct one with `GetGumpInfo`. Pass its current index and the button ID to `NumGumpButton`. Find the index again if the open windows change. |
| [UO.Connect](EN-UO-Topic-client-connection#uo-connect) · [UO.Connected](EN-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](EN-UO-Topic-client-connection#uo-disconnect) | Call `Connect` to request a manual login. Check `Connected` before acting in the world because login happens after the request. `Disconnect` closes the game connection, and enabled auto-reconnect can connect again. |
| [UO.SetARStatus](EN-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](EN-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Use `SetARStatus(1)` to allow automatic reconnection. If scripts should pause during the outage, also set `SetPauseScriptOnDisconnectStatus(1)`. Reconnection and pausing have separate settings. |
| [UO.StartScript](EN-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](EN-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](EN-UO-Topic-scripts-runtime#uo-getscriptstate) | Use `StartScript` to launch a saved file by path. `0xFFFF` means the launch failed. Success returns a script count, so fetch current indexes for `GetScriptState` with `GetScriptsList`. |
| [UO.SetGlobalShared](EN-API-UO-SetGlobalShared) · [UO.GetGlobalShared](EN-API-UO-GetGlobalShared) | To share a small piece of state between profiles using the same store, write it with `SetGlobalShared` and read it with `GetGlobalShared`. A missing key returns `N/A`. Write when the value changes to avoid repeated file writes. |
