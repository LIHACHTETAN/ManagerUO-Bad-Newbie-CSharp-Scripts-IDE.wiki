[Українська](Runtime-Helpers-3) · [Русский](RU-Runtime-Helpers-3) · [English](EN-Runtime-Helpers-3) · [Deutsch](DE-Runtime-Helpers-3) · [Français](FR-Runtime-Helpers-3) · [Italiano](IT-Runtime-Helpers-3) · [Español](ES-Runtime-Helpers-3) · [繁體中文](ZH-TW-Runtime-Helpers-3) · [日本語](JA-Runtime-Helpers-3) · [한국어](KO-Runtime-Helpers-3)

# Funciones auxiliares 3

Código interno de implementación; no es un script independiente.

<a id="helper-349ecec66fbf14e9"></a>
## `ClassicUO.Configuration.ProfileManager.ValidateFields`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Profile profile`

**Origen:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:403`.

`internal static void ValidateFields(Profile profile)`

**Resultado:** `void`.

**Condiciones:**

- `profile == null`
- `string.IsNullOrEmpty(profile.ServerName)`
- `string.IsNullOrEmpty(profile.Username)`
- `string.IsNullOrEmpty(profile.CharacterName)`

**Llamadas:**

- `Math.Clamp`
- `string.IsNullOrEmpty`
- `BackNewbieAutomationManager.ClampAutoLootDelay`
- `BackNewbieRuleLists.CreateDefault`
- `BackNewbieRuleLists.Normalize`
- `BackNewbieItemLabelManager.NormalizeProfile`
- `profile.BackNewbieSpellCastTimeOverrides.Remove`

El archivo de origen contiene el código completo; siguen extractos exactos.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static void ValidateFields(Profile profile)
        {
            if (profile == null)
            {
                return;
            }

            profile.BackNewbieObstacleScanDistance = Math.Clamp(profile.BackNewbieObstacleScanDistance, 0, 5);
// …
            if (string.IsNullOrEmpty(profile.ServerName))
// …
                throw new InvalidDataException();
// …
            if (string.IsNullOrEmpty(profile.Username))
// …
                throw new InvalidDataException();
// …
            if (string.IsNullOrEmpty(profile.CharacterName))
// …
                throw new InvalidDataException();
// …
            if (profile.WindowClientBounds.X < 600)
// …
            if (profile.WindowClientBounds.Y < 480)
// …
                if (spellId <= 0)
// …
            profile.YokoIdeCommandSidebarWidth = Math.Clamp(profile.YokoIdeCommandSidebarWidth, 360, 560);
            profile.YokoIdeInspectorApiHeight = Math.Clamp(profile.YokoIdeInspectorApiHeight, 54, 260);
            profile.YokoIdeInspectorCommandHeight = Math.Clamp(profile.YokoIdeInspectorCommandHeight, 60, 520);
            profile.YokoIdeBottomPrimaryPercent = Math.Clamp(profile.YokoIdeBottomPrimaryPercent, 35, 70);
            profile.YokoIdeBottomWatchPercent = Math.Clamp(profile.YokoIdeBottomWatchPercent, 15, 35);
            profile.YokoAutoloadWidth = Math.Clamp(profile.YokoAutoloadWidth, 980, 1800);
            profile.YokoAutoloadHeight = Math.Clamp(profile.YokoAutoloadHeight, 620, 1200);
        }
```


<a id="helper-35dcfb73b56513e6"></a>
## `ClassicUO.Game.GameActions.RequestPartyInviteByTarget`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:564`.

`public static void RequestPartyInviteByTarget()`

**Resultado:** `void`.

**Llamadas:**

- `Socket.Send_PartyInviteRequest`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyInviteByTarget()
        {
            Socket.Send_PartyInviteRequest();
        }
```


<a id="helper-3762872d9bf17b0c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`

Una solicitud del script no abre la confirmación de acciones criminales de la interfaz. Actualiza LastAttack/NewTargetSystemSerial y envía la solicitud de ataque; el servidor decide su aceptación y consecuencias. Los ataques manuales conservan la confirmación configurada.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:825`.

`public int AttackLast()`

**Resultado:** `int`.

**Condiciones:**

- `!last.IsEntity`

**Llamadas:**

- `Invoke`
- `GameActions.Attack`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int AttackLast() => Invoke(() =>

        {

            LastTargetInfo last = _world.TargetManager.LastTargetInfo;

            if (!last.IsEntity)

                return 0;



            GameActions.Attack(_world, last.Serial);

            return 1;

        });
```


<a id="helper-3ca1db594292222e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int spellId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2474`.

`public int Cast(int spellId)`

**Resultado:** `int`.

**Condiciones:**

- `spellId <= 0 || IsOnline() == 0 || Dead() != 0`

**Llamadas:**

- `IsOnline`
- `Dead`
- `Invoke`
- `GameActions.CastSpell`
- `ToClassicUOCastIndex`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Cast(int spellId)

        {

            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)

                return 0;

            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));

            return 1;

        }
```


<a id="helper-3c55a22e7586f433"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3741`.

`public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map)`

**Resultado:** `int[]`.

**Condiciones:**

- `_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex`
- `(uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue

                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue

                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue

                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2

                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0

                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]

                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1]`
- `Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1`
- `direction < 0`

**Llamadas:**

- `Invoke`
- `blocks.GetLength`
- `Math.Abs`
- `Math.Sign`
- `_world.Player.Pathfinder.CanWalkForQuery`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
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


