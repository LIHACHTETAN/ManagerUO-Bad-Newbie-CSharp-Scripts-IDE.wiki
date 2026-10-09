# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Text des neuesten lokalen Protokolleintrags.

## Genaue Syntax

```text
UO.LastJournalMessage() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst leeren Text enthält.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Aktualisiert die Auswahl und Felder von Line* auf die gleiche Weise wie Journal(0).
- Primärverzeichnis: 

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den Text des neuesten lokalen Protokolleintrags.

Eingetragene Formulare:
```text
UO.LastJournalMessage() -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Aktualisiert die Auswahl und Felder von Line* auf die gleiche Weise wie Journal(0).

Getestetes Fragment C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetJournalText`.

String – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst leeren Text enthält.


## Beispiele

### Text lesen und speichern

```vb
# Text lesen und speichern
#
# Liest den Text des neuesten lokalen Protokolleintrags.
#
# String – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst eine leere Zeichenfolge enthält
# Text.

SUB Main()
    # Es gibt keine Argumente; text kopiert die aktuell letzte Zeile.
    # Der Ausdruck nach dem Lesen kann selbst zur letzten Nachricht werden.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Es gibt keine Argumente; text kopiert die aktuell letzte Zeile.
- Der Ausdruck nach dem Lesen kann selbst zur letzten Nachricht werden.

### Teilzeichenfolge prüfen

```vb
# Teilzeichenfolge prüfen
#
# Liest den Text des neuesten lokalen Protokolleintrags.
#
# String – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst eine leere Zeichenfolge enthält
# Text.

SUB Main()
    # InStr gibt die Position von 1 oder 0 zurück. Es wird nur die letzte Zeile überprüft.
    # Um das gesamte Magazin zu durchsuchen, verwenden Sie InJournal.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- InStr gibt die Position von 1 oder 0 zurück. Es wird nur die letzte Zeile überprüft.
- Um das gesamte Magazin zu durchsuchen, verwenden Sie InJournal.

### Mit Suchergebnis vergleichen

```vb
# Mit Suchergebnis vergleichen
#
# Liest den Text des neuesten lokalen Protokolleintrags.
#
# String – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst eine leere Zeichenfolge enthält
# Text.

SUB Main()
    # matched wird gespeichert, bis latest gelesen wird, sodass es sich bei einer neuen Auswahl nicht ändert.
    # Die letzte Nachricht kann sich von der gefundenen unterscheiden; found > 0 bedeutet erfolgreiche Suche.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- matched wird gespeichert, bis latest gelesen wird, sodass es sich bei einer neuen Auswahl nicht ändert.
- Die letzte Nachricht kann sich von der gefundenen unterscheiden; found > 0 bedeutet erfolgreiche Suche.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
