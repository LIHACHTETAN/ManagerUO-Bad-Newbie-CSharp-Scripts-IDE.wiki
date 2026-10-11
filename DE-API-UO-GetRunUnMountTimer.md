[Українська](API-UO-GetRunUnMountTimer) · [Русский](RU-API-UO-GetRunUnMountTimer) · [English](EN-API-UO-GetRunUnMountTimer) · [Deutsch](DE-API-UO-GetRunUnMountTimer) · [Français](FR-API-UO-GetRunUnMountTimer) · [Italiano](IT-API-UO-GetRunUnMountTimer) · [Español](ES-API-UO-GetRunUnMountTimer) · [繁體中文](ZH-TW-API-UO-GetRunUnMountTimer) · [日本語](JA-API-UO-GetRunUnMountTimer) · [한국어](KO-API-UO-GetRunUnMountTimer)

# UO.GetRunUnMountTimer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetRunUnMountTimer();
```

Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int von 200 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 200. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

## Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetRunUnmountTimer() wird ohne Argumente aufgerufen. delayMs – Intervall des Laufens zu Fuß; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 200 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