<a id="helper-385eb9360b147d46"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int actionIndex, int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1503`.

`public void ClientMarkChar(int actionIndex, int id)`

**Resultado:** `void`.

**Condiciones:**

- `actionIndex is 1 or 3`
- `actionIndex is 2 or 3`
- `actionIndex < 1 || actionIndex > 3`

**Llamadas:**

- `Invoke`
- `_world.TargetManager.LastTargetInfo.SetEntity`
- `Error`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>

        {

            if (actionIndex is 1 or 3)

            {

                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);

            }

            if (actionIndex is 2 or 3)

            {

                _world.TargetManager.LastAttack = (uint)id;

            }

            if (actionIndex < 1 || actionIndex > 3)

            {

                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");

            }

        });
```


<a id="helper-3422af6b90270cdd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:185`.

`public string ClientPath`

**Resultado:** `string`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string ClientPath => CUOEnviroment.ExecutablePath;
```


<a id="helper-3e7af55ca025133f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int[] types, int[] colors, int[] containers, bool recursive`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2735`.

`public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)`

**Resultado:** `int`.

**Condiciones:**

- `!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes)

                        || !wantedContainers.Any(container => MatchesFindContainer(item, container, effectiveRange, recursive))`
- `wantedContainers.Any(IsGroundFindContainer)`
- `!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)`

**Llamadas:**

- `Invoke`
- `ResetFindResults`
- `State.IgnoreTypeLists.FilterFor`
- `BuildFindIdentityMask`
- `ResolveFindRange`
- `MatchesFindIdentity`
- `wantedContainers.Any`
- `MatchesFindContainer`
- `RegisterFound`
- `MatchesFindMobile`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                HashSet<ushort> wantedTypes = BuildFindIdentityMask(types);

                HashSet<ushort> wantedColors = BuildFindIdentityMask(colors);

                int[] wantedContainers = containers == null || containers.Length == 0 ? new[] { -1 } : containers;

                int effectiveRange = ResolveFindRange(State.FindDistance);



                foreach (Item item in _world.Items.Values)

                {

                    if (!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes)

                        || !wantedContainers.Any(container => MatchesFindContainer(item, container, effectiveRange, recursive)))

                    {

                        continue;

                    }



                    RegisterFound(item);

                }



                if (wantedContainers.Any(IsGroundFindContainer))

                {

                    foreach (Mobile mobile in _world.Mobiles.Values)

                    {

                        if (!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes))

                        {

                            continue;

                        }



                        RegisterFound(mobile);

                    }

                }



                return _findItem;

            });

        }
```


<a id="helper-317a2f2f2d849370"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3965`.

`public int GetAutoSellDelay()`

**Resultado:** `int`.

**Llamadas:**

- `Invoke`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```


<a id="helper-37c73cf1b3760623"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3972`.

`public string[] GetBuffBarInfo()`

**Resultado:** `string[]`.

**Llamadas:**

- `Invoke`
- `.BuffIcons.Values

            .Select(buff => string.Join("|",

                (int)buff.Type,

                buff.Graphic,

                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),

                buff.Text ?? string.Empty))

            .ToArray`
- `.BuffIcons.Values

            .Select`
- `string.Join`
- `Math.Max`
- `Array.Empty<string>`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values

            .Select(buff => string.Join("|",

                (int)buff.Type,

                buff.Graphic,

                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),

                buff.Text ?? string.Empty))

            .ToArray() ?? Array.Empty<string>());
```


<a id="helper-352001114b04db6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3073`.

`public string[] GetGumpButtonsDescription(int index)`

**Resultado:** `string[]`.

**Llamadas:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`
- `Array.Empty<string>`
- `Descendants(gump)

                .Where(IsButtonControl).Select(DescribeControl).ToArray`
- `Descendants(gump)

                .Where(IsButtonControl).Select`
- `Descendants(gump)

                .Where`
- `Descendants`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump)

                .Where(IsButtonControl).Select(DescribeControl).ToArray();

        });
```


<a id="helper-335a7ffc7dec04ca"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalText`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2191`.

`public string GetJournalText(int index)`

**Resultado:** `string`.

**Llamadas:**

- `GetJournalEntry`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index) => GetJournalEntry(index)?.Text ?? string.Empty;
```


<a id="helper-3063d097ac255001"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y, int map`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3727`.

`public int GetSurfaceZ(int x, int y, int map)`

**Resultado:** `int`.

**Condiciones:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land land`

**Llamadas:**

- `Invoke`
- `Error`
- `_world.Map.GetTile`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetSurfaceZ(int x, int y, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetSurfaceZ: map {map} is not the currently loaded map {_world.MapIndex}");

                return 0;

            }



            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Land land) return land.AverageZ;

            }

            return 0;

        });
```


<a id="helper-3b3a2e4bb1083701"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int group, int tileId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3844`.

`public string GetTileDataName(int group, int tileId)`

**Resultado:** `string`.

**Condiciones:**

- `group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length`
- `group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length`

**Llamadas:**

- `Invoke`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetTileDataName(int group, int tileId) => Invoke(() =>

        {

            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)

                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;

            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)

                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;

            return string.Empty;

        });
```


<a id="helper-3381bc5a5da7d9bf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y, int map, int tileStart, int tileEnd, string uoPath`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3871`.

`public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath)`

**Resultado:** `int[]`.

**Condiciones:**

- `_world.Map == null || map != _world.MapIndex`
- `tile.Graphic < tileStart || tile.Graphic > tileEnd`

**Llamadas:**

- `Invoke`
- `Error`
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");

                return Array.Empty<int>();

            }

            var result = new List<int>();

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)

                    continue;

                result.Add(tile.Graphic);

                result.Add(tile.X);

                result.Add(tile.Y);

                result.Add(tile.Z);

            }

            return result.ToArray();

        });
```


