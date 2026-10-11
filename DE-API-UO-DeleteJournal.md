[Українська](API-UO-DeleteJournal) · [Русский](RU-API-UO-DeleteJournal) · [English](EN-API-UO-DeleteJournal) · [Deutsch](DE-API-UO-DeleteJournal) · [Français](FR-API-UO-DeleteJournal) · [Italiano](IT-API-UO-DeleteJournal) · [Español](ES-API-UO-DeleteJournal) · [繁體中文](ZH-TW-API-UO-DeleteJournal) · [日本語](JA-API-UO-DeleteJournal) · [한국어](KO-API-UO-DeleteJournal)

# UO.DeleteJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? arg0);
```

Entfernt Zeilen aus dem gemeinsam genutzten lokalen Protokoll.

## Parameter

- `text` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage. Optional nur für DeleteJournal: Bei der Übertragung werden übereinstimmende Zeichenfolgen ohne Berücksichtigung der Groß-/Kleinschreibung entfernt. Ohne Argument wird der gesamte Puffer gelöscht.

## Rückgabewert

void – kein Rückgabewert. Gibt nicht die Anzahl der gelöschten Zeilen zurück. Der Trefferzähler und die aktuelle Skriptauswahl werden zurückgesetzt.

## Verhalten

- Der gemeinsame Puffer steht allen Skripten zur Verfügung: Gelöschte Zeilen sind nicht mehr vorhanden. Snapshots, die zuvor von anderen Skripten gespeichert wurden, bleiben möglicherweise erhalten, ihr Index wird jedoch zu -1.
- Ohne Textfilter wird der gesamte Classic-UO-Puffer gelöscht, einschließlich System. Die lokale Protokolldatei und die Servermeldungen werden nicht gelöscht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Ausgewählten Protokollbereich löschen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Alle Zeilen des Shared Buffers werden gelöscht.
- Der letzte Suchzähler wird zu 0; Print kann nach dem Löschen eine neue Zeile hinzufügen.

```csharp
UO.DeleteJournal();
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
    UO.DeleteJournal();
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
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

### 4. Nur passenden Text entfernen – direktes Skript

**Parameter und Ablauf:**

- Text enthält zwei Teilzeichenfolgen. Zeilen von jedem von ihnen werden ohne Berücksichtigung der Groß- und Kleinschreibung gelöscht; Die restlichen Nachrichten bleiben bestehen.
- Found=0, wenn nach dem Löschen keine neuen passenden Nachrichten vorhanden sind. Das leere Muster in dieser Implementierung stimmt mit allen Zeichenfolgen überein.

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```
