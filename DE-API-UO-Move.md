[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Move();
```

Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int 1 – Pathfinder ist aktiv oder Schritte verbleiben in der Charakteranimationswarteschlange; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist nicht die Anzahl der Schritte, das Ergebnis des Erreichens eines früheren Ziels oder ein Zeichen dafür, dass man die Maus hält.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Der Befehl liest nur den Status. Wenn das Ergebnis ungleich Null ist, wird der kompatible Timer TicksAnim aktualisiert. Per Maus/Tasten angeforderte Schritte werden auch gezählt, solange sie in der Warteschlange verbleiben.
- Um die automatische Route zu stoppen, verwenden Sie MoverStop. MoveOff steuert andere Tastaturschritte.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 0 beweist nicht, dass das Ziel erreicht wurde: Die Route hätte abgebrochen werden können.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2. Unbedingt auf Stopp warten – Skriptfunktion

**Parameter und Ablauf:**

- 100 wartet über 50 ms und legt den ungefähren Grenzwert von 5 Sekunden fest.
- Durch die Durchführung dieser Prüfung wird die Bewegung selbst nicht gestartet oder gestoppt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Aktive Route stoppen – Skriptklasse

**Parameter und Ablauf:**

- Move() prüft auf Aktivität, MoverStop() entfernt die Route.
- Bereits gesendete Pakete können weiterhin vom Server bestätigt werden.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
