# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.

## Genaue Syntax

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## Parameter

- `pattern` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `text` — Der gesuchte Teilstring oder mehrere Alternativen über |, zum Beispiel success|failed. Leerzeichen an den Rändern jeder Alternative werden entfernt, leere Alternativen werden übersprungen. Dies ist reiner Text, kein regulärer Ausdruck. Verwenden Sie eine nicht leere Vorlage.
- `startTime` — Erforderliche Bezeichnung Now(): Integer Millisekunden ab dem Start von runtime. 0 – Beginn der Ausführung. Dies ist nicht das Alter des Datensatzes oder das Bruchdatum LineTime.
- `endTime` — Optionales Endlabel Now(). Wenn es weggelassen wird oder nicht positiv ist, wird die aktuelle Zeit verwendet. Positive Grenzen können in umgekehrter Reihenfolge übermittelt werden; Die zukünftige Grenze ist auf die aktuelle Zeit begrenzt.
- `limit` — Optionales viertes Argument: -1 – keine Begrenzung und keine Berücksichtigung der Groß-/Kleinschreibung; positive Zahl – maximale Zeilenzahl im Intervall, Groß-/Kleinschreibung beachten; 0 und negative Werte außer -1 – Zeilen nicht prüfen.
- `maxLinesOrIgnoreCase` — Ein anderer Name für das vierte Argument von limit in der kompatiblen Registrierung lautet: -1 deaktiviert die Begrenzung und Groß-/Kleinschreibung, andernfalls die nicht negative Zeilenbegrenzung.

## Rückgabewert

Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1 ist der neueste Eintrag, 2 ist der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Schauen Sie sich result > 0 an. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dieser BASIC API verwendet den Index plus 1; Null bedeutet keine Übereinstimmung.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Bei Formularen mit zwei oder drei Argumenten muss die Groß-/Kleinschreibung beachtet werden. Ränder sind enthalten. Durch die Berechnung des Intervalls wird das Skript nicht angehalten.
- Übergeben Sie hier ganze Labels an Now(). LineTime gibt eine weitere Einheit zurück. Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. InJournalBetweenTimes

Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.

Eingetragene Formulare:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Bei Formularen mit zwei oder drei Argumenten muss die Groß-/Kleinschreibung beachtet werden. Ränder sind enthalten. Durch die Berechnung des Intervalls wird das Skript nicht angehalten.

Getestetes Fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Übergeben Sie hier ganze Labels an Now(). LineTime gibt eine weitere Einheit zurück. Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Übergeben Sie hier ganze Labels an Now(). LineTime gibt eine weitere Einheit zurück. Primärverzeichnis: 

Getestetes Fragment C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1 ist der neueste Eintrag, 2 ist der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Schauen Sie sich result > 0 an. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dieser BASIC API verwendet den Index plus 1; Null bedeutet keine Übereinstimmung.


## Beispiele

### Überprüfen Sie die Nachrichten nach der Aktion

```vb
# Überprüfen Sie die Nachrichten nach der Aktion
#
# Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # started wird bis UseSkill gespeichert. endTime weggelassen – bis zum aktuellen Zeitpunkt; hidden – Beispiel
    # Servertext.
    # Der Fall wird berücksichtigt. Die Nachricht stellt keinen Beweis für den aktuellen Status dar; UO.Hidden() liest den Zustand
    # Charakter.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- started wird bis UseSkill gespeichert. endTime weggelassen – bis zum aktuellen Zeitpunkt; hidden ist ein Beispiel für Servertext.
- Der Fall wird berücksichtigt. Die Nachricht stellt keinen Beweis für den aktuellen Status dar; UO.Hidden() liest den Status des Zeichens.

### Festes Intervall ab Start

```vb
# Festes Intervall ab Start
#
# Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # startTime=0 — Beginn der Ausführung; ended ist das gespeicherte Endlabel in Millisekunden.
    # Neue Nachrichten nach ended werden nicht berücksichtigt. Alte Einträge vor dem Start von runtime sind ebenfalls verfügbar
    # Intervall.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- startTime=0 — Beginn der Ausführung; ended ist das gespeicherte Endlabel in Millisekunden.
- Neue Nachrichten nach ended werden nicht berücksichtigt. Auch alte Rekorde vor dem Start von runtime liegen außerhalb des Intervalls.

### Intervall- und Groß-/Kleinschreibungs-Alternativen

```vb
# Intervall- und Groß-/Kleinschreibungs-Alternativen
#
# Sucht nach einer Zeichenfolge zwischen zwei Ausführungszeitstempeln und speichert den neuesten übereinstimmenden Eintrag.
#
# Integer – 0, wenn es keine Übereinstimmung gibt; andernfalls der aktuelle Index der neuesten übereinstimmenden Zeile plus 1 (1
# - der neueste Eintrag, 2 - der vorherige). Dies ist nicht die Anzahl der Übereinstimmungen oder serial. Überprüfen
# result > 0. Für Text verwenden Sie GetFoundedText(), für Mengen verwenden Sie LineCount(). Dabei
# BASIC API der Index plus 1 wird verwendet; Null bedeutet keine Übereinstimmung.

SUB Main()
    # Der letzte -1 entfernt die Zeilenbeschränkung und deaktiviert die Groß-/Kleinschreibung. Das dritte Argument ist das Endlabel,
    # keine Verzögerung.
    # Ergebnis ID: 0 für success, 1 für failed. Die Überprüfung von found > 0 ist erforderlich.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der letzte -1 entfernt die Zeilenbeschränkung und deaktiviert die Groß-/Kleinschreibung. Das dritte Argument ist die Endbezeichnung, nicht die Verzögerung.
- Ergebnis ID: 0 für success, 1 für failed. Die Überprüfung von found > 0 ist erforderlich.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
