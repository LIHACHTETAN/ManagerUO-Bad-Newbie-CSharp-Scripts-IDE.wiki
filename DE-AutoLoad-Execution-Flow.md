# So starten AutoLoad und reguläre C#-Skripte

Manager und Full Client führen C#-Skripte in der Sitzung des jeweiligen Charakters aus. Diese internen Methoden wählen eine AutoLoad-Datei aus, bereiten den Start vor und führen Befehle aus. Eine Annahme bedeutet, dass die Verarbeitung beginnen kann. Das Ergebnis kommt nach ihrem Abschluss.

| Interne Methode | Zweck | Eingaben | Ergebnis | Aufrufe |
| --- | --- | --- | --- | --- |
| `CaptureAutoloadControls` | Erfasst den Zustand der AutoLoad-Steuerung. | Charakterprofil und laufende AutoLoad-Aktion. | Dateiliste, Auswahlpfad, Zustand, Meldung und Aktionsnummer. | `GetAutoloadFileNames`, `SelectKnownAutoloadFileName` |
| `TrySetSelectedAutoloadFile` | Wählt eine vorhandene AutoLoad-Datei und speichert eine Profiländerung. | Dateiname und Freigabe zur Standardauswahl. | Wahr bei Annahme, auch bei unveränderter Auswahl. | `OnSelectedAutoloadSelectionChanged`, `ProfileManager.SaveCurrentProfile` |
| `RequestSelectedAutoloadAction` | Fordert Laden, Neuladen oder Entladen an. | Aktion, Autostart-Flag und optionaler Abschlussrückruf. | Annahmestatus. Der Rückruf erhält Ergebnis und Meldung. | `RequestIdeFileRemoval`, `ReadSelectedAutoloadForAction` |
| `ReadSavedLaunchSourceAsync` | Liest gespeicherten Code oder nutzt Text aus einer geprüften Dateiversion. | Vollständiger Pfad und Abbruchtoken. | Quelltext und bei unterstütztem Dateisystem eine Versionsmarke. | `FileContentHash.CaptureStamp` |
| `GetLaunchProcedures` | Findet Prozeduren, prüft Abhängigkeiten und bereitet den Start vor. | Quelltext, Pfade, Sitzungsdaten und optionaler Prozedurname. | Gefundene Prozeduren und nach Möglichkeit ein wiederverwendbarer Stand. | `CSharpLaunchCatalogue.DependenciesAreCurrent`, `CSharpScriptEngine.PrepareSubmissionLaunchAsync`, `DiscoverProcedures` |
| `ReloadFileCore` | Aktualisiert Prozeduren eines regulären Skripts nach Lesen oder Bearbeiten. | Pfad, optionaler Editortext und Anfragenummer. | Aktualisierte Prozeduren oder einen Lesefehler. | `ReadSavedLaunchSourceAsync`, `GetLaunchProcedures`, `QueueLaunchPreparation` |
| `RunChatCommandCore` | Analysiert den Chatbefehl. `UO.Method(...)` überspringt die Suche in der gewählten AutoLoad-Datei. | Befehlstext und optionaler Startauftrag. | Ob der Befehl angenommen oder verarbeitet wurde. | `ParseChatCommand`, `ExecuteInlineScriptCommand`, `QueueSelectedAutoloadCommand` |
| `BeginSelectedAutoloadPreparation` | Bindet die Vorbereitung an die aktuelle AutoLoad-Auswahl. | Aktionsnummer, Sitzungstoken und optionales Elterntoken. | Eine Abbruchquelle, die mit den übergebenen Token verknüpft ist. | `CancellationTokenSource.CreateLinkedTokenSource` |

Wenn sich Dateiidentität oder Änderungszeit ändern, wird der gespeicherte Text erneut gelesen. Abhängigkeiten werden separat geprüft. Eine neue AutoLoad-Auswahl bricht die alte Vorbereitung ab. Ein laufendes Skript behält seinen Code. Explizites Entladen oder Neuladen beendet die Prozeduren der gewählten Datei.

[Startregeln für AutoLoad](DE-AutoLoad-and-Macros#autoload-launch-rules) · [Ablauf der Engine-Befehle](DE-Runtime-Call-Flow)
