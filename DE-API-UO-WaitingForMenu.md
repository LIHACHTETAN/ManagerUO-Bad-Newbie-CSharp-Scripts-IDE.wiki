[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.

## Parameter

- `delay` – int-Timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `delayValue` – int-Timeout in Millisekunden, negativ wird zu 0. Auch bei 0 wird eine Prüfung durchgeführt.
- `menuCount` – Optionale Anzahl von Auftritten, mindestens 1; Der Standardwert ist 1. Dies ist nicht die Anzahl der Menüpunkte.
- `menuCountValue` – Optionale Anzahl von Auftritten, mindestens 1; Der Standardwert ist 1. Dies ist nicht die Anzahl der Menüpunkte.
- `blockMenu` – Eine optionale Zahl ungleich Null schließt das Menü, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `blockMenuValue` – Eine optionale Zahl ungleich Null schließt das Menü, wenn die Bedingung erfüllt ist; 0 verlässt ihn.
- `menuName` – Optionaler genauer Titel, Groß- und Kleinschreibung beachten; leer erlaubt jedem.
- `menuNameValue` – Optionaler genauer Titel, Groß- und Kleinschreibung beachten; leer erlaubt jedem.
- `skillOrSerial` – Optionales letztes Argument: TriggerWaitAction kann zuerst die Fertigkeit mit dem Namen oder das Objekt mit dem Namen serial verwenden. Standardmäßig ist 0 keine Aktion.

## Rückgabewert

Numerisches Flag int: 1 – mindestens menuCount verschiedene Vorkommen werden bemerkt und das letzte hat den gewünschten Titel; 0 – Zeitüberschreitung. Das vorhandene Menü kann sofort gezählt werden.

## Verhalten

- Nach TriggerWaitAction steht GetLastMenuIdentity; Die neue Identität erhöht den Zähler. Eine leere Identität setzt den Speicher der vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.
- Die Zählgrenze wird nur mit einer neuen Identität überprüft. Wenn und übereinstimmt, schließt blockMenu das Menü. Zwischen den Prüfungen UO.Wait bis 25 ms; Der Header wird anhand der Ordinalzahl überprüft, nicht anhand der Teilzeichenfolge.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Die erforderliche Anzahl an Servermenüauftritten ist begrenzt.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Nach TriggerWaitAction steht GetLastMenuIdentity; Die neue Identität erhöht den Zähler. Eine leere Identität setzt den Speicher der vorherigen zurück, sodass dasselbe Menü nach dem Schließen/Neuöffnen erneut gezählt werden kann.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Zählgrenze wird nur mit einer neuen Identität überprüft. Wenn und übereinstimmt, schließt blockMenu das Menü. Zwischen den Prüfungen UO.Wait bis 25 ms; Der Header wird anhand der Ordinalzahl überprüft, nicht anhand der Teilzeichenfolge.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
