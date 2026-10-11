[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## Parameter

- `subrutineName` – Optionale Zeichenfolge: Name der laufenden Prozedur, zum Beispiel Harvest; oder der genaue Schlüssel aus dem Verzeichnis, zum Beispiel Harvest.csx::Main. Der Fall ist nicht wichtig. „Alle“ bedeutet „Alle stoppen“ und entspricht UO.TerminateAll(). Eine leere Zeichenfolge, wie kein Argument, wählt die zuletzt laufende Prozedur aus. Ein unbekannter, nicht leerer Name stoppt nichts.

## Rückgabewert

void: Der Befehl gibt keine Zahl zurück und wartet nicht auf die Beendigung des Arbeitsthreads. Sie beantragt umgehend eine Stornierung. Die Ausführung stoppt bei der nächsten Stornierungsprüfung; Pausen, Haltepunkte und integrierte Wartezeiten werden unterbrochen. Serveraktionen, die bereits vor dem Abbruch ausgelöst wurden, werden nicht rückgängig gemacht.

## Verhalten

- UO.Terminate() wählt Prozeduren nach Ausführungsreihenfolge und nicht nach Name, Editorzeile, Zeitpunkt der letzten Aktion oder Anzeigereihenfolge aus. Ein angehaltener Vorgang gilt ebenfalls als ausgeführt.
- Das zu diesem Lauf gehörende lokale Ziel wird gelöscht und die verbleibende automatische Route wird abgebrochen. Die Bewegungsunterdrückung wird im Spielthread durchgeführt. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, wird sie vom Vorbesitzer nicht gestoppt. An den Server gesendete Schritte werden nicht zurückgerufen.
- Der Befehl bleibt verfügbar, wenn die Einstellung für einen gleichzeitigen Start aktiviert ist. Eine abgebrochene Prozedur gibt erst dann Speicherplatz frei, nachdem ihr Arbeitsthread gelöscht wurde. Zuvor wird der Neustart übersprungen.
- Das Stoppen nach Namen storniert auch die entsprechenden ausstehenden Starts. Abgeschlossene Prozeduren werden nicht verändert. Der Kunde meldet das Fehlen eines geeigneten Starts im Status. Ein hängengebliebener Aufruf eines nativen Plugins eines Drittanbieters, das den Abbruch nicht unterstützt, kann nicht sicher unterbrochen werden, indem der Thread gewaltsam beendet wird.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Hören Sie auf, nach Namen zu sammeln und andere Verfahren zu verlassen – direktes Skript

**Parameter und Ablauf:**

- Der einzelne Parameter subrutineName erhält den Wert procedureName, der der String Harvest ist.
- Alle gleichzeitig laufenden Prozeduren mit dem Namen Harvest werden abgebrochen, auch aus verschiedenen Dateien. Eine Prozedur mit einem anderen Namen, z. B. Heal, wird weiterhin ausgeführt.
- Print zeigt an, dass eine Abbruchanfrage gesendet wurde, und bestätigt nicht den Abschluss aller Threads. Diese Dienstprogrammmethode muss ausgeführt werden können. Wenn das Verbot paralleler Prozeduren aktiviert ist, verwenden Sie dasselbe UO.Terminate("Harvest") direkt im Befehlsmakro.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. Wählen Sie Main nur aus einer bestimmten Datei aus – Skriptfunktion

**Parameter und Ablauf:**

- Der Parameter subrutineName erhält den vollständigen Schlüssel Harvest.csx::Main: den Dateinamen relativ zu Autoload, zwei Doppelpunkte und den Namen der Prozedur.
- Ersetzen Sie den Beispielschlüssel durch den genauen Schlüssel Ihrer Prozedur. Für die zweite gleichnamige Anzeige kann das Verzeichnis den Zusatz #2 enthalten.
- Dieser Schlüssel stimmt nicht mit heal.csx::Main überein: Die andere Datei wird weiterhin ausgeführt. Wird der Schlüssel nicht gefunden, wird kein Zufallsverfahren ausgewählt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Kompatibles Konsolenformular über Exec – Skriptklasse

**Parameter und Ablauf:**

- UO.Exec empfängt einen String-Befehlsparameter. Innerhalb der Zeile ist „terminate“ ein Befehl und „Harvest“ das einzige Argument mit dem Namen der Prozedur.
- Dies ist die gleiche Stoppanforderung wie UO.Terminate("Harvest"). Im Spielchat lautet das Standardpräfix „Ernte beenden“.
- Fügen Sie nicht den Dateinamen anstelle des Prozedurnamens ohne das ::; hinzu. Separator. Zur genauen Auswahl verwenden Sie die Form des vorherigen Beispiels.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. Stoppen Sie die letzte Ausführung, wenn der Zustand niedrig ist – direktes Skript

**Parameter und Ablauf:**

- Das Formular ohne Argumente wählt das zuletzt laufende Skript aus, einschließlich des angehaltenen. Dabei handelt es sich um eine beispielhafte Politik und nicht um eine zwingende Reaktion auf einen schlechten Gesundheitszustand; Vor der Stornierungsanfrage wird eine Meldung angezeigt.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
