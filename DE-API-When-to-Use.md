# Wann UO-Befehle sinnvoll sind

[Коли використовувати команди UO](API-When-to-Use) · [When to use UO commands](EN-API-When-to-Use) · [Когда использовать команды UO](RU-API-When-to-Use) · [Wann UO-Befehle sinnvoll sind](DE-API-When-to-Use) · [Quand utiliser les commandes UO](FR-API-When-to-Use) · [Quando usare i comandi UO](IT-API-When-to-Use) · [Cuándo usar los comandos UO](ES-API-When-to-Use) · [何時使用 UO 命令](ZH-TW-API-When-to-Use) · [UO コマンドの使いどころ](JA-API-When-to-Use) · [UO 명령을 쓰는 경우](KO-API-When-to-Use)

[A–Z](DE-Runtime-API-Alphabetical-Index)

## Figuren und Gegenstände

| Befehl | Einsatz |
| --- | --- |
| [UO.GetHP](DE-UO-Topic-character-Part-2#uo-gethp) · [UO.GetMaxHP](DE-UO-Topic-character-Part-2#uo-getmaxhp) | Vergleiche vor Heilung oder Rückzug aktuelle und maximale Gesundheit mit deiner Schwelle. |
| [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.GetFoundItems](DE-UO-Topic-search-Part-2#uo-getfounditems) | Suche einen bekannten Gegenstandstyp mit FindType. Für alle Treffer dieser Suche lies direkt danach GetFoundItems. |
| [UO.GetWorldItems](DE-UO-Topic-search-Part-2#uo-getworlditems) | Nutze GetWorldItems einmal für eine gefilterte Liste geladener Gegenstände und verarbeite das Ergebnis weiter. |

## Bewegung und Zielwahl

| Befehl | Einsatz |
| --- | --- |
| [UO.MoveXY](DE-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](DE-UO-Topic-movement#uo-movexyz) | Nutze MoveXY für ein bekanntes X/Y-Ziel. Wenn Höhe oder Etage relevant ist, verwende MoveXYZ. |
| [UO.GetPathArray3D](DE-UO-Topic-movement#uo-getpatharray3d) | Berechne den Weg ohne Bewegung, um Schrittzahlen zu vergleichen oder die Erreichbarkeit zu prüfen. |
| [UO.Follow](DE-UO-Topic-movement#uo-follow) · [UO.FollowState](DE-API-UO-FollowState) · [UO.MoverStop](DE-UO-Topic-movement#uo-moverstop) | Follow lässt anderen Code während der Bewegung laufen. Nutze FollowState für den Status und MoverStop zum Anhalten. Prüfe die Zielkoordinaten separat. |
| [UO.moveHiddenObstacleRadius](DE-API-UO-moveHiddenObstacleRadius) | Setze vor der Bewegung den Radius, wenn der Umweg bei einem vom Server abgelehnten Schritt mehr Platz braucht. Wände und Türen unterliegen der normalen Wegsuche. |
| [UO.WaitTargetObject](DE-UO-Topic-targeting#uo-waittargetobject) · [UO.CancelTarget](DE-UO-Topic-targeting#uo-canceltarget) | Bereite mit WaitTargetObject ein bekanntes Objekt für die nächste Aktion vor. Beseitige den nach Abschluss oder Abbruch verbliebenen Zielcursor mit CancelTarget. |

## Nachrichten, Fenster und Sitzungen

| Befehl | Einsatz |
| --- | --- |
| [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.UOSay](DE-UO-Topic-speech-chat#uo-uosay) | Verwenden Sie `Print` für den Skriptstatus unten links im Spielfenster und im Journal. `CharPrint` zeigt Text über einem sichtbaren Objekt. `UOSay` sendet eine Äußerung an den Spielserver. |
| [UO.WaitJournalLine](DE-UO-Topic-journal-Part-2#uo-waitjournalline) · [UO.WaitJournalLineSystem](DE-UO-Topic-journal-Part-2#uo-waitjournallinesystem) | Wenn eine Aktion eine Journalzeile erzeugen soll, erfassen Sie vorher die Startzeit und nutzen Sie `WaitJournalLine`. Für Systemzeilen wählen Sie `WaitJournalLineSystem`. Eine positive Wartezeit in Millisekunden setzt ein Limit, 0 wartet unbegrenzt. |
| [UO.Info](DE-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](DE-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.InfoTile](DE-UO-Topic-diagnostics-introspection#uo-infotile) | Nutzen Sie `Info` für Objektdetails, `InfoColor` für den Farbwert und `InfoTile` für ein Kartenfeld. Ein Aufruf ohne Argumente öffnet im grafischen Client die Zielauswahl. Übergeben Sie im Skript die bekannte Seriennummer oder Koordinaten und verwenden Sie den Rückgabetext. |
| [UO.WaitForTarget](DE-UO-Topic-targeting#uo-waitfortarget) · [UO.CancelTarget](DE-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](DE-UO-Topic-targeting#uo-cancelwaittarget) | Fordert eine Aktion einen Zielcursor an, warten Sie mit `WaitForTarget` und einem Millisekundenlimit. Prüfen Sie vor der Auswahl das Ergebnis. Bleibt der Cursor offen, schließt `CancelTarget` ihn und leert die Warteschlange. `CancelWaitTarget` leert nur die Warteschlange. |
| [UO.WaitMenu](DE-UO-Topic-menus-context-menus#uo-waitmenu) · [UO.CancelMenu](DE-UO-Topic-menus-context-menus#uo-cancelmenu) | Für eine Auswahl in einem klassischen Menü registrieren Sie vor dem Öffnen den Menütitel und den Optionstext mit `WaitMenu`. Damit wird die automatische Antwort vorbereitet. Entfernen Sie den vorbereiteten Menü-Handler bei Bedarf mit `CancelMenu`. |
| [UO.GetGumpsCount](DE-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](DE-UO-Topic-gumps#uo-getgumpinfo) · [UO.NumGumpButton](DE-UO-Topic-gumps#uo-numgumpbutton) | Wenn ein Gump aufgeht, ermitteln Sie mit `GetGumpsCount` die Fensterzahl und mit `GetGumpInfo` das passende Fenster. Übergeben Sie seinen aktuellen Index und die Schaltflächen-ID an `NumGumpButton`. Ermitteln Sie den Index bei geänderten Fenstern erneut. |
| [UO.Connect](DE-UO-Topic-client-connection#uo-connect) · [UO.Connected](DE-UO-Topic-client-connection#uo-connected) · [UO.Disconnect](DE-UO-Topic-client-connection#uo-disconnect) | Für eine manuelle Anmeldung rufen Sie `Connect` auf. Prüfen Sie vor Aktionen im Spiel `Connected`, da die Anmeldung erst nach der Anfrage erfolgt. `Disconnect` trennt die Spielverbindung. Bei aktivierter Wiederverbindung kann sie erneut aufgebaut werden. |
| [UO.SetARStatus](DE-UO-Topic-character-Part-4#uo-setarstatus) · [UO.SetPauseScriptOnDisconnectStatus](DE-UO-Topic-scripts-runtime#uo-setpausescriptondisconnectstatus) | Mit `SetARStatus(1)` erlauben Sie die automatische Wiederverbindung. Sollen Skripte während der Unterbrechung pausieren, setzen Sie zusätzlich `SetPauseScriptOnDisconnectStatus(1)`. Wiederverbindung und Pause haben eigene Einstellungen. |
| [UO.StartScript](DE-UO-Topic-scripts-runtime#uo-startscript) · [UO.GetScriptsList](DE-UO-Topic-scripts-runtime#uo-getscriptslist) · [UO.GetScriptState](DE-UO-Topic-scripts-runtime#uo-getscriptstate) | Starten Sie eine gespeicherte Datei anhand ihres Pfads mit `StartScript`. `0xFFFF` kennzeichnet einen fehlgeschlagenen Start. Bei Erfolg gibt die Funktion die Skriptzahl zurück. Aktuelle Indizes für `GetScriptState` erhalten Sie mit `GetScriptsList`. |
| [UO.SetGlobalShared](DE-API-UO-SetGlobalShared) · [UO.GetGlobalShared](DE-API-UO-GetGlobalShared) | Für den Austausch eines kurzen Status zwischen Profilen mit gemeinsamem Speicher schreiben Sie den Wert mit `SetGlobalShared` und lesen ihn mit `GetGlobalShared`. Ein fehlender Schlüssel ergibt `N/A`. Schreiben Sie bei Änderungen, um wiederholte Dateizugriffe zu vermeiden. |
