# UO.GetTitle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.

## Genaue Syntax

```text
UO.GetTitle(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Obligatorisches serial/ID-Objekt, nicht type und nicht cliloc. Zulässig sind Integer, Dezimal/hex-String, self, backpack, lasttarget, finditem oder der Name AddObject. 0 bedeutet kein Objekt.

## Rückgabewert

String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld wie GetTitle.

## Verhalten

- Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie separat ClickOnObject; Die Antwort kommt asynchron.
- Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage – ob das Objekt geladen ist.
- Primärverzeichnis:  In dieser Implementierung wird der alternative Name dem Title-Feld des Charakters zugeordnet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.

Eingetragene Formulare:
```text
UO.GetTitle(ObjID:Any) -> Any
```

Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie separat ClickOnObject; Die Antwort kommt asynchron.

Getestetes Fragment C#:
```csharp
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetTitle

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage – ob das Objekt geladen ist.

Getestetes Fragment C#:
```csharp
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetTitle`.

String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld wie GetTitle.


## Beispiele

### Der Titel deines Charakters

```vb
# Der Titel deines Charakters
#
# Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.
#
# String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt jedoch nicht
# Zeichen oder ID fehlt. Es ist weder serial, noch ist es ein vollständiger Name, noch ist es ein Array von Eigenschaften. GetAltName
# verwendet das gleiche Feld wie GetTitle.

SUB Main()
    # ObjID=self ist der Charakter des aktuellen Clients.
    # title enthält nur den Titel; Ein leeres Feld bedeutet keinen Skriptfehler.

    VAR title = UO.GetTitle('self')
    UO.Print(title)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID=self ist der Charakter des aktuellen Clients.
- title enthält nur den Titel; Ein leeres Feld bedeutet keinen Skriptfehler.

### Überprüfen Sie das ausgewählte Zeichen

```vb
# Überprüfen Sie das ausgewählte Zeichen
#
# Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.
#
# String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt jedoch nicht
# Zeichen oder ID fehlt. Es ist weder serial, noch ist es ein vollständiger Name, noch ist es ein Array von Eigenschaften. GetAltName
# verwendet das gleiche Feld wie GetTitle.

SUB Main()
    # ObjID=id — serial des letzten Ziels. GetName und der Titel werden separat gelesen.
    # Das Elementziel verfügt über kein Title-Feld und gibt eine leere Zeichenfolge zurück.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetTitle(id)
        IF title <> '' THEN
            UO.Print(UO.GetName(id) + ' ' + title)
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID=id — serial des letzten Ziels. GetName und der Titel werden separat gelesen.
- Das Elementziel verfügt über kein Title-Feld und gibt eine leere Zeichenfolge zurück.

### Vor dem Lesen den Namen erfragen

```vb
# Vor dem Lesen den Namen erfragen
#
# Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.
#
# String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt jedoch nicht
# Zeichen oder ID fehlt. Es ist weder serial, noch ist es ein vollständiger Name, noch ist es ein Array von Eigenschaften. GetAltName
# verwendet das gleiche Feld wie GetTitle.

SUB Main()
    # 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist nicht der getter-Parameter.
    # Der Server antwortet möglicherweise später oder überträgt den Titel nicht. Behalten Sie die Behandlung leerer Zeichenfolgen bei.

    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetTitle(id))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist nicht der getter-Parameter.
- Der Server antwortet möglicherweise später oder überträgt den Titel nicht. Behalten Sie die Behandlung leerer Zeichenfolgen bei.

---

[ru](API-UO-GetTitle) · [en](API-UO-GetTitle-en) · [uk](API-UO-GetTitle-uk) · [de](API-UO-GetTitle-de) · [fr](API-UO-GetTitle-fr) · [it](API-UO-GetTitle-it) · [es](API-UO-GetTitle-es) · [zh-tw](API-UO-GetTitle-zh-tw) · [ja](API-UO-GetTitle-ja) · [ko](API-UO-GetTitle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
