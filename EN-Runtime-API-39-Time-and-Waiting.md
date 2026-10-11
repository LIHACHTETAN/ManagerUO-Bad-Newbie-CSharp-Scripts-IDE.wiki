[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Runtime API - Time and wait

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Each team opens a card with C#-signatures, parameters and several independent examples.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](EN-UO-Topic-magic#uo-addrecall)

[Magic](EN-UO-Topic-magic)

The command is used to add a recol charge to the standard Object runbook.

<a id="api-uo-callsub"></a>
### [UO.CallSub](EN-UO-Topic-scripts-runtime#uo-callsub)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Passes the procedure name to the script manager to run. The procedure must be accessible to the client; existence can be verified by SubExists. Does not accept program body instead of name.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](EN-UO-Topic-client-connection#uo-connectedtime)

[Client & Connection](EN-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](EN-UO-Topic-scripts-runtime#uo-date)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns a number of the form YYMMDD, where DD is the day, MM is the month, YY is the year (the next few years are only one digit out of two)

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](EN-UO-Topic-client-connection#uo-disconnectedtime)

[Client & Connection](EN-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](EN-UO-Topic-scripts-runtime#uo-exec)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

In the loaded script file, runs the name function.

<a id="api-uo-getping"></a>
### [UO.GetPing](EN-UO-Topic-client-connection#uo-getping)

[Client & Connection](EN-UO-Topic-client-connection)

Without an argument, returns the stored ServerPing from connection statistics. A form with a timeout initiates a ping test over the client connection and waits for a response until the specified time in milliseconds. Do not confuse with the separate function ICMP Ping an arbitrary node.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](EN-UO-Topic-movement#uo-getrunmounttimer)

[Movement](EN-UO-Topic-movement)

Returns the delay (in milliseconds) between steps when running while mounted (on a horse, etc.).

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](EN-UO-Topic-movement#uo-getrununmounttimer)

[Movement](EN-UO-Topic-movement)

Returns the delay (in milliseconds) between steps when running on foot (without mount), used by the Move* and Step* functions.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](EN-UO-Topic-scripts-runtime#uo-getscriptname)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](EN-UO-Topic-scripts-runtime#uo-getscriptscount)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](EN-UO-Topic-scripts-runtime#uo-getscriptslist)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](EN-UO-Topic-scripts-runtime#uo-getscriptstate)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](EN-UO-Topic-client-ui#uo-hide)

[Client UI](EN-UO-Topic-client-ui)

Without an argument, enables a crosshair to locally hide an item or character. Hide(serial) hides the specified loaded object on the client side. You can't hide yourself. The server object is not deleted, the Hiding skill is not applied; server updates may make the object visible again.

<a id="api-uo-linetime"></a>
### [UO.LineTime](EN-UO-Topic-journal#uo-linetime)

[Journal](EN-UO-Topic-journal)

Returns the timestamp of the found log line via JournalTimestamp; if there is no string found - 0. This is not the length of the wait. The units correspond to the log timestamps of this runtime.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](EN-UO-Topic-client-ui#uo-openide)

[Client UI](EN-UO-Topic-client-ui)

Opens the C# editor. Without an argument, opens a regular editor window; with path - the specified file. The relative path is resolved from the Autoload directory, the absolute path is used directly.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](EN-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Movement](EN-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Movement](EN-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](EN-UO-Topic-scripts-runtime#uo-setscriptname)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](EN-UO-Topic-scripts-runtime#uo-startscript)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](EN-UO-Topic-scripts-runtime#uo-stopallscripts)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](EN-UO-Topic-scripts-runtime#uo-stopscript)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](EN-UO-Topic-scripts-runtime#uo-subexists)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns 1 if manager C# finds a procedure with the given name, 0 otherwise. The presence of a procedure does not mean that it is already being performed.

<a id="api-uo-terminate"></a>
### [UO.Terminate](EN-UO-Topic-scripts-runtime#uo-terminate)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Stops a procedure found by manager C# by name. If it is not there, it does nothing. The command does not shut down Windows or close the entire client.

<a id="api-uo-time"></a>
### [UO.Time](EN-UO-Topic-scripts-runtime#uo-time)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns a number of the form HHMMSS, where SS is the second, MM is the minute, YY is the hour.

<a id="api-uo-timer"></a>
### [UO.Timer](EN-UO-Topic-scripts-runtime#uo-timer)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Returns the time since runtime in tenths of a second as int. The difference 10 corresponds to approximately one second. Differs from Timer() without UO., which returns seconds as double. The value is limited to the int range for very long periods of operation.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](EN-UO-Topic-client-ui#uo-updatefigure)

[Client UI](EN-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Pauses script execution for the specified time.

<a id="api-uo-waiting"></a>
### [UO.Waiting](EN-UO-Topic-scripts-runtime#uo-waiting)

[Scripts & Runtime](EN-UO-Topic-scripts-runtime)

Determines whether the crosshair trap of one of the UO.Wait* commands, such as WaitTargetObject, or such as Cast 'Flame' is set