<a id="helper-39519c232bd67abc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:143`.

`public int LastStatus`

**Resultado:** `int`.

**Llamadas:**

- `Invoke`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastStatus => Invoke(() => unchecked((int)_world.LastStatus));
```


<a id="helper-3233fd8bd13bf59f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:160`.

`public int Mana`

**Resultado:** `int`.

**Llamadas:**

- `Invoke`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Mana => Invoke(() => CurrentPlayer?.Mana ?? 0);
```


<a id="helper-3e5bed6dcd51e7e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int delayMs, int quantity, int type, int price, int destination, int x, int y, int z`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1449`.

`public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `_manager.CancelVendorPrices`
- `_manager.MassMover.Configure`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)

            => Invoke(() =>

            {

                _manager.CancelVendorPrices();

                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);

            });
```


<a id="helper-3b0194126ceaafa7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:162`.

`public int MaxWeight`

**Resultado:** `int`.

**Llamadas:**

- `Invoke`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight => Invoke(() => CurrentPlayer?.WeightMax ?? 0);
```


<a id="helper-325b0fc7a7004202"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int direction, int speed`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1785`.

`public void MoveBoat(int direction, int speed)`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `_world.BoatMovingManager.MoveRequest`
- `Math.Max`
- `Math.Min`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MoveBoat(int direction, int speed) => Invoke(() =>

            _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))));
```


<a id="helper-36856a299c9b6306"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string filePath`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2040`.

`public void OpenIDE(string filePath)`

**Resultado:** `void`.

**Llamadas:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.Combine`
- `Invoke`
- `YokoScriptEditorGump.Open`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(string filePath)

        {

            string requested = string.IsNullOrWhiteSpace(filePath)

                ? null

                : Path.IsPathRooted(filePath) ? filePath : Path.Combine(_manager.AutoloadPath, filePath);

            Invoke(() => YokoScriptEditorGump.Open(_world, requested));

        }
```


<a id="helper-37aafedad230a938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1535`.

`public void RClick(int x, int y)`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `WarpMouse`
- `MouseButton`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0008, 0x0010);

        });
```


<a id="helper-317327557b75a109"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3892`.

`public void RemoveUserStatic(int id)`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `_manager.RemoveUserStatic`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void RemoveUserStatic(int id) => Invoke(() => _manager.RemoveUserStatic(id));
```


<a id="helper-33453f381be53e7c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string command`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4328`.

`private static GameController RequireGameView(string command)`

**Resultado:** `GameController`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static GameController RequireGameView(string command) => Client.Game

            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```


<a id="helper-3d375a1f8be97ca8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string abilityNameOrId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2445`.

`public int ResolveAbility(string abilityNameOrId)`

**Resultado:** `int`.

**Llamadas:**

- `ResolveClassicUOAbilityId`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```


<a id="helper-3323251b48c006f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string spellNameOrId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2397`.

`internal static int ResolveClassicUOSpellId(string spellNameOrId)`

**Resultado:** `int`.

**Condiciones:**

- `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`
- `normalized.Length == 0`
- `NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized`

**Llamadas:**

- `(spellNameOrId ?? string.Empty).Trim`
- `int.TryParse`
- `SpellDefinition.FullIndexGetSpell`
- `NormalizeSpellName`
- `EnumerateClassicUOSpells`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static int ResolveClassicUOSpellId(string spellNameOrId)

        {

            string requested = (spellNameOrId ?? string.Empty).Trim();

            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))

            {

                SpellDefinition numericSpell = SpellDefinition.FullIndexGetSpell(numericId);

                return numericSpell != null && numericSpell.ID == numericId ? numericId : 0;

            }



            string normalized = NormalizeSpellName(requested);

            if (normalized.Length == 0)

                return 0;



            foreach (SpellDefinition spell in EnumerateClassicUOSpells())

            {

                if (NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized)

                    return spell.ID;

            }



            return 0;

        }
```


<a id="helper-37b931df20630f69"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int value`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4038`.

`public void SetAutoSellDelay(int value)`

**Resultado:** `void`.

**Condiciones:**

- `GameplaySettings == null`
- `_csharpState != null`

**Llamadas:**

- `Invoke`
- `Math.Clamp`
- `PersistGameplaySettings`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (GameplaySettings == null) return;
            GameplaySettings.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            if (_csharpState != null) _csharpState.AutoSellDelay = GameplaySettings.BackNewbieAutoSellDelay;
            PersistGameplaySettings();
        });
```


<a id="helper-3faa5230498c7973"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int length`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3981`.

`public void SetJournalLength(int length)`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `_manager.SetJournalLength`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```


<a id="helper-3943568c1fcaa32b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:606`.

`public int StealthCnt()`

**Resultado:** `int`.

**Condiciones:**

- `player == null || !player.IsHidden`
- `_lastStealthX >= 0 && _lastStealthY >= 0`

**Llamadas:**

- `Invoke`
- `Math.Max`
- `Math.Abs`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => Invoke(() =>

        {

            PlayerMobile player = _world.Player;

            if (player == null || !player.IsHidden)

            {

                _stealthCount = 0;

                _lastStealthX = player?.X ?? -1;

                _lastStealthY = player?.Y ?? -1;

                return 0;

            }



            if (_lastStealthX >= 0 && _lastStealthY >= 0)

            {

                _stealthCount += Math.Max(Math.Abs(player.X - _lastStealthX), Math.Abs(player.Y - _lastStealthY));

            }

            _lastStealthX = player.X;

            _lastStealthY = player.Y;

            return _stealthCount;

        });
