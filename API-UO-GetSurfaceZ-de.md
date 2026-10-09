# UO.GetSurfaceZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.

## Genaue Syntax

```text
UO.GetSurfaceZ(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameter

- `X` — Weltkoordinate X der aktuellen Kartenzelle, nicht die Position im Gump.
- `Y` — Weltkoordinate Y der aktuellen Kartenzelle.
- `WorldNum` — Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

## Rückgabewert

Integer - Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden- oder Karteninkongruenz vorliegt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von der wahren Höhe von 0 unterscheidet. Dabei handelt es sich nicht um Boolean, den Boden oder die Höhe der nächstgelegenen Statik.

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder target aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flags und die Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies ist eine Kette echter C#-Clientmethoden. Die Namen interner Methoden sind keine zusätzlichen UO-Befehle. Der auszuführende Code und alle unterstützenden Verfahren werden unten angezeigt.

#### 1. ExecuteClientApiCompatibility

Der Zweig GetSurfaceZ akzeptiert X/Y/WorldNum.

Gibt Integer von der gleichnamigen bridge-Methode zurück.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetSurfaceZ

Überträgt das Lesen an den Spielstream, überprüft die aktuelle Karte und sucht nach Land bis Map.GetTile.

Gibt AverageZ des ersten Landes zurück; wenn 0-Daten nicht verfügbar sind. Die Höhen Item/Multi/Static werden hier nicht ausgewählt.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetSurfaceZ`.

#### 3. GetChunk2

Ruft X/Y des Kartenblocks und das load-Flag ab. Überprüft beide Achsen vor der Berechnung des linearen Index; negative und zu große Koordinaten ergeben null.

Gibt den geladenen/wiederverwendeten Chunk oder null zurück. Wenn load=true einen Block von Ressourcen lesen kann; Beim Kaltlesen gibt es keine strikte Zeitgarantie.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Beim Lesen wird der Charakter nicht bewegt und keine Befehle an den Server gesendet. Die Geometrie ändert sich zwischen Anfragen; Das resultierende Array ist das Ergebnis dieses Lesens und kein Abonnement für Änderungen.


## Beispiele

### Durchschnittliche Höhe unter dem Charakter

```vb
# Durchschnittliche Höhe unter dem Charakter
#
# Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.
#
# Integer - Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden- oder
# Karteninkongruenz vorliegt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von
# der wahren Höhe von 0 unterscheidet. Dabei handelt es sich nicht um Boolean, den Boden oder
# die Höhe der nächstgelegenen Statik.

SUB Main()
    # Alle drei Parameter beziehen sich auf die aktuelle Zelle der Karte. z ist eine numerische
    # Höhe, nicht das Ergebnis einer Bewegung.

    # Alle drei Parameter beziehen sich auf die aktuelle Zelle der Karte. z ist eine numerische Höhe, nicht das Ergebnis einer Bewegung.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR z = UO.GetSurfaceZ(x, y, map)
    UO.Print('Average land Z: ' + CStr(z))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Alle drei Parameter beziehen sich auf die aktuelle Zelle der Karte. z ist eine numerische Höhe, nicht das Ergebnis einer Bewegung.

### Überprüfen Sie vor dem Lesen die Verfügbarkeit von Grundstücken

```vb
# Überprüfen Sie vor dem Lesen die Verfügbarkeit von Grundstücken
#
# Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.
#
# Integer - Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden- oder
# Karteninkongruenz vorliegt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von
# der wahren Höhe von 0 unterscheidet. Dabei handelt es sich nicht um Boolean, den Boden oder
# die Höhe der nächstgelegenen Statik.

SUB Main()
    # GetMapCell wird benötigt, um fehlende Daten von der Höhe von 0 zu unterscheiden. Die Karte
    # kann sich zwischen zwei Anrufen noch ändern.

    # GetMapCell wird benötigt, um fehlende Daten von der Höhe von 0 zu unterscheiden. Die Karte kann sich zwischen zwei Anrufen noch ändern.
    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Average: ' + CStr(UO.GetSurfaceZ(x, y, map)))
    ELSE
        UO.Print('No land data')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetMapCell wird benötigt, um fehlende Daten von der Höhe von 0 zu unterscheiden. Die Karte kann sich zwischen zwei Anrufen noch ändern.

### Zeigt die Änderung der durchschnittlichen Höhe nach Osten

```vb
# Zeigt die Änderung der durchschnittlichen Höhe nach Osten
#
# Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.
#
# Integer - Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden- oder
# Karteninkongruenz vorliegt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von
# der wahren Höhe von 0 unterscheidet. Dabei handelt es sich nicht um Boolean, den Boden oder
# die Höhe der nächstgelegenen Statik.

SUB Main()
    # Der Unterschied zeigt die Neigung der Erde. In diesem Beispiel wird nichts verschoben und die
    # Route wird nicht berechnet.

    # Der Unterschied zeigt die Neigung der Erde. In diesem Beispiel wird nichts verschoben und die Route wird nicht berechnet.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR a = UO.GetMapCell(x, y, map)
    VAR b = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(a) = 3 AND GetArrayLength(b) = 3 THEN
        VAR difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map)
        UO.Print('Average difference: ' + CStr(difference))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der Unterschied zeigt die Neigung der Erde. In diesem Beispiel wird nichts verschoben und die Route wird nicht berechnet.

---

[ru](API-UO-GetSurfaceZ) · [en](API-UO-GetSurfaceZ-en) · [uk](API-UO-GetSurfaceZ-uk) · [de](API-UO-GetSurfaceZ-de) · [fr](API-UO-GetSurfaceZ-fr) · [it](API-UO-GetSurfaceZ-it) · [es](API-UO-GetSurfaceZ-es) · [zh-tw](API-UO-GetSurfaceZ-zh-tw) · [ja](API-UO-GetSurfaceZ-ja) · [ko](API-UO-GetSurfaceZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
