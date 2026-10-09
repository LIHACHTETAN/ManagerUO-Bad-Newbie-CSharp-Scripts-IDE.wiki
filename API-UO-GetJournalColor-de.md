# UO.GetJournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

## Genaue Syntax

```text
UO.GetJournalColor(index:Integer) -> String
```

## Parameter

- `index` — Obligatorisch Integer ist der aktuelle Index: 0 bedeutet die neueste Zeile, 1 bedeutet die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante der Vorlage und kein positives Ergebnis von InJournal.

## Rückgabewert

String - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

## Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.
- Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. JournalColor

Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern. Zu diesem Zeitpunkt werden `JournalColor` aufgerufen. Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein. Familie Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Die Millisekundenmarke ist eine Anpassung an Now() dieses runtime.

```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `JournalColor`.

#### 2. JournalColor

Die `JournalColor`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `JournalColor`.

Ergebnis des externen Befehls: String - UO hue as 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.


## Beispiele

### Neues Eingabefeld

```vb
# Neues Eingabefeld
#
# Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# String - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

SUB Main()
    # 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
    # String - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

    # 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- String - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

### Feld „Vorheriger Beitrag“.

```vb
# Feld „Vorheriger Beitrag“.
#
# Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# String - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

SUB Main()
    # 1 ist die vorherige Zeile, nicht serial=1.
    # Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* ändert sich nicht.

    # 1 ist die vorherige Zeile, nicht serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalColor(1)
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
# Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.
#
# String - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

SUB Main()
    # value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht
    # aktualisiert.
    # Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits
    # ein weiterer Eintrag sein.

    # value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
    VAR value = UO.GetJournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

---

[ru](API-UO-GetJournalColor) · [en](API-UO-GetJournalColor-en) · [uk](API-UO-GetJournalColor-uk) · [de](API-UO-GetJournalColor-de) · [fr](API-UO-GetJournalColor-fr) · [it](API-UO-GetJournalColor-it) · [es](API-UO-GetJournalColor-es) · [zh-tw](API-UO-GetJournalColor-zh-tw) · [ja](API-UO-GetJournalColor-ja) · [ko](API-UO-GetJournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
