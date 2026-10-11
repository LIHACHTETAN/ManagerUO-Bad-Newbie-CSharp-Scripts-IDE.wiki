[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

Übersetzt die Cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.

## Parameter

- `ClilocID` – Obligatorisch int – ID einer lokalisierten Nachricht, nicht serial eines Objekts und nicht graphic. Zum Beispiel die Zahl aus Zeile[0] des Ergebnisses GetTooltipRec.
- `Params` – Obligatorisches Array<string> von Ersetzungen in der Reihenfolge ~1_...~, ~2_...~. Ein Skalarwert ist zulässig: Er wird zu einem Array aus einer Zeichenfolge. Für eine Vorlage ohne Parameter können Sie eine leere Zeichenfolge übergeben. Das Element #number verweist auf einen anderen Cliloc. Elemente werden in Strings umgewandelt; Es ist vorzuziehen, Zeichenfolgen explizit zu übergeben.

## Rückgabewert

string – übersetzte Vorlage mit Ersetzungen aus Params. Wenn kein Cliloc-Loader vorhanden ist, wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt das geladene ClilocLoader den Diagnosetext MegaCliloc: fehlt mit dieser Nummer und ersetzten Parametern zurück. Gibt kein Cliloc ID oder ein Erfolgszeichen zurück.

## Verhalten

- Für Objekteigenschaften zuerst GetTooltipRec(ObjID): Nachrichtennummer und Objekt sind unterschiedlich ID. Für vorgefertigten Text aller Eigenschaften verwenden Sie GetTooltip(ObjID).

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Vorlage ohne Platzhalter – direktes Skript

**Parameter und Ablauf:**

- ClilocID=1042971 – Beispielnummer; Ersetzen Sie es durch das, was Sie benötigen. Params ist eine leere Zeichenfolge, die als einzelner leerer Wert übergeben wird.
- Bei einem Muster ohne Platzhaltermarkierungen ändert ein leerer Parameter den Text nicht. Wenn die Vorlage Daten erwartet, übergeben Sie ein Array wie im folgenden Beispiel.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. Übergeben Sie zwei Werte – Skriptfunktion

**Parameter und Ablauf:**

- ClilocID=1042971 ist ein Beispiel für eine Vorlage. args[0] und args[1] belegen die Positionen des ersten und zweiten Parameters.
- Die Indexvariablendeklaration[1] erstellt zwei Elemente: 0 bis 1. Verwenden Sie die Vorlage ID, die entsprechende Parameter erwartet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. Übersetzen Sie die erste Immobilieneigenschaft – Skriptklasse

**Parameter und Ablauf:**

- Das erste Argument sind clilocID-Eigenschaften; Das zweite ist das vorgefertigte Params-Array.
- Es wird geprüft, ob mindestens ein Datensatz vorhanden ist. Alle Parameter werden vom Server empfangen und zusammen mit ihrem ID übertragen.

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
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
