[Українська](API-UO-Count) · [Русский](RU-API-UO-Count) · [English](EN-API-UO-Count) · [Deutsch](DE-API-UO-Count) · [Français](FR-API-UO-Count) · [Italiano](IT-API-UO-Count) · [Español](ES-API-UO-Count) · [繁體中文](ZH-TW-API-UO-Count) · [日本語](JA-API-UO-Count) · [한국어](KO-API-UO-Count)

# UO.Count

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

## Parameter

- `type` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `ObjType` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.
- `Color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.
- `container` – In Count(type,Farbe,Container): my oder numerisch -1 – alle Gegenstände, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizit 0/"0", ground oder 1 – Gegenstände und Mobilgeräte am Boden. In CountEx bedeuten die Ziffern -1 und 0xFFFFFFFF auch Grund, aber das konkrete serial bedeutet nur direkten Inhalt. CountEx nimmt backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie das resultierende serial vor dem Aufruf: Eine explizite Null wählt den Boden und nicht den fehlenden Container aus.
- `Container` – In Count(type,Farbe,Container): my oder numerisch -1 – alle Gegenstände, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizit 0/"0", ground oder 1 – Gegenstände und Mobilgeräte am Boden. In CountEx bedeuten die Ziffern -1 und 0xFFFFFFFF auch Grund, aber das konkrete serial bedeutet nur direkten Inhalt. CountEx nimmt backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie das resultierende serial vor dem Aufruf: Eine explizite Null wählt den Boden und nicht den fehlenden Container aus.

## Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes Mobiltelefon fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

## Verhalten

- Count sucht mit einem oder zwei Argumenten nach Gegenständen, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passender Mobiles, jedoch ohne self.
- Count(type,Farbe,serial) umgeht verschachtelte Taschen, CountEx(type,Farbe,serial) – nur direkte Inhalte. Die Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Goldeinheiten berechnen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED, Farbe=-1. Bereich - Rucksack; Berücksichtigen Sie den Rekursivitätsunterschied Count/CountEx.
- Ein Fuß von 1000 Stricheinheiten = 1000, nicht 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

### 2. Einheiten und Anzahl der Objekte getrennt anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
- Zwei Stapel von 50 ergeben 2 Gegenstände und 100 Einheiten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. Fahren Sie nur fort, wenn genügend Menge vorhanden ist – Szenarioklasse

**Parameter und Ablauf:**

- 100 ist in diesem Beispiel der Einheitenschwellenwert.
- Hierbei handelt es sich um eine Snapshot-Prüfung, nicht um eine Reservierung von Artikeln. Die Mengen können sich zwischen Überprüfung und Übertragung ändern.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
