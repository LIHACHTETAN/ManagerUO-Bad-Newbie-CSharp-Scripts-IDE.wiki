# UO.GetMultiPartsAtPosition

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die Komponenten von Häusern in der angegebenen Weltzelle.

## Genaue Syntax

```text
UO.GetMultiPartsAtPosition(X:Any, Y:Any) -> Any
```

## Parameter

- `X` — Weltkoordinate X der aktuellen Kartenzelle, nicht der Versatz innerhalb des Hauses.
- `Y` — Weltkoordinate Y der Zelle. Die Komponenten aller beladenen Häuser in dieser Zelle, in allen Höhen Z, werden zurückgegeben.

## Rückgabewert

Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY – Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben hier kein eigenes serial.

## Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen.
- Es werden die bekannten, nicht gelöschten Komponenten HouseManager zurückgegeben. Separate statische Karten und land sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Sortierung nach Z wird nicht zugesagt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest die Komponenten von Häusern in der angegebenen Weltzelle. Zu diesem Zeitpunkt werden `GetMultiPartsAtPosition` aufgerufen. Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter. Array ist ein Array mit Indizes von 0. Speichern Sie es in VAR und überprüfen Sie GetArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie Exists(serial), bevor Sie Maßnahmen ergreifen. Bekannte, nicht gelöschte HouseManager-Komponenten werden zurückgegeben. Separate statische Karten und land sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Sortierung nach Z wird nicht zugesagt.

```csharp
case "getmultipartsatposition":
                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. GetMultiPartsAtPosition

Die `GetMultiPartsAtPosition`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public int[][] GetMultiPartsAtPosition(int x, int y) => Invoke(() =>
            _world.HouseManager.Houses
                .SelectMany(house => house.GetMultiAt(x, y)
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
                        unchecked((int)house.Serial)
                    }))
                .ToArray());
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetMultiPartsAtPosition`.

Ergebnis des externen Befehls: Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY – Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben hier kein eigenes serial.


## Beispiele

### Komponenten zählen

```vb
# Komponenten zählen
#
# Liest die Komponenten von Häusern in der angegebenen Weltzelle.
#
# Array<Array<Integer>>. Jede Zeile enthält 9-Felder: [0] graphic/type-Komponenten, [1] hue, [2]
# Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Versatz von X von multi, [6] multiOffsetY –
# Versatz von Y, [7] multiOffsetZ – Versatz von Z, [8] multiSerial – serial um Zuhause. Keine
# Komponenten – leer Array. Graphic ist nicht ID; Die einzelnen statischen Komponenten haben
# hier kein eigenes serial.

SUB Main()
    # X/Y – die aktuelle Position des Charakters.
    # Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

    # X/Y – die aktuelle Position des Charakters.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- X/Y – die aktuelle Position des Charakters.
- Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

### Lesen Sie graphic und die Position der ersten Komponente

```vb
# Lesen Sie graphic und die Position der ersten Komponente
#
# Liest die Komponenten von Häusern in der angegebenen Weltzelle.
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
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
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
# Liest die Komponenten von Häusern in der angegebenen Weltzelle.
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
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetMultiPartsAtPosition) · [en](API-UO-GetMultiPartsAtPosition-en) · [uk](API-UO-GetMultiPartsAtPosition-uk) · [de](API-UO-GetMultiPartsAtPosition-de) · [fr](API-UO-GetMultiPartsAtPosition-fr) · [it](API-UO-GetMultiPartsAtPosition-it) · [es](API-UO-GetMultiPartsAtPosition-es) · [zh-tw](API-UO-GetMultiPartsAtPosition-zh-tw) · [ja](API-UO-GetMultiPartsAtPosition-ja) · [ko](API-UO-GetMultiPartsAtPosition-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
