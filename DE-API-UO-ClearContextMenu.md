[Українська](API-UO-ClearContextMenu) · [Русский](RU-API-UO-ClearContextMenu) · [English](EN-API-UO-ClearContextMenu) · [Deutsch](DE-API-UO-ClearContextMenu) · [Français](FR-API-UO-ClearContextMenu) · [Italiano](IT-API-UO-ClearContextMenu) · [Español](ES-API-UO-ClearContextMenu) · [繁體中文](ZH-TW-API-UO-ClearContextMenu) · [日本語](JA-API-UO-ClearContextMenu) · [한국어](KO-API-UO-ClearContextMenu)

# UO.ClearContextMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearContextMenu();
```

Entfernt das aktuelle lokale Kontextmenümodell.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Ruft Dispose auf ServerMenus.Context auf, wenn ein Modell vorhanden ist; Nach der nächsten Anfrage erscheint möglicherweise ein neues Servermenü. Das ist nicht CloseMenu.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Entfernt das aktuelle lokale Kontextmenümodell.

```csharp
UO.ClearContextMenu();
```

### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Lokales Kontextmenü nach dem Lesen des Snapshots entfernen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var entries = UO.GetContextMenu();
    UO.ClearContextMenu();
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
        UO.ClearContextMenu();
        UO.ClearContextMenu();
        return null;
    }
}
```