```


<a id="helper-37051420ade6521c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1787`.

`public void StopBoat()`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `_world.BoatMovingManager.MoveRequest`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void StopBoat() => Invoke(() =>

            _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0));
```


<a id="helper-316ddc6a2743f0f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3984`.

`public void Track(int x, int y)`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `_world.CharacterPanels.SetArrow`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Track(int x, int y) => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y));
```


<a id="helper-30d163f0a3f82410"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int windowIndex`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:652`.

`public string TradeName(int windowIndex)`

**Resultado:** `string`.

**Llamadas:**

- `Invoke`
- `FindTrade`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string TradeName(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-300738f8b2e1d3f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1614`.

`public void UsePrimaryAbility()`

**Resultado:** `void`.

**Llamadas:**

- `Invoke`
- `GameActions.UsePrimaryAbility`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UsePrimaryAbility() => Invoke(() => GameActions.UsePrimaryAbility(_world));
```


<a id="helper-3d478c40d0adc9f0"></a>
## `ClassicUO.Game.Scenes.LoginScene.ResolveReconnectPassword`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string account`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs:339`.

`internal static string ResolveReconnectPassword(string account)`

**Resultado:** `string`.

**Condiciones:**

- `_hasCachedCredentials

                && string.Equals(account, _cachedAccount, StringComparison.Ordinal)`
- `string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal)`

**Llamadas:**

- `string.Equals`
- `Crypter.Decrypt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static string ResolveReconnectPassword(string account)

        {

            if (_hasCachedCredentials

                && string.Equals(account, _cachedAccount, StringComparison.Ordinal))

            {

                return Crypter.Decrypt(_cachedPassword);

            }



            if (string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal))

                return Crypter.Decrypt(Settings.GlobalSettings.Password);



            return string.Empty;

        }
```


<a id="helper-3fa4f449936d4630"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.RemoveYokoMapFigure`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int figureId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:95`.

`internal static int RemoveYokoMapFigure(int figureId)`

**Resultado:** `int`.

**Llamadas:**

- `_yokoMapFigures.Remove`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static int RemoveYokoMapFigure(int figureId) => _yokoMapFigures.Remove(figureId) ? 1 : 0;
```


<a id="helper-30ca52745a44fe4b"></a>
## `ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `World world, IReadOnlyList<string> lines`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/YokoTextWindowGump.cs:46`.

`internal static YokoTextWindowGump Show(World world, IReadOnlyList<string> lines)`

**Resultado:** `YokoTextWindowGump`.

**Condiciones:**

- `gump == null || gump.IsDisposed`

**Llamadas:**

- `UIManager.GetGump<YokoTextWindowGump>`
- `UIManager.Add`
- `gump.SetLines`
- `gump.SetInScreen`
- `gump.BringOnTop`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static YokoTextWindowGump Show(World world, IReadOnlyList<string> lines)
        {
            YokoTextWindowGump gump = UIManager.GetGump<YokoTextWindowGump>();
            if (gump == null || gump.IsDisposed)
            {
                gump = new YokoTextWindowGump(world);
                UIManager.Add(gump);
            }
            gump.SetLines(lines);
            gump.SetInScreen();
            gump.BringOnTop();
            return gump;
        }
```


<a id="helper-3eaa5219448f6758"></a>
## `ClassicUO.Game.World.RemoveItemFromContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Item obj`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/World.cs:604`.

`public void RemoveItemFromContainer(Item obj)`

**Resultado:** `void`.

**Condiciones:**

- `containerSerial != 0xFFFF_FFFF`
- `SerialHelper.IsMobile(containerSerial)`
- `SerialHelper.IsItem(containerSerial)`
- `container != null`

**Llamadas:**

- `SerialHelper.IsMobile`
- `UIManager.GetGump<PaperDollGump>`
- `.RequestUpdateContents`
- `SerialHelper.IsItem`
- `UIManager.GetGump<ContainerGump>`
- `Get`
- `container.Remove`
- `obj.RemoveFromTile`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void RemoveItemFromContainer(Item obj)

        {

            uint containerSerial = obj.Container;



            // if entity is running the "dying" animation we have to reset container too.

            // SerialHelper.IsValid(containerSerial) is not ideal in this case

            if (containerSerial != 0xFFFF_FFFF)

            {

                if (SerialHelper.IsMobile(containerSerial))

                {

                    UIManager.GetGump<PaperDollGump>(containerSerial)?.RequestUpdateContents();

                }

                else if (SerialHelper.IsItem(containerSerial))

                {

                    UIManager.GetGump<ContainerGump>(containerSerial)?.RequestUpdateContents();

                }



                Entity container = Get(containerSerial);



                if (container != null)

                {

                    container.Remove(obj);

                }



                obj.Container = 0xFFFF_FFFF;

            }



            obj.Next = null;

            obj.Previous = null;

            obj.RemoveFromTile();

        }
```


<a id="helper-300ad5ea123b474b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, int argumentCount`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5306`.

`public int ApiSignatureExists(string name, int argumentCount)`

**Resultado:** `int`.

**Llamadas:**

- `metadata.NativeSubrutineExists`
- `NormalizeApiName`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```


<a id="helper-326cd9f5f9963fb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string kind, int serial, int graphic, int x, int y, int z, int hue, int group`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6439`.

