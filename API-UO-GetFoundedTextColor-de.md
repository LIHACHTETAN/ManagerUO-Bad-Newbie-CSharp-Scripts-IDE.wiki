# UO.GetFoundedTextColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt die Farbe des ausgewählten Protokolleintrags zurück.

## Genaue Syntax

```text
UO.GetFoundedTextColor() -> String
```

## Parameter

Keine Parameter.

## Rückgabewert

String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist auch hue=0 akzeptabel. Das ist nicht RGB.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt die Suche nicht durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.
- Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetFoundedTextColor

Gibt die Farbe des ausgewählten Protokolleintrags zurück. Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex gibt jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück. Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis. Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetFoundedTextColor`.

Ergebnis des externen Befehls: String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist auch hue=0 akzeptabel. Das ist nicht RGB.


## Beispiele

### Feld nach der Suche lesen

```vb
# Feld nach der Suche lesen
#
# Gibt die Farbe des ausgewählten Protokolleintrags zurück.
#
# String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist
# auch hue=0 akzeptabel. Das ist nicht RGB.

SUB Main()
    # notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach
    # erfolgreicher Suche aufgerufen.
    # String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist
    # auch hue=0 akzeptabel. Das ist nicht RGB.

    # notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextColor()
        UO.Print('Hue: ' + STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- notice ist ein Beispiel für den gesuchten Text. Getter wird ohne Parameter nur nach erfolgreicher Suche aufgerufen.
- String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist auch hue=0 akzeptabel. Das ist nicht RGB.

### Lesefeld einer bestimmten Zeile

```vb
# Lesefeld einer bestimmten Zeile
#
# Gibt die Farbe des ausgewählten Protokolleintrags zurück.
#
# String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist
# auch hue=0 akzeptabel. Das ist nicht RGB.

SUB Main()
    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    # Mit der index-Prüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen
    # Null- oder Leerfeld unterscheiden.

    # Journal(0) wählt einen neuen Eintrag aus. index und value werden vor Print gelesen.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextColor()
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
# Gibt die Farbe des ausgewählten Protokolleintrags zurück.
#
# String - UO hue im Format 0x0044 (4 hex-Ziffern). Keine Wahl – 0x0000; Für die Nachricht ist
# auch hue=0 akzeptabel. Das ist nicht RGB.

SUB Main()
    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved
    # enthält bereits eine Kopie des erforderlichen Feldes.
    # Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von
    # Nachrichten.

    # Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextColor()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die erste Suche wählt success aus, die zweite ersetzt oder setzt die Auswahl zurück. saved enthält bereits eine Kopie des erforderlichen Feldes.
- Der gespeicherte VAR ändert sich nicht durch eine neue Suche, das Löschen oder den Empfang von Nachrichten.

---

[ru](API-UO-GetFoundedTextColor) · [en](API-UO-GetFoundedTextColor-en) · [uk](API-UO-GetFoundedTextColor-uk) · [de](API-UO-GetFoundedTextColor-de) · [fr](API-UO-GetFoundedTextColor-fr) · [it](API-UO-GetFoundedTextColor-it) · [es](API-UO-GetFoundedTextColor-es) · [zh-tw](API-UO-GetFoundedTextColor-zh-tw) · [ja](API-UO-GetFoundedTextColor-ja) · [ko](API-UO-GetFoundedTextColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
