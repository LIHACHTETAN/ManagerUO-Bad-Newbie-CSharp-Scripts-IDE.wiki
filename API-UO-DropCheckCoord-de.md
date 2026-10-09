# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen gelassen werden.

## Genaue Syntax

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## Parameter

- `value` — Optionaler Wert: 0 deaktiviert, Integer ungleich Null aktiviert. Ohne Argument wird der Zustand nur gelesen.

## Rückgabewert

Integer 0/1 – aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl zurück.

## Verhalten

- Wenn MoveItemChecked einem Boden zugewiesen ist und das Flag aktiviert ist, weist es die Chebyshev-Entfernung X/Y zurück, die mehr als 2 Zellen vom Zeichen entfernt ist. Bei der Prüfung werden die Koordinaten nicht geändert und die Serverberechtigung zur Übertragung wird nicht überprüft. Containerzuweisungen sind nicht auf dieses Flag beschränkt.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen gelassen werden. Der Status von `DropCheckCoord` wird gelesen oder geändert. Wenn MoveItemChecked einem Boden zugewiesen ist und das Flag aktiviert ist, weist es die Chebyshev-Entfernung X/Y zurück, die mehr als 2 Zellen vom Zeichen entfernt ist. Bei der Prüfung werden die Koordinaten nicht geändert und die Serverberechtigung zur Übertragung wird nicht überprüft. Containerzuweisungen sind nicht auf dieses Flag beschränkt.

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

Ergebnis des externen Befehls: Integer 0/1 - aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl zurück.


## Beispiele

### Flagge lesen

```vb
# Flagge lesen
#
# Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen
# gelassen werden.
#
# Integer 0/1 – aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl
# zurück.

SUB Main()
    # Read gibt die aktuelle normalisierte Einstellung zurück.

    # Read gibt die aktuelle normalisierte Einstellung zurück.
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Read gibt die aktuelle normalisierte Einstellung zurück.

### Reichweitenschutz aktivieren

```vb
# Reichweitenschutz aktivieren
#
# Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen
# gelassen werden.
#
# Integer 0/1 – aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl
# zurück.

SUB Main()
    # Bodentransfers über MoveItemChecked sind jetzt auf zwei Felder beschränkt.

    # Bodentransfers über MoveItemChecked sind jetzt auf zwei Felder beschränkt.
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Bodentransfers über MoveItemChecked sind jetzt auf zwei Felder beschränkt.

### Einstellung wiederherstellen

```vb
# Einstellung wiederherstellen
#
# Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen
# gelassen werden.
#
# Integer 0/1 – aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl
# zurück.

SUB Main()
    # Der ursprüngliche Wert wird gespeichert und explizit wiederhergestellt.

    # Der ursprüngliche Wert wird gespeichert und explizit wiederhergestellt.
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der ursprüngliche Wert wird gespeichert und explizit wiederhergestellt.

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
