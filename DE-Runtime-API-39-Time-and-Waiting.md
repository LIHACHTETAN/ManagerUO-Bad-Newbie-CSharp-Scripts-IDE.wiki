[Українська](Runtime-API-39-Time-and-Waiting) · [Русский](RU-Runtime-API-39-Time-and-Waiting) · [English](EN-Runtime-API-39-Time-and-Waiting) · [Deutsch](DE-Runtime-API-39-Time-and-Waiting) · [Français](FR-Runtime-API-39-Time-and-Waiting) · [Italiano](IT-Runtime-API-39-Time-and-Waiting) · [Español](ES-Runtime-API-39-Time-and-Waiting) · [繁體中文](ZH-TW-Runtime-API-39-Time-and-Waiting) · [日本語](JA-Runtime-API-39-Time-and-Waiting) · [한국어](KO-Runtime-API-39-Time-and-Waiting)

# Laufzeit API – Zeit und Warten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Jedes Team öffnet eine Karte mit C#-Signaturen, Parametern und mehreren unabhängigen Beispielen.

<a id="api-uo-addrecall"></a>
### [UO.AddRecall](DE-UO-Topic-magic#uo-addrecall)

[Magie](DE-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-callsub"></a>
### [UO.CallSub](DE-UO-Topic-scripts-runtime#uo-callsub)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Startet den C#-Delegaten, der zuvor in der aktuellen Ausführung über RegisterRoutine(Name, Handler) registriert wurde. Der Aufruf gibt die Kontrolle zurück, bevor der Helfer fertig ist. Eine registrierte Aufgabe kann sich nicht selbst auferlegt werden.


<a id="api-uo-connectedtime"></a>
### [UO.ConnectedTime](DE-UO-Topic-client-connection#uo-connectedtime)

[Client & Verbindung](DE-UO-Topic-client-connection)

Gibt den Kalenderstempel des letzten erfolgreichen Eintritts des Charakters in die Welt zurück. Hilft Ihnen zu verstehen, ob sich die Verbindung während des Wartens oder Anhaltens geändert hat, bevor Sie mit der gleichen Aufgabe fortfahren.


<a id="api-uo-date"></a>
### [UO.Date](DE-UO-Topic-scripts-runtime#uo-date)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Liest das lokale Kalenderdatum des Computers mit der Nummer YYMMDD. Nützlich zum Benennen einer täglichen Aktivitätsreihe oder zum Erkennen von Datumsänderungen.


<a id="api-uo-disconnectedtime"></a>
### [UO.DisconnectedTime](DE-UO-Topic-client-connection#uo-disconnectedtime)

[Client & Verbindung](DE-UO-Topic-client-connection)

Gibt den Kalenderstempel des letzten Verbindungsabbruchs zum Spiel zurück. Es wird benötigt, um eine Unterbrechung zu diagnostizieren und die Dauer einer hergestellten Verbindung abzuschätzen, und nicht, um die Anzahl der Anmeldeversuche zu bestimmen.


<a id="api-uo-exec"></a>
### [UO.Exec](DE-UO-Topic-scripts-runtime#uo-exec)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Führt einen Textspielbefehl aus oder führt einen registrierten C#-Delegaten oder eine geladene C#-Datei aus.


<a id="api-uo-getping"></a>
### [UO.GetPing](DE-UO-Topic-client-connection#uo-getping)

[Client & Verbindung](DE-UO-Topic-client-connection)

Liest die Antwortverzögerung des Spielservers. Ohne Argument wird die letzte Dimension verwendet; mit einer Zeitüberschreitung fordert eine neue Antwort an.


<a id="api-uo-getrunmounttimer"></a>
### [UO.GetRunMountTimer](DE-UO-Topic-movement#uo-getrunmounttimer)

[Bewegung](DE-UO-Topic-movement)

Zeigt das konfigurierte Intervall eines Pferdelaufschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.


<a id="api-uo-getrununmounttimer"></a>
### [UO.GetRunUnMountTimer](DE-UO-Topic-movement#uo-getrununmounttimer)

[Bewegung](DE-UO-Topic-movement)

Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.


<a id="api-uo-getscriptname"></a>
### [UO.GetScriptName](DE-UO-Topic-scripts-runtime#uo-getscriptname)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Liest den Anzeigenamen des aktiven Laufs.


<a id="api-uo-getscriptscount"></a>
### [UO.GetScriptsCount](DE-UO-Topic-scripts-runtime#uo-getscriptscount)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Zählt aktive Ausführungen in diesem Client.


<a id="api-uo-getscriptslist"></a>
### [UO.GetScriptsList](DE-UO-Topic-scripts-runtime#uo-getscriptslist)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Gibt die aktuellen numerischen Skriptindizes zurück.


<a id="api-uo-getscriptstate"></a>
### [UO.GetScriptState](DE-UO-Topic-scripts-runtime#uo-getscriptstate)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Liest den Ausführungsstatus nach Index.


<a id="api-uo-hide"></a>
### [UO.Hide](DE-UO-Topic-client-ui#uo-hide)

[Client UI](DE-UO-Topic-client-ui)

Ermöglicht einem Fadenkreuz ohne Argument, ein Element oder Zeichen lokal auszublenden. Hide(serial) verbirgt das angegebene geladene Objekt auf der Clientseite. Du kannst dich nicht verstecken. Das Serverobjekt wird nicht gelöscht, die Fähigkeit „Ausblenden“ wird nicht angewendet; Server-Updates machen das Objekt möglicherweise wieder sichtbar.

<a id="api-uo-linetime"></a>
### [UO.LineTime](DE-UO-Topic-journal#uo-linetime)

[Journal](DE-UO-Topic-journal)

Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.


<a id="api-uo-openide"></a>
### [UO.OpenIDE](DE-UO-Topic-client-ui#uo-openide)

[Client UI](DE-UO-Topic-client-ui)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-pauseresumescript"></a>
### [UO.PauseResumeScript](DE-UO-Topic-scripts-runtime#uo-pauseresumescript)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Schaltet die manuelle Pause eines aktiven Laufs um. Verwenden Sie diese Option, um das Mining oder einen anderen Vorgang vorübergehend anzuhalten, ohne den aktuellen Fortschritt zu verlieren.


<a id="api-uo-setrunmounttimer"></a>
### [UO.SetRunMountTimer](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer)

[Bewegung](DE-UO-Topic-movement)

Legt das Schrittintervall für das Laufen zu Pferd fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.


<a id="api-uo-setrununmounttimer"></a>
### [UO.SetRunUnmountTimer](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer)

[Bewegung](DE-UO-Topic-movement)

Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.


<a id="api-uo-setscriptname"></a>
### [UO.SetScriptName](DE-UO-Topic-scripts-runtime#uo-setscriptname)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Ändert den Anzeigenamen eines aktiven Laufs. Hilft bei der Unterscheidung zwischen laufenden Aufgaben in der Liste und über GetScriptName.


<a id="api-uo-startscript"></a>
### [UO.StartScript](DE-UO-Topic-scripts-runtime#uo-startscript)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopallscripts"></a>
### [UO.StopAllScripts](DE-UO-Topic-scripts-runtime#uo-stopallscripts)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-stopscript"></a>
### [UO.StopScript](DE-UO-Topic-scripts-runtime#uo-stopscript)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Fordert die Stornierung eines aktiven Starts an, einschließlich eines pausierten Starts. Verwenden Sie diese Option, wenn dieser Lauf abgeschlossen werden muss und nicht später fortgesetzt werden muss.


<a id="api-uo-subexists"></a>
### [UO.SubExists](DE-UO-Topic-scripts-runtime#uo-subexists)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Überprüft, ob der C#-Delegierte mit dem angegebenen Namen bei der aktuellen Ausführung registriert ist. Dabei handelt es sich um eine Registrierung von Rückruffunktionen für eine bestimmte Sitzung, ohne dass durch Reflektion automatisch nach beliebigen Methoden gesucht wird. Auf explizit geladene Dateieingaben kann auch per Schlüssel zugegriffen werden.


<a id="api-uo-terminate"></a>
### [UO.Terminate](DE-UO-Topic-scripts-runtime#uo-terminate)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-time"></a>
### [UO.Time](DE-UO-Topic-scripts-runtime#uo-time)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Liest die lokale Tageszeit des Computers anhand der Zahl HHMMSS. Praktisch für die Auswahl der zulässigen Betriebszeit, nicht für die Messung der Dauer.


<a id="api-uo-timer"></a>
### [UO.Timer](DE-UO-Topic-scripts-runtime#uo-timer)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Liest die Laufzeit der aktuellen Laufzeit in Zehntelsekunden. Geeignet für Ihre eigenen Verzögerungen und Aktionsmarken.


<a id="api-uo-updatefigure"></a>
### [UO.UpdateFigure](DE-UO-Topic-client-ui#uo-updatefigure)

[Client UI](DE-UO-Topic-client-ui)

Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.


<a id="api-uo-UO.Wait"></a>
### UO.Wait

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Hält die Skriptausführung für die angegebene Zeit an.

<a id="api-uo-waiting"></a>
### [UO.Waiting](DE-UO-Topic-scripts-runtime#uo-waiting)

[Skripte & Laufzeit](DE-UO-Topic-scripts-runtime)

Prüft, ob vorbereitete Antworten in der Zielwarteschlange verbleiben.
