[Українська](API-UO-GetJournalSerial) · [Русский](RU-API-UO-GetJournalSerial) · [English](EN-API-UO-GetJournalSerial) · [Deutsch](DE-API-UO-GetJournalSerial) · [Français](FR-API-UO-GetJournalSerial) · [Italiano](IT-API-UO-GetJournalSerial) · [Español](ES-API-UO-GetJournalSerial) · [繁體中文](ZH-TW-API-UO-GetJournalSerial) · [日本語](JA-API-UO-GetJournalSerial) · [한국어](KO-API-UO-GetJournalSerial)

# UO.GetJournalSerial

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetJournalSerial(object? arg0);
```

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

## Parameter

- `index` – Obligatorisch int – aktueller Index: 0 bedeutet die neueste Zeile, 1 – die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante des Musters und kein positives Ergebnis von InJournal.

## Rückgabewert

string - serial des Autors als 0x00001234; wenn der Index 0x00000000 falsch ist.

## Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Neues Datensatzfeld – Direktskript

**Parameter und Ablauf:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- string - serial des Autors als 0x00001234; wenn der Index 0x00000000 falsch ist.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Feld „Vorheriger Datensatz“ – Skriptfunktion

**Parameter und Ablauf:**

- 1 ist die vorherige Zeile, nicht serial=1.
- Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* wird nicht verändert.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Wert vor der nächsten Aktion speichern – Skriptklasse

**Parameter und Ablauf:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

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
        var value = UO.GetJournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
