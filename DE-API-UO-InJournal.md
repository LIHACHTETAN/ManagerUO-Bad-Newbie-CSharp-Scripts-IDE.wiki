[Українська](API-UO-InJournal) · [Русский](RU-API-UO-InJournal) · [English](EN-API-UO-InJournal) · [Deutsch](DE-API-UO-InJournal) · [Français](FR-API-UO-InJournal) · [Italiano](IT-API-UO-InJournal) · [Español](ES-API-UO-InJournal) · [繁體中文](ZH-TW-API-UO-InJournal) · [日本語](JA-API-UO-InJournal) · [한국어](KO-API-UO-InJournal)

# UO.InJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.InJournal(object? arg0);
int UO.InJournal(object? arg0, object? arg1);
int UO.InJournal(object? arg0, object? arg1, object? arg2);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.InJournal(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.

## Parameter

- `pattern` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `Convert.ToString` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `maxLinesOrIgnoreCase` – Nur die Form von zwei Argumenten: -1 – das gesamte verfügbare Protokoll, ohne Berücksichtigung der Groß-/Kleinschreibung; 0 – keine Leitungen prüfen; positive Zahl – prüfen Sie nicht mehr als diese Anzahl der letzten Zeilen, Groß-/Kleinschreibung beachten. Andere negative Werte sind auf 0 begrenzt.
- `serial` – Das dritte und die folgenden Argumente enthalten die erweiterte Form. Das zweite Argument dieser Form ist der numerische serial des Nachrichtenautors, nicht graphic/type. -1 deaktiviert den Filter; 0 wählt serial=0. Ein Hex-String, der eine Zahl enthält, wird ebenfalls in eine Zahl umgewandelt; Der Objektaliasname ist hier nicht zulässig.
- `color` – Das dritte Argument der erweiterten Form ist numerisch UO hue; -1 oder 0xFFFF deaktiviert den Filter. 0 wählt hue=0. Das ist nicht RGB.
- `startTime` – Optionales Startlabel Now(), int in Millisekunden. Bei einem positiven endTime bedeutet der Wert startTime=0 den Beginn der Ausführung. Fehlen beide Markierungen/nicht positiv, gibt es keinen Zeitfilter.
- `endTime` – Optionales Endlabel Now(), int in Millisekunden. Abwesend oder 0 – aktuelle Uhrzeit. Die Reihenfolge der positiven Grenzen ist nicht von Bedeutung. Die Zukunftsbezeichnung ist auf die aktuelle Zeit beschränkt.
- `newestOnly` – Optional bool, Standard false. true stoppt die Suche nach der ersten Übereinstimmung; LineCount dann 0 oder 1. false zählt alle übereinstimmenden Zeilen und wählt immer noch die neueste aus.
- `caseSensitive` – Optionale erweiterte Form bool, Standard false. Bei true wird die Groß-/Kleinschreibung beachtet. Bei einem Nur-Muster-Formular hingegen muss immer die Groß-/Kleinschreibung beachtet werden.

## Rückgabewert
int: 0 – es gibt keine passende Linie; Eine positive Zahl ist die Position des neuesten übereinstimmenden Eintrags, gezählt vom Ende des gesamten Protokolls, beginnend mit 1. Dabei handelt es sich nicht um die Anzahl der Übereinstimmungen oder die Anzahl der Musteralternativen. Für den Nullindex verwenden Sie LineIndex/GetFoundedTextIndex, für die Anzahl der Übereinstimmungen verwenden Sie LineCount, für die alternative Zahl verwenden Sie GetFoundedTextID. Nachfolgende neue Nachrichten können den Index ändern, die gespeicherten Felder des ausgewählten Datensatzes bleiben jedoch verfügbar.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Die Suche erwartet keinen neuen Text. Das leere Muster im aktuellen InJournal passt zu jeder Zeichenfolge, gibt ID jedoch keine Alternative; Um nach Zeichenfolgen zu suchen, verwenden Sie HighJournal/LowJournal.
- Die Form mit zwei Argumenten gibt den Grenzwert/Fall an, nicht serial. Für serial ist es zwingend erforderlich, auch Farbe zu übergeben. Ein Ein-Argument SetJournalLine kann den Suchbereich einschränken.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Now() stellt den Host der aktuellen Ausführung bereit: Dies ist eine ganzzahlige Anzahl von Millisekunden derselben nativen Uhr, die das Protokoll verwendet. Ersetzen Sie es nicht durch Environment.TickCount, Unix-Zeit oder Ihre eigene Stoppuhr: Der Ursprung wird anders sein. Rufen Sie in einem normalen .cs/.csproj-Programm context.Now() für die übergebenen CSharpScriptGlobals auf.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Prüfen Sie die Groß- und Kleinschreibung der Nachricht – direktes Skript

**Parameter und Ablauf:**

- Muster=Sie sehen, es handelt sich um eine Teilzeichenfolge. Die Groß-/Kleinschreibung ist wichtig. „found=0“ bedeutet „abwesend“.
- Der Text wird aus dem gefundenen Eintrag kopiert; Das Eintreffen einer neuen Nachricht ersetzt diese nicht.

```csharp
var found = UO.InJournal("You see");
if (Truth(found > 0))
{
    var text = UO.GetFoundedText();
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Bei Mehrfachauswahl wird die Groß-/Kleinschreibung nicht beachtet – Skriptfunktion

**Parameter und Ablauf:**

- Das zweite Argument -1 entfernt die Zeilenbeschränkung und deaktiviert die Groß-/Kleinschreibung.
- Ergebnis=0 für Erfolg, 1 für fehlgeschlagen; Dies ist die Nummer der Alternative, nicht die ID des Sprechers.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.InJournal("success|failed", -1);
    if (Truth(found > 0))
    {
        var outcome = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(outcome));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Überprüfen Sie nur die letzten zwanzig Zeilen – Skriptklasse

**Parameter und Ablauf:**

- 20 – maximale Anzahl der zu prüfenden Zeilen, Groß-/Kleinschreibung ist wichtig. Übereinstimmungen – die Anzahl der übereinstimmenden Zeilen im überprüften Bereich.
- gefunden enthält die Position plus 1, keine Übereinstimmungen. Das Schreiben von Diagnosetext kann ebenfalls zum Protokoll hinzugefügt werden.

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
        var found = UO.InJournal("bank", 20);
        var matches = UO.LineCount();
        UO.Print("Matches: " + Convert.ToString(matches));
        return null;
    }
}
```

### 4. Alle erweiterten Optionen – direktes Skript

**Parameter und Ablauf:**

- serial=0x00001234 – Beispiel des Autors, Farbe=0x0044 – hue. Durch reale Werte ersetzen. gestartet/endTime – Millisekundenmarkierungen.
- true stoppt die Suche in der ersten Zeile; Bei false wird die Groß-/Kleinschreibung nicht beachtet. 350 ms separat wartend, InJournal wartet nicht selbst.

```csharp
var started = Now();
UO.Wait(350);
var found = UO.InJournal("hello", 0x00001234, 0x0044, started, Now(), true, false);
if (Truth(found > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Nur nach Zeit filtern – Skriptfunktion

**Parameter und Ablauf:**

- serial=-1 und color=-1 deaktivieren beide Filter. Zwei Markierungen begrenzen die Zeit.
- newestOnly und caseSensitive entfallen: false und false. Ohne Übereinstimmung wird 0 zurückgegeben.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = Now();
    UO.Wait(100);
    var found = UO.InJournal("notice", -1, -1, started, Now());
    if (Truth(found == 0))
    {
        UO.Print("No matching message");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
