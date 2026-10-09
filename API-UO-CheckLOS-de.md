# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über CheckPortableLineOfSight.

## Genaue Syntax

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## Parameter

- `Xfrom` — Original X: 0..65535.
- `Yfrom` — Original Y: 0..65535.
- `Zfrom` — Original Z, Integer.
- `Xto` — Endgültiges X: 0..65535.
- `Yto` — Endgültiges Y: 0..65535.
- `Zto` — Finale Z, Integer.
- `WorldNum` — 0..255. Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.

## Rückgabewert

Integer 1 – der lokale Strahl hat X/Y erreicht und die endgültige Höhe weicht von Zto um nicht mehr als 20 ab; 0 – ungültige Koordinaten, Hindernis oder Prüfgrenze.

## Verhalten

- Der Strahl bewegt sich mit dem Bresenham-Algorithmus, maximale 4096-Schritte. In jeder Zelle werden BadLocations, CheckWorldStep und die zurückgegebene Höhe berücksichtigt.
- Für LosOptions != 0 wird zusätzlich CheckLosCell verwendet; Bit 0x100 prüft beide Seitenquadrate der Diagonale. Die lokale Geometrieprüfung validiert nicht die LOS-Regeln eines bestimmten Servers und verschiebt nichts.
- Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.
- Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.
- CheckLosCell durchsucht geladene Land/Static/Multi/Item einer Zelle. Impassable Land blockiert bei abs(rayZ-land.Z)<=20. Static/Multi/Item-Flags gelten in tile.Z-2 .. tile.Z+max(1,Height)+2; erlaubte custom Window werden vor Wall/Impassable/NoShoot übersprungen. Der XY-Strahl nutzt Bresenham, maximal 4096 Schritte. Z folgt CheckWorldStep-Oberflächen statt linearer Interpolation zu Zto; Endtoleranz 20.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteClientApiCompatibility

Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über CheckPortableLineOfSight. Der Strahl bewegt sich mit dem Bresenham-Algorithmus, maximale 4096-Schritte. In jeder Zelle werden BadLocations, CheckWorldStep und die zurückgegebene Höhe berücksichtigt. Wenn zusätzlich LosOptions != 0 CheckLosCell verwendet wird; Bit 0x100 prüft beide Seitenzellen der Diagonale. Die lokale Geometrieprüfung validiert nicht die LOS-Regeln eines bestimmten Servers und verschiebt nichts.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

Die `CheckPortableLineOfSight`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar. Zu diesem Zeitpunkt werden `CheckWorldStep` und `CheckLosCell` aufgerufen. Der Status von `BadLocations`, `LosOptions` wird gelesen oder geändert.

Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.

```csharp
private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)
        {
            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue
                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue
                || map < 0 || map > byte.MaxValue)
                return false;
            int x = fromX;
            int y = fromY;
            int z = fromZ;
            int dx = Math.Abs(toX - fromX);
            int dy = Math.Abs(toY - fromY);
            int sx = fromX < toX ? 1 : -1;
            int sy = fromY < toY ? 1 : -1;
            int error = dx - dy;
            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)
            {
                int oldX = x;
                int oldY = y;
                int twice = error * 2;
                if (twice > -dy) { error -= dy; x += sx; }
                if (twice < dx) { error += dx; y += sy; }
                if (state.BadLocations.Contains(x + "," + y)) return false;
                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);
                if (step.Length == 0 || step[0] == 0) return false;
                if (step.Length > 1) z = step[1];

                int losOptions = state.LosOptions;
                if (losOptions != 0)
                {
                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)
                        return false;

                    // Sphere corner-check compatibility: for diagonal ray steps,
                    // optionally require both adjacent cardinal cells to remain clear.
                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)
                    {
                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0
                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)
                            return false;
                    }
                }
            }
            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;
        }
```

Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Die `CheckWorldStep`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

Ein Strahl mit Länge >0 liest nur die geladene _world.Map/World.Map: CheckWorldStep benötigt WorldNum == _world.MapIndex und einen lebenden Player.Pathfinder. Andere Facets werden nicht geladen/abgefragt; fehlende Karte/Spieler/Pathfinder oder unpassierbarer Schritt: 0. Bei gleichen X/Y entfällt die Zellschleife: X/Y in 0..65535, WorldNum in 0..255 und abs(Zfrom-Zto)<=20 liefern 1 sogar ohne Karte oder bei anderer Kartennummer. Das beweist keine Geometrie/Erreichbarkeit. Es ist eine lokale Prüfung, keine Server-LOS-Entscheidung.

```csharp
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex)
            {
                return new[] { 0, currentZ };
            }

            // Validate before the identity shortcut and before coordinate arithmetic.
            // Otherwise an absent map cell can report success without touching terrain.
            int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;
            if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue
                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue
                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue
                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2
                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0
                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]
                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1])
                return new[] { 0, currentZ };

            int deltaX = destinationX - currentX;
            int deltaY = destinationY - currentY;
            if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1)
                return new[] { 0, currentZ };

            int dx = Math.Sign(deltaX);
            int dy = Math.Sign(deltaY);
            int direction = dx == 0
                ? (dy < 0 ? 0 : dy > 0 ? 4 : -1)
                : dy == 0
                    ? (dx > 0 ? 2 : 6)
                    : dx > 0
                        ? (dy < 0 ? 1 : 3)
                        : (dy > 0 ? 5 : 7);
            if (direction < 0) return new[] { 1, currentZ };

            Direction actualDirection = (Direction)direction;
            int x = currentX;
            int y = currentY;
            sbyte z = (sbyte)currentZ;
            bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z)
                && x == destinationX && y == destinationY;
            return new[] { passable ? 1 : 0, (int)z };
        });
```

