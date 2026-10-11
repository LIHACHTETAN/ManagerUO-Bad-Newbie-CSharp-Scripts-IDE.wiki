[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetScriptPath(object? arg0);
```

Liest den Pfad der aktiven Startquelldatei.

## Parameter

- `ScriptIndex` – Obligatorisch ScriptIndex – Ganzzahl, Index von Null ab neu GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Betreffs, den Namen der Prozedur oder ID des Starts von IDE.

## Rückgabewert

string: gespeicherter Pfad der Quelldatei oder „“, wenn kein Index vorhanden ist. Beim Ausführen der Datei ist dies normalerweise der vollständige Pfad. Der Befehl oder die Quelle verfügt möglicherweise nicht über eine reguläre Datei im Speicher.

## Verhalten

- Berücksichtigt werden laufende und pausierte Starts; Ausgenommen sind diejenigen, die ausgefüllt wurden und bei denen eine Stornierungsanfrage eingegangen ist. Ein laufendes Skript berücksichtigt normalerweise sich selbst. Das einfache Laden der Registerkarte IDE gilt nicht als Start.
- Indizes sind die aktuellen Positionen in der Startreihenfolge. Beim Starten/Stoppen von Skripten kann es zu Positionsverschiebungen kommen. Unterschiedliche Aufrufe bilden keinen gemeinsamen atomaren Schnappschuss; Lesen Sie die Liste vor dem nächsten Steuerbefehl erneut.
- GetScriptsList gibt die Indizes an, GetScriptsCount die Menge, GetScriptState den Drei-Zustands-Code. Ersetzen Sie nicht das eine durch das andere und behandeln Sie kein Ergebnis ungleich Null als Wert von true.
- ScriptIndex=0 wählt den ersten aktuellen Lauf aus. Das Ergebnis gibt seine Quelle an; Der Befehl öffnet, speichert oder führt diese Datei nicht aus.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erster Aufruf und Ergebnis – direktes Drehbuch

**Parameter und Ablauf:**

- Führen Sie das angegebene C#-Skript aus. Die Zahl 0 bezeichnet dort, wo sie übergeben wird, den Index; Leere Klammern bedeuten keine Argumente. Der Text Print ist nur eine Beispielnachricht.
- ScriptIndex=0 wählt den ersten aktuellen Lauf aus. Das Ergebnis gibt seine Quelle an; Der Befehl öffnet, speichert oder führt diese Datei nicht aus.
- string: gespeicherter Pfad der Quelldatei oder „“, wenn kein Index vorhanden ist. Beim Ausführen der Datei ist dies normalerweise der vollständige Pfad. Der Befehl oder die Quelle verfügt möglicherweise nicht über eine reguläre Datei im Speicher.
- Obligatorisch ScriptIndex ist eine Ganzzahl, Index von Null ab dem neuen GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Elements, den Namen der Prozedur oder ID des Starts von IDE.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Verwendung in einer Schleife oder Bedingung – Skriptfunktion

**Parameter und Ablauf:**

- Dies ist ein konkretes Beispiel für die gemeinsame Nutzung von Befehlen. Die Array-Indizierung beginnt bei Null; Bitte überprüfen Sie die Länge vor der Handhabung. UO.Wait(250) wartet dort, wo es verwendet wird, 250 Millisekunden.
- ScriptIndex=0 wählt den ersten aktuellen Lauf aus. Das Ergebnis gibt seine Quelle an; Der Befehl öffnet, speichert oder führt diese Datei nicht aus.
- string: gespeicherter Pfad der Quelldatei oder „“, wenn kein Index vorhanden ist. Beim Ausführen der Datei ist dies normalerweise der vollständige Pfad. Der Befehl oder die Quelle verfügt möglicherweise nicht über eine reguläre Datei im Speicher.
- Obligatorisch ScriptIndex ist eine Ganzzahl, Index von Null ab dem neuen GetScriptsList. Bei einem negativen oder fehlenden Index wird das beschriebene leere/unbekannte Ergebnis zurückgegeben. Übergeben Sie nicht serial des Elements, den Namen der Prozedur oder ID des Starts von IDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Unter Main befindet sich die gesamte Funktion. Seine Parameter und sein Ergebnis werden getrennt vom aufgerufenen API-Befehl erläutert.
- ReadScriptPath ersetzt den Fallback-Parameter nur, wenn der Pfad leer ist. Dies ist eine separate Funktion und keine neue GetScriptPath-Überladung.
- string: gespeicherter Pfad der Quelldatei oder „“, wenn kein Index vorhanden ist. Beim Ausführen der Datei ist dies normalerweise der vollständige Pfad. Der Befehl oder die Quelle verfügt möglicherweise nicht über eine reguläre Datei im Speicher.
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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
