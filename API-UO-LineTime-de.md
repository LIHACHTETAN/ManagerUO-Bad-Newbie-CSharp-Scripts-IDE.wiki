# UO.LineTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.

## Genaue Syntax

```text
UO.LineTime() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Decimal — OLE Automation Date, Anzahl der Tage ab 30.12.1899, der Bruchteil gibt die Tageszeit an. Keine Wahl 0. Dies sind keine Millisekunden Now() und nicht die gesamten Unix timestamp. Die Differenz zweier solcher Markierungen wird mit 86400000 für Millisekunden multipliziert.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt die Suche nicht durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.

Eingetragene Formulare:
```text
UO.LineTime() -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Decimal — OLE Automation Date, Anzahl der Tage ab 30.12.1899, der Bruchteil gibt die Tageszeit an. Keine Wahl 0. Dies sind keine Millisekunden Now() und nicht die gesamten Unix timestamp. Die Differenz zweier solcher Markierungen wird mit 86400000 für Millisekunden multipliziert.


## Beispiele

### Feld nach der Suche lesen

```vb
# Feld nach der Suche lesen
#
# Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.
#
# Decimal – OLE Automation Date, die Anzahl der Tage von 30.12.1899, der Bruchteil gibt die Tageszeit an. Ohne
# Wählen Sie 0. Dies sind nicht die Millisekunden Now() und nicht die gesamten Unix timestamp. Der Unterschied zwischen zwei solchen Marken
# multipliziert mit 86400000 für Millisekunden.

SUB Main()
    # notice ist ein Beispiel für den gesuchten Text. Getter wird erst nach Erfolg ohne Parameter aufgerufen
    # suchen.
    # Decimal – OLE Automation Date, die Anzahl der Tage von 30.12.1899, der Bruchteil gibt die Tageszeit an. Ohne
    # Wählen Sie 0. Dies sind nicht die Millisekunden Now() und nicht die gesamten Unix timestamp. Der Unterschied zwischen zwei solchen Marken
    # multipliziert mit 86400000 für Millisekunden.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTime()
        UO.Print('OLE date: ' + STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
- Decimal — OLE Automation Date, Anzahl der Tage ab 30.12.1899, der Bruchteil gibt die Tageszeit an. Keine Wahl 0. Dies sind keine Millisekunden Now() und nicht die gesamten Unix timestamp. Die Differenz zweier solcher Markierungen wird mit 86400000 für Millisekunden multipliziert.

### Lesefeld einer bestimmten Zeile

```vb
# Lesefeld einer bestimmten Zeile
#
# Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.
#
# Decimal – OLE Automation Date, die Anzahl der Tage von 30.12.1899, der Bruchteil gibt die Tageszeit an. Ohne
# Wählen Sie 0. Dies sind nicht die Millisekunden Now() und nicht die gesamten Unix timestamp. Der Unterschied zwischen zwei solchen Marken
# multipliziert mit 86400000 für Millisekunden.

SUB Main()
    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    # Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTime()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
- Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

### Feld vor der nächsten Suche speichern

```vb
# Feld vor der nächsten Suche speichern
#
# Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.
#
# Decimal – OLE Automation Date, die Anzahl der Tage von 30.12.1899, der Bruchteil gibt die Tageszeit an. Ohne
# Wählen Sie 0. Dies sind nicht die Millisekunden Now() und nicht die gesamten Unix timestamp. Der Unterschied zwischen zwei solchen Marken
# multipliziert mit 86400000 für Millisekunden.

SUB Main()
    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie
    # das erforderliche Feld.
    # Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTime()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
- Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

---

[ru](API-UO-LineTime) · [en](API-UO-LineTime-en) · [uk](API-UO-LineTime-uk) · [de](API-UO-LineTime-de) · [fr](API-UO-LineTime-fr) · [it](API-UO-LineTime-it) · [es](API-UO-LineTime-es) · [zh-tw](API-UO-LineTime-zh-tw) · [ja](API-UO-LineTime-ja) · [ko](API-UO-LineTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
