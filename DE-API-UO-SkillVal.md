[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Liest den Legacy-Wert einer Fertigkeit oder ihren Modus/Wachstum.

## Parameter

- `variant` – Optionaler int: 0 – effektiver Wert (Standard), 1 – Basiswert, 2 – Erhöhung des Basiswerts ab dem ersten Lesen dieses Skills zur Laufzeit, 3 – Blockierungsmodus.
- `skillName` – Name aus dem Laufzeitwörterbuch skillNameToSkillId, zum Beispiel „Mining“. Die Groß-/Kleinschreibung ist nicht wichtig, aber Leerzeichen werden nicht gekürzt und _ wird nicht ersetzt. Der numerische Text in dieser Legacy-Funktion ist kein Index; Unbekannter Name zeigt eine Meldung an und gibt 0 aus.
- `skill` – Name aus dem Laufzeitwörterbuch skillNameToSkillId, zum Beispiel „Mining“. Die Groß-/Kleinschreibung ist nicht wichtig, aber Leerzeichen werden nicht gekürzt und _ wird nicht ersetzt. Der numerische Text in dieser Legacy-Funktion ist kein Index; Unbekannter Name zeigt eine Meldung an und gibt 0 aus.

## Rückgabewert

int: Optionen 0/1/2 – Zehntel Fertigkeitspunkte (951 = 95.1); Option 3 - Modus 0/1/2 oder -1, wenn kein Spieler/Fähigkeit vorhanden ist. Unbekannter Name/Variante ergibt 0. Option 2 kann negativ sein, wenn base niedriger ist als die gespeicherte Basislaufzeit, auch wenn kein Player und base=0 vorhanden sind. Das ist nicht bool.

## Verhalten

- Vor der Auswahl der Variante wird SkillBaseVal genommen und, wenn die Fertigkeit zum ersten Mal gelesen wird, wird die Grundlinie gespeichert. Daher legt bereits das Lesen von Variante=0/1/3 den Ausgangspunkt für zukünftiges Wachstum von Variante=2 fest.
- Eine falsche Variante zeigt eine Meldung an und gibt 0 aus, aber die Grundlinie wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit double-Brillen gemessen und haben eine andere Skala.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Legacy-Wert einer Fertigkeit oder ihren Modus/Wachstum.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Vor der Auswahl der Variante wird SkillBaseVal genommen und, wenn die Fertigkeit zum ersten Mal gelesen wird, wird die Grundlinie gespeichert. Daher legt bereits das Lesen von Variante=0/1/3 den Ausgangspunkt für zukünftiges Wachstum von Variante=2 fest.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Eine falsche Variante zeigt eine Meldung an und gibt 0 aus, aber die Grundlinie wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit double-Brillen gemessen und haben eine andere Skala.

## Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
