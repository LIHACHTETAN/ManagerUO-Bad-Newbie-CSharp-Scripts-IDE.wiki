# UO.GetMapCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest graphic, Höhe und Landflaggen in einer Kartenzelle.

## Genaue Syntax

```text
UO.GetMapCell(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameter

- `X` — Weltkoordinate X der aktuellen Kartenzelle, nicht die Position im Gump.
- `Y` — Weltkoordinate Y der aktuellen Kartenzelle.
- `WorldNum` — Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

## Rückgabewert

Array von drei Integer: [0] graphic/type-Länder, [1] Welt-Z-Basen land, [2] kleinere 32-Flagbits tiledata. Eine nicht zugängliche Zelle oder eine andere Karte führt zu einem leeren Array. Dies ist nicht serial, Boolean oder Pascal record; Verwenden Sie keine .Tile/.Z-Felder. Für die Anzahl der Felder rufen Sie GetArrayLength(cell) auf.

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder target aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flags und die Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.

### Interne Funktionen: vom Aufruf zum Ergebnis

Dies ist eine Kette echter C#-Clientmethoden. Die Namen interner Methoden sind keine zusätzlichen UO-Befehle. Der auszuführende Code und alle unterstützenden Verfahren werden unten angezeigt.

#### 1. ExecuteClientApiCompatibility

Der Zweig GetMapCell nimmt drei Argumente X/Y/WorldNum und wandelt sie in Integer um.

Kopiert int[] von bridge.GetLandscapeTile zu Array-Skriptwerten und behält dabei die Reihenfolge aller drei Felder bei.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. GetLandscapeTile

Empfängt X/Y/Karte über Invoke im Game-Stream. Wenn die Karte nicht übereinstimmt, wird ein leeres int[] zurückgegeben. Andernfalls wird in der Zellenliste nach Land gesucht.

Gibt [graphic, Z, flags32] oder ein leeres Array zurück. Z ist die Basis von land, flags32 ist das niederwertige 32 des tiledata-Bits. GetSurfaceZ liest AverageZ separat.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLandscapeTile`.

#### 3. GetChunk2

Ruft X/Y des Kartenblocks und das load-Flag ab. Überprüft beide Achsen vor der Berechnung des linearen Index; negative und zu große Koordinaten ergeben null.

Gibt den geladenen/wiederverwendeten Chunk oder null zurück. Wenn load=true einen Block von Ressourcen lesen kann; Beim Kaltlesen gibt es keine strikte Zeitgarantie.

Исходник проекта: `src/ClassicUO.Client/Game/Map/Map.cs`; функция `GetChunk2`.

Beim Lesen wird der Charakter nicht bewegt und keine Befehle an den Server gesendet. Die Geometrie ändert sich zwischen Anfragen; Das resultierende Array ist das Ergebnis dieses Lesens und kein Abonnement für Änderungen.


## Beispiele

### Lesen Sie den Boden unter der Figur

```vb
# Lesen Sie den Boden unter der Figur
#
# Liest graphic, Höhe und Landflaggen in einer Kartenzelle.
#
# Array von drei Integer: [0] graphic/type-Länder, [1] Welt-Z-Basen land, [2] kleinere
# 32-Flagbits tiledata. Eine nicht zugängliche Zelle oder eine andere Karte führt zu einem
# leeren Array. Dies ist nicht serial, Boolean oder Pascal record; Verwenden Sie keine
# .Tile/.Z-Felder. Für die Anzahl der Felder rufen Sie GetArrayLength(cell) auf.

SUB Main()
    # X/Y werden von self übernommen, WorldNum ist die aktuelle Karte. cell speichert alle Felder
    # eines Aufrufs.
    # Die Indizes beginnen mit 0. cell[1] ist eine Höhe, kein Zeichen einer erfolgreichen Suche; Ein
    # leeres Array wird vor der Indizierung überprüft.

    # X/Y werden von self übernommen, WorldNum ist die aktuelle Karte. cell speichert alle Felder eines Aufrufs.
    VAR cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(cell) = 3 THEN
        UO.Print('Type: ' + CStr(cell[0]))
        UO.Print('Land Z: ' + CStr(cell[1]))
        UO.Print('Flags: ' + CStr(cell[2]))
    ELSE
        UO.Print('Map cell unavailable')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- X/Y werden von self übernommen, WorldNum ist die aktuelle Karte. cell speichert alle Felder eines Aufrufs.
- Die Indizes beginnen mit 0. cell[1] ist eine Höhe, kein Zeichen einer erfolgreichen Suche; Ein leeres Array wird vor der Indizierung überprüft.

### Vergleichen Sie zwei benachbarte Zellen

```vb
# Vergleichen Sie zwei benachbarte Zellen
#
# Liest graphic, Höhe und Landflaggen in einer Kartenzelle.
#
# Array von drei Integer: [0] graphic/type-Länder, [1] Welt-Z-Basen land, [2] kleinere
# 32-Flagbits tiledata. Eine nicht zugängliche Zelle oder eine andere Karte führt zu einem
# leeren Array. Dies ist nicht serial, Boolean oder Pascal record; Verwenden Sie keine
# .Tile/.Z-Felder. Für die Anzahl der Felder rufen Sie GetArrayLength(cell) auf.

