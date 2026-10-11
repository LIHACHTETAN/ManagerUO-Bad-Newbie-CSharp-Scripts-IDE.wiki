[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Sucht nach geladenen Weltobjekten auf einer exakten X/Y-Kachel der aktuellen Karte.

## Parameter

- `X` – horizontale Weltkoordinate, int 0..65535. Obligatorisch; Dies sind keine Containerfensterpixel.
- `Y` ist die vertikale Weltkoordinate, int 0..65535. Erforderlich. Es gibt keine zusätzlichen Optionen für Z, Karte, type oder Radius.

## Rückgabewert

int - serial das erste passende Element in der Ergebnisliste dieses Kunden. 0: keine Übereinstimmungen, Zeichen fehlen/gelöscht oder Koordinaten außerhalb von 0..65535. Dies ist der ID des Objekts, nicht der type, die Menge oder der bool. Alle 32-Bits werden gespeichert; check != 0, nicht == true und nicht > 0. Das gleiche ID wird in FindItem() geschrieben.

## Verhalten

- Überprüft nicht gelöschte Gegenstände am Boden und auf Mobilgeräten, einschließlich des Charakters selbst in dieser Zelle. Der Inhalt von Behältern und getragenen Gegenständen ist ausgeschlossen: Ihre X/Y können nicht als Weltkoordinaten betrachtet werden. Serien sind aus der Liste Ignore ausgeschlossen.
- Alle Z-Höhen bei gegebenem X/Y sind geeignet. FindDistance und FindVertical beschränken diese Suche nicht auf die genaue Zelle. Es sind nur geladene Objekte der aktuellen Welt sichtbar; Landschafts-, statische und andere Karten werden nicht geladen. Pakete werden nicht gesendet, Ziel wird nicht geöffnet, Elemente werden nicht verschoben.
- Jeder Aufruf löscht zunächst die vorherige Suche. FindCount() zählt Objekte, FindFullQuantity() summiert Einheiten in Stapeln (Mobile fügt eine hinzu), GetFoundItems() gibt die gefundenen zurück serial. Zuerst wird nach dem Artikel gesucht, dann nach dem Mobilgerät. Innerhalb von Sammlungen gilt die aktuelle Aufzählungsreihenfolge. Speichern Sie die Liste für die nächste Suche, die die Ergebnisse ersetzt.
- Die Auswahlreihenfolge und Filter oben beschreiben die Implementierung dieses Clients.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Holen Sie sich ein ID – direktes Skript

**Parameter und Ablauf:**

- 1445 und 1690 sind Beispiele für die X/Y der Welt: Ersetzen Sie sie durch Ihre Zelle. id speichert ein serial; HEX gibt es hexadezimal aus. != 0 prüft, ob ein Ergebnis vorhanden ist, nicht die Menge.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Alle Objekte auf einem Zeichenquadrat anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- x/y werden aus dem Zeichen gelesen; ids speichert die Liste der aktuellen Suchen. Jede ID repräsentiert ein Objekt, einschließlich des gesamten Stapels. GetType(id) liest graphic/body. Elemente werden nicht ausgewählt oder verwendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Vollständige Funktion CountGraphicAt – Skriptklasse

**Parameter und Ablauf:**

- CountGraphicAt(x, y, graphic) sucht einmal nach einer Zelle, iteriert durch die gespeicherten ID und zählt Objekte mit den gewünschten Grafiken. graphic=0x0EED – Gold. Es wird die Anzahl der Objekte/Stapel zurückgegeben, nicht die Summe der Einsen und nicht true/false; Ein Stapel ergibt einen. Die Funktion ist nach Main vollständig definiert.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
