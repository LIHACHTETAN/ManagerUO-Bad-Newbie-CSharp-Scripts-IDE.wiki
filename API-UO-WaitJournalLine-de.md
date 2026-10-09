# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Wartet auf eine passende Meldung im lokalen Protokoll.

## Genaue Syntax

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## Parameter

- `StartTime` — Erforderliches Startlabel: Integer Now() in Millisekunden, 0 ist der Start der Ausführung. Decimal OLE date von LineTime (moderne Daten 20000...100000 Tage) wird ebenfalls akzeptiert. Ganzzahlen 20000...100000 sind immer Millisekunden, kein Datum. Geben Sie nicht das Alter des Eintrags an.
- `Str` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage. Suche ohne Berücksichtigung der Groß-/Kleinschreibung.
- `MaxWaitTimeMS` — Obligatorisches Integer-Timeout in Millisekunden; Ein positiver Wert begrenzt das Warten, 0 bedeutet unbegrenztes Warten. Negative Werte sind auf 0 beschränkt. Das Anhalten des Skripts unterbricht die Wartezeit.

## Rückgabewert

Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Dies ist kein Index oder eine Größe. Boolesche Werte können im Skript auch als 1/0 erscheinen.

Logisches Ergebnis: 1 = TRUE, 0 = FALSE. Nach VAR result = Befehl(...) sind IF result = TRUE THEN und IF result = 1 THEN gleichwertig; entsprechend IF result = FALSE THEN und IF result = 0 THEN. TRUE/FALSE ohne Anführungszeichen. Einmal aufrufen und speichern: Ein weiterer Aufruf kann die Aktion wiederholen oder einen geänderten Zustand lesen.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Die anfängliche Grenze ist beim Aufruf festgelegt, die Abfrage erfolgt etwa alle 25 ms. Die Vorfreude selbst löst die Fertigkeit oder den Gegenstand nicht aus. LineCount nach dem Warten bezieht sich auf die letzte Suche.
- Um nur Systemzeichenfolgen zu filtern, verwenden Sie WaitJournalLineSystem.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Wartet auf eine passende Meldung im lokalen Protokoll.

Eingetragene Formulare:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die anfängliche Grenze ist beim Aufruf festgelegt, die Abfrage erfolgt etwa alle 25 ms. Die Vorfreude selbst löst die Fertigkeit oder den Gegenstand nicht aus. LineCount nach dem Warten bezieht sich auf die letzte Suche.

Getestetes Fragment C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Um nur Systemzeichenfolgen zu filtern, verwenden Sie WaitJournalLineSystem.

Getestetes Fragment C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `InJournalBetweenTimes`.

#### 5. Wait

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: 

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

Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Dies ist kein Index oder eine Größe. Boolesche Werte können im Skript auch als 1/0 erscheinen.


## Beispiele

### Warten auf gespeichertes Tag

```vb
# Warten auf gespeichertes Tag
#
# Wartet auf eine passende Meldung im lokalen Protokoll.
#
# Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Das ist nicht der Fall
# Index und nicht Menge. Boolesche Werte können im Skript auch als 1/0 erscheinen.

SUB Main()
    # started – Grenze vor dem Warten. 3000 – maximale Wartezeit in Millisekunden. Die Vorlage enthält zwei
    # Ergebnis.
    # FALSE – Text in diesem Zeitraum nicht gefunden; Der Server hätte eine andere Formulierung verwenden können.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- started – Grenze vor dem Warten. 3000 – maximale Wartezeit in Millisekunden. Das Muster enthält zwei Ergebnisse.
- FALSE – Text in diesem Zeitraum nicht gefunden; Der Server hätte eine andere Formulierung verwenden können.

### Ein kurzer Check vom Beginn der Ausführung an

```vb
# Ein kurzer Check vom Beginn der Ausführung an
#
# Wartet auf eine passende Meldung im lokalen Protokoll.
#
# Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Das ist nicht der Fall
# Index und nicht Menge. Boolesche Werte können im Skript auch als 1/0 erscheinen.

SUB Main()
    # 0 ist der Beginn von runtime, nicht das Timeout. 100 – Zeitüberschreitung.
    # Die gefundene Zeile befindet sich möglicherweise bereits vor dem Anruf im Protokoll.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der Beginn von runtime, nicht das Timeout. 100 – Zeitüberschreitung.
- Die gefundene Zeile befindet sich möglicherweise bereits vor dem Anruf im Protokoll.

### Kalendergrenze der ausgewählten Zeile

```vb
# Kalendergrenze der ausgewählten Zeile
#
# Wartet auf eine passende Meldung im lokalen Protokoll.
#
# Boolean – TRUE, wenn der Text gefunden wird, FALSE, wenn ein positiver Timeout ohne Übereinstimmung vorliegt. Das ist nicht der Fall
# Index und nicht Menge. Boolesche Werte können im Skript auch als 1/0 erscheinen.

SUB Main()
    # stamp speichert Decimal LineTime ohne CInt/STR: Dies ist ein Kalenderdatum, nicht Now(). 1500 —
    # Millisekunden Wartezeit.
    # Der Rand ist aktiviert. Die ausgewählte Zeichenfolge selbst kann geeignet sein, wenn sie response enthält.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- stamp speichert Decimal LineTime ohne CInt/STR: Dies ist ein Kalenderdatum, nicht Now(). 1500 – Millisekunden warten.
- Der Rand ist aktiviert. Die ausgewählte Zeichenfolge selbst kann geeignet sein, wenn sie response enthält.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
