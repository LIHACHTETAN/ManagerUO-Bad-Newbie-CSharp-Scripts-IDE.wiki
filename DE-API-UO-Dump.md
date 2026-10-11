[Українська](API-UO-Dump) · [Русский](RU-API-UO-Dump) · [English](EN-API-UO-Dump) · [Deutsch](DE-API-UO-Dump) · [Français](FR-API-UO-Dump) · [Italiano](IT-API-UO-Dump) · [Español](ES-API-UO-Dump) · [繁體中文](ZH-TW-API-UO-Dump) · [日本語](JA-API-UO-Dump) · [한국어](KO-API-UO-Dump)

# UO.Dump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Druckt einen Diagnose-Snapshot eines dem Client bekannten Objekts.

## Parameter

- `object` – Optional serial/Link. Ohne Argument wird „bridge.LastTarget“ verwendet.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Die Nachricht enthält serial als 0xXXXXXXXX, Name, graphic/type, hue und X/Y/Z. Die Felder werden aus dem lokalen Modell gelesen; Ein fehlendes Objekt führt zu einem leeren Namen und Nullfeldern. Der Befehl fordert nicht die neuesten Servereigenschaften an.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Schnappschuss des letzten Ziels – direktes Skript

**Parameter und Ablauf:**

- Ein fehlendes Argument bedeutet LastTarget.

```csharp
UO.Dump();
```

### 2. Selbstaufnahme – Skriptfunktion

**Parameter und Ablauf:**

- Alle Felder sind spezifisch für Ihren eigenen Charakter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

### 3. Schnappschuss des geprüften Objekts – Skriptklasse

**Parameter und Ablauf:**

- Die Exists-Prüfung trennt ein fehlendes Modell von einem Objekt mit Nullfeldern.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
