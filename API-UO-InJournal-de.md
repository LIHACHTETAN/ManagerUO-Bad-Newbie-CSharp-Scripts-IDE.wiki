# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.

## Genaue Syntax

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## Parameter

- `pattern` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `Str` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `maxLinesOrIgnoreCase` — Nur die Form von zwei Argumenten: -1 – das gesamte verfügbare Protokoll, ohne Berücksichtigung der Groß- und Kleinschreibung; 0 – keine Zeilen prüfen; positive Zahl – prüfen Sie nicht mehr als diese Anzahl der letzten Zeilen, Groß-/Kleinschreibung beachten. Andere negative Werte sind auf 0 beschränkt.
- `serial` — Das dritte und die folgenden Argumente umfassen die erweiterte Form. Das zweite Argument dieses Formulars ist der numerische serial des Nachrichtenautors, nicht graphic/type. -1 deaktiviert den Filter; 0 wählt serial=0. Hex-String mit einer Zahl wird ebenfalls in eine Zahl umgewandelt; Der Objektaliasname ist hier nicht zulässig.
- `color` — Das dritte Argument der erweiterten Form ist der numerische Wert UO hue; -1 oder 0xFFFF deaktiviert den Filter. 0 wählt hue=0. Das ist nicht RGB.
- `startTime` — Optionales Startlabel Now(), Integer in Millisekunden. Bei Angabe eines positiven endTime bedeutet der Wert startTime=0 den Beginn der Ausführung. Fehlen beide Markierungen/nicht positiv, gibt es keinen Zeitfilter.
- `endTime` — Optionales Endlabel Now(), Integer in Millisekunden. Abwesend oder 0 – aktuelle Uhrzeit. Die Reihenfolge der positiven Grenzen ist nicht von Bedeutung. Die Zukunftsbezeichnung ist auf die aktuelle Zeit beschränkt.
- `newestOnly` — Optional Boolean, Standard FALSE. TRUE stoppt die Suche nach der ersten Übereinstimmung; LineCount, dann 0 oder 1. FALSE zählt alle übereinstimmenden Zeilen und wählt immer noch die neueste aus.
- `caseSensitive` — Optionale erweiterte Form Boolean, Standard FALSE. Bei TRUE wird die Groß-/Kleinschreibung beachtet. Bei der reinen pattern-Form hingegen muss immer die Groß-/Kleinschreibung beachtet werden.

## Rückgabewert

Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1 ist der neueste Eintrag, 2 ist der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Schauen Sie sich result > 0 an. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dieser BASIC API verwendet den Index plus 1; Null bedeutet keine Übereinstimmung.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Die Suche erwartet keinen neuen Text. Das leere Muster im aktuellen InJournal entspricht einer beliebigen Zeichenfolge, gibt jedoch keine ID-Alternative an. Um nach Zeichenfolgen zu suchen, verwenden Sie HighJournal/LowJournal.
- Die Form mit zwei Argumenten gibt den Grenzwert/das Register an, nicht serial. Für serial ist es zwingend erforderlich, auch color zu übertragen. Der Ein-Argument-SetJournalLine kann den Suchbereich einschränken.
- Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. InJournal

Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.

Eingetragene Formulare:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InJournal`.

#### 2. InJournal

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Suche erwartet keinen neuen Text. Das leere Muster im aktuellen InJournal entspricht einer beliebigen Zeichenfolge, gibt jedoch keine ID-Alternative an. Um nach Zeichenfolgen zu suchen, verwenden Sie HighJournal/LowJournal.

Getestetes Fragment C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InJournal`.

#### 3. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Form mit zwei Argumenten gibt den Grenzwert/das Register an, nicht serial. Für serial ist es zwingend erforderlich, auch color zu übertragen. Der Ein-Argument-SetJournalLine kann den Suchbereich einschränken.

Getestetes Fragment C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 4. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Verifiziertes Fragment C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 5. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Verifiziertes Fragment C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

#### 6. Register

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

