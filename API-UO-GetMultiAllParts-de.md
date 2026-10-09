# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest Aufzeichnungen einer Komponente eines Hauses.

## Genaue Syntax

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## Parameter

- `MultiID` — Serial/ID eines bestimmten Objekts: Integer, dezimal/hex Zeichenfolge oder etablierter Alias self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type. Es muss ID zu Hause in HouseManager geladen sein.

## Rückgabewert

Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY – Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben hier kein eigenes serial.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Es werden die bekannten, nicht gelöschten Komponenten HouseManager zurückgegeben. Separate statische Karten und land sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Sortierung nach Z wird nicht zugesagt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest Aufzeichnungen einer Komponente eines Hauses. Zu diesem Zeitpunkt werden `GetMultiAllParts` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Bekannte, nicht gelöschte HouseManager-Komponenten werden zurückgegeben. Separate statische Karten und land sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Sortierung nach Z wird nicht zugesagt.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

Die `GetMultiAllParts`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMultiAllParts`.

Ergebnis des externen Befehls: Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY – Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben hier kein eigenes serial.


## Beispiele

### Komponenten zählen

```vb
# Komponenten zählen
#
# Liest Aufzeichnungen einer Komponente eines Hauses.
#
# Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2]
# Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY –
# Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine
# Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben
# hier kein eigenes serial.

SUB Main()
    # Zunächst wird ein beladenes Haus ausgewählt.
    # Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

    # Zunächst wird ein beladenes Haus ausgewählt.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zunächst wird ein beladenes Haus ausgewählt.
- Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

### Lesen Sie graphic und die Position der ersten Komponente

```vb
# Lesen Sie graphic und die Position der ersten Komponente
#
# Liest Aufzeichnungen einer Komponente eines Hauses.
#
# Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2]
# Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY –
# Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine
# Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben
# hier kein eigenes serial.

SUB Main()
    # parts[0] ist die erste Zeile des Arrays. Ihr [0] – type, [2]/[3]/[4] – Welt X/Y/Z.
    # Die Indizes [5]/[6]/[7] enthalten stattdessen relative Offsets.

    # parts[0] ist die erste Zeile des Arrays. Ihr [0] – type, [2]/[3]/[4] – Welt X/Y/Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- parts[0] ist die erste Zeile des Arrays. Ihr [0] – type, [2]/[3]/[4] – Welt X/Y/Z.
- Die Indizes [5]/[6]/[7] enthalten stattdessen relative Offsets.

### Komponenten umgehen und Eigentümer ableiten

```vb
# Komponenten umgehen und Eigentümer ableiten
#
# Liest Aufzeichnungen einer Komponente eines Hauses.
#
# Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2]
# Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY –
# Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine
# Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben
# hier kein eigenes serial.

SUB Main()
    # [8] – serial zu Hause, [7] – versetzte Z-Komponenten.
    # Übergeben Sie part[0] nicht an einen Befehl, der zu Hause serial erwartet: Dies ist graphic
    # einer separaten Komponente.

    # [8] – serial zu Hause, [7] – versetzte Z-Komponenten.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- [8] – serial zu Hause, [7] – versetzte Z-Komponenten.
- Übergeben Sie part[0] nicht an einen Befehl, der zu Hause serial erwartet: Dies ist graphic einer separaten Komponente.

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