`private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- `bridge.GetTileDataProperties`
- `Array.Empty<int>`
- `bridge.GetTileFlags`
- `bridge.GetTileDataName`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)

        {

            int[] properties = bridge.GetTileDataProperties(group, graphic) ?? Array.Empty<int>();

            int layer = group == 0 || properties.Length < 2 ? 0 : properties[1];

            int height = group == 0 || properties.Length < 7 ? 0 : properties[6];

            return new InjectionValue(new[]

            {

                new InjectionValue(kind), new InjectionValue(serial), new InjectionValue(graphic),

                new InjectionValue(x), new InjectionValue(y), new InjectionValue(z), new InjectionValue(hue),

                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, graphic))),

                new InjectionValue(bridge.GetTileDataName(group, graphic)),

                new InjectionValue(layer), new InjectionValue(height)

            });

        }
```


<a id="helper-3355be612a124ba3"></a>
## `InjectionScript.Runtime.InjectionApiUO.CastAtTarget`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue spellName, InjectionValue target`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5976`.

`private int CastAtTarget(InjectionValue spellName, InjectionValue target)`

**Resultado:** `int`.

**Condiciones:**

- `!spellId.HasValue`
- `targetSerial <= 0`
- `accepted != 0`

**Llamadas:**

- `ConvertSpellName`
- `SystemMessage`
- `GetObject`
- `WaitTargetObject`
- `bridge.Cast`
- `Timer`
- `bridge.CancelTarget`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int CastAtTarget(InjectionValue spellName, InjectionValue target)

        {

            var spellId = ConvertSpellName((string)spellName);

            if (!spellId.HasValue)

            {

                SystemMessage("Unknown spell name");

                return 0;

            }



            int targetSerial = GetObject(target);

            if (targetSerial <= 0)

            {

                SystemMessage("UO.Cast: invalid target.");

                return 0;

            }



            // The target cursor must be prepared before ClassicUO sends the cast.

            // Fast shards can return the cursor immediately, so queuing it after

            // Cast would intermittently miss the target.

            WaitTargetObject(targetSerial);

            int accepted = bridge.Cast(spellId.Value);

            if (accepted != 0)

                ticksSpell = Timer();

            else

                bridge.CancelTarget();

            return accepted;

        }
```


<a id="helper-37be45f6071c39dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2101`.

`private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)`

**Resultado:** `bool`.

**Condiciones:**

- `fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue`
- `twice > -dy`
- `twice < dx`
- `state.BadLocations.Contains(x + "," + y)`

**Llamadas:**

- `Math.Abs`
- `state.BadLocations.Contains`
- `bridge.CheckWorldStep`
- `bridge.CheckLosCell`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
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


<a id="helper-333d17afc18c5d7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactStepQ`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue[] values`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2324`.

`private int CompactStepQ(InjectionValue[] values)`

**Resultado:** `int`.

**Condiciones:**

- `values == null || values.Length < 2 || values.Length > 5`
- `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`
- `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`
- `state.MoveOpenDoor != 0`

**Llamadas:**

- `bridge.IsOnline`
- `NumberConversions.ToInt`
- `ToBoolean`
- `Math.Max`
- `bridge.TryOpenDoorForStep`
- `bridge.OpenDoor`
- `bridge.StepQueued`
- `bridge.StepControlled`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int CompactStepQ(InjectionValue[] values)

        {

            if (values == null || values.Length < 2 || values.Length > 5)

                throw new NativeSubrutineException("UO.StepQ expects direction,run[,timeout[,queue[,waitForAck]]].");

            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                return -1;

            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                return -1;



            int direction = NumberConversions.ToInt(values[0]) & 7;

            bool running = ToBoolean(values[1]);

            int timeout = values.Length > 2 ? Math.Max(0, NumberConversions.ToInt(values[2])) : 0;

            bool queue = values.Length <= 3 || ToBoolean(values[3]);

            bool waitForAck = values.Length > 4 && ToBoolean(values[4]);



            state.LastStepUsedDoor = 0;

            if (state.MoveOpenDoor != 0)

            {

                state.LastStepUsedDoor = bridge.TryOpenDoorForStep(direction);

                if (state.LastStepUsedDoor == 0)

                    bridge.OpenDoor();

            }

            if (values.Length <= 2)

                return bridge.StepQueued(direction, running);

            return bridge.StepControlled(direction, running, timeout, queue, waitForAck);

        }
```


<a id="helper-3a9452d01780895a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type, InjectionValue color, InjectionValue container`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5330`.

`public int Count(InjectionValue type, InjectionValue color, InjectionValue container)`

**Resultado:** `int`.

**Llamadas:**

- `Count`
- `ResolveType`
- `NumberConversions.ToInt`
- `ConvertContainer`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```


<a id="helper-35cf24539e81de11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `index`, `fields`, `figureText`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1159`.

`bool TryMapFigureArg(int index, out int[] fields, out string figureText)`

**Resultado:** `bool`.

**Resultado:** `false`; `true`.

