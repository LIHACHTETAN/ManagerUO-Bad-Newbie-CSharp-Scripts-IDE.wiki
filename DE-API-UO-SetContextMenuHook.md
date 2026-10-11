[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registriert eine einmalige Auswahl eines Kontextmenüelements.

## Parameter

- `MenuID` – Seriennummer des Menüobjekts, reduziert auf uint; 0 passt zu jedem serial. Das ist kein Serverfehler ID.
- `EntryNumber` — Nullpunktindex; Ein negativer Wert deaktiviert den ausstehenden Kontext-Hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge übergibt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert ist. Der ProcessMenuHooks-Handler wartet auf ein vorhandenes passendes Kontextmenü.
- Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem Setter nicht angefordert: Verwenden Sie nur RequestContextMenu. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Registriert eine einmalige Auswahl eines Kontextmenüelements.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge übergibt Daten an _manager.SetContextMenuHook, wo _contextMenuSerial/_contextMenuEntry gespeichert ist. Der ProcessMenuHooks-Handler wartet auf ein vorhandenes passendes Kontextmenü.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wenn SelectYokoItem erfolgreich ist, werden die Felder auf 0/-1 gelöscht. Das Menü wird von diesem Setter nicht angefordert: Verwenden Sie nur RequestContextMenu. Der Aufruf selbst blockiert oder bestätigt die Serveraktion nicht.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
