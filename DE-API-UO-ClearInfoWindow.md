[Українська](API-UO-ClearInfoWindow) · [Русский](RU-API-UO-ClearInfoWindow) · [English](EN-API-UO-ClearInfoWindow) · [Deutsch](DE-API-UO-ClearInfoWindow) · [Français](FR-API-UO-ClearInfoWindow) · [Italiano](IT-API-UO-ClearInfoWindow) · [Español](ES-API-UO-ClearInfoWindow) · [繁體中文](ZH-TW-API-UO-ClearInfoWindow) · [日本語](JA-API-UO-ClearInfoWindow) · [한국어](KO-API-UO-ClearInfoWindow)

# UO.ClearInfoWindow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearInfoWindow();
```

Löscht die Zeilen des Client-Textfensters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- TextClear löscht den Puffer; Wenn das Fenster geöffnet war, wird es mit leerem Inhalt aktualisiert. Das Fenster schließt sich nicht unbedingt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Löscht die Zeilen des Client-Textfensters.

```csharp
UO.ClearInfoWindow();
```

### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Löschen Sie eine zuvor hinzugefügte Textfensterzeile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```
