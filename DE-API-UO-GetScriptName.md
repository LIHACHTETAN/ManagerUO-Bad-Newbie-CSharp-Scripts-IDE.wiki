[Українська](API-UO-GetScriptName) · [Русский](RU-API-UO-GetScriptName) · [English](EN-API-UO-GetScriptName) · [Deutsch](DE-API-UO-GetScriptName) · [Français](FR-API-UO-GetScriptName) · [Italiano](IT-API-UO-GetScriptName) · [Español](ES-API-UO-GetScriptName) · [繁體中文](ZH-TW-API-UO-GetScriptName) · [日本語](JA-API-UO-GetScriptName) · [한국어](KO-API-UO-GetScriptName)

# UO.GetScriptName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetScriptName(object? arg0);
```

Liest den Anzeigenamen des aktiven Laufs.

## Parameter

- `ScriptIndex` – Obligatorisch ScriptIndex – Ganzzahl, Index von Null ab neu GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Betreffs, den Namen der Prozedur oder ID des Starts von IDE.

## Rückgabewert

string: Anzeigename oder „“, wenn kein Index vorhanden ist. Der Name eines vorhandenen Starts kann auch explizit auf die leere Zeichenfolge festgelegt werden.

## Verhalten

- Berücksichtigt werden laufende und pausierte Starts; Ausgenommen sind diejenigen, die ausgefüllt wurden und bei denen eine Stornierungsanfrage eingegangen ist. Ein laufendes Skript berücksichtigt normalerweise sich selbst. Das einfache Laden der Registerkarte IDE gilt nicht als Start.
- Indizes sind die aktuellen Positionen in der Startreihenfolge. Beim Starten/Stoppen von Skripten kann es zu Positionsverschiebungen kommen. Unterschiedliche Aufrufe bilden keinen gemeinsamen atomaren Schnappschuss; Lesen Sie die Liste vor dem nächsten Steuerbefehl erneut.
- GetScriptsList gibt die Indizes an, GetScriptsCount die Menge, GetScriptState den Drei-Zustands-Code. Ersetzen Sie nicht das eine durch das andere und behandeln Sie kein Ergebnis ungleich Null als Wert von true.
- ScriptIndex=0 – der erste aktuelle Start, nicht unbedingt Aufruf des Skripts. SetScriptName ändert den Anzeigenamen, ohne die Datei umzubenennen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erster Aufruf und Ergebnis – direktes Drehbuch

**Parameter und Ablauf:**

- Führen Sie das angegebene C#-Skript aus. Die Zahl 0 bezeichnet dort, wo sie übergeben wird, den Index; Leere Klammern bedeuten keine Argumente. Der Text Print ist nur eine Beispielnachricht.
- ScriptIndex=0 – der erste aktuelle Start, nicht unbedingt Aufruf des Skripts. SetScriptName ändert den Anzeigenamen, ohne die Datei umzubenennen.
- string: Anzeigename oder „“, wenn kein Index vorhanden ist. Der Name eines vorhandenen Starts kann auch explizit auf die leere Zeichenfolge festgelegt werden.
- Obligatorisch ScriptIndex ist eine Ganzzahl, Index von Null ab dem neuen GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Elements, den Namen der Prozedur oder ID des Starts von IDE.

```csharp
var index = 0;
var name = UO.GetScriptName(index);
UO.Print(name);
```

### 2. Verwendung in einer Schleife oder Bedingung – Skriptfunktion

**Parameter und Ablauf:**

- Dies ist ein konkretes Beispiel für die gemeinsame Nutzung von Befehlen. Die Array-Indizierung beginnt bei Null; Bitte überprüfen Sie die Länge vor der Handhabung. UO.Wait(250) wartet dort, wo es verwendet wird, 250 Millisekunden.
- ScriptIndex=0 – der erste aktuelle Start, nicht unbedingt Aufruf des Skripts. SetScriptName ändert den Anzeigenamen, ohne die Datei umzubenennen.
- string: Anzeigename oder „“, wenn kein Index vorhanden ist. Der Name eines vorhandenen Starts kann auch explizit auf die leere Zeichenfolge festgelegt werden.
- Obligatorisch ScriptIndex ist eine Ganzzahl, Index von Null ab dem neuen GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Elements, den Namen der Prozedur oder ID des Starts von IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        var name = UO.GetScriptName(index);
        UO.Print(Convert.ToString(index) + " = " + name);
    }

    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Unter Main befindet sich die gesamte Funktion. Seine Parameter und sein Ergebnis werden getrennt vom aufgerufenen API-Befehl erläutert.
- DescribeScript prüft den Status und verkettet den Namen mit dem Pfad. Pausen zwischen Anrufen sind möglich; „fehlt“ ist der Wert unserer Funktion, nicht das Ergebnis von GetScriptName.
- string: Anzeigename oder „“, wenn kein Index vorhanden ist. Der Name eines vorhandenen Starts kann auch explizit auf die leere Zeichenfolge festgelegt werden.
- Obligatorisch ScriptIndex ist eine Ganzzahl, Index von Null ab dem neuen GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Elements, den Namen der Prozedur oder ID des Starts von IDE.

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
        UO.Print(DescribeScript(0));
        return null;
    }

    dynamic DescribeScript(dynamic index)
    {
        if (Truth(UO.GetScriptState(index) == 0))
        {
            return "missing";
        }

        return UO.GetScriptName(index) + " | " + UO.GetScriptPath(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
