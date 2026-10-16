[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API - Time and wait

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](EN-UO-Topic-magic#uo-addrecall)

[Magic](EN-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](EN-UO-Topic-scripts-runtime#uo-callsub)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Launches the C# delegate previously registered in the current execution via RegisterRoutine(name, handler). The call returns control before the helper completes; One registered task cannot be imposed on itself.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](EN-UO-Topic-client-connection#uo-connectedtime)

[Client & Connection](EN-UO-Topic-client-connection)

Returns the calendar stamp of the character's last successful entry into the world. Helps you understand if the connection has changed while waiting or pausing before continuing the same task.


<a id="api-uo-date"></a>
### [UO.Date](EN-UO-Topic-scripts-runtime#uo-date)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Reads the local calendar date of the computer with the number YYMMDD. Useful for naming a daily series of activities or detecting date changes.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](EN-UO-Topic-client-connection#uo-disconnectedtime)

[Client & Connection](EN-UO-Topic-client-connection)

Returns the calendar stamp of the last time the game connection was lost. It is needed to diagnose a break and estimate the duration of a completed connection, and not to determine the number of login attempts.


<a id="api-uo-exec"></a>
### [UO.Exec](EN-UO-Topic-scripts-runtime#uo-exec)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Executes a text game command or runs a registered C# delegate or a loaded C# file.


<a id="api-uo-getping"></a>
### [UO.GetPing](EN-UO-Topic-client-connection#uo-getping)

[Client & Connection](EN-UO-Topic-client-connection)

Reads the game server response delay. Without argument, uses the last dimension; with a timeout requests a fresh response.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](EN-UO-Topic-movement#uo-getrunmounttimer)

[Movement](EN-UO-Topic-movement)

Shows the configured interval of one horse running step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](EN-UO-Topic-movement#uo-getrununmounttimer)

[Movement](EN-UO-Topic-movement)

Shows the configured interval of one walking step in milliseconds. Useful for checking the mode, estimating the timing and saving the setting before slowing down temporarily.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](EN-UO-Topic-scripts-runtime#uo-getscriptname)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Reads the display name of the active run.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](EN-UO-Topic-scripts-runtime#uo-getscriptscount)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Counts active runs in this client.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](EN-UO-Topic-scripts-runtime#uo-getscriptslist)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns the current numeric script indexes.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](EN-UO-Topic-scripts-runtime#uo-getscriptstate)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Reads the execution status by index.


<a id="api-uo-hide"></a>
### [UO.Hide](EN-UO-Topic-client-ui#uo-hide)

[Client UI](EN-UO-Topic-client-ui)

Without an argument, enables a crosshair to locally hide an item or character. Hide(serial) hides the specified loaded object on the client side. You can't hide yourself. The server object is not deleted, the Hiding skill is not applied; server updates may make the object visible again.

<a id="api-uo-linetime"></a>
### [UO.LineTime](EN-UO-Topic-journal#uo-linetime)

[Journal](EN-UO-Topic-journal)

Returns the calendar timestamp of the selected log entry.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](EN-UO-Topic-client-ui#uo-openide)

[Client UI](EN-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](EN-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Toggles manual pause of one active run. Use to temporarily stop mining or another procedure without losing its current progress.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Movement](EN-UO-Topic-movement)

Sets the step interval for running on horseback. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Movement](EN-UO-Topic-movement)

Sets the walking stride interval. Use to intentionally slow down or return to standard speed. You cannot speed up movement beyond the standard tempo with this command.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](EN-UO-Topic-scripts-runtime#uo-setscriptname)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Changes the display name of one active run. Helps distinguish between running tasks in the list and through GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](EN-UO-Topic-scripts-runtime#uo-startscript)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](EN-UO-Topic-scripts-runtime#uo-stopallscripts)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](EN-UO-Topic-scripts-runtime#uo-stopscript)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Requests the cancellation of one active launch, including one that is paused. Use when this run needs to be completed rather than continued later.


<a id="api-uo-subexists"></a>
### [UO.SubExists](EN-UO-Topic-scripts-runtime#uo-subexists)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Checks whether the C# delegate with the specified name is registered with the current execution. This is a registry of callback functions for a given session, without automatically searching for arbitrary methods through reflection; explicitly loaded file inputs are also accessible by key.


<a id="api-uo-terminate"></a>
### [UO.Terminate](EN-UO-Topic-scripts-runtime#uo-terminate)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](EN-UO-Topic-scripts-runtime#uo-time)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Reads the computer's local time of day using the number HHMMSS. Convenient for selecting the allowed operating time, not for measuring duration.


<a id="api-uo-timer"></a>
### [UO.Timer](EN-UO-Topic-scripts-runtime#uo-timer)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Reads the running time of the current runtime in tenths of a second. Suitable for your own delays and action marks.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](EN-UO-Topic-client-ui#uo-updatefigure)

[Client UI](EN-UO-Topic-client-ui)

Replaces the description of an existing local map figure.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Pauses script execution for the specified time.

<a id="api-uo-waiting"></a>
### [UO.Waiting](EN-UO-Topic-scripts-runtime#uo-waiting)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Checks whether prepared responses remain in the target queue.
