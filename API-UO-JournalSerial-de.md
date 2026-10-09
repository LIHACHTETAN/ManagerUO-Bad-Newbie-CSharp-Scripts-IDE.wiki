# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

## Genaue Syntax

```text
UO.JournalSerial(index:Integer) -> String
```

## Parameter

- `index` — Obligatorisch Integer ist der aktuelle Index: 0 bedeutet die neueste Zeile, 1 bedeutet die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante der Vorlage und kein positives Ergebnis von InJournal.

## Rückgabewert

String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

## Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.
- Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. JournalSerial

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

Eingetragene Formulare:
```text
UO.JournalSerial(index:Integer) -> String
```

Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.

Getestetes Fragment C#:
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `JournalSerial`.

#### 2. JournalSerial

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

Verifiziertes Fragment C#:
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `JournalSerial`.

String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.


## Beispiele

### Neues Eingabefeld

```vb
# Neues Eingabefeld
#
# Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

SUB Main()
    # 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
    # String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

### Feld „Vorheriger Beitrag“.

```vb
# Feld „Vorheriger Beitrag“.
#
# Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

SUB Main()
    # 1 ist die vorherige Zeile, nicht serial=1.
    # Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* ändert sich nicht.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
# Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

SUB Main()
    # value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
    # Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; es könnte schon jemand anderes sein
    # aufzeichnen.

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
