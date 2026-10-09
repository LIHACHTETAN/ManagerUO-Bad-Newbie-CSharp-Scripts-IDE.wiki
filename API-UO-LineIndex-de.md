# UO.LineIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.

## Genaue Syntax

```text
UO.LineIndex() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl gibt oder der ausgewählte Eintrag bereits gelöscht/geräumt wurde. Dies ist nicht das Ergebnis von InJournal: Es besteht keine Notwendigkeit, 1 vom Index abzuziehen.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Der Index wird basierend auf der Identität des Datensatzes neu berechnet. Neue Nachrichten erhöhen es. Der alte gespeicherte Index ist nicht dauerhaft ID; GetFoundedText ist sicherer für Text.
- Primärverzeichnis:  ; Die Indexreihenfolge wird an Basic angepasst: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.

Eingetragene Formulare:
```text
UO.LineIndex() -> Any
```

Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex geben -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.

Getestetes Fragment C#:
```csharp
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetFoundedTextIndex

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Der Index wird basierend auf der Identität des Datensatzes neu berechnet. Neue Nachrichten erhöhen es. Der alte gespeicherte Index ist nicht dauerhaft ID; GetFoundedText ist sicherer für Text.

Getestetes Fragment C#:
```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetFoundedTextIndex`.

Integer ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl gibt oder der ausgewählte Eintrag bereits gelöscht/geräumt wurde. Dies ist nicht das Ergebnis von InJournal: Es besteht keine Notwendigkeit, 1 vom Index abzuziehen.


## Beispiele

### Index des gefundenen Datensatzes

```vb
# Index des gefundenen Datensatzes
#
# Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.
#
# Integer ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl oder Auswahl gibt
# Der Eintrag wurde bereits gelöscht/geräumt. Dies ist nicht das Ergebnis von InJournal: 1 muss nicht vom Index abgezogen werden.

SUB Main()
    # Getter ohne Argumente liest die Auswahl des aktuellen Skripts. 0 – neue Zeile, -1 – kein Zeileneingang
    # aktueller Puffer.
    # Der Text wird aus dem gespeicherten Eintrag übernommen, sodass er nicht durch neue Nachrichten ersetzt wird.

    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.LineIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Getter ohne Argumente liest die Auswahl des aktuellen Skripts. 0 – neue Zeile, -1 – keine Zeile im aktuellen Puffer.
- Der Text wird aus dem gespeicherten Eintrag übernommen, sodass er nicht durch neue Nachrichten ersetzt wird.

### Lesen Sie weiter

```vb
# Lesen Sie weiter
#
# Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.
#
# Integer ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl oder Auswahl gibt
# Der Eintrag wurde bereits gelöscht/geräumt. Dies ist nicht das Ergebnis von InJournal: 1 muss nicht vom Index abgezogen werden.

SUB Main()
    # Journal(0) wählt den letzten Eintrag aus; Die Prüfung schließt ein leeres Protokoll aus.
    # Für einen gültigen Eintrag ist ein leeres text zulässig.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Journal(0) wählt den letzten Eintrag aus; Die Prüfung schließt ein leeres Protokoll aus.
- Für einen gültigen Eintrag ist ein leeres text zulässig.

### Index nach dem Warten aktualisieren

```vb
# Index nach dem Warten aktualisieren
#
# Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.
#
# Integer ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl oder Auswahl gibt
# Der Eintrag wurde bereits gelöscht/geräumt. Dies ist nicht das Ergebnis von InJournal: 1 muss nicht vom Index abgezogen werden.

SUB Main()
    # Das Warten auf 100 ms ermöglicht das Eintreffen neuer Nachrichten. after findet denselben Eintrag erneut.
    # after kann sich vergrößern oder zu -1 werden, wenn es entfernt wird; GetFoundedText enthält noch gespeicherte Dateien
    # Text.

    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.LineIndex()
        UO.Wait(100)
        VAR after = UO.LineIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Das Warten auf 100 ms ermöglicht das Eintreffen neuer Nachrichten. after findet denselben Eintrag erneut.
- after kann sich vergrößern oder zu -1 werden, wenn es entfernt wird; GetFoundedText enthält noch den gespeicherten Text.

---

[ru](API-UO-LineIndex) · [en](API-UO-LineIndex-en) · [uk](API-UO-LineIndex-uk) · [de](API-UO-LineIndex-de) · [fr](API-UO-LineIndex-fr) · [it](API-UO-LineIndex-it) · [es](API-UO-LineIndex-es) · [zh-tw](API-UO-LineIndex-zh-tw) · [ja](API-UO-LineIndex-ja) · [ko](API-UO-LineIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
