[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

Zählt nicht leere Textfelder. Ermöglicht Ihnen, die Anzahl der Koordinaten vor dem Parsen zu überprüfen und die Grenzen der Aufzählung der Liste zu bestimmen.

## Parameter

- `value` – Quellzeichenfolge. Die Funktion analysiert genau den übertragenen Text: Sie liest nicht selbstständig das Magazin, die Datei, das Gerät oder die Welt.
- `delimiter` – Optionales Trennzeichen. Ohne es, mit „“ oder mit einem einzelnen Leerzeichen „ “ wird der Text durch alle Unicode-Leerzeichen, einschließlich Tabulatoren und Zeilenumbrüche, geteilt. Ein weiteres Trennzeichen ist die genaue Reihenfolge in ihrer Gesamtheit: „::“ bedeutet zwei Doppelpunkte hintereinander, nicht jeder Doppelpunkt. Leere Teile werden entsorgt; Nicht leere Teile werden nicht beschnitten.

## Rückgabewert

int – Anzahl der nicht leeren Teile. Eine leere Zeichenfolge und eine nur durch Trennzeichen getrennte Zeichenfolge ergeben 0. Dies ist ein Zähler, nicht bool: 2 ist ebenfalls ein gültiges Ergebnis; Überprüfen Sie die Anzahl > 0 oder die genaue Menge, die Sie benötigen.

## Verhalten

- Funktioniert lokal, ohne Pakete oder Spielaktionen. GetWord und UO.GetWord rufen denselben Handler auf; GetWordCount und UO.GetWordCount sind ebenfalls gleich. Bei jedem Aufruf wird der gesamte Text neu aufgeteilt. Speichern Sie in der Schleife die Menge im Voraus. Für große wiederholte Parsingvorgänge ist es besser, bereits analysierte Felder in einem Array zu speichern. Dies ist kein CSV-Parser: Anführungszeichen schützen keine Trennzeichen, leere Spalten gehen verloren.
- GetWord · GetWordCount · IsNumeric

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. UO.GetWordCount – 1 – direktes Skript

**Parameter und Ablauf:**

- HasPoint akzeptiert „1445 1690 0“. Erfordert jeweils genau drei Wörter und numerischen Text und gibt dann 1 zurück; andernfalls 0. Dabei handelt es sich lediglich um eine Prüfung der Form, nicht aber der Gültigkeit der Karte, der Koordinatengrenzen oder der Passierbarkeit. GetWordCount gibt hier 3 zurück und bool wird von unserem Helfer zurückgegeben.
- HasPoint lehnt zusätzlich NaN und Unendlichkeiten ab, die IsNumeric selbst akzeptieren kann. Gebrochene endliche Zahlen sind zulässig; Vor der Bewegung ist eine gesonderte Überprüfung der gesamten Spielkoordinaten erforderlich.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWordCount — 2 — Skriptfunktion

**Parameter und Ablauf:**

- JoinPriorities erhält „mage||tank|archer|“. Zählt drei nicht leere Elemente einmal, durchläuft die Indizes 0..2 und gibt „Magier > Panzer > Bogenschütze“ zurück. Anfang, Ende und Wiederholung | Erstellen Sie keine separate Priorität.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.GetWordCount – 3 – Szenarioklasse

**Parameter und Ablauf:**

- CountPlaces erhält „Britain::Bank:west::“. Das ::-Trennzeichen ergibt zwei Felder, das abschließende leere Feld wird entfernt: Das Ergebnis ist 2. Single: Bank:west teilt den Text nicht auf. Dies ist keine Liste der Städte des Clients, sondern ein Beispiel für Ihr Setup-Format.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
