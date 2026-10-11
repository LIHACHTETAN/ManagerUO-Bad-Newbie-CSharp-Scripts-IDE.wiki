[Українська](API-UO-GetContextMenu) · [Русский](RU-API-UO-GetContextMenu) · [English](EN-API-UO-GetContextMenu) · [Deutsch](DE-API-UO-GetContextMenu) · [Français](FR-API-UO-GetContextMenu) · [Italiano](IT-API-UO-GetContextMenu) · [Español](ES-API-UO-GetContextMenu) · [繁體中文](ZH-TW-API-UO-GetContextMenu) · [日本語](JA-API-UO-GetContextMenu) · [한국어](KO-API-UO-GetContextMenu)

# UO.GetContextMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetContextMenu();
```

Liest die Elementzeichenfolgen des aktuellen Kontextmenümodells.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array von Strings aus ServerMenus.Context.GetYokoItems(); Wenn kein Modell vorhanden ist, ein leeres Array.

## Verhalten

- Sendet kein RequestContextMenu und wartet nicht auf eine Serverantwort. Um ein neues Menü zu erhalten, fordern Sie es zunächst separat an und warten Sie, bis das Modell angezeigt wird. ClearContextMenu löscht das Modell nach dem Lesen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Aktuelles Menü lesen – Direktskript

**Parameter und Ablauf:**

- Das vorhandene Modell wird gelesen.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Anfordern und später lesen – Skriptfunktion

**Parameter und Ablauf:**

- 500 ms – Beispielpause, keine Garantie für eine Serverantwort; Ein leeres Array ist akzeptabel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Snapshot vor der Bereinigung – Skriptklasse

**Parameter und Ablauf:**

- Das gespeicherte Array verschwindet nach dem Löschen des Menümodells nicht.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
