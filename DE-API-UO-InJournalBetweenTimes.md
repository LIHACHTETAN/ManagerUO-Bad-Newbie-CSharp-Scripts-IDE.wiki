[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.

## Parameter

- `pattern` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `text` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `startTime` – Obligatorische Bezeichnung Now(): int Millisekunden ab dem Start der Laufzeit. 0 – Beginn der Ausführung. Dabei handelt es sich nicht um das Alter des Datensatzes oder das Bruchdatum LineTime.
- `endTime` – Optionale Now()-Endbezeichnung. Wenn es weggelassen wird oder nicht positiv ist, wird die aktuelle Zeit verwendet. Positive Grenzen können in umgekehrter Reihenfolge übermittelt werden; Die zukünftige Grenze ist auf die aktuelle Zeit begrenzt.
- `limit` – Optionales viertes Argument: -1 – keine Einschränkung und keine Berücksichtigung der Groß-/Kleinschreibung; positive Zahl – maximale Zeilenzahl im Intervall, Groß-/Kleinschreibung beachten; 0 und negative Werte außer -1 – Zeichenfolgen werden nicht überprüft.
- `maxLinesOrIgnoreCase` – Ein anderer Name für das vierte Argument zur Begrenzung bei der kompatiblen Registrierung: -1 deaktiviert die Begrenzung und Groß-/Kleinschreibung, andernfalls nicht negative Zeilenbegrenzung.

## Rückgabewert
int: 0 – es gibt keine passende Linie; Eine positive Zahl ist die Position des neuesten übereinstimmenden Eintrags, gezählt vom Ende des gesamten Protokolls, beginnend mit 1. Dabei handelt es sich nicht um die Anzahl der Übereinstimmungen oder die Anzahl der Musteralternativen. Für den Nullindex verwenden Sie LineIndex/GetFoundedTextIndex, für die Anzahl der Übereinstimmungen verwenden Sie LineCount, für die alternative Zahl verwenden Sie GetFoundedTextID. Nachfolgende neue Nachrichten können den Index ändern, die gespeicherten Felder des ausgewählten Datensatzes bleiben jedoch verfügbar.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Bei Formularen mit zwei oder drei Argumenten muss die Groß-/Kleinschreibung beachtet werden. Ränder sind enthalten. Durch die Berechnung des Intervalls wird das Skript nicht angehalten.
- Übergeben Sie hier ganze Beschriftungen an Now(). LineTime gibt eine andere Einheit zurück. Primärverzeichnis: .

Now() stellt den Host der aktuellen Ausführung bereit: Dies ist eine ganzzahlige Anzahl von Millisekunden derselben nativen Uhr, die das Protokoll verwendet. Ersetzen Sie es nicht durch Environment.TickCount, Unix-Zeit oder Ihre eigene Stoppuhr: Der Ursprung wird anders sein. Rufen Sie in einem normalen .cs/.csproj-Programm context.Now() für die übergebenen CSharpScriptGlobals auf.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Nachrichten nach Aktion prüfen – direktes Skript

**Parameter und Ablauf:**

- Der gestartete Wert wird bis UseSkill gespeichert. endTime weggelassen – bis zum aktuellen Zeitpunkt; „hidden“ ist ein Beispiel für serverseitigen Text.
- Der Fall wird berücksichtigt. Die Nachricht stellt keinen Beweis für den aktuellen Status dar; UO.Hidden() liest den Status des Charakters.

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Festes Intervall ab Start – Skriptfunktion

**Parameter und Ablauf:**

- startTime=0 — Beginn der Ausführung; beendet – gespeicherte Endbezeichnung in Millisekunden.
- Neue Nachrichten nach dem Ende werden nicht berücksichtigt. Auch alte Datensätze vor der Laufzeit liegen außerhalb des Intervalls.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3. Alternativen ohne Berücksichtigung von Intervallen und Groß-/Kleinschreibung – Skriptklasse

**Parameter und Ablauf:**

- Der letzte -1 entfernt die Zeilenbegrenzung und deaktiviert die Groß-/Kleinschreibung. Das dritte Argument ist die Endbezeichnung, nicht die Verzögerung.
- Ergebnis ID: 0 für Erfolg, 1 für fehlgeschlagen. Überprüfung gefunden > 0 ist erforderlich.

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
