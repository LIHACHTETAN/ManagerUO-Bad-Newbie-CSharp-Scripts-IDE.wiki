[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetActiveAbility();
```

Liest den Namen der aktivierten Kampffähigkeit Ihres Charakters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

string ist der englische Name der aktivierten Fähigkeit, zum Beispiel Armor Ignore. Zeichenfolge „0“, wenn keine Fähigkeit aktiviert ist oder ein Charakter fehlt. Dies ist weder eine int 0 noch eine ID-Fähigkeit, noch ist es eine Bestätigung eines erfolgreichen Treffers.

## Verhalten

- Die PrimaryAbility/SecondaryAbility Flags des aktuellen Zeichens werden gelesen. Wenn beide aktiv sind, wird die primäre Fähigkeit gewählt. Das Aktivitätskennzeichen wird von der Nummer entfernt, bevor der Name gesucht wird.
- Daten werden lokal gelesen; Der Getter selbst aktiviert die Fähigkeit nicht und verbraucht kein Mana. Nach dem Angriff kann der Server die Aktivierung entfernen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Aktive Fähigkeit zeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente; Der Charakter des aktuellen Clients wird gelesen.
- Erfolgt keine Aktivierung, wird die Zeichenfolge 0 gedruckt.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Aktivieren Sie eine Primärfähigkeit nur, wenn keine aktive Fähigkeit vorhanden ist – Skriptfunktion

**Parameter und Ablauf:**

- Der Vergleich erfolgt mit der Zeichenfolge 0. UsePrimaryAbility wird separat aufgerufen.
- Dies ist eine Aktivierungsanfrage, kein Beweis für einen erfolgreichen Strike. Die Verfügbarkeit hängt von den Waffen und den Serverregeln ab.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Konvertieren Sie den Namen in ID-Fähigkeiten – Skriptklasse

**Parameter und Ablauf:**

- GetAbilityID erhält den vom Getter zurückgegebenen Namen.
- Die ID-Fähigkeit ist nicht die serial-Waffe oder der Charakter. Zunächst wird das Fehlen einer aktiven Fähigkeit ausgeschlossen.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
