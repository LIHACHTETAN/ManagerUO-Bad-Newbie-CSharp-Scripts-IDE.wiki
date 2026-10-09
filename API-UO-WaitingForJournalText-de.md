# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.

## Genaue Syntax

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## Parameter

- `startTime` — Obligatorische Bezeichnung Now(), Integer Millisekunden ab Beginn von runtime. Zeilen mit einer Beschriftung von mindestens startTime werden überprüft; 0 enthält Einträge mit der Bezeichnung Null.
- `maxDelay` — Obligatorische maximale Wartezeit in Millisekunden. 0 und negative Werte bedeuten einen sofortigen Durchgang statt einer unendlichen Wartezeit.
- `text` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `equals` — Optional Integer: 0 (Standard) – Teilzeichenfolge; Wert ungleich Null – der gesamte Text muss mit einer Alternative übereinstimmen.
- `ignoreCase` — Optional Integer: 0 (Standard) – Groß-/Kleinschreibung beachten; ungleich Null – ignorieren.
- `skillNameOrObjectId` — Optionaler Skill nach Name, serial/hex-Zeichenfolge oder auflösbarem Objektalias. Zuerst wird der Name der Fertigkeit erkannt, andernfalls wird das Objekt verwendet. 0/empty string deaktiviert die Aktion. Die Fertigkeit/der Gegenstand wird vor der Suche einmal ausgelöst.

## Rückgabewert

Unit – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Abschluss bedeutet GetFoundedTextIndex >= 0, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/Datensatz gelöscht. GetFoundedTextID zeigt die passende Alternative nur an, wenn die Auswahl erfolgreich ist.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Poll mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das Boolean-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WaitingForJournalText

Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.

Eingetragene Formulare:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitingForJournalText`.

#### 2. WaitingForJournalText

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Abfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das Boolean-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

Getestetes Fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitingForJournalText`.

#### 3. WaitingForJournalText

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Abfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das Boolean-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

Getestetes Fragment C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitingForJournalText`.

#### 4. WaitingForJournalText

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Abfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das Boolean-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

Getestetes Fragment C#:
```csharp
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

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitingForJournalText`.

#### 5. JournalEntryCount

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Abfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das Boolean-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

Getestetes Fragment C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `JournalEntryCount`.

#### 6. Wait

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Abfrage mit Pause bis 25 ms; Wenn Sie das Skript stoppen, wird es unterbrochen. Eine leere Liste mit Alternativen findet keinen Text. Für das Boolean-Ergebnis verwenden Sie WaitJournalLine mit seinen eigenen Parametern und der Bedeutung eines Null-Timeouts.

Getestetes Fragment C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `Wait`.

Unit – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Abschluss bedeutet GetFoundedTextIndex >= 0, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/Datensatz gelöscht. GetFoundedTextID zeigt die passende Alternative nur an, wenn die Auswahl erfolgreich ist.


## Beispiele

### Erwarten Sie einen Teilstring

```vb
# Erwarten Sie einen Teilstring
#
# Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.
#
# Unit – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Fertigstellung
# GetFoundedTextIndex >= 0 bedeutet, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/aufgezeichnet
# gelöscht. GetFoundedTextID zeigt die passende Alternative nur an, wenn die Auswahl erfolgreich ist.

SUB Main()
    # startTime – Vor dem Warten markieren; maxDelay=2000 ms; Vergleich von Teilzeichenfolgen unter Berücksichtigung der Groß- und Kleinschreibung.
    # Der Befehl gibt kein TRUE/FALSE zurück: Der ausgewählte Eintrag wird überprüft.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- startTime – Vor dem Warten markieren; maxDelay=2000 ms; Vergleich von Teilzeichenfolgen unter Berücksichtigung der Groß- und Kleinschreibung.
- Der Befehl gibt kein TRUE/FALSE zurück: Der ausgewählte Eintrag wird überprüft.

### Exakte Übereinstimmung ohne Hülle

```vb
# Exakte Übereinstimmung ohne Hülle
#
# Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.
#
# Unit – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Fertigstellung
# GetFoundedTextIndex >= 0 bedeutet, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/aufgezeichnet
# gelöscht. GetFoundedTextID zeigt die passende Alternative nur an, wenn die Auswahl erfolgreich ist.

SUB Main()
    # startTime=0; maxDelay=0 – ein Durchgang. equals=1 – vollständiger Text, ignoreCase=1 – keine Groß-/Kleinschreibung.
    # Die Alternativnummer 0 oder 1 wird angezeigt; eine lange Zeile mit zusätzlichen Wörtern wird nicht funktionieren.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- startTime=0; maxDelay=0 – ein Durchgang. equals=1 – vollständiger Text, ignoreCase=1 – keine Groß-/Kleinschreibung.
- Die Alternativnummer 0 oder 1 wird angezeigt; eine lange Zeile mit zusätzlichen Wörtern wird nicht funktionieren.

### Führen Sie den Skill aus und erwarten Sie Ergebnisse

```vb
# Führen Sie den Skill aus und erwarten Sie Ergebnisse
#
# Erwartet Text mit zusätzlichen Vergleichsmodi und optionalem Fertigkeits-/Gegenstandsstart.
#
# Unit – kein Rückgabewert, weisen Sie den Aufruf keiner Variablen zu. Nach Fertigstellung
# GetFoundedTextIndex >= 0 bedeutet, dass der ausgewählte Eintrag noch verfügbar ist; -1 – nicht gefunden/aufgezeichnet
# gelöscht. GetFoundedTextID zeigt die passende Alternative nur an, wenn die Auswahl erfolgreich ist.

SUB Main()
    # Das sechste Argument Hiding führt den Skill einmal aus. equals=0 – Teilzeichenfolge, ignoreCase=1 – ohne
    # registrieren.
    # Die Wörter hidden/failed sind Beispiele. Ersetzen Sie sie durch den Text Ihres Servers. Anstelle einer Fertigkeit können Sie auch angeben
    # serial oder lastobject, um den Artikel zu verwenden.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das sechste Argument Hiding führt den Skill einmal aus. equals=0 – Teilzeichenfolge, ignoreCase=1 – kein Fall.
- Die Wörter hidden/failed sind Beispiele. Ersetzen Sie sie durch den Text Ihres Servers. Anstelle einer Fertigkeit können Sie serial oder lastobject angeben, um den Gegenstand zu verwenden.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
