[Українська](API-UO-FindFullQuantity) · [Русский](RU-API-UO-FindFullQuantity) · [English](EN-API-UO-FindFullQuantity) · [Deutsch](DE-API-UO-FindFullQuantity) · [Français](FR-API-UO-FindFullQuantity) · [Italiano](IT-API-UO-FindFullQuantity) · [Español](ES-API-UO-FindFullQuantity) · [繁體中文](ZH-TW-API-UO-FindFullQuantity) · [日本語](JA-API-UO-FindFullQuantity) · [한국어](KO-API-UO-FindFullQuantity)

# UO.FindFullQuantity

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.FindFullQuantity();
```

Liest die Gesamtzahl der Einheiten im letzten Such-Snapshot.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes gefundene Zeichen fügt 1 hinzu. 0 keine Übereinstimmungen. Zwei Stapel von 50 ergeben 100 und FindCount ergeben 2. Dabei handelt es sich um eine Momentaufnahme zum Zeitpunkt der Suche, nicht um eine ständig aktualisierte Menge.

## Verhalten

- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Gold-Suchergebnisse messen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED – Gold; color=-1 – beliebig hue; backpack – nur der direkte Inhalt des Rucksacks in dieser Form FindType.
- int – Summe max(1, Menge) der gefundenen Elemente; Jedes gefundene Zeichen fügt 1 hinzu. 0 keine Übereinstimmungen. Zwei Stapel von 50 ergeben 100 und FindCount ergeben 2. Dabei handelt es sich um eine Momentaufnahme zum Zeitpunkt der Suche, nicht um eine ständig aktualisierte Menge.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

### 2. Artikel und Einheiten vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Alle vier Lesevorgänge gehören zu einer Suche, bis dazwischen eine weitere Suche aufgerufen wird.
- Zum Beispiel zwei Stapel von 50: Artikel=2, Erster Stapel=50, Alle Einheiten=100; Zuerst enthält ID das eindeutige ID eines Stapels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Ergebnis bis zur nächsten Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Das erste type ist Gold, das zweite 0x0F7A ist ein separater Reagenztyp. Das neue Team verändert die Gesamtaufnahme.
- Gespeichert bleibt die Nummer aus der ersten Suche. Der zweite Messwert gilt für das Reagenz, auch wenn keine Übereinstimmung vorliegt.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```
