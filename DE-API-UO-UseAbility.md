[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.UseAbility(object? arg0);
```

Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

## Parameter

- `abilityName` – Fähigkeitsname oder int ID 1..AbilityData.Abilities.Length. Namen werden normalisiert: Es werden nur Buchstaben/Zahlen in Großbuchstaben gespeichert und verglichen. Numerischer Text bedeutet ID.
- `abilityId` – Fähigkeitsname oder int ID 1..AbilityData.Abilities.Length. Namen werden normalisiert: Es werden nur Buchstaben/Zahlen in Großbuchstaben gespeichert und verglichen. Numerischer Text bedeutet ID.

## Rückgabewert

Numerisches Flag int: 1 – ID entspricht der primären/sekundären Fähigkeit des aktuellen Spielers und das entsprechende GameActions wird aufgerufen; 0 – kein Spieler, unbekannt ID/Name oder Fähigkeit gehört nicht zur aktuellen Waffe.

## Verhalten

- Die Zeichenfolgenform verwendet ResolveAbility; Numerisch sofort Brücke.UseAbility. Bridge maskiert 0x80 aus zwei aktuellen Fähigkeiten und passt ID und ruft dann UsePrimaryAbility oder UseSecondaryAbility auf.
- Dabei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer Manaausgabe oder einer Aktivierung durch den Server. Verfügbare ID werden gelesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.
- GameActions schaltet das Fähigkeitsauswahlbit 0x80 um. Eine bereits ausgewählte Fähigkeit sendet ID 0 und deaktiviert sie; andernfalls werden beide Auswahlbits gelöscht, der ausgewählte ID wird gesendet und dann wird sein Bit lokal gesetzt. Daher kann ein erneuter Aufruf die Fähigkeit deaktivieren. Eine lokale Änderung bedeutet keinen erfolgreichen Treffer oder eine Serverbestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Zeichenfolgenform verwendet ResolveAbility; Numerisch sofort Brücke.UseAbility. Bridge maskiert 0x80 aus zwei aktuellen Fähigkeiten und passt ID und ruft dann UsePrimaryAbility oder UseSecondaryAbility auf.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dabei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer Manaausgabe oder einer Aktivierung durch den Server. Verfügbare ID werden gelesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
