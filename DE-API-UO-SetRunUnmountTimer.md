[Українська](API-UO-SetRunUnmountTimer) · [Русский](RU-API-UO-SetRunUnmountTimer) · [English](EN-API-UO-SetRunUnmountTimer) · [Deutsch](DE-API-UO-SetRunUnmountTimer) · [Français](FR-API-UO-SetRunUnmountTimer) · [Italiano](IT-API-UO-SetRunUnmountTimer) · [Español](ES-API-UO-SetRunUnmountTimer) · [繁體中文](ZH-TW-API-UO-SetRunUnmountTimer) · [日本語](JA-API-UO-SetRunUnmountTimer) · [한국어](KO-API-UO-SetRunUnmountTimer)

# UO.SetRunUnmountTimer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetRunUnmountTimer(object? arg0);
```

Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.

## Parameter

- `Value` – Erforderliche Ganzzahl in Millisekunden. Bereich 200..2000; Kleinere Werte, einschließlich 0 und negative, steigen auf 200, größere Werte sinken auf 2000.

## Rückgabewert

void – kein Wert. Rufen Sie auf einer separaten Leitung an. Um den angewendeten Abstand abzulesen, verwenden Sie UO.GetRunUnmountTimer(). Dies ist keine Bestätigung des Schritts durch den Server.

## Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Standardtempo wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Wert=200 – Millisekunden. Der Aufruf richtet die Folgebewegung ein, startet jedoch keine Route.

```csharp
UO.SetRunUnmountTimer(200);
```

### 2. Eine Bewegungsanforderung vorübergehend verlangsamen – Skriptfunktion

**Parameter und Ablauf:**

- Value=300 fügt 100 ms zum Standardintervall hinzu. Die Änderung gilt nur für das Laufen zu Fuß. Wählen Sie beispielsweise eine freie Richtung aus.
- UO.Step erhält Direction=2 und Running=true. Der Code 7 kann nur Abbiegen bedeuten; andere Codes sind nicht true/false. `finally` stellt die vorherige Einstellung bei normalem Herunterfahren oder Fehlerbehandlung wieder her.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie den Schutz vor zu niedrigem Wert – Skriptklasse

**Parameter und Ablauf:**

- Nachdem der angewendete Wert=1 gleich 200 ist. Das Beispiel verschiebt das Zeichen nicht und stellt den ursprünglichen Abstand wieder her.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```
