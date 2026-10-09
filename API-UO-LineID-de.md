# UO.LineID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.

## Genaue Syntax

```text
UO.LineID() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – 32-Bit serial Autor. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund von signed Integer zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Dies ist nicht graphic/type.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt die Suche nicht durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Gibt den numerischen Wert serial des Autors des ausgewählten Journaleintrags zurück.

Eingetragene Formulare:
```text
UO.LineID() -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Integer – 32-Bit serial Autor. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund von signed Integer zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Dies ist nicht graphic/type.


## Beispiele

### Feld nach der Suche lesen

```vb
# Feld nach der Suche lesen
#
# Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.
#
# Integer - 32-Bit serial des Autors. Keine Wahl - 0. Das höchstwertige Bit kann eine negative Zahl ergeben
# wegen signed Integer; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Das ist nicht der Fall
# graphic/type.

SUB Main()
    # notice ist ein Beispiel für den gesuchten Text. Getter wird erst nach Erfolg ohne Parameter aufgerufen
    # suchen.
    # Integer - 32-Bit serial des Autors. Keine Wahl - 0. Das höchstwertige Bit kann eine negative Zahl ergeben
    # wegen signed Integer; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Das ist nicht der Fall
    # graphic/type.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineID()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
- Integer – 32-Bit serial Autor. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund von signed Integer zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Dies ist nicht graphic/type.

### Lesefeld einer bestimmten Zeile

```vb
# Lesefeld einer bestimmten Zeile
#
# Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.
#
# Integer - 32-Bit serial des Autors. Keine Wahl - 0. Das höchstwertige Bit kann eine negative Zahl ergeben
# wegen signed Integer; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Das ist nicht der Fall
# graphic/type.

SUB Main()
    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    # Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineID()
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
# Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.
#
# Integer - 32-Bit serial des Autors. Keine Wahl - 0. Das höchstwertige Bit kann eine negative Zahl ergeben
# wegen signed Integer; GetFoundedTextSerial behält die vollständige hex-Darstellung bei. Das ist nicht der Fall
# graphic/type.

SUB Main()
    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie
    # das erforderliche Feld.
    # Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineID()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
- Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

---

[ru](API-UO-LineID) · [en](API-UO-LineID-en) · [uk](API-UO-LineID-uk) · [de](API-UO-LineID-de) · [fr](API-UO-LineID-fr) · [it](API-UO-LineID-it) · [es](API-UO-LineID-es) · [zh-tw](API-UO-LineID-zh-tw) · [ja](API-UO-LineID-ja) · [ko](API-UO-LineID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