SUB Main()
    # Der zweite Anruf liest das Quadrat im Osten vor, beide verwenden dieselbe Karte.
    # Der Bodenhöhenunterschied ist kein Beweis für die Passierbarkeit: Wände, Statik und andere
    # Objekte werden gesondert geprüft.

    # Der zweite Anruf liest das Quadrat im Osten vor, beide verwenden dieselbe Karte.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR here = UO.GetMapCell(x, y, map)
    VAR east = UO.GetMapCell(x + 1, y, map)
    IF GetArrayLength(here) = 3 AND GetArrayLength(east) = 3 THEN
        UO.Print('Land difference: ' + CStr(east[1] - here[1]))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der zweite Anruf liest das Quadrat im Osten vor, beide verwenden dieselbe Karte.
- Der Bodenhöhenunterschied ist kein Beweis für die Passierbarkeit: Wände, Statik und andere Objekte werden gesondert geprüft.

### Vergleichen Sie die Erdoberfläche mit der durchschnittlichen Erdoberfläche

```vb
# Vergleichen Sie die Erdoberfläche mit der durchschnittlichen Erdoberfläche
#
# Liest graphic, Höhe und Landflaggen in einer Kartenzelle.
#
# Array von drei Integer: [0] graphic/type-Länder, [1] Welt-Z-Basen land, [2] kleinere
# 32-Flagbits tiledata. Eine nicht zugängliche Zelle oder eine andere Karte führt zu einem
# leeren Array. Dies ist nicht serial, Boolean oder Pascal record; Verwenden Sie keine
# .Tile/.Z-Felder. Für die Anzahl der Felder rufen Sie GetArrayLength(cell) auf.

SUB Main()
    # GetMapCell liest Land.Z; GetSurfaceZ liest Land.AverageZ.
    # Beide Werte sind Höhe. Auf abschüssigem Gelände können sie variieren; Dies ist nicht die Höhe
    # des Bodens des Hauses.

    # GetMapCell liest Land.Z; GetSurfaceZ liest Land.AverageZ.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR map = UO.WorldNum()
    VAR cell = UO.GetMapCell(x, y, map)
    IF GetArrayLength(cell) = 3 THEN
        VAR average = UO.GetSurfaceZ(x, y, map)
        UO.Print('Base: ' + CStr(cell[1]) + ', average: ' + CStr(average))
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- GetMapCell liest Land.Z; GetSurfaceZ liest Land.AverageZ.
- Beide Werte sind Höhe. Auf abschüssigem Gelände können sie variieren; Dies ist nicht die Höhe des Bodens des Hauses.

---

[ru](API-UO-GetMapCell) · [en](API-UO-GetMapCell-en) · [uk](API-UO-GetMapCell-uk) · [de](API-UO-GetMapCell-de) · [fr](API-UO-GetMapCell-fr) · [it](API-UO-GetMapCell-it) · [es](API-UO-GetMapCell-es) · [zh-tw](API-UO-GetMapCell-zh-tw) · [ja](API-UO-GetMapCell-ja) · [ko](API-UO-GetMapCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
