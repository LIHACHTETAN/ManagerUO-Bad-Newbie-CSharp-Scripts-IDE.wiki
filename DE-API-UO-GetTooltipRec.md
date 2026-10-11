[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Liest strukturierte Eigenschaften: Cliloc ID und Parameter jedes Eintrags OPL.

## Parameter

- `ObjID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

## Rückgabewert

Array<Array> ist eine einzelne Momentaufnahme von Eigenschaftszeilen. Jede Zeile ist gleich [clilocID:int, Parameter:Array<string>]. rows[i][0] ist die Nummer der lokalisierten Nachricht, rows[i][1] ist ein Array von Parametern. ArrayLength(Zeilen) – Anzahl der Eigenschaften; ArrayLength(Parameter) – die Anzahl der Parameter für eine Eigenschaft. Ein leeres Array, wenn ObjID=0 oder keine Datensätze empfangen wurden. Dies ist keine Liste von ID-Elementen oder ein fertiger Text.

## Verhalten

- Der Cache-Eintrag wird sofort zurückgegeben. Wenn OPL fehlt, werden Eigenschaften mit einer Wartezeit von bis zu 120 ms abgefragt; Durch den Abbruch des Vorgangs wird die Wartezeit unterbrochen. Das bekannte leere OPL löst keine Vorfreude aus.
- Die anfänglichen Service-Registerkarten werden wie in ClilocLoader übersprungen. Leere interne Parameter speichern Positionen; #Die Nummer wird zur späteren Lokalisierung als Zeichenfolge gespeichert. Unbekannte Parameter erzeugen ein leeres Array.
- Durch das Ändern des zurückgegebenen Arrays wird der Cache des Clients nicht geändert. Für Text verwenden Sie GetTooltip/GetCliloc; um eine Zeile zu übersetzen - GetClilocByID(clilocID, Parameter).

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Alle Objektnummern anzeigen – direktes Skript

**Parameter und Ablauf:**

- ObjID=lasttarget – Objekt. rows enthält Eigenschaften, i ist der Index von 0. row[0] ist cliloc, nicht serial.
- Die Schleife schlägt bei einem leeren Array fehl. Jeder Datensatz wird einmal verarbeitet.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Übersetzen Sie jeden Datensatz mit seinen Parametern – Skriptfunktion

**Parameter und Ablauf:**

- GetClilocByID empfängt clilocID=row[0] und Substitution array=row[1].
- Die Parameter werden in Ordnung gehalten. Übergeben Sie nicht die gesamte Zeile anstelle eines Arrays von Parametern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Rufen Sie den numerischen Parameter einer bekannten Eigenschaft ab – Skriptklasse

**Parameter und Ablauf:**

- gesucht – Beispiel für ID-Eigenschaften; durch den gewünschten Cliloc ersetzen. args[0] ist der erste Parameter, zunächst ein string.
- Die Anzahl der Parameter und das Zahlenformat werden vor Val überprüft. Der Parameter kann Text oder ein #cliloc-Link sein.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
