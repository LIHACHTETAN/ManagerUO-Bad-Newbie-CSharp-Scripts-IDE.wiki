[Українська](Runtime-Helpers-3) · [Русский](RU-Runtime-Helpers-3) · [English](EN-Runtime-Helpers-3) · [Deutsch](DE-Runtime-Helpers-3) · [Français](FR-Runtime-Helpers-3) · [Italiano](IT-Runtime-Helpers-3) · [Español](ES-Runtime-Helpers-3) · [繁體中文](ZH-TW-Runtime-Helpers-3) · [日本語](JA-Runtime-Helpers-3) · [한국어](KO-Runtime-Helpers-3)

# 補助関数 3

内部実装のコードです。単独のスクリプトとして実行できません。

<a id="helper-349ecec66fbf14e9"></a>
## `ClassicUO.Configuration.ProfileManager.ValidateFields`

示された呼び出しと状態更新を実行します。

**引数:** `Profile profile`

**ソース:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:403`.

`internal static void ValidateFields(Profile profile)`

**結果:** `void`.

**条件:**

- `profile == null`
- `string.IsNullOrEmpty(profile.ServerName)`
- `string.IsNullOrEmpty(profile.Username)`
- `string.IsNullOrEmpty(profile.CharacterName)`

**呼び出し:**

- `Math.Clamp`
- `string.IsNullOrEmpty`
- `BackNewbieAutomationManager.ClampAutoLootDelay`
- `BackNewbieRuleLists.CreateDefault`
- `BackNewbieRuleLists.Normalize`
- `BackNewbieItemLabelManager.NormalizeProfile`
- `profile.BackNewbieSpellCastTimeOverrides.Remove`

完全なコードはソースファイルにあります。以下は正確な抜粋です。

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:564`.

`public static void RequestPartyInviteByTarget()`

**結果:** `void`.

**呼び出し:**

- `Socket.Send_PartyInviteRequest`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyInviteByTarget()
        {
            Socket.Send_PartyInviteRequest();
        }
```


<a id="helper-3762872d9bf17b0c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`

スクリプトの要求は GUI の犯罪行為確認ダイアログを開きません。LastAttack/NewTargetSystemSerial を更新して攻撃要求を送り、受理と結果はサーバーが判断します。手動の GUI 攻撃では設定された確認を維持します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:825`.

`public int AttackLast()`

**結果:** `int`.

**条件:**

- `!last.IsEntity`

**呼び出し:**

- `Invoke`
- `GameActions.Attack`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int spellId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2474`.

`public int Cast(int spellId)`

**結果:** `int`.

**条件:**

- `spellId <= 0 || IsOnline() == 0 || Dead() != 0`

**呼び出し:**

- `IsOnline`
- `Dead`
- `Invoke`
- `GameActions.CastSpell`
- `ToClassicUOCastIndex`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3741`.

`public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map)`

**結果:** `int[]`.

**条件:**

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

**呼び出し:**

- `Invoke`
- `blocks.GetLength`
- `Math.Abs`
- `Math.Sign`
- `_world.Player.Pathfinder.CanWalkForQuery`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int actionIndex, int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1503`.

`public void ClientMarkChar(int actionIndex, int id)`

**結果:** `void`.

**条件:**

- `actionIndex is 1 or 3`
- `actionIndex is 2 or 3`
- `actionIndex < 1 || actionIndex > 3`

**呼び出し:**

- `Invoke`
- `_world.TargetManager.LastTargetInfo.SetEntity`
- `Error`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:185`.

`public string ClientPath`

**結果:** `string`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string ClientPath => CUOEnviroment.ExecutablePath;
```


<a id="helper-3e7af55ca025133f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`

示された呼び出しと状態更新を実行します。

