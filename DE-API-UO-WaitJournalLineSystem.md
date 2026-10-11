[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

Wartet auf eine passende Nachricht mit dem Namen des Autors System.

## Parameter

- `StartTime` – Erforderliches Startlabel: int Now() in Millisekunden, 0 – Beginn der Ausführung. Ebenfalls akzeptiert wird das Datum double OLE ab LineTime (moderne Daten 20000…100000 Tage). Ganze 20000…100000 sind immer Millisekunden, kein Datum. Geben Sie nicht das Alter des Eintrags an.
- `Convert.ToString` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage. Suche ohne Berücksichtigung der Groß-/Kleinschreibung.
- `MaxWaitTimeMS` – Obligatorisches int-Timeout in Millisekunden; Ein positiver Wert begrenzt das Warten, 0 bedeutet Warten ohne Begrenzung. Negative Werte sind auf 0 begrenzt. Das Anhalten des Skripts unterbricht die Wartezeit.

## Rückgabewert

bool - true, wenn der Text gefunden wird, false, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Dies ist kein Index oder eine Größe. Boolesche Werte können im Skript auch als 1/0 angezeigt werden.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Die anfängliche Grenze ist beim Aufruf festgelegt, die Abfrage erfolgt ungefähr alle 25 ms. Die Vorfreude selbst löst die Fertigkeit oder den Gegenstand nicht aus. LineCount nach dem Warten bezieht sich auf die letzte Suche.
- In dieser Anpassung wird System durch den Namen des Autors identifiziert, wobei die Groß- und Kleinschreibung nicht beachtet wird. Das Team arbeitet mit der allgemeinen Zeitschrift ClassicUO zusammen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Warten auf ein gespeichertes Label – direktes Skript

**Parameter und Ablauf:**

- begonnen – die Grenze vor dem Warten. 3000 – maximale Wartezeit in Millisekunden. Das Muster enthält zwei Ergebnisse.
- false – Text wurde innerhalb dieses Zeitraums nicht gefunden; Der Server hätte eine andere Formulierung verwenden können.

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Kurzer Check ab Ausführungsbeginn – Script-Funktion

**Parameter und Ablauf:**

- 0 – Start der Laufzeit, Timeout nicht deaktivieren. 100 – Zeitüberschreitung.
- Die gefundene Zeile befindet sich möglicherweise bereits vor dem Anruf im Protokoll.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Kalendergrenze der ausgewählten Zeile – Skriptklasse

**Parameter und Ablauf:**

- Stempel speichert double LineTime ohne Konvertieren.ToInt32/Konvertieren.ToString: Dies ist ein Kalenderdatum, nicht Now(). 1500 – Millisekunden warten.
- Der Rand ist aktiviert. Die ausgewählte Zeichenfolge selbst kann geeignet sein, wenn sie eine Antwort enthält.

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
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
