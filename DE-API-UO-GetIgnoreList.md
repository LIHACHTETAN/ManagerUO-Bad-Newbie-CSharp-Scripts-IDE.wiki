[Українська](API-UO-GetIgnoreList) · [Русский](RU-API-UO-GetIgnoreList) · [English](EN-API-UO-GetIgnoreList) · [Deutsch](DE-API-UO-GetIgnoreList) · [Français](FR-API-UO-GetIgnoreList) · [Italiano](IT-API-UO-GetIgnoreList) · [Español](ES-API-UO-GetIgnoreList) · [繁體中文](ZH-TW-API-UO-GetIgnoreList) · [日本語](JA-API-UO-GetIgnoreList) · [한국어](KO-API-UO-GetIgnoreList)

# UO.GetIgnoreList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetIgnoreList();
```

Zeigt bestimmte ID an, die dem serial-Filter bis Ignore hinzugefügt wurden. Hilft zu überprüfen, welche Artikel bereits bearbeitet wurden und von der erneuten Suche ausgeschlossen werden. Die benannten Regeln type/hue von AddIgnoreList sind in diesem Array nicht enthalten.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array<int> - serial aus der Ignore-Liste in aufsteigender Reihenfolge der numerischen ID. Leeres Array, wenn die Liste leer ist. ID existiert möglicherweise nicht mehr auf der Welt; Dabei handelt es sich um Suchregeln, nicht um eine Liste sichtbarer Elemente.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Im Client gehört der Satz zum allgemeinen Zustand der Profilskripte. Das Array ist eine Kopie: IgnoreOff(serial) löscht eine Ausnahme, IgnoreReset löscht alle serial. Sie deaktivieren die ausgewählten Regeln type/hue nicht; sie erfordern SelectIgnoreList, DeleteIgnoreList oder ClearIgnoreList. GetContent/GetEquipment und GetWorldItems ohne Argumente wenden diesen Filter selbst nicht an.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass die benannten Regeln type/hue fehlen.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass die benannten Regeln type/hue fehlen.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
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

- Es gibt keine Parameter; Es wird eine Momentaufnahme offensichtlicher serial-Ausnahmen gelesen. Ein leeres Array bedeutet nicht, dass die benannten Regeln type/hue fehlen.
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
        var items = UO.GetIgnoreList();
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
