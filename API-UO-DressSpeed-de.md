# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder setzt die Pause zwischen Ausrüstungsaktionen dieser Runtime, um Anfragen den Serverregeln anzupassen.

## Genaue Syntax

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## Parameter

- `value` — Optionale Millisekunden. Ohne Argument lesen; mit Argument auf 10..10000 begrenzen. Vor der ersten Einstellung kann 0 gelesen werden; Schreiben von 0 ist nicht möglich.

## Rückgabewert

Ohne Argument: Integer in Millisekunden. Mit Argument: Unit, kein Wert; anschließend UO.DressSpeed() getrennt lesen. Kein Boolean.

## Verhalten

- EquipItems/UnequipItems warten nach angenommener Aktion vor dem nächsten Element um DressSpeed; Disarm/Undress nach jedem belegten Platz. Angenommenes Ablegen beachtet zusätzlich DropDelay. Andere Runtimes bleiben unverändert; kürzere Pausen umgehen keine Serverregeln.
- [UO.EquipItems](API-UO-EquipItems-de) · [UO.UnequipItems](API-UO-UnequipItems-de) · [UO.DressSpeed](API-UO-DressSpeed-de) · [UO.DropDelay](API-UO-DropDelay-de) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-de)

### Interne Funktionen: vom Aufruf zum Ergebnis

EquipItems/UnequipItems warten nach angenommener Aktion vor dem nächsten Element um DressSpeed; Disarm/Undress nach jedem belegten Platz. Angenommenes Ablegen beachtet zusätzlich DropDelay. Andere Runtimes bleiben unverändert; kürzere Pausen umgehen keine Serverregeln.

#### 1. SetDressSpeed

Optionale Millisekunden. Ohne Argument lesen; mit Argument auf 10..10000 begrenzen. Vor der ersten Einstellung kann 0 gelesen werden; Schreiben von 0 ist nicht möglich.

C# void: kein Rückgabewert.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetDressSpeed`.




## Beispiele

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# Liest oder setzt die Pause zwischen Ausrüstungsaktionen dieser Runtime, um Anfragen den
# Serverregeln anzupassen.
#
# Ohne Argument: Integer in Millisekunden. Mit Argument: Unit, kein Wert; anschließend
# UO.DressSpeed() getrennt lesen. Kein Boolean.

SUB Main()
    # Pause lesen und Minimum für das nächste Set wählen; 0 bedeutet noch nicht eingestellt.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Pause lesen und Minimum für das nächste Set wählen; 0 bedeutet noch nicht eingestellt.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# Liest oder setzt die Pause zwischen Ausrüstungsaktionen dieser Runtime, um Anfragen den
# Serverregeln anzupassen.
#
# Ohne Argument: Integer in Millisekunden. Mit Argument: Unit, kein Wert; anschließend
# UO.DressSpeed() getrennt lesen. Kein Boolean.

SUB Main()
    # 350 ms setzen und getrennt zurücklesen. Der Setter liefert Unit, keinen zuweisbaren Wert.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- 350 ms setzen und getrennt zurücklesen. Der Setter liefert Unit, keinen zuweisbaren Wert.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# Liest oder setzt die Pause zwischen Ausrüstungsaktionen dieser Runtime, um Anfragen den
# Serverregeln anzupassen.
#
# Ohne Argument: Integer in Millisekunden. Mit Argument: Unit, kein Wert; anschließend
# UO.DressSpeed() getrennt lesen. Kein Boolean.

SUB Main()
    # ConfigureDressDelay übernimmt eine Skripteinstellung. 15000 wird auf 10000 ms begrenzt; der
    # Helfer liefert den gespeicherten Wert.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**Erläuterung der Parameter und Ausführung:**

- ConfigureDressDelay übernimmt eine Skripteinstellung. 15000 wird auf 10000 ms begrenzt; der Helfer liefert den gespeicherten Wert.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
