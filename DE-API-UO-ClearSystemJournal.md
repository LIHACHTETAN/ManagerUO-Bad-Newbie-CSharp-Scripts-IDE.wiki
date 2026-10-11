[Українська](API-UO-ClearSystemJournal) · [Русский](RU-API-UO-ClearSystemJournal) · [English](EN-API-UO-ClearSystemJournal) · [Deutsch](DE-API-UO-ClearSystemJournal) · [Français](FR-API-UO-ClearSystemJournal) · [Italiano](IT-API-UO-ClearSystemJournal) · [Español](ES-API-UO-ClearSystemJournal) · [繁體中文](ZH-TW-API-UO-ClearSystemJournal) · [日本語](JA-API-UO-ClearSystemJournal) · [한국어](KO-API-UO-ClearSystemJournal)

# UO.ClearSystemJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ClearSystemJournal();
```

Entfernt Zeilen mit dem Autorennamen System.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

## Verhalten

- Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index wird jedoch zu -1.
- Das System wird anhand des Namens des Autors erkannt, Groß- und Kleinschreibung wird nicht beachtet. Dies ist der allgemeine Journalfilter von ClassicUO.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Ausgewählten Protokollbereich löschen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Es werden nur die Systemzeilen entfernt.
- Der letzte Suchzähler wird zu 0; Print kann nach dem Löschen eine neue Zeile hinzufügen.

```csharp
UO.ClearSystemJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2. Vor dem Warten löschen – Skriptfunktion

**Parameter und Ablauf:**

- Das Löschen erfolgt, bevor der Zeitstempel gespeichert wird. 1000 – begrenzte Wartezeit in Millisekunden.
- Um alte Nachrichten auszuschließen, reicht in der Regel ein Zeitstempel aus; Die Bereinigung betrifft auch andere Skripte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearSystemJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3. Aktivieren Sie „Ausgewählten Eintrag zurücksetzen – Skriptklasse“.

**Parameter und Ablauf:**

- Nach dem Bereinigen durch das aktuelle Skript index=-1, auch wenn nur ein Teil des Puffers gelöscht wurde.
- Die Textvariable speichert die zuvor gelesene Kopie und GetFoundedText wurde bereits gelöscht.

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
        var text = UO.Journal(0);
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
