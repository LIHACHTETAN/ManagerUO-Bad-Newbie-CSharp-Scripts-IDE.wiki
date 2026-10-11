[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetAbilityID(object? arg0);
```

Löst den Namen oder die Nummer einer Waffenfähigkeit im ID-Client-Verzeichnis auf.

## Parameter

- `abilityName` - string: Name AbilityData, Enum-Fähigkeitsname oder Dezimalzahl ID. Leerzeichen/Satzzeichen werden beim Namensvergleich entfernt und die Groß-/Kleinschreibung wird nicht beachtet.

## Rückgabewert

int 1..AbilityData.Abilities.Length – bekannte Fähigkeit; 0 ist ein unbekannter Name, eine leere normalisierte Zeichenfolge oder ein numerisches ID außerhalb des Verzeichnisses.

## Verhalten

- ResolveClassicUOAbilityId analysiert zuerst die Dezimalzahl int und vergleicht dann die normalisierten Verzeichnis- und Enum-Namen. Der Befehl aktiviert weder die Fähigkeit noch prüft er die Kompatibilität mit der aktuellen Waffe.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Namen auflösen – direktes Skript

**Parameter und Ablauf:**

- Die Zahl stellt den ID des Katalogs dar, nicht die Nutzung der Fähigkeit.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2. Zahlenzeichenfolge – Skriptfunktion

**Parameter und Ablauf:**

- Die Linie 1 durchquert den numerischen Pfad des Resolvers.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3. Unbekannter Name – Skriptklasse

**Parameter und Ablauf:**

- Ein fehlender Name gibt 0 zurück.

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```
