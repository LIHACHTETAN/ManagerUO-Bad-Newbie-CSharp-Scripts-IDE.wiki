[Українська](API-UO-GetFoundItems) · [Русский](RU-API-UO-GetFoundItems) · [English](EN-API-UO-GetFoundItems) · [Deutsch](DE-API-UO-GetFoundItems) · [Français](FR-API-UO-GetFoundItems) · [Italiano](IT-API-UO-GetFoundItems) · [Español](ES-API-UO-GetFoundItems) · [繁體中文](ZH-TW-API-UO-GetFoundItems) · [日本語](JA-API-UO-GetFoundItems) · [한국어](KO-API-UO-GetFoundItems)

# UO.GetFoundItems

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetFoundItems();
```

Erstellt eine Kopie der Liste ID der letzten normalen Suche.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array<int> ist ein separates Array serial/ID in der letzten Suchreihenfolge. Ein leeres Array, wenn es keine Übereinstimmungen gab. Enthält nicht graphic, hue oder Betrag. Durch das Ändern des zurückgegebenen Arrays wird die gespeicherte Suchliste nicht bearbeitet.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. Es gibt keine Parameter.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. Es gibt keine Parameter.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie den ersten Datensatz vor dem Lesen – Skriptklasse

**Parameter und Ablauf:**

- Der übliche FindType für Gold im Rucksack ist vorgefertigt. Es gibt keine Parameter.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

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
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
