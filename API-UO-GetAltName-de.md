# UO.GetAltName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.

## Genaue Syntax

```text
UO.GetAltName(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Obligatorisches serial/ID-Objekt, nicht type und nicht cliloc. Zulässig sind Integer, Dezimal/hex-String, self, backpack, lasttarget, finditem oder der Name AddObject. 0 bedeutet kein Objekt.

## Rückgabewert

String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld wie GetTitle.

## Verhalten

- Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie separat ClickOnObject; Die Antwort kommt asynchron.
- Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage – ob das Objekt geladen ist.
- Primärverzeichnis:  In dieser Implementierung wird der alternative Name dem Title-Feld des Charakters zugeordnet.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen. Zu diesem Zeitpunkt werden `GetAltName` aufgerufen. Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie separat ClickOnObject; Die Antwort kommt asynchron. Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage – ob das Objekt geladen ist. Primärverzeichnis:  In dieser Implementierung wird der alternative Name dem Title-Feld des Charakters zugeordnet.

```csharp
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetAltName

Die `GetAltName`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetAltName(int id) => GetTitle(id);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetAltName`.

Ergebnis des externen Befehls: String – Text des Title-Feldes von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld wie GetTitle.


## Beispiele

### Der Titel deines Charakters

```vb
# Der Titel deines Charakters
#
# Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach
# dem Namen.
#
# String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist,
# das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen
# vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld
# wie GetTitle.

SUB Main()
    # ObjID=self ist der Charakter des aktuellen Clients.
    # title enthält nur den Titel; Ein leeres Feld bedeutet keinen Skriptfehler.

    # ObjID=self ist der Charakter des aktuellen Clients.
    VAR title = UO.GetAltName('self')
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
# Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach
# dem Namen.
#
# String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist,
# das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen
# vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld
# wie GetTitle.

SUB Main()
    # ObjID=id — serial des letzten Ziels. GetName und der Titel werden separat gelesen.
    # Das Elementziel verfügt über kein Title-Feld und gibt eine leere Zeichenfolge zurück.

    # ObjID=id — serial des letzten Ziels. GetName und der Titel werden separat gelesen.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        VAR title = UO.GetAltName(id)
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
# Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach
# dem Namen.
#
# String – Text des Feldes Title von Mobile. Leere Zeichenfolge, wenn der Titel unbekannt ist,
# das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich weder um serial, noch um einen
# vollständigen Namen, noch um ein Array von Eigenschaften. GetAltName verwendet dasselbe Feld
# wie GetTitle.

SUB Main()
    # 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist nicht der
    # getter-Parameter.
    # Der Server antwortet möglicherweise später oder überträgt den Titel nicht. Behalten Sie die
    # Behandlung leerer Zeichenfolgen bei.

    # 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist nicht der getter-Parameter.
    VAR id = UO.GetSerial('lasttarget')
    IF UO.Exists(id) THEN
        UO.ClickOnObject(id)
        UO.Wait(350)
        UO.Print(UO.GetAltName(id))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist nicht der getter-Parameter.
- Der Server antwortet möglicherweise später oder überträgt den Titel nicht. Behalten Sie die Behandlung leerer Zeichenfolgen bei.

---

[ru](API-UO-GetAltName) · [en](API-UO-GetAltName-en) · [uk](API-UO-GetAltName-uk) · [de](API-UO-GetAltName-de) · [fr](API-UO-GetAltName-fr) · [it](API-UO-GetAltName-it) · [es](API-UO-GetAltName-es) · [zh-tw](API-UO-GetAltName-zh-tw) · [ja](API-UO-GetAltName-ja) · [ko](API-UO-GetAltName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
