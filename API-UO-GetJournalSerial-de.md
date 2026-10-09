# UO.GetJournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

## Genaue Syntax

```text
UO.GetJournalSerial(index:Integer) -> String
```

## Parameter

- `index` — Obligatorisch Integer ist der aktuelle Index: 0 bedeutet die neueste Zeile, 1 bedeutet die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante der Vorlage und kein positives Ergebnis von InJournal.

## Rückgabewert

String - serial vom Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.

## Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.
- Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. JournalSerial

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern. Zu diesem Zeitpunkt werden `JournalSerial` aufgerufen. Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein. Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `JournalSerial`.

#### 2. JournalSerial

Die `JournalSerial`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `JournalSerial`.

Ergebnis des externen Befehls: String - serial Autor als 0x00001234; wenn der Index 0x00000000 falsch ist.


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

    # 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalSerial(0)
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

    # 1 ist die vorherige Zeile, nicht serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalSerial(1)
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
    # value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht
    # aktualisiert.
    # Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits
    # ein weiterer Eintrag sein.

    # value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
    VAR value = UO.GetJournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

---

[ru](API-UO-GetJournalSerial) · [en](API-UO-GetJournalSerial-en) · [uk](API-UO-GetJournalSerial-uk) · [de](API-UO-GetJournalSerial-de) · [fr](API-UO-GetJournalSerial-fr) · [it](API-UO-GetJournalSerial-it) · [es](API-UO-GetJournalSerial-es) · [zh-tw](API-UO-GetJournalSerial-zh-tw) · [ja](API-UO-GetJournalSerial-ja) · [ko](API-UO-GetJournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
