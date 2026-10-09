# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das timestamp-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

## Genaue Syntax

```text
UO.JournalTimer(index:Integer) -> Integer
```

## Parameter

- `index` — Obligatorisch Integer ist der aktuelle Index: 0 bedeutet die neueste Zeile, 1 bedeutet die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante der Vorlage und kein positives Ergebnis von InJournal.

## Rückgabewert

Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für die Aufnahme vor dem Start runtime; -1 für ungültigen Index/Zeit. Dies ist nicht das Alter der Aufnahme oder Zehntelsekunden UO.Timer().

## Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.
- Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. JournalTimer

Liest das timestamp-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

Eingetragene Formulare:
```text
UO.JournalTimer(index:Integer) -> Integer
```

Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.

Getestetes Fragment C#:
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `JournalTimer`.

Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für die Aufnahme vor dem Start runtime; -1 für ungültigen Index/Zeit. Dies ist nicht das Alter der Aufnahme oder Zehntelsekunden UO.Timer().


## Beispiele

### Neues Eingabefeld

```vb
# Neues Eingabefeld
#
# Liest das timestamp-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für Aufnahmen bis zu
# runtime starten; -1 für ungültigen Index/Zeit. Hierbei handelt es sich nicht um das Alter der Aufnahme und nicht um Zehntelsekunden
# UO.Timer().

SUB Main()
    # 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
    # Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für Aufnahmen bis zu
    # runtime starten; -1 für ungültigen Index/Zeit. Hierbei handelt es sich nicht um das Alter der Aufnahme und nicht um Zehntelsekunden
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für die Aufnahme vor dem Start runtime; -1 für ungültigen Index/Zeit. Dies ist nicht das Alter der Aufnahme oder Zehntelsekunden UO.Timer().

### Feld „Vorheriger Beitrag“.

```vb
# Feld „Vorheriger Beitrag“.
#
# Liest das timestamp-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für Aufnahmen bis zu
# runtime starten; -1 für ungültigen Index/Zeit. Hierbei handelt es sich nicht um das Alter der Aufnahme und nicht um Zehntelsekunden
# UO.Timer().

SUB Main()
    # 1 ist die vorherige Zeile, nicht serial=1.
    # Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* ändert sich nicht.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 1 ist die vorherige Zeile, nicht serial=1.
- Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* ändert sich nicht.

### Speichern Sie den Wert vor der nächsten Aktion

```vb
# Speichern Sie den Wert vor der nächsten Aktion
#
# Liest das timestamp-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# Integer – Plattenlabel in Millisekunden ab dem Start von runtime, kompatibel mit Now(). 0 für Aufnahmen bis zu
# runtime starten; -1 für ungültigen Index/Zeit. Hierbei handelt es sich nicht um das Alter der Aufnahme und nicht um Zehntelsekunden
# UO.Timer().

SUB Main()
    # value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
    # Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; es könnte schon jemand anderes sein
    # aufzeichnen.

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
