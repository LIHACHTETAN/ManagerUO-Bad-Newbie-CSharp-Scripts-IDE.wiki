[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

Ändert den Text einer Zeile; Ein separates Formular mit einem Argument gibt die Untergrenze der Suche an.

## Parameter

- `index` – Für Formular (Index, Text): aktueller Index von 0, wobei 0 eine neue Zeile ist. Für Formular (Index): Anzahl der alten Zeilen, die vom Anfang des internen Puffers übersprungen wurden, nicht Index Journal; 0 hebt die Einschränkung auf. Die negative Ein-Argument-Grenze ist auf 0 beschränkt.
- `StringIndex` – Der Name des Index in der kompatiblen Protokollierung mit zwei Argumenten: der aktuelle Index Journal von 0.
- `text` – Neuer Text einer vorhandenen Zeile, einschließlich einer Leerzeile. Erforderlich im Textersetzungsformular.
- `Text` – Gleicher Textwert bei kompatibler Registrierung.

## Rückgabewert

void – kein Rückgabewert. Wenn der Index ungültig ist, ändert die Form mit zwei Argumenten nichts. Die Ein-Argument-Form ändert den Text nicht.

## Verhalten

- Der Ersatz erfolgt lokal, es wird nichts an den Server gesendet. Die Felder „Autor/Zeit“ bleiben erhalten. Ein bereits ausgewählter Text-Snapshot bleibt unverändert, bis das Journal oder die Suche wiederholt wird.
- Die Ein-Argument-Grenze ist eine veraltete Erweiterung: die Anzahl der alten Zeilen im aktuellen Puffer; Wenn Datensätze verdrängt/gelöscht werden, ändert sich ihre Bedeutung. Für eine zuverlässige Grenze zwischen Aktionen verwenden Sie InJournalBetweenTimes mit Now().

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Letzte Zeile markieren – direktes Skript

**Parameter und Ablauf:**

- 0 – neue Zeile; Das zweite Argument ist der neue Volltext.
- Dadurch ändert sich der lokale Puffer. Zwischen Lesen und Schreiben können neue Nachrichten eintreffen; der Index ist nicht konstant ID.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Text durch leere Zeichenfolge ersetzen – Skriptfunktion

**Parameter und Ablauf:**

- Eine leere Zeile ersetzt den Text, entfernt jedoch weder den Eintrag noch seinen Autor.
- Ungültiger Index wird übersprungen. existiert kann true sein, auch mit text="".

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3. Suchbeschränkung entfernen – Skriptklasse

**Parameter und Ablauf:**

- Ein Argument 0 bedeutet, alte Zeilen nicht zu überspringen; Dies ist eine andere Form des Befehls.
- Suche ohne Einschränkungen und ohne Berücksichtigung der Groß-/Kleinschreibung. Durch dieses Formular wird kein Text ersetzt.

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
