[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.StartScript(object? arg0);
```

## Parameter

## Rückgabewert

int: Anzahl der aktiven Läufe nach einem akzeptierten Lauf; 65535 (0xFFFF) = Startfehler. Dies ist weder der Index des neuen Skripts noch bool noch das Ergebnis der Vervollständigung.

## Verhalten

- Berücksichtigt werden laufende und pausierte Starts; Ausgenommen sind diejenigen, die ausgefüllt wurden und bei denen eine Stornierungsanfrage eingegangen ist. Ein laufendes Skript berücksichtigt normalerweise sich selbst. Das einfache Laden der Registerkarte IDE gilt nicht als Start.
- Indizes sind die aktuellen Positionen in der Startreihenfolge. Beim Starten/Stoppen von Skripten kann es zu Positionsverschiebungen kommen. Unterschiedliche Aufrufe bilden keinen gemeinsamen atomaren Schnappschuss; Lesen Sie die Liste vor dem nächsten Steuerbefehl erneut.
- GetScriptsList gibt die Indizes an, GetScriptsCount die Menge, GetScriptState den Drei-Zustands-Code. Ersetzen Sie nicht das eine durch das andere und behandeln Sie kein Ergebnis ungleich Null als Wert von true.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erster Aufruf und Ergebnis – direktes Drehbuch

**Parameter und Ablauf:**

- Führen Sie das angegebene C#-Skript aus. Die Zahl 0 bezeichnet dort, wo sie übergeben wird, den Index; Leere Klammern bedeuten keine Argumente. Der Text Print ist nur eine Beispielnachricht.
- Erstellen Sie vor den Beispielen separat die angegebenen Worker.csx-Dateien. Ein ungültiger/unzugänglicher Pfad, ein ungeeigneter Hauptpfad, ein deaktivierter C# oder ein deaktivierter Parallellauf führen zu einem Fehler. Wenn der vorherige Lauf immer noch gestoppt ist, ist ein verzögerter Wiederholungsversuch möglich; Das Akzeptieren des Anfangs bedeutet nicht die Vollendung. Ein kurzes Skript kann beendet werden, bevor die zurückgegebene Menge gelesen wird.
- int: Anzahl der aktiven Läufe nach einem akzeptierten Lauf; 65535 (0xFFFF) = Startfehler. Dies ist weder der Index des neuen Skripts noch bool noch das Ergebnis der Vervollständigung.
- Obligatorisch ScriptPath ist eine Zeichenfolge. Der relative Pfad beginnt im Ordner AutoLoad dieses Clients; Der absolute Pfad ist akzeptabel. Schließen Sie Pfade mit Leerzeichen in Anführungszeichen ein. Sie benötigen .csx mit einem Top-Level-Code oder einen regulären .cs/.csproj mit einem unterstützten Einstiegspunkt C#.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Verwendung in einer Schleife oder Bedingung – Skriptfunktion

**Parameter und Ablauf:**

- Dies ist ein konkretes Beispiel für die gemeinsame Nutzung von Befehlen. Die Array-Indizierung beginnt bei Null; Bitte überprüfen Sie die Länge vor der Handhabung. UO.Wait(250) wartet dort, wo es verwendet wird, 250 Millisekunden.
- Erstellen Sie vor den Beispielen separat die angegebenen Worker.csx-Dateien. Ein ungültiger/unzugänglicher Pfad, ein ungeeigneter Hauptpfad, ein deaktivierter C# oder ein deaktivierter Parallellauf führen zu einem Fehler. Wenn der vorherige Lauf immer noch gestoppt ist, ist ein verzögerter Wiederholungsversuch möglich; Das Akzeptieren des Anfangs bedeutet nicht die Vollendung. Ein kurzes Skript kann beendet werden, bevor die zurückgegebene Menge gelesen wird.
- int: Anzahl der aktiven Läufe nach einem akzeptierten Lauf; 65535 (0xFFFF) = Startfehler. Dies ist weder der Index des neuen Skripts noch bool noch das Ergebnis der Vervollständigung.
- Obligatorisch ScriptPath ist eine Zeichenfolge. Der relative Pfad beginnt im Ordner AutoLoad dieses Clients; Der absolute Pfad ist akzeptabel. Schließen Sie Pfade mit Leerzeichen in Anführungszeichen ein. Sie benötigen .csx mit einem Top-Level-Code oder einen regulären .cs/.csproj mit einem unterstützten Einstiegspunkt C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Unter Main befindet sich die gesamte Funktion. Seine Parameter und sein Ergebnis werden getrennt vom aufgerufenen API-Befehl erläutert.
- TryStartCSharp vergleicht das Ergebnis mit 65535 und gibt true/false zurück. Es wartet nicht auf den Abschluss und wandelt die Menge nicht in einen Index um.
- int: Anzahl der aktiven Läufe nach einem akzeptierten Lauf; 65535 (0xFFFF) = Startfehler. Dies ist weder der Index des neuen Skripts noch bool noch das Ergebnis der Vervollständigung.
- Obligatorisch ScriptPath ist eine Zeichenfolge. Der relative Pfad beginnt im Ordner AutoLoad dieses Clients; Der absolute Pfad ist akzeptabel. Schließen Sie Pfade mit Leerzeichen in Anführungszeichen ein. Sie benötigen .csx mit einem Top-Level-Code oder einen regulären .cs/.csproj mit einem unterstützten Einstiegspunkt C#.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
