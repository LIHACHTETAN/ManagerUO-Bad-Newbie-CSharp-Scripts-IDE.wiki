# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la percorribilità locale di una linea tra due punti sulla mappa tramite CheckPortableLineOfSight.

## Sintassi esatta

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## Parametri

- `Xfrom` — X originale: 0..65535.
- `Yfrom` — Y originale: 0..65535.
- `Zfrom` — Z originale, Integer.
- `Xto` — X finale: 0..65535.
- `Yto` — Y finale: 0..65535.
- `Zto` — Finale Z, Integer.
- `WorldNum` — 0..255. Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.

## Restituisce

Integer 1 - il raggio locale ha raggiunto X/Y e l'altezza finale differisce da Zto di non più di 20; 0 - coordinate, ostacolo o limite di controllo non validi.

## Comportamento

- Il raggio si sposta utilizzando l'algoritmo Bresenham, passi massimi 4096. Su ciascuna cella vengono presi in considerazione BadLocations, CheckWorldStep e l'altezza restituita.
- Per LosOptions != 0 viene utilizzato anche CheckLosCell; il bit 0x100 controlla entrambi i quadrati laterali della diagonale. Il controllo della geometria locale non convalida le regole LOS di un particolare server e non sposta nulla.
- Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.
- Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.
- CheckLosCell scorre Land/Static/Multi/Item caricati nella cella. Impassable Land blocca con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item valgono in tile.Z-2 .. tile.Z+max(1,Height)+2; Window consentito in custom viene saltato prima di Wall/Impassable/NoShoot. Il raggio X/Y usa Bresenham, massimo 4096 passi; Z segue le superfici CheckWorldStep, non l’interpolazione verso Zto, con tolleranza finale 20.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Verifica la percorribilità locale di una linea tra due punti sulla mappa tramite CheckPortableLineOfSight. Il raggio si sposta utilizzando l'algoritmo Bresenham, passi massimi 4096. Su ciascuna cella vengono presi in considerazione BadLocations, CheckWorldStep e l'altezza restituita. Quando viene utilizzato in aggiunta LosOptions != 0 CheckLosCell; il bit 0x100 controlla entrambe le celle laterali della diagonale. Il controllo della geometria locale non convalida le regole LOS di un particolare server e non sposta nulla.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

Il metodo `CheckPortableLineOfSight` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `CheckWorldStep`, `CheckLosCell`. Lo stato di `BadLocations`, `LosOptions` viene letto o modificato.

Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.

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

Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Il metodo `CheckWorldStep` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.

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

CheckLosCell scorre Land/Static/Multi/Item caricati nella cella. Impassable Land blocca con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item valgono in tile.Z-2 .. tile.Z+max(1,Height)+2; Window consentito in custom viene saltato prima di Wall/Impassable/NoShoot. Il raggio X/Y usa Bresenham, massimo 4096 passi; Z segue le superfici CheckWorldStep, non l’interpolazione verso Zto, con tolleranza finale 20.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CheckWorldStep`.

#### 4. CheckLosCell

Il metodo `CheckLosCell` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.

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

CheckLosCell scorre Land/Static/Multi/Item caricati nella cella. Impassable Land blocca con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item valgono in tile.Z-2 .. tile.Z+max(1,Height)+2; Window consentito in custom viene saltato prima di Wall/Impassable/NoShoot. Il raggio X/Y usa Bresenham, massimo 4096 passi; Z segue le superfici CheckWorldStep, non l’interpolazione verso Zto, con tolleranza finale 20.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CheckLosCell`.

Risultato del comando esterno: Integer 1 - il raggio locale ha raggiunto X/Y e l'altezza finale differisce da Zto di non più di 20; 0 - coordinate, ostacolo o limite di controllo non validi.


## Esempi

### Linea sulla cella corrente

```vb
# Linea sulla cella corrente
#
# Verifica la percorribilità locale di una linea tra due punti sulla mappa tramite
# CheckPortableLineOfSight.
#
# Integer 1 - il raggio locale ha raggiunto X/Y e l'altezza finale differisce da Zto di non più
# di 20; 0 - coordinate, ostacolo o limite di controllo non validi.

SUB Main()
    # Punti identici passano su X/Y/map validi.

    # Punti identici passano su X/Y/map validi.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Punti identici passano su X/Y/map validi.

### Controllo di una cella adiacente

```vb
# Controllo di una cella adiacente
#
# Verifica la percorribilità locale di una linea tra due punti sulla mappa tramite
# CheckPortableLineOfSight.
#
# Integer 1 - il raggio locale ha raggiunto X/Y e l'altezza finale differisce da Zto di non più
# di 20; 0 - coordinate, ostacolo o limite di controllo non validi.

SUB Main()
    # L'altezza e la permeabilità della cella vicina vengono lette dalla mappa locale.

    # L'altezza e la permeabilità della cella vicina vengono lette dalla mappa locale.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'altezza e la permeabilità della cella vicina vengono lette dalla mappa locale.

### Coordinata non valida

```vb
# Coordinata non valida
#
# Verifica la percorribilità locale di una linea tra due punti sulla mappa tramite
# CheckPortableLineOfSight.
#
# Integer 1 - il raggio locale ha raggiunto X/Y e l'altezza finale differisce da Zto di non più
# di 20; 0 - coordinate, ostacolo o limite di controllo non validi.

SUB Main()
    # Uno X negativo viene rifiutato con esito 0 senza attraversare la mappa.

    # Uno X negativo viene rifiutato con esito 0 senza attraversare la mappa.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Uno X negativo viene rifiutato con esito 0 senza attraversare la mappa.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