**引数:** `int[] types, int[] colors, int[] containers, bool recursive`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2735`.

`public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)`

**結果:** `int`.

**条件:**

- `!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes)

                        || !wantedContainers.Any(container => MatchesFindContainer(item, container, effectiveRange, recursive))`
- `wantedContainers.Any(IsGroundFindContainer)`
- `!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)`

**呼び出し:**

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

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3965`.

`public int GetAutoSellDelay()`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```


<a id="helper-37c73cf1b3760623"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3972`.

`public string[] GetBuffBarInfo()`

**結果:** `string[]`.

**呼び出し:**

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

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int index`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3073`.

`public string[] GetGumpButtonsDescription(int index)`

**結果:** `string[]`.

**呼び出し:**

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

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int index`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2191`.

`public string GetJournalText(int index)`

**結果:** `string`.

**呼び出し:**

- `GetJournalEntry`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index) => GetJournalEntry(index)?.Text ?? string.Empty;
```


<a id="helper-3063d097ac255001"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y, int map`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3727`.

`public int GetSurfaceZ(int x, int y, int map)`

**結果:** `int`.

**条件:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land land`

**呼び出し:**

- `Invoke`
- `Error`
- `_world.Map.GetTile`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int group, int tileId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3844`.

`public string GetTileDataName(int group, int tileId)`

**結果:** `string`.

**条件:**

- `group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length`
- `group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length`

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y, int map, int tileStart, int tileEnd, string uoPath`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3871`.

`public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath)`

**結果:** `int[]`.

**条件:**

- `_world.Map == null || map != _world.MapIndex`
- `tile.Graphic < tileStart || tile.Graphic > tileEnd`

**呼び出し:**

- `Invoke`
- `Error`
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:143`.

`public int LastStatus`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int LastStatus => Invoke(() => unchecked((int)_world.LastStatus));
```


<a id="helper-3233fd8bd13bf59f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:160`.

`public int Mana`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Mana => Invoke(() => CurrentPlayer?.Mana ?? 0);
```


<a id="helper-3e5bed6dcd51e7e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`

示された呼び出しと状態更新を実行します。

**引数:** `int delayMs, int quantity, int type, int price, int destination, int x, int y, int z`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1449`.

`public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_manager.CancelVendorPrices`
- `_manager.MassMover.Configure`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:162`.

`public int MaxWeight`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MaxWeight => Invoke(() => CurrentPlayer?.WeightMax ?? 0);
```


<a id="helper-325b0fc7a7004202"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`

示された呼び出しと状態更新を実行します。

**引数:** `int direction, int speed`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1785`.

`public void MoveBoat(int direction, int speed)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_world.BoatMovingManager.MoveRequest`
- `Math.Max`
- `Math.Min`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void MoveBoat(int direction, int speed) => Invoke(() =>

            _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))));
```


<a id="helper-36856a299c9b6306"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`

示された呼び出しと状態更新を実行します。

**引数:** `string filePath`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2040`.

`public void OpenIDE(string filePath)`

**結果:** `void`.

**呼び出し:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.Combine`
- `Invoke`
- `YokoScriptEditorGump.Open`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1535`.

`public void RClick(int x, int y)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `WarpMouse`
- `MouseButton`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0008, 0x0010);

        });
```


<a id="helper-317327557b75a109"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3892`.

`public void RemoveUserStatic(int id)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_manager.RemoveUserStatic`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void RemoveUserStatic(int id) => Invoke(() => _manager.RemoveUserStatic(id));
```


<a id="helper-33453f381be53e7c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`

示された呼び出しと状態更新を実行します。

**引数:** `string command`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4328`.

`private static GameController RequireGameView(string command)`

**結果:** `GameController`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static GameController RequireGameView(string command) => Client.Game

            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```


<a id="helper-3d375a1f8be97ca8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`

示された呼び出しと状態更新を実行します。

**引数:** `string abilityNameOrId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2445`.

`public int ResolveAbility(string abilityNameOrId)`

**結果:** `int`.

**呼び出し:**

- `ResolveClassicUOAbilityId`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```


<a id="helper-3323251b48c006f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`

