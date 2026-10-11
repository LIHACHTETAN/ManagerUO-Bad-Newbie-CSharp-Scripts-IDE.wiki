[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Analysiert eine numerische Maske von Kachelflags in ein Array von Aufzählungsnamen TileFlag.

## Parameter

- `Group` – int: nur 1 oder 2 ermöglichen die Konvertierung; Jeder andere Wert führt zu einem leeren Array.
- `Value` – Eine Maske, die Arg in ein vorzeichenbehaftetes 32-Bit int umwandelt, dann führt die Brücke zu ulong. Für Flags mit hohem 64-Bit behält diese Form nicht die vollständige Maske bei.

## Rückgabewert

Array von Zeichenfolgen mit dem Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden sind. Die Maske 0 erzeugt ein leeres Array.

## Verhalten

- Die Gruppen 1 und 2 verwenden dieselbe Enum.GetValues<TileFlag> und nicht unterschiedliche Verzeichnisse. Dies ist eine lokale Maskentransformation; Kacheldaten werden nicht angefordert.
- Die API-Registrierung verwendet object?, aber der Arg(1)-Dispatcher sendet int. Das negative int-Zeichen wird erweitert, wenn es in ulong umgewandelt wird. GetTileFlags gibt außerdem nur die niedrigen 32-Bits mit Vorzeichen zurück. int: Dieses kompatible Paar stellt nicht den vollständigen 64-Bit-Kacheldatenvertrag bereit.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Nullmaske – direktes Skript

**Parameter und Ablauf:**

- In der Maske 0 ist kein Flag ungleich Null vorhanden.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Low-Bit-Maske – Skriptfunktion

**Parameter und Ablauf:**

- Das Array enthält die echten Namen TileFlag der ausgewählten Maske.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Ungültige Gruppe – Skriptklasse

**Parameter und Ablauf:**

- Gruppe 0 wird von diesem Befehl nicht akzeptiert und gibt ein leeres Array zurück.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
