[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.

## Parameter

- `SpellName` - string mit dem Namen des Zauberspruchs, einschließlich Unterstrich anstelle eines Leerzeichens, oder einer Zahl ID für Brücke.Cast.
- `ObjID` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

## Rückgabewert

int/boolean result 1 – der Client hat die Cast-Anfrage akzeptiert; 0 – Anfrage abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.

## Verhalten

- Die Zeichenfolgenform geht durch CastAtTarget; Die numerische Form setzt WaitTargetObject, dann Bridge.Cast. Wenn Cast fehlschlägt, wird das ausstehende Ziel abgebrochen. Bei der Annahme wird ticksSpell aktualisiert.
- Bridge lehnt nicht positives spellId, keine Verbindung und totes Zeichen ab. Der Timer markiert das Senden, nicht das Ende des Wurfs; Das Ergebnis der Auswirkung auf das Objekt hängt vom Server ab.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Gönnen Sie sich etwas – direktes Drehbuch

**Parameter und Ablauf:**

- Heal macht self zum Ziel des nächsten Server-Cursors.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2. Numerisch ID – Skriptfunktion

**Parameter und Ablauf:**

- Die numerische Form übergibt ID 4 an den Client; 1 bedeutet das Senden einer Anfrage.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Überprüfen Sie das ausgewählte Objekt – Skriptklasse

**Parameter und Ablauf:**

- Eine lokale Existenzprüfung hilft, die Verwendung des fehlenden lasttarget zu vermeiden.

## Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
