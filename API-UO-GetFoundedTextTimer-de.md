# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den Millisekunden-Zeitstempel des ausgewählten Protokolleintrags zurück.

## Genaue Syntax

```text
UO.GetFoundedTextTimer() -> Integer
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – Aufnahmemoment in Millisekunden ab Beginn von runtime, kompatibel mit Now(). Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt die Suche nicht durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.
- Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetFoundedTextTimer

Gibt den Millisekunden-Zeitstempel des ausgewählten Protokolleintrags zurück. Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex gibt jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück. Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis. Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetFoundedTextTimer`.

Ergebnis des externen Befehls: Integer – Moment der Aufzeichnung in Millisekunden ab Beginn von runtime, kompatibel mit Now(). Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().


## Beispiele

### Feld nach der Suche lesen

```vb
# Feld nach der Suche lesen
#
# Gibt den Millisekunden-Zeitstempel des ausgewählten Protokolleintrags zurück.
#
# Integer – Aufnahmemoment in Millisekunden ab Beginn von runtime, kompatibel mit Now().
# Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung
# ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().

SUB Main()
    # notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach
    # erfolgreicher Suche aufgerufen.
    # Integer – Aufnahmemoment in Millisekunden ab Beginn von runtime, kompatibel mit Now().
    # Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung
    # ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().

    # notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
- Integer – Aufnahmemoment in Millisekunden ab Beginn von runtime, kompatibel mit Now(). Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().

### Lesefeld einer bestimmten Zeile

```vb
# Lesefeld einer bestimmten Zeile
#
# Gibt den Millisekunden-Zeitstempel des ausgewählten Protokolleintrags zurück.
#
# Integer – Aufnahmemoment in Millisekunden ab Beginn von runtime, kompatibel mit Now().
# Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung
# ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().

SUB Main()
    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    # Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen
    # Null- oder Leerfeld unterscheiden.

    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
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
# Gibt den Millisekunden-Zeitstempel des ausgewählten Protokolleintrags zurück.
#
# Integer – Aufnahmemoment in Millisekunden ab Beginn von runtime, kompatibel mit Now().
# Nennungen vor dem Start erfolgen unter 0. Keine Wahl, auch 0; Eine falsche Kalendermarkierung
# ergibt -1. Das ist keine vergangene Zeit und keine Zehntelsekunde UO.Timer().

SUB Main()
    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved
    # enthält bereits eine Kopie des erforderlichen Feldes.
    # Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von
    # Nachrichten.

    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
- Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
