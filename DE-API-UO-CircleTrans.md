[Українська](API-UO-CircleTrans) · [Русский](RU-API-UO-CircleTrans) · [English](EN-API-UO-CircleTrans) · [Deutsch](DE-API-UO-CircleTrans) · [Français](FR-API-UO-CircleTrans) · [Italiano](IT-API-UO-CircleTrans) · [Español](ES-API-UO-CircleTrans) · [繁體中文](ZH-TW-API-UO-CircleTrans) · [日本語](JA-API-UO-CircleTrans) · [한국어](KO-API-UO-CircleTrans)

# UO.CircleTrans

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.

## Parameter

- `enabled` - int: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Ohne Argument ist die Einstellung schreibgeschützt.

## Rückgabewert

Ohne Argument int 1/0; Das Formular mit einem Argument gibt null zurück.

## Verhalten

- Das Lesen ohne Profil ergibt 0. Ein Eintrag ohne Profil gibt einen Fehler aus; Wenn ein Profil vorhanden ist, ändert sich UseCircleOfTransparency und speichert das Profil. Dies ist eine visuelle Anpassung des Clients.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Das Lesen verändert das Profil nicht.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

### 2. Transparenz aktivieren – Skriptfunktion

**Parameter und Ablauf:**

- Bei der Aufnahme bleibt der Transparenzkreis eingeschaltet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

### 3. Vorherigen Wert wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- Das gespeicherte Flag wird nach einer vorübergehenden Änderung der Einstellung wiederhergestellt.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```
