# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den numerischen Wert graphic eines Elements oder body eines Zeichens.

## Genaue Syntax

```text
UO.GetType(ObjID:Any) -> Any
```

## Parameter

- `ObjID` — Obligatorisches Spielobjekt serial/ID oder String-Alias "self", "backpack", "lasttarget" oder Name AddObject. Dies ist nicht graphic/type oder ein Name wie Basic. Um sich selbst zu lesen, übergeben Sie explizit "self"; Ohne Argumente gibt es keine Form.

## Rückgabewert

Integer – graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold. Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text "0x…" zurück; Die Zeichenfolgenform wird durch GetGraphic angegeben.

## Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein target und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie die Abwesenheit eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteClientApiCompatibility

Liest den numerischen Wert graphic eines Elements oder body eines Zeichens.

Eingetragene Formulare:
```text
UO.GetType(ObjID:Any) -> Any
```

Der Befehl liest die lokalen Daten des Clients. Es sendet kein target und ändert das Objekt auf dem Server nicht.

Getestetes Fragment C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie die Abwesenheit eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

Getestetes Fragment C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetGraphics`.

Integer – graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold. Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text "0x…" zurück; Die Zeichenfolgenform wird durch GetGraphic angegeben.


## Beispiele

### Vergleichen Sie den numerischen Wert type mit einer Konstante

```vb
# Vergleichen Sie den numerischen Wert type mit einer Konstante
#
# Liest den numerischen Wert graphic eines Elements oder body eines Zeichens.
#
# Integer – graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold.
# Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text "0x…" zurück;
# Die Zeichenfolgenform wird durch GetGraphic angegeben.

SUB Main()
    # ObjID="lastobject" – Alias eines bestimmten Objekts.
    # 0x0EED ist die Nummer von graphic; Der Vergleich sucht nicht nach einem Objekt mit einem solchen serial.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID="lastobject" – Alias eines bestimmten Objekts.
- 0x0EED ist die Nummer von graphic; Der Vergleich sucht nicht nach einem Objekt mit einem solchen serial.

### Holen Sie sich type Ihren eigenen Rucksack

```vb
# Holen Sie sich type Ihren eigenen Rucksack
#
# Liest den numerischen Wert graphic eines Elements oder body eines Zeichens.
#
# Integer – graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold.
# Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text "0x…" zurück;
# Die Zeichenfolgenform wird durch GetGraphic angegeben.

SUB Main()
    # ObjID="backpack" - aktueller Rucksack.
    # CStr formatiert die zurückgegebene Zahl für die Ausgabe.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- ObjID="backpack" - aktueller Rucksack.
- CStr formatiert die zurückgegebene Zahl für die Ausgabe.

### Überprüfen Sie die Objektexistenz, bevor Sie type lesen

```vb
# Überprüfen Sie die Objektexistenz, bevor Sie type lesen
#
# Liest den numerischen Wert graphic eines Elements oder body eines Zeichens.
#
# Integer – graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold.
# Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text "0x…" zurück;
# Die Zeichenfolgenform wird durch GetGraphic angegeben.

SUB Main()
    # Der leere String FindType wird vor Exists geprüft.
    # Exists gibt den booleschen Wert 1/0 zurück; GetType gibt die Zahl graphic zurück.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der leere String FindType wird vor Exists geprüft.
- Exists gibt den booleschen Wert 1/0 zurück; GetType gibt die Zahl graphic zurück.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