示された呼び出しと状態更新を実行します。

**引数:** `string spellNameOrId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2397`.

`internal static int ResolveClassicUOSpellId(string spellNameOrId)`

**結果:** `int`.

**条件:**

- `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`
- `normalized.Length == 0`
- `NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized`

**呼び出し:**

- `(spellNameOrId ?? string.Empty).Trim`
- `int.TryParse`
- `SpellDefinition.FullIndexGetSpell`
- `NormalizeSpellName`
- `EnumerateClassicUOSpells`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int value`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4038`.

`public void SetAutoSellDelay(int value)`

**結果:** `void`.

**条件:**

- `GameplaySettings == null`
- `_csharpState != null`

**呼び出し:**

- `Invoke`
- `Math.Clamp`
- `PersistGameplaySettings`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int length`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3981`.

`public void SetJournalLength(int length)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_manager.SetJournalLength`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```


<a id="helper-3943568c1fcaa32b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:606`.

`public int StealthCnt()`

**結果:** `int`.

**条件:**

- `player == null || !player.IsHidden`
- `_lastStealthX >= 0 && _lastStealthY >= 0`

**呼び出し:**

- `Invoke`
- `Math.Max`
- `Math.Abs`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1787`.

`public void StopBoat()`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_world.BoatMovingManager.MoveRequest`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void StopBoat() => Invoke(() =>

            _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0));
```


<a id="helper-316ddc6a2743f0f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3984`.

`public void Track(int x, int y)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_world.CharacterPanels.SetArrow`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Track(int x, int y) => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y));
```


<a id="helper-30d163f0a3f82410"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`

示された呼び出しと状態更新を実行します。

**引数:** `int windowIndex`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:652`.

`public string TradeName(int windowIndex)`

**結果:** `string`.

**呼び出し:**

- `Invoke`
- `FindTrade`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string TradeName(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-300738f8b2e1d3f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1614`.

`public void UsePrimaryAbility()`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `GameActions.UsePrimaryAbility`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UsePrimaryAbility() => Invoke(() => GameActions.UsePrimaryAbility(_world));
```


<a id="helper-3d478c40d0adc9f0"></a>
## `ClassicUO.Game.Scenes.LoginScene.ResolveReconnectPassword`

示された呼び出しと状態更新を実行します。

**引数:** `string account`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs:339`.

`internal static string ResolveReconnectPassword(string account)`

**結果:** `string`.

**条件:**

- `_hasCachedCredentials

                && string.Equals(account, _cachedAccount, StringComparison.Ordinal)`
- `string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal)`

**呼び出し:**

- `string.Equals`
- `Crypter.Decrypt`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int figureId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:95`.

`internal static int RemoveYokoMapFigure(int figureId)`

**結果:** `int`.

**呼び出し:**

- `_yokoMapFigures.Remove`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal static int RemoveYokoMapFigure(int figureId) => _yokoMapFigures.Remove(figureId) ? 1 : 0;
```


<a id="helper-30ca52745a44fe4b"></a>
## `ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`

示された呼び出しと状態更新を実行します。

**引数:** `World world, IReadOnlyList<string> lines`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/YokoTextWindowGump.cs:46`.

`internal static YokoTextWindowGump Show(World world, IReadOnlyList<string> lines)`

**結果:** `YokoTextWindowGump`.

**条件:**

- `gump == null || gump.IsDisposed`

**呼び出し:**

- `UIManager.GetGump<YokoTextWindowGump>`
- `UIManager.Add`
- `gump.SetLines`
- `gump.SetInScreen`
- `gump.BringOnTop`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `Item obj`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/World.cs:604`.

`public void RemoveItemFromContainer(Item obj)`

**結果:** `void`.

**条件:**

- `containerSerial != 0xFFFF_FFFF`
- `SerialHelper.IsMobile(containerSerial)`
- `SerialHelper.IsItem(containerSerial)`
- `container != null`