**Llamadas:** `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `(value.String ?? string.Empty).Split`, `raw.Select(part => new InjectionValue(part)).ToArray`, `raw.Select`, `NumberConversions.TryStr2Int`, `NumberConversions.ToInt`, `parts[10].ToString`.

**Condiciones:** `index >= arguments.Length`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String`; `parts.Length < 9`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(parts[i].String, out fields[i])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(parts[i])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(parts[9].String, out fields[9])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(parts[9])`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `parts[10].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
bool TryMapFigureArg(int index, out int[] fields, out string figureText)
            {
                fields = Array.Empty<int>();
                figureText = string.Empty;
                if (index >= arguments.Length)
                    return false;

                InjectionValue value = arguments[index];
                InjectionValue[] parts;
                if (value.Kind == InjectionValueKind.Array)
// …
                else if (value.Kind == InjectionValueKind.String)
// …
                    return false;
// …
                if (parts.Length < 9)
                    return false;
// …
                    if (parts[i].Kind == InjectionValueKind.String)
// …
                        if (!NumberConversions.TryStr2Int(parts[i].String, out fields[i]))
                            return false;
// …
                if (parts.Length > 9)
// …
                    if (parts[9].Kind == InjectionValueKind.String)
// …
                        if (!NumberConversions.TryStr2Int(parts[9].String, out fields[9]))
                            return false;
// …
                if (parts.Length > 10)
// …
                return true;
// …
```

El archivo de origen contiene el código completo; siguen extractos exactos.

<a id="helper-32ffd4a835a5d606"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1538`.

**Resultado:** `new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocalculatedirection): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-3cd9c5950d82e4d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1818`.

**Resultado:** `new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0)`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocheckportablelineofsight): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(6)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<a id="helper-3c581e99cee5b27f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1646`.

**Resultado:** `new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](ES-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclienttargetresponse): `bridge.ClientTargetResponse()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-306d12871cfc2393"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1609`.

**Resultado:** `InjectionValue.Unit`.

**Condiciones:** `bridge is IApiGumpAccess gumpAccess`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeclosesimplegump): `bridge.CloseSimpleGump(Arg(0))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-370b10fb1e8f9df6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1492`.

**Resultado:** `new InjectionValue(bridge.Dexterity)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgedexterity): `bridge.Dexterity`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<a id="helper-302da9162eb9d8ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1616`.

**Resultado:** `new InjectionValue(bridge.DragItem(Arg(0), Arg(1)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](ES-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgedragitem): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<a id="helper-37f9ac3837ce0734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1617`.

**Resultado:** `new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](ES-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgedropdraggeditem): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-32658dbfd60faba1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1389`.

**Resultado:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](ES-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetfounditems): `bridge.GetFoundItems()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3787d50e993604b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1598`.

**Resultado:** `new InjectionValue(bridge.GetGumpCount())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgegetgumpcount): `bridge.GetGumpCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<a id="helper-3dea6746a82d7400"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1449`.

**Resultado:** `new InjectionValue(value)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](ES-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-30b91a6684eafd46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1337`.

**Resultado:** `new InjectionValue(state.RunMountTimer)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<a id="helper-360b98374ee0570c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1509`.

**Resultado:** `new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](ES-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegettitle): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<a id="helper-3ee46aa96884a1b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1391`.

**Resultado:** `new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ES-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetworlditems): `bridge.GetWorldItems()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3cd57e690d4f6d37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1274`.

**Resultado:** `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)))`.

**Condiciones:** `arguments.Length > 3`; `arguments.Length > 2`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoinjournalbetweentimes): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoinjournalbetweentimes): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoinjournalbetweentimes): `InJournalBetweenTimes(Text(0), Arg(1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a id="helper-39f3a6828881564b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1700`.

**Resultado:** `new InjectionValue(bridge.InParty())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinparty): `bridge.InParty()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<a id="helper-31ceefd5d2745d00"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1513`.

**Resultado:** `new InjectionValue(bridge.IsHouse(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](ES-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeishouse): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<a id="helper-3168d49df456227a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2033`.

**Resultado:** `new InjectionValue(GetJournalText(Arg(0)))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](ES-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetjournaltext): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a id="helper-30302ce04e3fb103"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1493`.

**Resultado:** `new InjectionValue(bridge.MaxMana)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](ES-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgemaxmana): `bridge.MaxMana`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<a id="helper-3eee58472c3d56a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1904`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](ES-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeactivategumpbutton): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-375a2e2749cb27c5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1731`.

**Resultado:** `new InjectionValue(removed)`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](ES-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgeremovemapfigure): `bridge.RemoveMapFigure(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<a id="helper-3681766f89a6de1f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1629`.

**Resultado:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuochangeequipmentitems): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](ES-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<a id="helper-30393936340ab850"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2934`.

**Condiciones:** `arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgerequestinteractivetileinfotarget): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](ES-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgegettileinfotext): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ES-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "infotile":

                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)

                        break;

                    SystemMessage(bridge.GetTileInfoText(

                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),

                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),

                        bridge.WorldNumber));

                    break;
```

<a id="helper-3f06b7493510c8ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3022`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuounequip): `Unequip("Ear")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<a id="helper-3a60414d2527c7fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2977`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](ES-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgesavehotkeys): `bridge.SaveHotkeys()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<a id="helper-3990a714d447d5bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3032`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<a id="helper-37309b211b6d5c48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3055`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](ES-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeplaysound): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<a id="helper-33895f859f1c4a3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2905`.

**Condiciones:** `arguments.Length >= 2`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a id="helper-37310f1df27789e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionOrKind`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3663`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)`

**Resultado:** `int`.

**Resultado:** `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

**Llamadas:** `FindMobile`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)

            => FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"));
```

<a id="helper-380ec0ced0eb342f"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int color, int containerId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4721`.

`public string FindType(int type, int color, int containerId)`

**Resultado:** `string`.

**Llamadas:**

- `FindType`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId)

            => FindType(type, color, containerId, -1, false);
```


<a id="helper-3927ec42cdd5cad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFlags`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3898`.

`public int GetFlags(InjectionValue id)`

**Resultado:** `int`.