CheckLosCell durchsucht geladene Land/Static/Multi/Item einer Zelle. Impassable Land blockiert bei abs(rayZ-land.Z)<=20. Static/Multi/Item-Flags gelten in tile.Z-2 .. tile.Z+max(1,Height)+2; erlaubte custom Window werden vor Wall/Impassable/NoShoot übersprungen. Der XY-Strahl nutzt Bresenham, maximal 4096 Schritte. Z folgt CheckWorldStep-Oberflächen statt linearer Interpolation zu Zto; Endtoleranz 20.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CheckWorldStep`.

#### 4. CheckLosCell

Die `CheckLosCell`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

Das niedrigste Byte (value & 0xFF) wählt Algorithmus 1..4; andere Werte verwenden in CheckLosCell Algorithmus 3. 1/2 blockieren Wall und Impassable, 3 zusätzlich NoShoot, und 4 aktiviert NoShoot nur mit 0x200 und überspringt Window-Hindernisse nur mit 0x400. Bit 0x100 prüft bei jedem diagonalen Strahlschritt beide seitlichen Zellen, unabhängig vom Algorithmus. value=0 deaktiviert zusätzliche CheckLosCell-/Diagonalprüfungen, nicht BadLocations oder CheckWorldStep. 4+0x100+0x200+0x400 wählt custom mit allen drei Bits; der Setter speichert den ursprünglichen Integer, keinen normalisierten Algorithmus.

```csharp
public int CheckLosCell(int x, int y, int z, int map, int options) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;

            int algorithm = options & 0xFF;
            if (algorithm < 1 || algorithm > 4)
                algorithm = 3;
            bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0);
            bool allowWindow = algorithm == 4 && (options & 0x400) != 0;

            bool Blocks(StaticTiles data, int tileZ)
            {
                int height = Math.Max(1, (int)data.Height);
                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;
                if (!overlapsRay)
                    return false;
                if (data.IsWindow && allowWindow)
                    return false;
                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;
            }

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                {
                    if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20)
                        return 0;
                    continue;
                }

                if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z))
                    return 0;
                if (tile is Multi multi && Blocks(multi.ItemData, multi.Z))
                    return 0;
                if (tile is Item item && Blocks(item.ItemData, item.Z))
                    return 0;
            }

            return 1;
        });
```

CheckLosCell durchsucht geladene Land/Static/Multi/Item einer Zelle. Impassable Land blockiert bei abs(rayZ-land.Z)<=20. Static/Multi/Item-Flags gelten in tile.Z-2 .. tile.Z+max(1,Height)+2; erlaubte custom Window werden vor Wall/Impassable/NoShoot übersprungen. Der XY-Strahl nutzt Bresenham, maximal 4096 Schritte. Z folgt CheckWorldStep-Oberflächen statt linearer Interpolation zu Zto; Endtoleranz 20.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `CheckLosCell`.

Ergebnis des externen Befehls: Integer 1 – der lokale Strahl hat X/Y erreicht und die endgültige Höhe weicht von Zto um nicht mehr als 20 ab; 0 – ungültige Koordinaten, Hindernis oder Prüfgrenze.


## Beispiele

### Zeile in der aktuellen Zelle

```vb
# Zeile in der aktuellen Zelle
#
# Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über
# CheckPortableLineOfSight.
#
# Integer 1 – der lokale Strahl hat X/Y erreicht und die endgültige Höhe weicht von Zto um nicht
# mehr als 20 ab; 0 – ungültige Koordinaten, Hindernis oder Prüfgrenze.

SUB Main()
    # Identische Punkte passieren bei gültigem X/Y/map.

    # Identische Punkte passieren bei gültigem X/Y/map.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Identische Punkte passieren bei gültigem X/Y/map.

### Überprüfung einer benachbarten Zelle

```vb
# Überprüfung einer benachbarten Zelle
#
# Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über
# CheckPortableLineOfSight.
#
# Integer 1 – der lokale Strahl hat X/Y erreicht und die endgültige Höhe weicht von Zto um nicht
# mehr als 20 ab; 0 – ungültige Koordinaten, Hindernis oder Prüfgrenze.

SUB Main()
    # Die Höhe und Durchlässigkeit der Nachbarzelle werden aus der lokalen Karte abgelesen.

    # Die Höhe und Durchlässigkeit der Nachbarzelle werden aus der lokalen Karte abgelesen.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Höhe und Durchlässigkeit der Nachbarzelle werden aus der lokalen Karte abgelesen.

### Ungültige Koordinate

```vb
# Ungültige Koordinate
#
# Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über
# CheckPortableLineOfSight.
#
# Integer 1 – der lokale Strahl hat X/Y erreicht und die endgültige Höhe weicht von Zto um nicht
# mehr als 20 ab; 0 – ungültige Koordinaten, Hindernis oder Prüfgrenze.

SUB Main()
    # Ein negatives X wird mit dem Ergebnis 0 zurückgewiesen, ohne die Karte zu durchlaufen.

    # Ein negatives X wird mit dem Ergebnis 0 zurückgewiesen, ohne die Karte zu durchlaufen.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ein negatives X wird mit dem Ergebnis 0 zurückgewiesen, ohne die Karte zu durchlaufen.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