**呼び出し:**

- `SerialHelper.IsMobile`
- `UIManager.GetGump<PaperDollGump>`
- `.RequestUpdateContents`
- `SerialHelper.IsItem`
- `UIManager.GetGump<ContainerGump>`
- `Get`
- `container.Remove`
- `obj.RemoveFromTile`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `string name, int argumentCount`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5306`.

`public int ApiSignatureExists(string name, int argumentCount)`

**結果:** `int`.

**呼び出し:**

- `metadata.NativeSubrutineExists`
- `NormalizeApiName`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```


<a id="helper-326cd9f5f9963fb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`

示された呼び出しと状態更新を実行します。

**引数:** `string kind, int serial, int graphic, int x, int y, int z, int hue, int group`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6439`.

`private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)`

**結果:** `InjectionValue`.

**呼び出し:**

- `bridge.GetTileDataProperties`
- `Array.Empty<int>`
- `bridge.GetTileFlags`
- `bridge.GetTileDataName`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue spellName, InjectionValue target`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5976`.

`private int CastAtTarget(InjectionValue spellName, InjectionValue target)`

**結果:** `int`.

**条件:**

- `!spellId.HasValue`
- `targetSerial <= 0`
- `accepted != 0`

**呼び出し:**

- `ConvertSpellName`
- `SystemMessage`
- `GetObject`
- `WaitTargetObject`
- `bridge.Cast`
- `Timer`
- `bridge.CancelTarget`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2101`.

`private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)`

**結果:** `bool`.

**条件:**

- `fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue`
- `twice > -dy`
- `twice < dx`
- `state.BadLocations.Contains(x + "," + y)`

**呼び出し:**

- `Math.Abs`
- `state.BadLocations.Contains`
- `bridge.CheckWorldStep`
- `bridge.CheckLosCell`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue[] values`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2324`.

`private int CompactStepQ(InjectionValue[] values)`

**結果:** `int`.

**条件:**

- `values == null || values.Length < 2 || values.Length > 5`
- `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`
- `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`
- `state.MoveOpenDoor != 0`

**呼び出し:**

- `bridge.IsOnline`
- `NumberConversions.ToInt`
- `ToBoolean`
- `Math.Max`
- `bridge.TryOpenDoorForStep`
- `bridge.OpenDoor`
- `bridge.StepQueued`
- `bridge.StepControlled`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type, InjectionValue color, InjectionValue container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5330`.

`public int Count(InjectionValue type, InjectionValue color, InjectionValue container)`

**結果:** `int`.

**呼び出し:**

- `Count`
- `ResolveType`
- `NumberConversions.ToInt`
- `ConvertContainer`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```


<a id="helper-35cf24539e81de11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`

以下の条件を確認し、示された結果を返します。

**引数:** `index`, `fields`, `figureText`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1159`.

`bool TryMapFigureArg(int index, out int[] fields, out string figureText)`

**結果:** `bool`.

**結果:** `false`; `true`.

**呼び出し:** `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `(value.String ?? string.Empty).Split`, `raw.Select(part => new InjectionValue(part)).ToArray`, `raw.Select`, `NumberConversions.TryStr2Int`, `NumberConversions.ToInt`, `parts[10].ToString`.

**条件:** `index >= arguments.Length`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String`; `parts.Length < 9`.

**呼び出し:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(parts[i].String, out fields[i])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(parts[i])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(parts[9].String, out fields[9])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(parts[9])`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `parts[10].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

完全なコードはソースファイルにあります。以下は正確な抜粋です。

<a id="helper-32ffd4a835a5d606"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1538`.

**結果:** `new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocalculatedirection): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-3cd9c5950d82e4d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1818`.

**結果:** `new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0)`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocheckportablelineofsight): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(6)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<a id="helper-3c581e99cee5b27f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1646`.

**結果:** `new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclienttargetresponse): `bridge.ClientTargetResponse()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-306d12871cfc2393"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1609`.