**Llamadas:**

- `bridge.GetFlags`
- `GetObject`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```


<a id="helper-3a7f7a6a10f3a52f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3734`.

`public string GetGraphics(int id)`

**Resultado:** `string`.

**Llamadas:**

- `bridge.GetGraphics`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```


<a id="helper-3483b7adf5b7a959"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6291`.

`public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- `ToArray`
- `bridge.GetLandscapeTile`
- `NumberConversions.ToInt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-3d1ad995edb94a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3717`.

`public int GetNotoriety(string id)`

**Resultado:** `int`.

**Llamadas:**

- `GetNotoriety`
- `GetObject`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```


<a id="helper-3bb5c75fbeec5653"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3862`.

`public int GetPing()`

**Resultado:** `int`.

**Llamadas:**

- `bridge.GetPing`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```


<a id="helper-379443e621178acc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetShopList`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6456`.

`public InjectionValue GetShopList()`

**Resultado:** `InjectionValue`.

**Llamadas:**

- `(bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray`
- `(bridge.GetShopList() ?? Array.Empty<string>()).Select`
- `bridge.GetShopList`
- `Array.Empty<string>`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```


<a id="helper-387ce7e60dc28bc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3677`.

`public int GetX()`

**Resultado:** `int`.

**Llamadas:**

- `GetX`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```


<a id="helper-3488b2e2badf1f09"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMineTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue x, InjectionValue y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3435`.

`public int IsMineTile(InjectionValue x, InjectionValue y)`

**Resultado:** `int`.

**Llamadas:**

- `bridge.IsMineTile`
- `NumberConversions.ToInt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-3926f7f50155d8c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMoving`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3889`.

`public int IsMoving()`

**Resultado:** `int`.

**Llamadas:**

- `bridge.IsMoving`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```


<a id="helper-390b4557b5fb67a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOn`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3645`.

`public void MoveOn()`

**Resultado:** `void`.

**Llamadas:**

- `bridge.EnableMove`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```


<a id="helper-32a7e0e316faee7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string handler`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6178`.

`private static string NormalizeLegacyEventHandler(string handler)`

**Resultado:** `string`.

**Condiciones:**

- `value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**Llamadas:**

- `(handler ?? string.Empty).Trim`
- `value.StartsWith`
- `value.Substring(5).Trim`
- `value.Substring`
- `value.Substring(6).Trim`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeLegacyEventHandler(string handler)

        {

            string value = (handler ?? string.Empty).Trim();

            if (value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase))

                value = value.Substring(5).Trim();

            else if (value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase))

                value = value.Substring(6).Trim();

            return value;

        }
```


<a id="helper-315706dd791672f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4056`.

`private int ResolveType(InjectionValue type)`

**Resultado:** `int`.

**Condiciones:**

- `type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic)`

**Llamadas:**

- `state.Types.TryGet`
- `NumberConversions.ToInt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int ResolveType(InjectionValue type)

        {

            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))

                return graphic;

            return NumberConversions.ToInt(type);

        }
```


<a id="helper-38b2c70842d3db41"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int result, string pattern, bool ignoreCase`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5596`.

`private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)`

**Resultado:** `void`.

**Condiciones:**

- `selectedJournalEntry != null`

**Llamadas:**

- `SelectJournalEntry`
- `reader.ReadJournalSearchResult`
- `ReadJournalSnapshot`
- `FindJournalPatternId`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)

        {

            SelectJournalEntry(result <= 0 ? null : bridge is IApiJournalReader reader

                ? reader.ReadJournalSearchResult() : ReadJournalSnapshot(result - 1));

            if (selectedJournalEntry != null)

                foundedTextId = FindJournalPatternId(selectedJournalEntry.Text, pattern, false, ignoreCase);

        }
```


<a id="helper-31e45ff9f13dd58b"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3353`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)`

**Resultado:** `int`.

**Llamadas:**

- `bridge.SendGumpSelect`
- `NumberConversions.ToInt`
- `Math.Max`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-3d406969f53fec95"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetClassMask`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue[] args`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:71`.

`private int SetClassMask(InjectionValue[] args)`

**Resultado:** `int`.

**Condiciones:**

- `groups.Any(group => group.All(forbidden.Contains))`

**Llamadas:**

- `ReadClassName`
- `required.Array.Any`
- `required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray`
- `required.Array.Select`
- `ReadEquipmentGroup`
- `groups.Any`
- `group.All`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int SetClassMask(InjectionValue[] args)
        {
            string name = ReadClassName(args[0]);
            InjectionValue required = args[1];
            HashSet<int>[] groups = required.Kind == InjectionValueKind.Array && required.Array.Any(v => v.Kind == InjectionValueKind.Array)
                ? required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray()
                : new[] { ReadEquipmentGroup(required, false) };
            HashSet<int> forbidden = args.Length == 3 ? ReadEquipmentGroup(args[2], true) : new HashSet<int>();
            if (groups.Any(group => group.All(forbidden.Contains)))
                throw new StatementFailedException("ClassMask: a required equipment group is entirely forbidden.");
            // Construct fully before replacing; invalid edits preserve the previous rule.
            var rule = new EquipmentClassRule(groups, forbidden);
            lock (classRulesSync) classRules[name] = rule;
            return 1;
        }
```


<a id="helper-3f3fc06f0774abbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEquip`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`, `equipSet`, `supportedLayers`, `successMessage`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5633`.

`private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)`

**Resultado:** `void`.

**Llamadas:** `equipSet.Set`, `GetEquips`, `SystemMessage`.

