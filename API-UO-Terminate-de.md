# UO.Terminate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Fordert einen Notstopp für die Prozedur Basic an. Wählt ohne Argumente die letzte laufende Prozedur aus, die noch nicht gestoppt wurde. Mit Name werden alle Läufe mit diesem Namen gestoppt; Ein exakter Schlüssel der Form harvest.sc::Main wählt eine bestimmte Prozedur aus einer Datei aus. Um alle Skripte generell zu stoppen, wird ein separates UO.TerminateAll() bereitgestellt.

## Genaue Syntax

```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

## Parameter

- `subrutineName` — Optionale Zeichenfolge: Name der laufenden Prozedur, zum Beispiel Harvest; oder der genaue Schlüssel aus dem Verzeichnis, zum Beispiel harvest.sc::Main. Der Fall ist nicht wichtig. "all" bedeutet „Alle stoppen“ und entspricht UO.TerminateAll(). Eine leere Zeichenfolge, wie kein Argument, wählt die zuletzt laufende Prozedur aus. Ein unbekannter, nicht leerer Name stoppt nichts.

## Rückgabewert

Unit: Der Befehl gibt keine Zahl zurück und wartet nicht auf den Abschluss des Arbeitsthreads. Sie beantragt umgehend eine Stornierung. Die Ausführung stoppt bei der nächsten Stornierungsprüfung; Pausen, Haltepunkte und integrierte Wartezeiten werden unterbrochen. Serveraktionen, die bereits vor dem Abbruch ausgelöst wurden, werden nicht rückgängig gemacht.

## Verhalten

- UO.Terminate() wählt eine Prozedur nach Ausführungsreihenfolge aus, nicht nach Name, Editorzeile, Zeitpunkt der letzten Aktion oder Anzeigereihenfolge. Ein angehaltener Vorgang gilt ebenfalls als ausgeführt.
- Es werden einzelne Läufe ausgewählt. Normale Aufrufe an verschachtelte SUB/FUNCTION funktionieren im selben Lauf; Beim Stoppen wird die gesamte Aufrufkette beendet. Der Befehl beendet den Windows-Client oder die Prozesse nicht.
- Das zu diesem Lauf gehörende lokale Ziel wird gelöscht und die verbleibende automatische Route wird abgebrochen. Die Bewegungsunterdrückung wird im Spielthread durchgeführt. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, wird sie vom Vorbesitzer nicht gestoppt. An den Server gesendete Schritte werden nicht zurückgerufen.
- Wenn Sie ein neues SUB StopLast() erstellen und daraus UO.Terminate() aufrufen, ist StopLast selbst möglicherweise der letzte Lauf. Verwenden Sie für einen Gaming-Hotkey die Makroaktion „Basic Command“ mit dem Text UO.Terminate(): Ein solcher Aufruf wird direkt verarbeitet, ohne dass eine zusätzliche Prozedur ausgeführt wird.
- Zum Binden Einstellungen → Makros öffnen, Makro erstellen, Aktion Basic Command auswählen, Befehl eingeben, Tastaturkürzel zuweisen und speichern. Geben Sie für ein bestimmtes Verfahren UO.Terminate("Harvest") ein.
- Der Befehl bleibt verfügbar, wenn die Einstellung für einen gleichzeitigen Start aktiviert ist. Eine abgebrochene Prozedur gibt erst dann Speicherplatz frei, nachdem ihr Arbeitsthread gelöscht wurde. Zuvor wird der Neustart übersprungen.
- Das Stoppen nach Namen storniert auch die entsprechenden ausstehenden Starts. Abgeschlossene Prozeduren werden nicht verändert. Der Kunde meldet das Fehlen eines geeigneten Starts im Status. Ein hängengebliebener Aufruf eines nativen Plugins eines Drittanbieters, das den Abbruch nicht unterstützt, kann nicht sicher unterbrochen werden, indem der Thread gewaltsam beendet wird.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Terminate

Fordert einen Notstopp für die Prozedur Basic an. Wählt ohne Argumente die letzte laufende Prozedur aus, die noch nicht gestoppt wurde. Mit Name werden alle Läufe mit diesem Namen gestoppt; Ein exakter Schlüssel der Form harvest.sc::Main wählt eine bestimmte Prozedur aus einer Datei aus. Um alle Skripte generell zu stoppen, wird ein separates UO.TerminateAll() bereitgestellt.

Eingetragene Formulare:
```text
UO.Terminate() -> Unit
UO.Terminate(subrutineName:String) -> Unit
```

UO.Terminate() wählt eine Prozedur nach Ausführungsreihenfolge aus, nicht nach Name, Editorzeile, Zeitpunkt der letzten Aktion oder Anzeigereihenfolge. Ein angehaltener Vorgang gilt ebenfalls als ausgeführt.

Getestetes Fragment C#:
```csharp
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Terminate`.

#### 2. Terminate

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Es werden einzelne Läufe ausgewählt. Normale Aufrufe an verschachtelte SUB/FUNCTION funktionieren im selben Lauf; Beim Stoppen wird die gesamte Aufrufkette beendet. Der Befehl beendet den Windows-Client oder die Prozesse nicht.

Getestetes Fragment C#:
```csharp
public void Terminate() => bridge.Terminate(string.Empty);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Terminate`.

#### 3. Terminate

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Das zu diesem Lauf gehörende lokale Ziel wird gelöscht und die verbleibende automatische Route wird abgebrochen. Die Bewegungsunterdrückung wird im Spielthread durchgeführt. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, wird sie vom Vorbesitzer nicht gestoppt. An den Server gesendete Schritte werden nicht zurückgerufen.

Getestetes Fragment C#:
```csharp
public void Terminate(string subrutineName)
        {
            // Control operations must not wait on the game thread or a paused worker.
            _manager.TerminateProcedures(subrutineName);
            _cancellationToken.ThrowIfCancellationRequested();
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Terminate`.

Unit: Der Befehl gibt keine Zahl zurück und wartet nicht auf den Abschluss des Arbeitsthreads. Sie beantragt umgehend eine Stornierung. Die Ausführung stoppt bei der nächsten Stornierungsprüfung; Pausen, Haltepunkte und integrierte Wartezeiten werden unterbrochen. Serveraktionen, die bereits vor dem Abbruch ausgelöst wurden, werden nicht rückgängig gemacht.


## Beispiele

### Hotkey für den zuletzt ausgeführten Vorgang

```text
UO.Terminate()
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente: Es werden leere Klammern verwendet. Fügen Sie diese Zeile in die Makroaktion Basic Command ein und weisen Sie dann eine Taste zu.
- Wenn zuerst Harvest und dann Heal gestartet wird, wird beim ersten Drücken Heal abgebrochen. Beim nächsten Drücken kann Harvest abgebrochen werden. Durch erneutes Drücken wird ein gestoppter Lauf nicht fortgesetzt.
- Dieses Beispiel ist der Befehlstext für ein Makro. Schließen Sie es nicht in ein separates SUB StopLast() ein, wenn Sie ein zuvor ausgeführtes Skript stoppen müssen.

### Stoppen Sie die Ernte namentlich und verlassen Sie andere Verfahren

```vb
# Stoppen Sie die Ernte namentlich und verlassen Sie andere Verfahren
#
# Fordert einen Notstopp für die Prozedur Basic an. Wählt ohne Argumente das letzte laufende aus
# ein Vorgang, der noch nicht beendet ist. Mit Name werden alle Läufe mit diesem Namen gestoppt;
# Ein exakter Schlüssel der Form harvest.sc::Main wählt eine bestimmte Prozedur aus einer Datei aus. Ganz aufhören
# Alle Skripte haben einen separaten UO.TerminateAll().
#
# Unit: Der Befehl gibt keine Zahl zurück und wartet nicht auf den Abschluss des Arbeitsthreads. Sie sofort
# beantragt die Stornierung. Die Ausführung stoppt bei der nächsten Stornierungsprüfung; Pausen, Punkte
# Stopps und eingebaute Wartezeiten werden unterbrochen. Serveraktionen, die bereits vor dem Abbruch übermittelt wurden, sind nicht der Fall
# zurückrollen.

# Der einzige Parameter subrutineName erhält den Wert procedureName, also die Zeichenfolge Harvest.
# Alle gleichzeitig laufenden Prozeduren mit dem Namen Harvest erhalten einen Abbruch, auch von unterschiedlichen
# Dateien. Eine Prozedur mit einem anderen Namen, z. B. Heal, wird weiterhin ausgeführt.
# Print zeigt an, dass eine Abbruchanforderung gesendet wurde, und bestätigt nicht, dass alle Threads abgeschlossen wurden. Dieses hier
# der Dienst SUB muss gestartet werden können; wenn das Parallelverbot aktiviert ist
# Verfahren verwenden Sie dasselbe UO.Terminate("Harvest") direkt im Befehlsmakro.

SUB StopHarvest()
    VAR procedureName = 'Harvest'
    UO.Terminate(procedureName)
    UO.Print('Cancellation requested for Harvest')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der einzige Parameter subrutineName erhält den Wert procedureName, also die Zeichenfolge Harvest.
- Alle gleichzeitig laufenden Prozeduren mit dem Namen Harvest erhalten einen Abbruch, auch aus verschiedenen Dateien. Eine Prozedur mit einem anderen Namen, z. B. Heal, wird weiterhin ausgeführt.
- Print zeigt an, dass eine Abbruchanforderung gesendet wurde, und bestätigt nicht, dass alle Threads abgeschlossen wurden. Dieses Dienstprogramm SUB muss gestartet werden können; Wenn das Verbot paralleler Prozeduren aktiviert ist, verwenden Sie dasselbe UO.Terminate("Harvest") direkt im Befehlsmakro.

### Wählen Sie Main nur aus einer bestimmten Datei aus

```vb
# Wählen Sie Main nur aus einer bestimmten Datei aus
#
# Fordert einen Notstopp für die Prozedur Basic an. Wählt ohne Argumente das letzte laufende aus
# ein Vorgang, der noch nicht beendet ist. Mit Name werden alle Läufe mit diesem Namen gestoppt;
# Ein exakter Schlüssel der Form harvest.sc::Main wählt eine bestimmte Prozedur aus einer Datei aus. Ganz aufhören
# Alle Skripte haben einen separaten UO.TerminateAll().
#
# Unit: Der Befehl gibt keine Zahl zurück und wartet nicht auf den Abschluss des Arbeitsthreads. Sie sofort
# beantragt die Stornierung. Die Ausführung stoppt bei der nächsten Stornierungsprüfung; Pausen, Punkte
# Stopps und eingebaute Wartezeiten werden unterbrochen. Serveraktionen, die bereits vor dem Abbruch übermittelt wurden, sind nicht der Fall
# zurückrollen.

# Der Parameter subrutineName erhält den vollständigen Schlüssel harvest.sc::Main: Dateiname relativ zu Autoload,
# zwei Doppelpunkte und den Namen der Prozedur.
# Ersetzen Sie den Beispielschlüssel durch den genauen Schlüssel Ihrer Prozedur. Für die zweite gleichnamige Anzeige
# Das Verzeichnis kann das Suffix #2 enthalten.
# Dieser Schlüssel stimmt nicht mit heal.sc::Main überein: Die andere Datei wird weiterhin ausgeführt. Wenn der Schlüssel nicht gefunden wird,
# Es wird kein Zufallsverfahren ausgewählt.

SUB StopOneFile()
    VAR procedureKey = 'harvest.sc::Main'
    UO.Terminate(procedureKey)
    UO.Print('Cancellation requested: ' + procedureKey)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Parameter subrutineName erhält den vollständigen Schlüssel harvest.sc::Main: den Dateinamen relativ zu Autoload, zwei Doppelpunkte und den Prozedurnamen.
- Ersetzen Sie den Beispielschlüssel durch den genauen Schlüssel Ihrer Prozedur. Für die zweite gleichnamige Anzeige kann das Verzeichnis das Suffix #2 enthalten.
- Dieser Schlüssel stimmt nicht mit heal.sc::Main überein: Die andere Datei wird weiterhin ausgeführt. Wird der Schlüssel nicht gefunden, wird kein Zufallsverfahren ausgewählt.

### Kompatible Konsolenform über Exec

```vb
# Kompatible Konsolenform über Exec
#
# Fordert einen Notstopp für die Prozedur Basic an. Wählt ohne Argumente das letzte laufende aus
# ein Vorgang, der noch nicht beendet ist. Mit Name werden alle Läufe mit diesem Namen gestoppt;
# Ein exakter Schlüssel der Form harvest.sc::Main wählt eine bestimmte Prozedur aus einer Datei aus. Ganz aufhören
# Alle Skripte haben einen separaten UO.TerminateAll().
#
# Unit: Der Befehl gibt keine Zahl zurück und wartet nicht auf den Abschluss des Arbeitsthreads. Sie sofort
# beantragt die Stornierung. Die Ausführung stoppt bei der nächsten Stornierungsprüfung; Pausen, Punkte
# Stopps und eingebaute Wartezeiten werden unterbrochen. Serveraktionen, die bereits vor dem Abbruch übermittelt wurden, sind nicht der Fall
# zurückrollen.

# UO.Exec empfängt einen String-Parameter command. In der Zeile terminate steht ein Befehl und Harvest
# – sein einziges Argument mit dem Namen der Prozedur.
# Dies ist die gleiche Stoppanforderung wie UO.Terminate("Harvest"). Im Spielchat mit Standard
# Das Präfix ist ,terminate Harvest.
# Fügen Sie nicht den Dateinamen anstelle des Prozedurnamens ohne das ::; hinzu. Separator. für eine präzise Auswahl
# Verwenden Sie die Form des vorherigen Beispiels.

SUB StopGathering()
    VAR command = 'terminate Harvest'
    UO.Exec(command)
    UO.Print('Stop command sent')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- UO.Exec empfängt einen String-Parameter command. In der Zeile terminate befindet sich ein Befehl und Harvest ist das einzige Argument mit dem Namen der Prozedur.
- Dies ist die gleiche Stoppanforderung wie UO.Terminate("Harvest"). Im Spielchat lautet das Standardpräfix terminate Harvest.
- Fügen Sie nicht den Dateinamen anstelle des Prozedurnamens ohne das ::; hinzu. Separator. Zur genauen Auswahl verwenden Sie die Form des vorherigen Beispiels.

---

[ru](API-UO-Terminate) · [en](API-UO-Terminate-en) · [uk](API-UO-Terminate-uk) · [de](API-UO-Terminate-de) · [fr](API-UO-Terminate-fr) · [it](API-UO-Terminate-it) · [es](API-UO-Terminate-es) · [zh-tw](API-UO-Terminate-zh-tw) · [ja](API-UO-Terminate-ja) · [ko](API-UO-Terminate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