Verifiziertes Fragment C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Register`.

Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1 ist der neueste Eintrag, 2 ist der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Schauen Sie sich result > 0 an. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dieser BASIC API verwendet den Index plus 1; Null bedeutet keine Übereinstimmung.


## Beispiele

### Überprüfen Sie die Nachricht auf Groß- und Kleinschreibung

```vb
# Überprüfen Sie die Nachricht auf Groß- und Kleinschreibung
#
# Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # pattern=You see ist ein Teilstring, Groß- und Kleinschreibung ist wichtig. found=0 bedeutet Abwesenheit.
    # Der Text wird aus dem gefundenen Eintrag kopiert; Das Eintreffen einer neuen Nachricht ersetzt diese nicht.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- pattern=You see ist ein Teilstring, Groß- und Kleinschreibung ist wichtig. found=0 bedeutet Abwesenheit.
- Der Text wird aus dem gefundenen Eintrag kopiert; Das Eintreffen einer neuen Nachricht ersetzt diese nicht.

### Bei Mehrfachauswahl wird die Groß-/Kleinschreibung nicht beachtet

```vb
# Bei Mehrfachauswahl wird die Groß-/Kleinschreibung nicht beachtet
#
# Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # Das zweite Argument -1 entfernt die Zeilenbeschränkung und deaktiviert die Groß-/Kleinschreibung.
    # outcome=0 für success, 1 für failed; Dies ist die Nummer der Alternative, nicht die ID des Sprechers.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das zweite Argument -1 entfernt die Zeilenbeschränkung und deaktiviert die Groß-/Kleinschreibung.
- outcome=0 für success, 1 für failed; Dies ist die Nummer der Alternative, nicht die ID des Sprechers.

### Überprüfen Sie nur die letzten zwanzig Zeilen

```vb
# Überprüfen Sie nur die letzten zwanzig Zeilen
#
# Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # 20 – maximale Anzahl der zu prüfenden Zeilen, Groß-/Kleinschreibung ist wichtig. matches – Anzahl geeigneter Zeilen in
    # überprüfter Bereich.
    # found enthält die Position plus 1, nicht matches. Das Aufzeichnen von Diagnosetexten kann ebenfalls erfolgen
    # Füllen Sie das Magazin auf.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 20 – maximale Anzahl der zu prüfenden Zeilen, Groß-/Kleinschreibung ist wichtig. matches ist die Anzahl der übereinstimmenden Zeilen im überprüften Bereich.
- found enthält die Position plus 1, nicht matches. Das Schreiben von Diagnosetext kann ebenfalls zum Protokoll hinzugefügt werden.

### Alle erweiterten Optionen

```vb
# Alle erweiterten Optionen
#
# Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # serial=0x00001234 – Beispiel des Autors, color=0x0044 – hue. Durch reale Werte ersetzen.
    # started/endTime – Millisekundenmarkierungen.
    # TRUE stoppt die Suche in der ersten Zeile; Bei FALSE wird die Groß-/Kleinschreibung nicht beachtet. Warten auf 350 ms
    # separat wartet InJournal selbst nicht.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- serial=0x00001234 – Beispiel des Autors, color=0x0044 – hue. Durch reale Werte ersetzen. started/endTime – Millisekundenmarkierungen.
- TRUE stoppt die Suche in der ersten Zeile; Bei FALSE wird die Groß-/Kleinschreibung nicht beachtet. 350 wartet separat auf ms, InJournal wartet nicht auf sich selbst.

### Nur nach Zeit filtern

```vb
# Nur nach Zeit filtern
#
# Sucht im lokalen Protokoll nach einer Nachricht und speichert den gefundenen Datensatz mit seinen Feldern.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # serial=-1 und color=-1 deaktivieren beide Filter. Zwei Markierungen begrenzen die Zeit.
    # newestOnly und caseSensitive entfallen: FALSE und FALSE. Ohne Übereinstimmung wird 0 zurückgegeben.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- serial=-1 und color=-1 deaktivieren beide Filter. Zwei Markierungen begrenzen die Zeit.
- newestOnly und caseSensitive entfallen: FALSE und FALSE. Ohne Übereinstimmung wird 0 zurückgegeben.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
