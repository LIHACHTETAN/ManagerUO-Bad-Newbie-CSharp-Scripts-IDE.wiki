[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.CastAbility(object? arg0);
```

Schaltet die aktuell ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes Aufrufen einer bereits ausgewählten Fähigkeit wird diese deaktiviert.

## Parameter

- `abilityName` – Fähigkeitsname oder Zahlenfolge, aufgelöst durch ResolveClassicUOAbilityId; der unbekannte Wert ergibt 0.
- `abilityId` – int von 1 bis Verzeichnislänge AbilityData.Abilities; Die Fähigkeit muss mit der primären oder sekundären Fähigkeit des aktuellen Charakters übereinstimmen.

## Rückgabewert

int 1 – der Client hat die aktuelle primäre/sekundäre Fähigkeit aufgerufen; 0 – kein Charakter, unbekannt ID oder die Fähigkeit passt nicht zur aktuellen Waffe.

## Verhalten

- 1 beschreibt die Annahme einer Client-Anfrage und nicht einen erfolgreichen Treffer oder eine Abschreibung von Ressourcen durch den Server. ID, das nicht die aktuelle primäre/sekundäre Fähigkeit ist, gibt 0 zurück, selbst wenn es sich im Verzeichnis befindet.
- GameActions.UsePrimaryAbility/UseSecondaryAbility Überprüfen Sie das 0x80-Bit. Wenn das Bit deaktiviert ist, deaktivieren Sie die andere Option und senden Sie die ausgewählte Fähigkeit. Wenn die Funktion bereits aktiviert ist, senden Sie zum Deaktivieren ID 0. Dann wird das Bit umgeschaltet. Die Rückgabe von 1 bestätigt den Anruf an diesen Client-Zweig, einschließlich des Herunterfahrens.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Fähigkeitsname auflösen – Direktes Skript

**Parameter und Ablauf:**

- Die Verfügbarkeit im Katalog ist unabhängig vom Waffen-Matching.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Call by Name – Skriptfunktion

**Parameter und Ablauf:**

- Der Name wird zu ID aufgelöst und mit der aktuellen Waffe verglichen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Ungültige ID – Skriptklasse

**Parameter und Ablauf:**

- Null liegt außerhalb des Verzeichnisses und gibt ohne Aktivierung 0 zurück.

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