**結果:** `InjectionValue.Unit`.

**条件:** `bridge is IApiGumpAccess gumpAccess`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeclosesimplegump): `bridge.CloseSimpleGump(Arg(0))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-370b10fb1e8f9df6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1492`.

**結果:** `new InjectionValue(bridge.Dexterity)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgedexterity): `bridge.Dexterity`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<a id="helper-302da9162eb9d8ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1616`.

**結果:** `new InjectionValue(bridge.DragItem(Arg(0), Arg(1)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgedragitem): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<a id="helper-37f9ac3837ce0734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1617`.

**結果:** `new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgedropdraggeditem): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-32658dbfd60faba1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1389`.

**結果:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetfounditems): `bridge.GetFoundItems()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3787d50e993604b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1598`.

**結果:** `new InjectionValue(bridge.GetGumpCount())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgegetgumpcount): `bridge.GetGumpCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<a id="helper-3dea6746a82d7400"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1449`.

**結果:** `new InjectionValue(value)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-30b91a6684eafd46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1337`.

**結果:** `new InjectionValue(state.RunMountTimer)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<a id="helper-360b98374ee0570c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1509`.

**結果:** `new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegettitle): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<a id="helper-3ee46aa96884a1b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1391`.

**結果:** `new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetworlditems): `bridge.GetWorldItems()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3cd57e690d4f6d37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1274`.

**結果:** `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)))`.

**条件:** `arguments.Length > 3`; `arguments.Length > 2`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoinjournalbetweentimes): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoinjournalbetweentimes): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoinjournalbetweentimes): `InJournalBetweenTimes(Text(0), Arg(1))`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1700`.

**結果:** `new InjectionValue(bridge.InParty())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinparty): `bridge.InParty()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<a id="helper-31ceefd5d2745d00"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1513`.

**結果:** `new InjectionValue(bridge.IsHouse(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeishouse): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<a id="helper-3168d49df456227a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2033`.

**結果:** `new InjectionValue(GetJournalText(Arg(0)))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetjournaltext): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a id="helper-30302ce04e3fb103"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1493`.

**結果:** `new InjectionValue(bridge.MaxMana)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgemaxmana): `bridge.MaxMana`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<a id="helper-3eee58472c3d56a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1904`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeactivategumpbutton): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-375a2e2749cb27c5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1731`.

**結果:** `new InjectionValue(removed)`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](JA-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgeremovemapfigure): `bridge.RemoveMapFigure(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1629`.

**結果:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](JA-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuochangeequipmentitems): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](JA-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<a id="helper-30393936340ab850"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2934`.

**条件:** `arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgerequestinteractivetileinfotarget): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgegettileinfotext): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3022`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuounequip): `Unequip("Ear")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<a id="helper-3a60414d2527c7fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2977`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgesavehotkeys): `bridge.SaveHotkeys()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<a id="helper-3990a714d447d5bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3032`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<a id="helper-37309b211b6d5c48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3055`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeplaysound): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<a id="helper-33895f859f1c4a3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2905`.

**条件:** `arguments.Length >= 2`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a id="helper-37310f1df27789e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

以下の式の値を返します。

**引数:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionOrKind`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3663`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)`

**結果:** `int`.

**結果:** `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

**呼び出し:** `FindMobile`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)

            => FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"));
```

<a id="helper-380ec0ced0eb342f"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int color, int containerId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4721`.

`public string FindType(int type, int color, int containerId)`

**結果:** `string`.

**呼び出し:**

- `FindType`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId)

            => FindType(type, color, containerId, -1, false);
```


<a id="helper-3927ec42cdd5cad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFlags`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3898`.

`public int GetFlags(InjectionValue id)`

**結果:** `int`.

**呼び出し:**

- `bridge.GetFlags`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```


<a id="helper-3a7f7a6a10f3a52f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3734`.

`public string GetGraphics(int id)`

