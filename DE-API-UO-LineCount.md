[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.LineCount();
```

Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0 wenn es keine Übereinstimmungen gibt; für newestOnly=true nicht mehr als 1. Dabei handelt es sich nicht um die Anzahl der Zeilen im gesamten Protokoll, noch um die Anzahl des Vorkommens einer Teilzeichenfolge in einer Nachricht, noch um die Position des gefundenen Textes.

## Verhalten

- Die Suche berücksichtigt Grenzwert, Zeit, serial, hue und ein Argument SetJournalLine. Direkt Journal/GetJournal berechnet den Zähler nicht neu. Durch die Reinigung wird es zurückgesetzt. Der Zähler gehört zur Bridge des aktuellen Skripts.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Alle Übereinstimmungen sind direkte Skripte

**Parameter und Ablauf:**

- Unbegrenzt suchen und registrieren. Es werden die Linien gezählt, nicht die Anzahl der Erze innerhalb der Linie.
- Ergebnis – Position plus 1; Streichhölzer - eine separate Menge.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2. Übereinstimmungen zwischen den letzten zehn Zeilen sind eine Funktion des Skripts

**Parameter und Ablauf:**

- 10 – maximale Anzahl der zu prüfenden Zeilen; Fall berücksichtigt wird.
- Die Anzahl kann von 0 bis 10 reichen, auch wenn es noch viel mehr ältere Übereinstimmungen gibt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3. Frühe Abschlusssuche – Skriptklasse

**Parameter und Ablauf:**

- serial/Farbe=-1, Zeit=0/0 – Filter sind deaktiviert. true stoppt die Suche bei der ersten passenden Zeile.
- checkedMatches ist gleich 0 oder 1 und gibt nicht die Gesamtzahl der Übereinstimmungen im gesamten Protokoll an.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
