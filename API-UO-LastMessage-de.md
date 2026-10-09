# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Text des neuesten lokalen Protokolleintrags.

## Genaue Syntax

```text
UO.LastMessage() -> String
```

## Parameter

Keine Parameter.

## Rückgabewert

String – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst leeren Text enthält.

## Verhalten

- Dieser getter liest den neuen Eintrag, behält aber die vorherige Auswahl GetFoundedText/Line* bei. Um den letzten Eintrag auszuwählen, verwenden Sie LastJournalMessage oder Journal(0).
- Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. LastMessage

Liest den Text des neuesten lokalen Protokolleintrags.

Eingetragene Formulare:
```text
UO.LastMessage() -> String
```

Dieser getter liest den neuen Eintrag, behält aber die vorherige Auswahl GetFoundedText/Line* bei. Um den letzten Eintrag auszuwählen, verwenden Sie LastJournalMessage oder Journal(0).

Getestetes Fragment C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `LastMessage`.

#### 2. LastMessage

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

Getestetes Fragment C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `LastMessage`.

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

    VAR text = UO.LastMessage()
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

    VAR text = UO.LastMessage()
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
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- matched wird gespeichert, bis latest gelesen wird, sodass es sich bei einer neuen Auswahl nicht ändert.
- Die letzte Nachricht kann sich von der gefundenen unterscheiden; found > 0 bedeutet erfolgreiche Suche.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