**結果:** `string`.

**呼び出し:**

- `bridge.GetGraphics`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```


<a id="helper-3483b7adf5b7a959"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue x, InjectionValue y, InjectionValue map`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6291`.

`public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)`

**結果:** `InjectionValue`.

**呼び出し:**

- `ToArray`
- `bridge.GetLandscapeTile`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-3d1ad995edb94a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

示された呼び出しと状態更新を実行します。

**引数:** `string id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3717`.

`public int GetNotoriety(string id)`

**結果:** `int`.

**呼び出し:**

- `GetNotoriety`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```


<a id="helper-3bb5c75fbeec5653"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3862`.

`public int GetPing()`

**結果:** `int`.

**呼び出し:**

- `bridge.GetPing`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```


<a id="helper-379443e621178acc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetShopList`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6456`.

`public InjectionValue GetShopList()`

**結果:** `InjectionValue`.

**呼び出し:**

- `(bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray`
- `(bridge.GetShopList() ?? Array.Empty<string>()).Select`
- `bridge.GetShopList`
- `Array.Empty<string>`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```


<a id="helper-387ce7e60dc28bc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3677`.

`public int GetX()`

**結果:** `int`.

**呼び出し:**

- `GetX`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```


<a id="helper-3488b2e2badf1f09"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMineTile`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue x, InjectionValue y`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3435`.

`public int IsMineTile(InjectionValue x, InjectionValue y)`

**結果:** `int`.

**呼び出し:**

- `bridge.IsMineTile`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-3926f7f50155d8c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMoving`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3889`.

`public int IsMoving()`

**結果:** `int`.

**呼び出し:**

- `bridge.IsMoving`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```


<a id="helper-390b4557b5fb67a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOn`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3645`.

`public void MoveOn()`

**結果:** `void`.

**呼び出し:**

- `bridge.EnableMove`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```


<a id="helper-32a7e0e316faee7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`

示された呼び出しと状態更新を実行します。

**引数:** `string handler`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6178`.

`private static string NormalizeLegacyEventHandler(string handler)`

**結果:** `string`.

**条件:**

- `value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**呼び出し:**

- `(handler ?? string.Empty).Trim`
- `value.StartsWith`
- `value.Substring(5).Trim`
- `value.Substring`
- `value.Substring(6).Trim`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4056`.

`private int ResolveType(InjectionValue type)`

**結果:** `int`.

**条件:**

- `type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic)`

**呼び出し:**

- `state.Types.TryGet`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int result, string pattern, bool ignoreCase`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5596`.

`private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)`

**結果:** `void`.

**条件:**

- `selectedJournalEntry != null`

**呼び出し:**

- `SelectJournalEntry`
- `reader.ReadJournalSearchResult`
- `ReadJournalSnapshot`
- `FindJournalPatternId`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3353`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)`

**結果:** `int`.

**呼び出し:**

- `bridge.SendGumpSelect`
- `NumberConversions.ToInt`
- `Math.Max`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-3d406969f53fec95"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetClassMask`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue[] args`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:71`.

`private int SetClassMask(InjectionValue[] args)`

**結果:** `int`.

**条件:**

- `groups.Any(group => group.All(forbidden.Contains))`

**呼び出し:**

- `ReadClassName`
- `required.Array.Any`
- `required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray`
- `required.Array.Select`
- `ReadEquipmentGroup`
- `groups.Any`
- `group.All`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `name`, `equipSet`, `supportedLayers`, `successMessage`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5633`.

`private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)`

**結果:** `void`.

**呼び出し:** `equipSet.Set`, `GetEquips`, `SystemMessage`.

**呼び出し:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](JA-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetEquips`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetequips): `GetEquips(supportedLayers)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(successMessage)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4479`.

`public void SetReceivingContainer(int id)`

**結果:** `void`.

**条件:**

- `id <= 0`

**呼び出し:**

