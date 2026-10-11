[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripte. Die Form mit zwei Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den Cursor aus.

## Parameter

- `name` ist ein nicht leerer Name, unter dem das Objekt zur Laufzeit verfügbar ist.
- `objectRawId` - serial oder ein bereits gespeicherter Objektname. Die Ein-Argument-Überladung akzeptiert diesen Parameter nicht, sondern fordert stattdessen die Auswahl eines Objekts an.

## Rückgabewert

`void`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens lesen. Der Anruf gibt nicht serial zurück.

## Verhalten

- Bei zwei Argumenten löst die Laufzeit `objectRawId` auf und speichert serial unter `name`. Mit einem Argument fordert der Client eine Objektauswahl an: Das Element oder mobile wird ausgewählt, nicht jedoch die Kartenzelle. Vor der Auswahl wird die vorherige Bindung mit demselben Namen gelöscht; Durch Abbrechen/Verlieren des Cursors wird dieser nicht wiederhergestellt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Speichern Sie serial eines bekannten Artikels unter einem passenden Namen. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie serial eines bekannten Artikels unter einem passenden Namen.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. Fordern Sie die Auswahl eines Elements an oder mobile mit dem Cursor und nennen Sie es Ziel. - Skriptfunktion

**Parameter und Ablauf:**

- Fordern Sie die Auswahl eines Elements an oder mobile mit dem Cursor und nennen Sie es Ziel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt. - Skriptklasse

**Parameter und Ablauf:**

- Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