**Llamadas:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ES-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetEquips`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetequips): `GetEquips(supportedLayers)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(successMessage)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)

        {

            equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)));



            SystemMessage(successMessage);

        }
```

<a id="helper-3d8a5f52e74cacb2"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4479`.

`public void SetReceivingContainer(int id)`

**Resultado:** `void`.

**Condiciones:**

- `id <= 0`

**Llamadas:**

- `bridge.UnsetReceivingContainer`
- `bridge.SetReceivingContainer`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```


<a id="helper-3de91eb0fe7f52a4"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue windowIndex`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3422`.

`public int TradeCheck(InjectionValue windowIndex)`

**Resultado:** `int`.

**Llamadas:**

- `bridge.TradeCheck`
- `NumberConversions.ToInt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```


<a id="helper-3e1aa8178a082c81"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue windowIndex`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3419`.

`public string TradeContainer(InjectionValue windowIndex)`

**Resultado:** `string`.

**Llamadas:**

- `NumberConversions.ToHex`
- `bridge.TradeContainer`
- `NumberConversions.ToInt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```


<a id="helper-3ebd18055033b48c"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkill`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string skillName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5871`.

`public int UseSkill(string skillName)`

**Resultado:** `int`.

**Llamadas:**

- `UseSkillCore`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```


<a id="helper-313e2091bc968b14"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Resultado:** `bridge.GetDir(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ES-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetdir): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-3bed05febef9b825"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4697`.

`values`

**Resultado:** `values`.

**Llamadas:** `FindFilteredMobileSerial`, `CombineMask`, `NumberConversions.ToInt`, `bridge.GetFindVertical`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](ES-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuofindfilteredmobileserial): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocombinemask): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](ES-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a id="helper-3b33ff494f4be826"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:374`.

`values`

**Resultado:** `values`.

**Llamadas:** `FindMobile`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](ES-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-349450745b0ef0ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4640`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(CompactFindNotoriety(values))`.

**Llamadas:** `CompactFindNotoriety`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a id="helper-382e3a79cf31bede"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**Resultado:** `bridge.ColdResistance`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ES-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgecoldresistance): `bridge.ColdResistance`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-32d7aea6182bd4ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Resultado:** `bridge.Intelligence`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeintelligence): `bridge.Intelligence`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-32bc987b795fa389"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.GetLocked(serial)`.

**Llamadas:** `bridge.GetLocked`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegetlocked): `bridge.GetLocked(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-3745760ae2b1009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:907`.

`values`

**Resultado:** `values`.

**Resultado:** `CompactGetPathArray3D(values)`.

**Llamadas:** `CompactGetPathArray3D`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ES-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactgetpatharray3d): `CompactGetPathArray3D(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a id="helper-3e83ff8d4824923d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1052`.

**Resultado:** `bridge.WorldNumber`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

<a id="helper-32330721e3724d05"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1070`.

**Resultado:** `bridge.GetName(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

<a id="helper-3f96de6c201325eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1057`.

**Resultado:** `bridge.GetNotoriety(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](ES-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-301bc1ded0b9d173"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:29`.

`args`

**Resultado:** `args`.

**Resultado:** `new InjectionValue(SetClassMask(args))`.

**Llamadas:** `SetClassMask`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ES-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetclassmask): `SetClassMask(args)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a id="helper-38bcdd043d862343"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Resultado:** `value`.

**Resultado:** `getter(GetObject(value))`.

**Llamadas:** `getter`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-3e35189ea9b694e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-3af2b32770c25baa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Resultado:** `value`.

**Resultado:** `getter(GetObject(value))`.

**Llamadas:** `getter`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-340ac0ae7b240ab4"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:19`.

`public static int ToInt(InjectionValue value)`

**Resultado:** `int`.

**Llamadas:**

- `ToInt`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static int ToInt(InjectionValue value)
        {
            switch (value.Kind)
            {
                case InjectionValueKind.Integer:
                    return value.Integer;
                case InjectionValueKind.String:
                    return ToInt(value.String);
                case InjectionValueKind.Array:
                    return 0;
                case InjectionValueKind.Decimal:
                    // Keep truncation toward zero, but reject NaN, infinities
                    // and overflow before a typed assignment or API call can
                    // store/use a runtime-dependent, silently corrupted value.
                    return checked((int)value.Decimal);
                case InjectionValueKind.Unit:
                    return 0;
                default:
                    throw new InvalidCastException($"Cannot convert {value.Kind} to Integer.");
            }
        }
```


<a id="helper-3bc5dc974a3b1bd4"></a>
## `InjectionScript.Runtime.State.NamedTypes.ValidateName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:13`.

`public static string ValidateName(string name)`

**Resultado:** `string`.

**Condiciones:**

- `key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase)`

**Llamadas:**

- `(name ?? string.Empty).Trim`
- `key.Any`
- `key.Contains`
- `NumberConversions.TryStr2Int`
- `key.Equals`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static string ValidateName(string name)
        {
            string key = (name ?? string.Empty).Trim();
            if (key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.AddType requires a nonempty name, not a number, 'any', or a | mask.");
            return key;
        }
```


<a id="helper-3cf9192f0044e883"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.Get`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:108`.

`public string Get(string name)`

**Resultado:** `string`.

**Llamadas:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- `Snapshot`
- `values.TryGetValue`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string Get(string name)

        {

            ArgumentException.ThrowIfNullOrWhiteSpace(name);

            var values = Snapshot();

            return values.TryGetValue(name, out var value) ? value : "N/A";

        }
```
