[Українська](API-UO-Dist) · [Русский](RU-API-UO-Dist) · [English](EN-API-UO-Dist) · [Deutsch](DE-API-UO-Dist) · [Français](FR-API-UO-Dist) · [Italiano](IT-API-UO-Dist) · [Español](ES-API-UO-Dist) · [繁體中文](ZH-TW-API-UO-Dist) · [日本語](JA-API-UO-Dist) · [한국어](KO-API-UO-Dist)

# UO.Dist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Berechnet den Abstand in Zellen zwischen zwei Weltpunkten: der größte der absoluten Unterschiede zwischen X und Y.

## Parameter

- `Xfrom` — X-Koordinate des Startpunkts.
- `Yfrom` — Y-Koordinate des Startpunkts.
- `Xto` – X-Koordinate des Ziels.
- `Yto` – Y-Koordinate des Ziels.

## Rückgabewert

int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.

## Verhalten

- Nur Koordinaten berechnen: keine Stapel, kein Warten, kein Laden der Karte, keine Hindernisprüfung, kein Z, keine Weltkarte. Das Team sucht nicht nach einer passierbaren Route und übernimmt keine Garantie für das Erreichen des Ziels. Die Punkte müssen zum selben Koordinatensystem gehören; Das Vermeiden von Hindernissen kann den Weg verlängern.
- Alle vier Parameter werden benötigt. Senden Sie Weltkoordinaten int im dokumentierten Bereich 0..65535. object? in der Signatur weist auf einen Universaladapter hin, nicht auf den ID des Artikels. Diese Befehle haben keine Standardwerte, keine Koordinaten innerhalb der Truhe, kein fünftes Z und keine Überladung mit einem Objekt.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Berechnung – direktes Skript

**Parameter und Ablauf:**

- Von (100,100) bis (103,104): Die absoluten Unterschiede betragen 3 und 4, mit einem Maximum von 4. Main gibt int 4 zurück.
- int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

```csharp
return UO.Dist(100,100,103,104);
```

### 2. Die korrekte Überprüfung des Ergebnisses ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Von (100,100) bis (101,99) beträgt der Abstand 1. Ein separater Vergleich der Distanz<=2 ergibt true=1. Main gibt „1:1“ zurück: Die erste Einheit ist die Distanz, die zweite das logische Ergebnis des Vergleichs.
- int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

### 3. Vollständige Skriptanalyse – Skriptklasse

**Parameter und Ablauf:**

- UO.Dist gibt 4 zurück. RebuildTileDistance berechnet die Differenzen über Abs, vergleicht sie und gibt den größeren zurück, ebenso 4. Main gibt „4:4“ zurück. Der Assistent wird im Beispiel vollständig dargestellt und ist kein weiterer Motorbefehl.
- int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
