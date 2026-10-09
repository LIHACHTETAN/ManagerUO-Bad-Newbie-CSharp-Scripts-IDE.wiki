# UO.GetFoundedTextSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt serial den Autor des ausgewählten Journaleintrags zurück.

## Genaue Syntax

```text
UO.GetFoundedTextSerial() -> String
```

## Parameter

Keine Parameter.

## Rückgabewert

String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt die Suche nicht durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.
- Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetFoundedTextSerial

Gibt serial den Autor des ausgewählten Journaleintrags zurück. Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex gibt jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück. Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis. Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextSerial() => selectedJournalEntry != null
            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetFoundedTextSerial`.

Das Ergebnis des externen Befehls: String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.


## Beispiele

### Feld nach der Suche lesen

```vb
# Feld nach der Suche lesen
#
# Gibt serial den Autor des ausgewählten Journaleintrags zurück.
#
# String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies
# ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.

SUB Main()
    # notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach
    # erfolgreicher Suche aufgerufen.
    # String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies
    # ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.

    # notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextSerial()
        UO.Print('Speaker serial: ' + STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
- String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.

### Lesefeld einer bestimmten Zeile

```vb
# Lesefeld einer bestimmten Zeile
#
# Gibt serial den Autor des ausgewählten Journaleintrags zurück.
#
# String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies
# ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.

SUB Main()
    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    # Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen
    # Null- oder Leerfeld unterscheiden.

    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextSerial()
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
# Gibt serial den Autor des ausgewählten Journaleintrags zurück.
#
# String - serial des Autors im Format 0x00001234 (8 hex-Ziffern). Keine Wahl – 0x00000000. Dies
# ist nicht das type des Fachgebiets oder das Indexverzeichnis der Zeitschrift.

SUB Main()
    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved
    # enthält bereits eine Kopie des erforderlichen Feldes.
    # Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von
    # Nachrichten.

    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextSerial()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
- Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

---

[ru](API-UO-GetFoundedTextSerial) · [en](API-UO-GetFoundedTextSerial-en) · [uk](API-UO-GetFoundedTextSerial-uk) · [de](API-UO-GetFoundedTextSerial-de) · [fr](API-UO-GetFoundedTextSerial-fr) · [it](API-UO-GetFoundedTextSerial-it) · [es](API-UO-GetFoundedTextSerial-es) · [zh-tw](API-UO-GetFoundedTextSerial-zh-tw) · [ja](API-UO-GetFoundedTextSerial-ja) · [ko](API-UO-GetFoundedTextSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
