[Українська](API-UO-GetMultiPartsAtPosition) · [Русский](RU-API-UO-GetMultiPartsAtPosition) · [English](EN-API-UO-GetMultiPartsAtPosition) · [Deutsch](DE-API-UO-GetMultiPartsAtPosition) · [Français](FR-API-UO-GetMultiPartsAtPosition) · [Italiano](IT-API-UO-GetMultiPartsAtPosition) · [Español](ES-API-UO-GetMultiPartsAtPosition) · [繁體中文](ZH-TW-API-UO-GetMultiPartsAtPosition) · [日本語](JA-API-UO-GetMultiPartsAtPosition) · [한국어](KO-API-UO-GetMultiPartsAtPosition)

# UO.GetMultiPartsAtPosition

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetMultiPartsAtPosition(object? arg0, object? arg1);
```

Liest die Komponenten von Häusern in der angegebenen Weltzelle.

## Parameter

- `X` – Welt-X-Koordinate der aktuellen Kartenzelle, nicht der Versatz innerhalb des Hauses.
- `Y` — Weltkoordinate Y der Zelle. Die Komponenten aller beladenen Häuser in dieser Zelle werden auf allen Z-Höhen zurückgegeben.

## Rückgabewert

Array<Array<int>>. Jede Zeile enthält 9 Felder: [0] graphic/type Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Offset X von Multi, [6] multiOffsetY – Offset Y, [7] multiOffsetZ – Offset Z, [8] multiSerial - serial zu Hause. Keine Komponenten – leeres Array. Grafik ist nicht ID; Die einzelnen statischen Komponenten haben hier keine eigene serial.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Es werden die bekannten, nicht gelöschten Komponenten HouseManager zurückgegeben. Separate statische Karten und Grundstücke sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Z-Sortierung wird nicht versprochen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Komponenten zählen – direktes Skript

**Parameter und Ablauf:**

- X/Y – die aktuelle Position des Charakters.
- Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Lesen Sie graphic und Position der ersten Komponente – Skriptfunktion

**Parameter und Ablauf:**

- parts[0] ist die erste Zeile des Arrays. Ihr [0] – type, [2]/[3]/[4] – Welt X/Y/Z.
- Die Indizes [5]/[6]/[7] enthalten stattdessen relative Offsets.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Traverse-Komponenten und Ausgabebesitzer – Skriptklasse

**Parameter und Ablauf:**

- [8] ist serial zu Hause, [7] ist der Offset von Z Komponenten.
- Übergeben Sie Teil[0] nicht an einen Befehl, der zu Hause serial erwartet: Das ist graphic einer separaten Komponente.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
