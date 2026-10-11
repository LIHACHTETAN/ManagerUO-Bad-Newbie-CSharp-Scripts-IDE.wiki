[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Gibt ein Array ID von Weltelementen oder dem ausgewählten Container zurück.

## Parameter

- `type` – Erstes Argument der gefilterten Form: graphic/type, -1 oder 0xFFFF – beliebig. Das ist nicht serial. Ohne alle Argumente wird ein separates Formular ohne Filterung verwendet.
- `color` – Farbton; Standard: 1, jede Farbe. 0xFFFF akzeptiert auch jedes hue.
- `distance` – Radius in Zellen entlang X/Y. Negativer Wert oder Abwesenheit verwenden FindDistance; 0 bedeutet dieselbe Zelle. Bei einem Container wird der Abstand zum Container überprüft, nicht sein internes X/Y.
- `container` – Standardmäßig auf Masse. ground, numerische 0/1 und ihre Zeichenfolgen sind gemahlen. backpack, my und numerisch -1 sind die direkten Inhalte des Rucksacks. Seriennummer/Hex-String/Alias ​​des Containers – sein direkter Inhalt; self wählt Elemente aus, deren übergeordnetes Element ein Charakter ist. Ein unbekannter Name und ein fehlender Rucksack ergeben ein leeres Array, kein Land.
- `nearest` – Standard false. true sortiert nach Entfernung, dann nach numerischem serial. Für einen Container ist der Abstand für alle Ergebnisse gleich.
- `maxZ` – Zulässiger Höhenunterschied relativ zu self. Negativer Wert oder Abwesenheit verwenden FindVertical; 0 erfordert die gleiche Höhe. Bei einem Container wird die Höhe des Containers selbst gemessen.

## Rückgabewert

Array<int> – serial/ID Elemente, nicht type, Koordinaten oder Menge. Ein leeres Array ohne Übereinstimmungen. GetWorldItems() gibt alle geladenen Artikel außerhalb von Containern ohne Ignore/range/height zurück; GetWorldItems(type,...) verwendet die aufgeführten Filter und Ignore. NPC/Spieler sind in keiner Form enthalten.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Das Foto FindItem/FindCount/GetFoundItems ändert sich nicht. Das Team öffnet den Container nicht und geht nicht durch die beiliegenden Beutel.
- Um Einschränkungen zu deaktivieren, reicht -1 nicht aus: Dies ist die Auswahl der aktuellen Einstellung, nicht des unendlichen Radius. Geben Sie den gewünschten nicht negativen Abstand/maxZ an oder verwenden Sie das Formular ohne Argumente für alle geladenen Landelemente.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Alle geladenen Landgegenstände zählen – direktes Skript

**Parameter und Ablauf:**

- Keine Parameter: Sonderform ohne Filter.
- Das Ergebnis betrifft nicht alle Karten- oder Serverelemente. Ignore gilt hier nicht.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Finden Sie den nächstgelegenen Stapel des gewünschten Typs und der gewünschten Farbe – Skriptfunktion

**Parameter und Ablauf:**

- type=0x0EED — Gold, Farbe=-1 — beliebig; Abstand=5, Container=ground, Nächster=true, maxZ=3.
- Der erste Eintrag ist das am besten passende, nicht ignorierbare Element. Der Abstand überprüft weder Wände noch die Zugänglichkeit.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Zählen Sie den direkten Inhalt des Rucksacks – Skriptklasse

**Parameter und Ablauf:**

- Beliebige type/Farbe; my wählt einen Rucksack aus. Der Abstand 20 und die Differenz Z 255 beziehen sich auf den Behälter. false behält die ursprüngliche Reihenfolge bei.
- Gezählt werden gerade Artikel, nicht gestapelte Einheiten und nicht der Inhalt ineinander verschachtelter Beutel. Ohne Rucksack wird ein leeres Array zurückgegeben.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
