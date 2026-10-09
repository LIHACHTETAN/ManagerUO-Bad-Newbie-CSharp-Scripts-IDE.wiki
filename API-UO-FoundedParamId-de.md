# UO.FoundedParamId

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Gibt die Nummer der passenden Suchmusteralternative zurück.

## Genaue Syntax

```text
UO.FoundedParamId() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer – Index von 0 in der Liste der nicht leeren Alternativen über |: success|failed ergibt 0 für success und 1 für failed. Gibt es mehrere passende Alternativen, wird die erste in der Vorlage genommen. Ohne passendes oder nach direktem Journal auch 0. Dies ist nicht serial des Autors, nicht die Zeilennummer und nicht type der Nachricht.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex geben jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Überprüfen Sie zunächst das Suchergebnis > 0. Der 0-Wert allein bestätigt keinen Erfolg. Randräume und leere Alternativen werden vor der Nummerierung entfernt.
- Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In dieser Adaption steht ID für Alternative, die Felder Autor und Typ sind separat über LineID/LineMsgType verfügbar.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Gibt die Nummer der passenden Suchmusteralternative zurück. Suchen und Journal/GetJournal/LastJournalMessage speichern den Text und die Felder eines Datensatzes im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem eingeschränkten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, LineIndex/GetFoundedTextIndex gibt jedoch -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück. Überprüfen Sie zunächst das Suchergebnis > 0. Der 0-Wert allein bestätigt keinen Erfolg. Randräume und leere Alternativen werden vor der Nummerierung entfernt. Primäre Verzeichnisse: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In dieser Adaption steht ID für Alternative, die Felder „Autor“ und „Typ“ sind separat über LineID/LineMsgType verfügbar.

```csharp
case "foundedparamid":
                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Ergebnis des externen Befehls: Integer - Index von 0 in der Liste der nicht leeren Alternativen über |: success|failed ergibt 0 für success und 1 für failed. Gibt es mehrere passende Alternativen, wird die erste in der Vorlage genommen. Ohne passendes oder nach direktem Journal auch 0. Dies ist nicht serial des Autors, nicht die Zeilennummer und nicht type der Nachricht.


## Beispiele

### Zwei Ergebnisse

```vb
# Zwei Ergebnisse
#
# Gibt die Nummer der passenden Suchmusteralternative zurück.
#
# Integer – Index von 0 in der Liste der nicht leeren Alternativen über |: success|failed ergibt
# 0 für success und 1 für failed. Gibt es mehrere passende Alternativen, wird die erste in der
# Vorlage genommen. Ohne passendes oder nach direktem Journal auch 0. Dies ist nicht serial des
# Autors, nicht die Zeilennummer und nicht type der Nachricht.

SUB Main()
    # success ist eine Alternative zu 0, failed ist eine Alternative zu 1. Der Sucherfolg wird
    # gesondert überprüft.
    # Hierbei handelt es sich um eine Textanalyse, nicht um die Bestätigung eines Spielvorgangs
    # durch den Server.

    # success ist eine Alternative zu 0, failed ist eine Alternative zu 1. Der Sucherfolg wird gesondert überprüft.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        IF outcome = 0 THEN
            UO.Print('Success text')
        ELSE
            UO.Print('Failure text')
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- success ist eine Alternative zu 0, failed ist eine Alternative zu 1. Der Sucherfolg wird gesondert überprüft.
- Hierbei handelt es sich um eine Textanalyse, nicht um die Bestätigung eines Spielvorgangs durch den Server.

### Drei Auswahlen ohne Hülle

```vb
# Drei Auswahlen ohne Hülle
#
# Gibt die Nummer der passenden Suchmusteralternative zurück.
#
# Integer – Index von 0 in der Liste der nicht leeren Alternativen über |: success|failed ergibt
# 0 für success und 1 für failed. Gibt es mehrere passende Alternativen, wird die erste in der
# Vorlage genommen. Ohne passendes oder nach direktem Journal auch 0. Dies ist nicht serial des
# Autors, nicht die Zeilennummer und nicht type der Nachricht.

SUB Main()
    # -1 deaktiviert das Register. Die Ergebnisse 0, 1, 2 entsprechen der Reihenfolge der
    # Alternativen.
    # Wenn die Zeichenfolge mehrere Optionen enthält, wird das erste passende Muster in der
    # Reihenfolge zurückgegeben.

    # -1 deaktiviert das Register. Die Ergebnisse 0, 1, 2 entsprechen der Reihenfolge der Alternativen.
    IF UO.InJournal('mining|ore|empty', -1) > 0 THEN
        VAR kind = UO.FoundedParamId()
        UO.Print('Alternative: ' + STR(kind))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- -1 deaktiviert das Register. Die Ergebnisse 0, 1, 2 entsprechen der Reihenfolge der Alternativen.
- Wenn die Zeichenfolge mehrere Optionen enthält, wird das erste passende Muster in der Reihenfolge zurückgegeben.

### Speichern Sie das Ergebnis, bevor Sie eine weitere Zeile lesen

```vb
# Speichern Sie das Ergebnis, bevor Sie eine weitere Zeile lesen
#
# Gibt die Nummer der passenden Suchmusteralternative zurück.
#
# Integer – Index von 0 in der Liste der nicht leeren Alternativen über |: success|failed ergibt
# 0 für success und 1 für failed. Gibt es mehrere passende Alternativen, wird die erste in der
# Vorlage genommen. Ohne passendes oder nach direktem Journal auch 0. Dies ist nicht serial des
# Autors, nicht die Zeilennummer und nicht type der Nachricht.

SUB Main()
    # Journal(0) kehrt die Auswahl um und setzt ID-Alternativen zurück, sodass outcome im Voraus
    # gespeichert wird.
    # Der neue Aufruf getter nach Journal beschreibt nicht mehr das bisherige Muster.

    # Journal(0) kehrt die Auswahl um und setzt ID-Alternativen zurück, sodass outcome im Voraus gespeichert wird.
    IF UO.InJournal('success|failed') > 0 THEN
        VAR outcome = UO.FoundedParamId()
        VAR latest = UO.Journal(0)
        UO.Print('Saved outcome: ' + STR(outcome))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Journal(0) kehrt die Auswahl um und setzt ID-Alternativen zurück, sodass outcome im Voraus gespeichert wird.
- Der neue Aufruf getter nach Journal beschreibt nicht mehr das bisherige Muster.

---

[ru](API-UO-FoundedParamId) · [en](API-UO-FoundedParamId-en) · [uk](API-UO-FoundedParamId-uk) · [de](API-UO-FoundedParamId-de) · [fr](API-UO-FoundedParamId-fr) · [it](API-UO-FoundedParamId-it) · [es](API-UO-FoundedParamId-es) · [zh-tw](API-UO-FoundedParamId-zh-tw) · [ja](API-UO-FoundedParamId-ja) · [ko](API-UO-FoundedParamId-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
