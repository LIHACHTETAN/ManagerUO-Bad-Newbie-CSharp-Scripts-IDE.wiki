# UO.LineName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den Autorennamen des ausgewählten Journaleintrags zurück.

## Genaue Syntax

```text
UO.LineName() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; leere Zeichenfolge ohne Auswahl/ohne Namen. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt die Suche nicht durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Gibt den Autorennamen des ausgewählten Journaleintrags zurück.

Eingetragene Formulare:
```text
UO.LineName() -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; leere Zeichenfolge ohne Auswahl/ohne Namen. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.


## Beispiele

### Feld nach der Suche lesen

```vb
# Feld nach der Suche lesen
#
# Gibt den Autorennamen des ausgewählten Journaleintrags zurück.
#
# String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; Leerzeile ohne
# Wahl/kein Name. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

SUB Main()
    # notice ist ein Beispiel für den gesuchten Text. Getter wird erst nach Erfolg ohne Parameter aufgerufen
    # suchen.
    # String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; Leerzeile ohne
    # Wahl/kein Name. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineName()
        UO.Print('Speaker: ' + STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
- String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; leere Zeichenfolge ohne Auswahl/ohne Namen. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

### Lesefeld einer bestimmten Zeile

```vb
# Lesefeld einer bestimmten Zeile
#
# Gibt den Autorennamen des ausgewählten Journaleintrags zurück.
#
# String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; Leerzeile ohne
# Wahl/kein Name. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

SUB Main()
    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    # Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineName()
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
# Gibt den Autorennamen des ausgewählten Journaleintrags zurück.
#
# String – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; Leerzeile ohne
# Wahl/kein Name. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

SUB Main()
    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie
    # das erforderliche Feld.
    # Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineName()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
- Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

---

[ru](API-UO-LineName) · [en](API-UO-LineName-en) · [uk](API-UO-LineName-uk) · [de](API-UO-LineName-de) · [fr](API-UO-LineName-fr) · [it](API-UO-LineName-it) · [es](API-UO-LineName-es) · [zh-tw](API-UO-LineName-zh-tw) · [ja](API-UO-LineName-ja) · [ko](API-UO-LineName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
