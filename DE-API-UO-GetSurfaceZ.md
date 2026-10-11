[Українська](API-UO-GetSurfaceZ) · [Русский](RU-API-UO-GetSurfaceZ) · [English](EN-API-UO-GetSurfaceZ) · [Deutsch](DE-API-UO-GetSurfaceZ) · [Français](FR-API-UO-GetSurfaceZ) · [Italiano](IT-API-UO-GetSurfaceZ) · [Español](ES-API-UO-GetSurfaceZ) · [繁體中文](ZH-TW-API-UO-GetSurfaceZ) · [日本語](JA-API-UO-GetSurfaceZ) · [한국어](KO-API-UO-GetSurfaceZ)

# UO.GetSurfaceZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.

## Parameter

- `X` – Weltkoordinate X der Zelle der aktuellen Karte, nicht die Position im Gump.
- `Y` — Welt-Y-Koordinate der aktuellen Kartenzelle.
- `WorldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

## Rückgabewert

int – Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden vorhanden ist oder die Karte nicht übereinstimmt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von der wahren Höhe 0 unterscheidet. Es handelt sich nicht um bool, den Boden oder die Höhe der nächstgelegenen Statik.

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Durchschnittliche Höhe unter dem Zeichen – direktes Skript

**Parameter und Ablauf:**

- Alle drei Parameter beziehen sich auf die aktuelle Zelle der Karte. z ist eine numerische Höhe, nicht das Ergebnis einer Bewegung.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

### 2. Überprüfen Sie vor dem Lesen die Bodenverfügbarkeit – Skriptfunktion

**Parameter und Ablauf:**

- GetMapCell wird benötigt, um fehlende Daten von der Höhe 0 zu unterscheiden. Die Karte kann sich zwischen zwei Anrufen noch ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Änderung der durchschnittlichen Höhe nach Osten anzeigen – Szenarioklasse

**Parameter und Ablauf:**

- Der Unterschied zeigt die Neigung der Erde. In diesem Beispiel wird nichts verschoben und die Route wird nicht berechnet.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
