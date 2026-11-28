[Українська](API-UO-WaitingForJournalText) · [Русский](RU-API-UO-WaitingForJournalText) · [English](EN-API-UO-WaitingForJournalText) · [Deutsch](DE-API-UO-WaitingForJournalText) · [Français](FR-API-UO-WaitingForJournalText) · [Italiano](IT-API-UO-WaitingForJournalText) · [Español](ES-API-UO-WaitingForJournalText) · [繁體中文](ZH-TW-API-UO-WaitingForJournalText) · [日本語](JA-API-UO-WaitingForJournalText) · [한국어](KO-API-UO-WaitingForJournalText)

# UO.WaitingForJournalText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase);
void UO.WaitingForJournalText(object? startTime, object? maxDelay, object? text, object? equals, object? ignoreCase, object? skillNameOrObjectId);
```

Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.

## Parameter

- `startTime` – Obligatorische Bezeichnung Now(), int Millisekunden ab dem Start der Laufzeit. Zeilen mit einer Beschriftung nicht kleiner als startTime werden überprüft; 0 umfasst Einträge mit der Bezeichnung Null.
- `maxDelay` – Obligatorische maximale Wartezeit in Millisekunden. 0 und negative Werte bedeuten einen sofortigen Durchgang und nicht ein unendliches Warten.
- `text` – Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `equals` – Optionaler int: 0 (Standard) – Teilzeichenfolge; Wert ungleich Null – der gesamte Text muss mit einer Alternative übereinstimmen.
- `ignoreCase` – Optionaler int: 0 (Standard) – Groß- und Kleinschreibung beachten; ungleich Null – ignorieren.
- `skillNameOrObjectId` – Optionaler Skill nach Name, serial/Hex-Zeichenfolge oder auflösbarem Objektalias. Zuerst wird der Name der Fertigkeit erkannt, andernfalls wird das Objekt verwendet. 0/leere Zeile deaktiviert die Aktion. Die Fertigkeit/der Gegenstand wird vor der Suche einmal ausgelöst.

## Rückgabewert

void – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Abschluss bedeutet GetFoundedTextIndex >= 0, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/Datensatz gelöscht. GetFoundedTextID zeigt die passende Alternative nur bei erfolgreicher Auswahl an.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Umfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das bool-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitingForJournalText");
UO.WaitingForJournalText(Now(), 2000, "notice");
```

### 1. Erwarten Sie einen Teilstring – direktes Skript

**Parameter und Ablauf:**

- startTime – vor dem Warten markieren; maxDelay=2000 ms; Vergleich von Teilzeichenfolgen unter Berücksichtigung der Groß- und Kleinschreibung.
- Der Befehl gibt nicht true/false zurück: Der ausgewählte Eintrag wird überprüft.

```csharp
var started = Now();
UO.WaitingForJournalText(started, 2000, "notice");
if (Truth(UO.GetFoundedTextIndex() >= 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Exakte Übereinstimmung ohne Groß- und Kleinschreibung – Skriptfunktion

**Parameter und Ablauf:**

- startTime=0; maxDelay=0 – ein Durchgang. equal=1 – vollständiger Text, ignoreCase=1 – keine Groß-/Kleinschreibung.
- Die Alternativnummer 0 oder 1 wird angezeigt; eine lange Zeile mit zusätzlichen Wörtern wird nicht funktionieren.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitingForJournalText(0, 0, "success|failed", 1, 1);
    if (Truth(UO.GetFoundedTextIndex() >= 0))
    {
        UO.Print(Convert.ToString(UO.GetFoundedTextID()));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Führen Sie den Skill aus und erwarten Sie das Ergebnis – die Skriptklasse

**Parameter und Ablauf:**

- Das sechste Argument von Hiding führt den Skill einmal aus. equal=0 – Teilzeichenfolge, ignoreCase=1 – kein Fall.
- Die Wörter „hidden/failed“ sind Beispiele. Ersetzen Sie sie durch den Text Ihres Servers. Anstelle einer Fertigkeit können Sie serial oder lastobject angeben, um den Gegenstand zu verwenden.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var started = Now();
        UO.WaitingForJournalText(started, 3000, "hidden|failed", 0, 1, "Hiding");
        if (Truth(UO.GetFoundedTextIndex() >= 0))
        {
            UO.Print(UO.GetFoundedText());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.WaitingForJournalText(startTime, maxDelay, text)` — `UO.WaitingForJournalText(Integer,Integer,String)`

**Parameter:** `startTime` (Integer), `maxDelay` (Integer), `text` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-6#helper-60c509d6f676290f).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

### `UO.WaitingForJournalText(startTime, maxDelay, text, equals)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer)`

**Parameter:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-7#helper-7079f0ee6b874760).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer)`

**Parameter:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-C#helper-ce2381fc2620aeb5).
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

### `UO.WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, skillNameOrObjectId)` — `UO.WaitingForJournalText(Integer,Integer,String,Integer,Integer,Any)`

**Parameter:** `startTime` (Integer), `maxDelay` (Integer), `text` (String), `equals` (Integer), `ignoreCase` (Integer), `skillNameOrObjectId` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](DE-Runtime-Helpers-A#helper-a2530ebebb1f3490).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](DE-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](DE-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillNameOrObjectId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](DE-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](DE-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](DE-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(entry.Timestamp)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`](DE-Runtime-Helpers-F#helper-f79bf12bbaa43b6e): `FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, timeout)))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)

        {

            int timeout = Math.Max(0, maxDelay);

            bool exactMatch = equals != 0;

            bool caseInsensitive = ignoreCase != 0;

            string pattern = text ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            SelectJournalEntry(null);



            TriggerWaitAction(skillNameOrObjectId);



            do

            {

                int journalCount = Math.Max(0, bridge.JournalEntryCount());

                for (int index = 0; index < journalCount; index++)

                {

                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);

                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);

                    if (lineTime < 0 || lineTime < startTime)

                        continue;



                    string journalText = entry.Text;

                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);

                    if (matchId >= 0)

                    {

                        SelectJournalEntry(entry);

                        foundedTextId = matchId;

                        return;

                    }

                }

                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));

            }

            while (true);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