- `bridge.UnsetReceivingContainer`
- `bridge.SetReceivingContainer`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue windowIndex`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3422`.

`public int TradeCheck(InjectionValue windowIndex)`

**結果:** `int`.

**呼び出し:**

- `bridge.TradeCheck`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```


<a id="helper-3e1aa8178a082c81"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeContainer`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue windowIndex`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3419`.

`public string TradeContainer(InjectionValue windowIndex)`

**結果:** `string`.

**呼び出し:**

- `NumberConversions.ToHex`
- `bridge.TradeContainer`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```


<a id="helper-3ebd18055033b48c"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkill`

示された呼び出しと状態更新を実行します。

**引数:** `string skillName`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5871`.

`public int UseSkill(string skillName)`

**結果:** `int`.

**呼び出し:**

- `UseSkillCore`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```


<a id="helper-313e2091bc968b14"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**結果:** `bridge.GetDir(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetdir): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-3bed05febef9b825"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4697`.

`values`

**結果:** `values`.

**呼び出し:** `FindFilteredMobileSerial`, `CombineMask`, `NumberConversions.ToInt`, `bridge.GetFindVertical`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](JA-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuofindfilteredmobileserial): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](JA-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocombinemask): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a id="helper-3b33ff494f4be826"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:374`.

`values`

**結果:** `values`.

**呼び出し:** `FindMobile`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-349450745b0ef0ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4640`.

`values`

**結果:** `values`.

**結果:** `new InjectionValue(CompactFindNotoriety(values))`.

**呼び出し:** `CompactFindNotoriety`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactfindnotoriety): `CompactFindNotoriety(values)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a id="helper-382e3a79cf31bede"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**結果:** `bridge.ColdResistance`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgecoldresistance): `bridge.ColdResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-32d7aea6182bd4ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**結果:** `bridge.Intelligence`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeintelligence): `bridge.Intelligence`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-32bc987b795fa389"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**結果:** `serial`.

**結果:** `bridge.GetLocked(serial)`.

**呼び出し:** `bridge.GetLocked`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegetlocked): `bridge.GetLocked(serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-3745760ae2b1009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:907`.

`values`

**結果:** `values`.

**結果:** `CompactGetPathArray3D(values)`.

**呼び出し:** `CompactGetPathArray3D`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactgetpatharray3d): `CompactGetPathArray3D(values)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a id="helper-3e83ff8d4824923d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1052`.

**結果:** `bridge.WorldNumber`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

<a id="helper-32330721e3724d05"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1070`.

**結果:** `bridge.GetName(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

<a id="helper-3f96de6c201325eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1057`.

**結果:** `bridge.GetNotoriety(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-301bc1ded0b9d173"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:29`.

`args`

**結果:** `args`.

**結果:** `new InjectionValue(SetClassMask(args))`.

**呼び出し:** `SetClassMask`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuosetclassmask): `SetClassMask(args)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a id="helper-38bcdd043d862343"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼び出し:** `getter`, `GetObject`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-3e35189ea9b694e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**結果:** `getter(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-3af2b32770c25baa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼び出し:** `getter`, `GetObject`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-340ac0ae7b240ab4"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:19`.

`public static int ToInt(InjectionValue value)`

**結果:** `int`.

**呼び出し:**

- `ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `string name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:13`.

`public static string ValidateName(string name)`

**結果:** `string`.

**条件:**

- `key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase)`

**呼び出し:**

- `(name ?? string.Empty).Trim`
- `key.Any`
- `key.Contains`
- `NumberConversions.TryStr2Int`
- `key.Equals`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `string name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:108`.

`public string Get(string name)`

**結果:** `string`.

**呼び出し:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- `Snapshot`
- `values.TryGetValue`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string Get(string name)

        {

            ArgumentException.ThrowIfNullOrWhiteSpace(name);

            var values = Snapshot();

            return values.TryGetValue(name, out var value) ? value : "N/A";

        }
```
