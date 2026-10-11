[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Laufzeit API – Zeit und Warten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](DE-API-UO-AddRecall)

[Magie](DE-UO-Topic-magic)

Der Befehl wird verwendet, um eine Recol-Gebühr zum Standardobjekt-Runbook hinzuzufügen.

<a id="api-uo-callsub"></a>
### [UO.CallSub](DE-API-UO-CallSub)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Übergibt den Prozedurnamen zur Ausführung an den Skriptmanager. Das Verfahren muss für den Auftraggeber zugänglich sein; Die Existenz kann durch SubExists überprüft werden. Akzeptiert keinen Programmkörper anstelle des Namens.

<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](DE-API-UO-ConnectedTime)

[Client & Verbindung](DE-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-date"></a>
### [UO.Date](DE-API-UO-Date)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt eine Zahl der Form YYMMDD zurück, wobei DD der Tag, MM der Monat und YY das Jahr ist (die nächsten Jahre bestehen nur aus einer von zwei Ziffern).

<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](DE-API-UO-DisconnectedTime)

[Client & Verbindung](DE-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-exec"></a>
### [UO.Exec](DE-API-UO-Exec)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Führt in der geladenen Skriptdatei die Namensfunktion aus.

<a id="api-uo-getping"></a>
### [UO.GetPing](DE-API-UO-GetPing)

[Client & Verbindung](DE-UO-Topic-client-connection)

Gibt ohne Argument den gespeicherten ServerPing aus der Verbindungsstatistik zurück. Ein Formular mit einer Zeitüberschreitung initiiert einen Ping-Test über die Client-Verbindung und wartet bis zur angegebenen Zeit in Millisekunden auf eine Antwort. Do not confuse with the separate function ICMP Ping an arbitrary node.

<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](DE-API-UO-GetRunMountTimer)

[Bewegung](DE-UO-Topic-movement)

Gibt die Verzögerung (in Millisekunden) zwischen Schritten beim Laufen auf einem Pferd (auf einem Pferd usw.) zurück.

<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](DE-API-UO-GetRunUnMountTimer)

[Bewegung](DE-UO-Topic-movement)

Gibt die Verzögerung (in Millisekunden) zwischen Schritten beim Laufen zu Fuß (ohne Reittier) zurück, die von den Funktionen Move* und Step* verwendet wird.

<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](DE-API-UO-GetScriptName)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](DE-API-UO-GetScriptsCount)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](DE-API-UO-GetScriptsList)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](DE-API-UO-GetScriptState)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-hide"></a>
### [UO.Hide](DE-API-UO-Hide)

[Client UI](DE-UO-Topic-client-ui)

Ermöglicht einem Fadenkreuz ohne Argument, ein Element oder Zeichen lokal auszublenden. Hide(serial) verbirgt das angegebene geladene Objekt auf der Clientseite. Du kannst dich nicht verstecken. Das Serverobjekt wird nicht gelöscht, die Fähigkeit „Ausblenden“ wird nicht angewendet; Server-Updates machen das Objekt möglicherweise wieder sichtbar.

<a id="api-uo-linetime"></a>
### [UO.LineTime](DE-API-UO-LineTime)

[Journal](DE-UO-Topic-journal)

Gibt den Zeitstempel der gefundenen Protokollzeile über JournalTimestamp zurück; wenn keine Zeichenfolge gefunden wird - 0. Dies ist nicht die Länge der Wartezeit. Die Einheiten entsprechen den Protokollzeitstempeln dieser Laufzeit.

<a id="api-uo-openide"></a>
### [UO.OpenIDE](DE-API-UO-OpenIDE)

[Client UI](DE-UO-Topic-client-ui)

Öffnet den C#-Editor. Ohne Argument wird ein normales Editorfenster geöffnet. mit Pfad - die angegebene Datei. Der relative Pfad wird aus dem Autoload-Verzeichnis aufgelöst, der absolute Pfad wird direkt verwendet.

<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](DE-API-UO-PauseResumeScript)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](DE-API-UO-SetRunMountTimer)

[Bewegung](DE-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running while mounted**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](DE-API-UO-SetRunUnmountTimer)

[Bewegung](DE-UO-Topic-movement)

Sets the ClassicUO player movement completion delay used when **running on foot**. The value is propagated from C# runtime state into `MovementSpeed.TimeToCompleteMovement`; it is no longer a state-only compatibility variable.

<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](DE-API-UO-SetScriptName)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-startscript"></a>
### [UO.StartScript](DE-API-UO-StartScript)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](DE-API-UO-StopAllScripts)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stopscript"></a>
### [UO.StopScript](DE-API-UO-StopScript)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-subexists"></a>
### [UO.SubExists](DE-API-UO-SubExists)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt 1 zurück, wenn Manager C# eine Prozedur mit dem angegebenen Namen findet, andernfalls 0. Das Vorhandensein eines Verfahrens bedeutet nicht, dass es bereits durchgeführt wird.

<a id="api-uo-terminate"></a>
### [UO.Terminate](DE-API-UO-Terminate)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Stoppt eine vom Manager C# anhand des Namens gefundene Prozedur. Wenn es nicht da ist, passiert nichts. Der Befehl fährt weder Windows herunter noch schließt er den gesamten Client.

<a id="api-uo-time"></a>
### [UO.Time](DE-API-UO-Time)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt eine Zahl der Form HHMMSS zurück, wobei SS die Sekunde, MM die Minute und YY die Stunde ist.

<a id="api-uo-timer"></a>
### [UO.Timer](DE-API-UO-Timer)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt die Zeit seit der Laufzeit in Zehntelsekunden als int zurück. Der Unterschied 10 entspricht etwa einer Sekunde. Unterscheidet sich von Timer() ohne UO., das Sekunden als double zurückgibt. Bei sehr langen Betriebszeiten ist der Wert auf den Bereich int begrenzt.

<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](DE-API-UO-UpdateFigure)

[Client UI](DE-UO-Topic-client-ui)

Replaces the stored geometry/style/text for an existing figure and the next World Map render uses the updated values.

<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Hält die Skriptausführung für die angegebene Zeit an.

<a id="api-uo-waiting"></a>
### [UO.Waiting](DE-API-UO-Waiting)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Legt fest, ob die Fadenkreuzfalle eines der UO.Wait*-Befehle, z. B. WaitTargetObject, oder z. B. Cast „Flamme“ gesetzt ist
