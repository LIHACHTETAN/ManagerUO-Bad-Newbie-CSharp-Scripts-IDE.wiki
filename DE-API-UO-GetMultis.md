[Українська](API-UO-GetMultis) · [Русский](RU-API-UO-GetMultis) · [English](EN-API-UO-GetMultis) · [Deutsch](DE-API-UO-GetMultis) · [Français](FR-API-UO-GetMultis) · [Italiano](IT-API-UO-GetMultis) · [Español](ES-API-UO-GetMultis) · [繁體中文](ZH-TW-API-UO-GetMultis) · [日本語](JA-API-UO-GetMultis) · [한국어](KO-API-UO-GetMultis)

# UO.GetMultis

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetMultis();
```

Liste der geladenen Objekte, die vom Client als Home/Multi erkannt wurden.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array<int> ist serial von Weltelementen, für die IsHouse 1 zurückgibt. Ein leeres Array, wenn keine solchen Objekte vorhanden sind. Dies sind ID Häuser, keine Liste von Grafikkomponenten, keine Koordinaten und keine Liste aller Häuser auf dem Server.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Daten werden von geladenen Weltelementen gelesen. Für Komponenten eines Hauses verwenden Sie GetMultiAllParts(serial).

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter; Beladene Haus-/Mehrfachartikel sind ausgewählt.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Es gibt keine Parameter; Beladene Haus-/Mehrfachartikel sind ausgewählt.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMultis();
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

- Es gibt keine Parameter; Beladene Haus-/Mehrfachartikel sind ausgewählt.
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
        var items = UO.GetMultis();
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
