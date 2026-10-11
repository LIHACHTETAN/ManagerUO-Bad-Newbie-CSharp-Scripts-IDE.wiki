[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Ruft ein einzelnes Wort oder Feld aus Text ab. Nützlich zum Parsen von Koordinaten, einer Prioritätenliste oder gespeicherten Skripteinstellungen.

## Parameter

- `value` – Quellzeichenfolge. Die Funktion analysiert genau den übertragenen Text: Sie liest nicht selbstständig das Magazin, die Datei, das Gerät oder die Welt.
- `wordIndex` – Gesamtindex des Wortes aus 0: 0 ist das erste, 1 ist das zweite. Ein negativer Index und ein Index, der nicht kleiner als die Anzahl der Wörter ist, geben eine leere Zeichenfolge zurück.
- `delimiter` – Optionales Trennzeichen. Ohne es, mit „“ oder mit einem einzelnen Leerzeichen „ “ wird der Text durch alle Unicode-Leerzeichen, einschließlich Tabulatoren und Zeilenumbrüche, geteilt. Ein weiteres Trennzeichen ist die genaue Reihenfolge in ihrer Gesamtheit: „::“ bedeutet zwei Doppelpunkte hintereinander, nicht jeder Doppelpunkt. Leere Teile werden entsorgt; Nicht leere Teile werden nicht beschnitten.

## Rückgabewert

string – ausgewählter nicht leerer Teil oder „“, wenn kein Index vorhanden ist. Dies ist Text, nicht ID, type oder eine Zahl: Für eine Zahl kreuzen Sie IsNumeric separat an und konvertieren Sie den Wert.

## Verhalten

- Funktioniert lokal, ohne Pakete oder Spielaktionen. GetWord und UO.GetWord rufen denselben Handler auf; GetWordCount und UO.GetWordCount sind ebenfalls gleich. Bei jedem Aufruf wird der gesamte Text neu aufgeteilt. Speichern Sie in der Schleife die Menge im Voraus. Für große wiederholte Parsingvorgänge ist es besser, bereits analysierte Felder in einem Array zu speichern. Dies ist kein CSV-Parser: Anführungszeichen schützen keine Trennzeichen, leere Spalten gehen verloren.
- GetWord · GetWordCount · IsNumeric

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.GetWord – 1 – direktes Skript

**Parameter und Ablauf:**

- ReadX empfängt die Zeichenfolge „move 1445 1690“. Testet drei Wörter und den Namenszug; Index 1 wählt X aus. IsNumeric prüft den Text, Konvertieren. ToInt32 gibt 1445 zurück. Dies ist nur eine Aufschlüsselung des Setups; Der Charakter bewegt sich nicht. Wenn das Formular falsch ist, wird -1 zurückgegeben.
- ReadX erfordert außerdem das gesamte X im Bereich 0..65535 vor Convert.ToInt32; NaN, Unendlich und gebrochenes X werden abgelehnt. Y wird hier nicht getestet.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWord — 2 — Skriptfunktion

**Parameter und Ablauf:**

- PriorityAt erhält die Liste „mage||tank|archer|“ and index=1. Separator | verwirft leere Elemente, das Ergebnis ist also tank. Names are arbitrary; hier wird weder ClassMask registriert noch die Kleidung überprüft. Verwenden Sie beim Zählen und Auswählen dieselben Teilungsregeln.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReadPlace teilt „Britain::Bank:west“ mit dem genauen Trennzeichen ::. Der Index 1 gibt Bank:west zurück und lässt den inneren einzelnen Doppelpunkt übrig. Wenn es nicht genau zwei nicht leere Teile gibt, gibt der Helfer „“ zurück. Freiräume um Teile herum bleiben erhalten.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
