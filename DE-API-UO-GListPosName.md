[Українська](API-UO-GListPosName) · [Русский](RU-API-UO-GListPosName) · [English](EN-API-UO-GListPosName) · [Deutsch](DE-API-UO-GListPosName) · [Français](FR-API-UO-GListPosName) · [Italiano](IT-API-UO-GListPosName) · [Español](ES-API-UO-GListPosName) · [繁體中文](ZH-TW-API-UO-GListPosName) · [日本語](JA-API-UO-GListPosName) · [한국어](KO-API-UO-GListPosName)

# UO.GListPosName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GListPosName(object? arg0);
```

Liest den Datensatznamen anhand seiner Position, um die Regeln aufzuzählen.

## Parameter

- `index` - int: Index von 0 bis GListSize()-1 einschließlich. Es handelt sich nicht um serial, graphic oder die Anzahl der Einheiten im Stapel.

## Rückgabewert

string ist der Name in der zuletzt aufgezeichneten Form des Registers. Ungültiger Index gibt „“ zurück; ein leerer Schlüssel gibt auch „“ zurück.

## Verhalten

- Die Liste gehört zur Laufzeitinstanz. Andere Skriptausführungen haben ihre eigenen Listen. GList ist kein gemeinsam genutzter profilübergreifender Speicher. Diese Befehle schreiben keine Datei und geben keinen gespeicherten Profilstatus ein. Die neue Laufzeit erhält eine leere Liste. Es ist auch keine var/Variablendeklaration und nicht UO.SetGlobal.
- Der neue Name wird am Ende hinzugefügt. Durch die Wiederholung eines Namens, bei dem die Groß-/Kleinschreibung nicht beachtet wird, werden Bedeutung und Schreibweise des Namens an der ursprünglichen Stelle ersetzt. Beim Lesen wird nichts gelöscht. Wenn Sie stabile Indizes benötigen, können Sie während einer Suche keine Datensätze löschen oder hinzufügen.
- Die Vorgänge sind lokal: keine Pakete, keine Objektsuche, keine Latenz. Set/Get sucht nacheinander nach dem Namen; Für größere Mengen verwenden Sie Dictionary. Es gibt keinen separaten Befehl zum Löschen eines Schlüssels in dieser Familie; Clear löscht alle Einträge.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. GListPosName – 1 – direktes Skript

**Parameter und Ablauf:**

- Der Index 0 bedeutet die erste Regel. Vor dem Lesen wird überprüft, ob die Liste nicht leer ist.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListPosName — 2 — Skriptfunktion

**Parameter und Ablauf:**

- HasEntry gibt „true“ für einen geschriebenen Nullzähler und „false“ für einen fehlenden Namen zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListPosName – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Durch Wiederholen von BANDAGE ändert sich die Schreibweise des Namens an der ersten Position; Gold bleibt Zweiter.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
