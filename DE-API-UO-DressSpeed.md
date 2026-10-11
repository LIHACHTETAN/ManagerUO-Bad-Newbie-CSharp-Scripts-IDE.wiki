[Українська](API-UO-DressSpeed) · [Русский](RU-API-UO-DressSpeed) · [English](EN-API-UO-DressSpeed) · [Deutsch](DE-API-UO-DressSpeed) · [Français](FR-API-UO-DressSpeed) · [Italiano](IT-API-UO-DressSpeed) · [Español](ES-API-UO-DressSpeed) · [繁體中文](ZH-TW-API-UO-DressSpeed) · [日本語](JA-API-UO-DressSpeed) · [한국어](KO-API-UO-DressSpeed)

# UO.DressSpeed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? arg0);
```

Liest oder setzt die Pause zwischen An-/Ausziehvorgängen in der aktuellen Laufzeit. Hilft zu vermeiden, dass eine Reihe von Aktionen für Serverregeln zu schnell gesendet werden.

## Parameter

- `value` – Optionale Millisekunden. Ohne Argument - Lesen; Mit Argument wird der Wert auf 10..10000 begrenzt. Der Anfangswert der Laufzeit kann 0 sein, wenn die Verzögerung noch nicht angegeben wurde; Mit diesem Befehl können Sie 0 nicht schreiben.

## Rückgabewert

Kein Argument: int, aktuelle Millisekunden. Mit Argument: null gibt es keinen Rückgabewert; Lesen Sie dann UO.DressSpeed() separat. Das ist nicht bool.

## Verhalten

- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- [UO.EquipItems](DE-API-UO-EquipItems) · [UO.UnequipItems](DE-API-UO-UnequipItems) · [UO.DressSpeed](DE-API-UO-DressSpeed) · [UO.DropDelay](DE-API-UO-DropDelay) · [UO.ObjAtLayerEx](DE-API-UO-ObjAtLayerEx)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. DressSpeed – 1 – direktes Skript

**Parameter und Ablauf:**

- Lesen Sie die aktuelle Pause und wählen Sie das Minimum für den nächsten Satz aus. 0 bedeutet eine Verzögerung, die noch nicht angegeben wurde.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. DressSpeed — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Stellen Sie 350 ms ein und überprüfen Sie den gespeicherten Wert separat. Sie können das Ergebnis eines Setters nicht einer Variablen zuweisen: Setter gibt Einheit zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

### 3. DressSpeed – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ConfigureDressDelay übernimmt die Skripteinstellung. 15000 ist auf 10000 ms begrenzt; Der Assistent gibt die tatsächlich eingesparten Millisekunden zurück.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```
