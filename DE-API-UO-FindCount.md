[Українська](API-UO-FindCount) · [Русский](RU-API-UO-FindCount) · [English](EN-API-UO-FindCount) · [Deutsch](DE-API-UO-FindCount) · [Français](FR-API-UO-FindCount) · [Italiano](IT-API-UO-FindCount) · [Español](ES-API-UO-FindCount) · [繁體中文](ZH-TW-API-UO-FindCount) · [日本語](JA-API-UO-FindCount) · [한국어](KO-API-UO-FindCount)

# UO.FindCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Liest die Anzahl der Einsen im angegebenen Stapel, wenn ID übergeben wird. Die Form ohne Argumente behält eine eigene Bedeutung: die Anzahl der Objekte der letzten Suche.

## Parameter

- `id` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type. Optionales Argument. Wenn ID übergeben wird, wird der aktuelle Betrag dieses bestimmten Artikels gelesen. Der Finditem-Alias ​​wählt explizit das erste Suchergebnis aus. Ohne Argument wird die Anzahl der gefundenen Objekte zurückgegeben.

## Rückgabewert

int: FindCount(id) – Anzahl der Einheiten im angegebenen Stapel (Amount); Ein normales einzelnes Element ergibt 1, ein unbekanntes/entferntes Element, ein fehlerhafter Alias ​​oder ein Mobilgerät ergibt 0. FindCount() ohne ID ist die Anzahl der Objekte in der letzten Suche: Ein Stapel wird unabhängig von der Menge als ein Objekt betrachtet. Zum Beispiel drei Stapel von 20, 50 und 100: FindCount()=3, FindCount(ID des zweiten Stapels)=50, FindFullQuantity()=170.

## Verhalten

- FindCount(id) entspricht dem Lesen von GetQuantity(id), löst keine Suche aus und ändert FindItem/FindCount()/FindFullQuantity/GetFoundItems nicht.
- ID bedeutet serial eines bestimmten Artikels, nicht type. Die Mengenänderung wird beim nächsten Aufruf von FindCount(id) berücksichtigt. Die Menge im entfernten Artikel beträgt 0; Es wird nicht automatisch nach einem anderen Stapel gesucht.
- Die ursprüngliche Kompatibilität ohne Argumente bleibt erhalten: FindCount() zählt Objekte. FindQuantity() liest einen gefundenen Stapel, FindFullQuantity() summiert die Einheiten aus der letzten Suche.
- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Menge in einem bestimmten Stapel durch ID – direktes Skript

**Parameter und Ablauf:**

- id=0x40001234 ist ein Beispiel für einen serial-Stack. Ersetzen Sie den ID des Artikels durch Ihren.
- Ein Stapel von 50-Einheiten gibt 50 zurück; Einzelstück - 1; unbekannt ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

### 2. Finden Sie einen Artikel und lesen Sie seine Menge ab – Skriptfunktion

**Parameter und Ablauf:**

- FindType erhält type Gold 0x0EED, jedes hue=-1, Bereich backpack und gibt serial zurück.
- Das zurückgegebene serial-Element wird an FindCount übergeben. type 0x0EED selbst kann hier nicht übertragen werden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Die Menge im letzten Ziel und im gespeicherten Namen ist die Szenarioklasse

**Parameter und Ablauf:**

- lasttarget muss auf ein Objekt hinweisen. AddObject speichert dieses serial unter dem Namen selected_stack.
- FindCount löst den Namen in ID auf und liest den Betrag. Wenn ein Zeichenziel ausgewählt ist, wird 0 zurückgegeben.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Gold-Suchergebnisse messen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED – Gold; color=-1 – beliebig hue; backpack – nur der direkte Inhalt des Rucksacks in dieser Form FindType.
- int – Anzahl der gefundenen Elemente/Zeichen, 0 ohne Übereinstimmungen. Ein Stapel von 1000-Einheiten zählt als ein Objekt. Dies ist keine Summe von Einheiten; es erfordert FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

### 5. Artikel und Einheiten vergleichen – Skriptfunktion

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

### 6. Ergebnis bis zur nächsten Suche speichern – Skriptklasse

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
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```
