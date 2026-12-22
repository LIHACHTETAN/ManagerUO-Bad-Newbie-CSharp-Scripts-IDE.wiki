[Українська](Runtime-Helpers-3) · [Русский](RU-Runtime-Helpers-3) · [English](EN-Runtime-Helpers-3) · [Deutsch](DE-Runtime-Helpers-3) · [Français](FR-Runtime-Helpers-3) · [Italiano](IT-Runtime-Helpers-3) · [Español](ES-Runtime-Helpers-3) · [繁體中文](ZH-TW-Runtime-Helpers-3) · [日本語](JA-Runtime-Helpers-3) · [한국어](KO-Runtime-Helpers-3)

# 輔助函式 3

內部實作程式碼，不能作為獨立腳本執行。

<a id="helper-349ecec66fbf14e9"></a>
## `ClassicUO.Configuration.ProfileManager.ValidateFields`

執行所示呼叫及狀態更新。

**參數:** `Profile profile`

**來源:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:414`.

`internal static void ValidateFields(Profile profile)`

**結果:** `void`.

**條件:**

- `profile == null`
- `string.IsNullOrEmpty(profile.ServerName)`
- `string.IsNullOrEmpty(profile.Username)`
- `string.IsNullOrEmpty(profile.CharacterName)`

**呼叫:**

- `Math.Clamp`
- `string.IsNullOrEmpty`
- `BackNewbieAutomationManager.ClampAutoLootDelay`
- `BackNewbieRuleLists.CreateDefault`
- `BackNewbieRuleLists.Normalize`
- `BackNewbieItemLabelManager.NormalizeProfile`
- `profile.BackNewbieSpellCastTimeOverrides.Remove`

完整程式碼位於來源檔案，下方為精確節錄。

內部實作程式碼，不能作為獨立腳本執行。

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
            profile.BadNewbieIdeCommandSidebarWidth = Math.Clamp(profile.BadNewbieIdeCommandSidebarWidth, 360, 560);
            profile.BadNewbieIdeInspectorApiHeight = Math.Clamp(profile.BadNewbieIdeInspectorApiHeight, 54, 260);
            profile.BadNewbieIdeInspectorCommandHeight = Math.Clamp(profile.BadNewbieIdeInspectorCommandHeight, 60, 520);
            profile.BadNewbieIdeBottomPrimaryPercent = Math.Clamp(profile.BadNewbieIdeBottomPrimaryPercent, 35, 70);
            profile.BadNewbieIdeBottomWatchPercent = Math.Clamp(profile.BadNewbieIdeBottomWatchPercent, 15, 35);
            profile.BadNewbieAutoloadWidth = Math.Clamp(profile.BadNewbieAutoloadWidth, 980, 1800);
            profile.BadNewbieAutoloadHeight = Math.Clamp(profile.BadNewbieAutoloadHeight, 620, 1200);
        }
```


<a id="helper-35dcfb73b56513e6"></a>
## `ClassicUO.Game.GameActions.RequestPartyInviteByTarget`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:596`.

`public static void RequestPartyInviteByTarget()`

**結果:** `void`.

**呼叫:**

- `Socket.Send_PartyInviteRequest`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyInviteByTarget()
        {
            Socket.Send_PartyInviteRequest();
        }
```


<a id="helper-3762872d9bf17b0c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`

腳本請求不會開啟 GUI 的犯罪行為確認視窗。它會更新 LastAttack/NewTargetSystemSerial 並送出攻擊請求；是否接受及其後果由伺服器決定。手動 GUI 攻擊仍保留設定的確認。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:859`.

`public int AttackLast()`

**結果:** `int`.

**條件:**

- `!last.IsEntity`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.Attack`](ZH-TW-Runtime-Helpers-B#helper-bae6455f81a15f1e)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int spellId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2626`.

`public int Cast(int spellId)`

**結果:** `int`.

**條件:**

- `spellId <= 0 || IsOnline() == 0 || Dead() != 0`

**呼叫:**

- [`IsOnline`](ZH-TW-Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`Dead`](ZH-TW-Runtime-Helpers-C#helper-c9210c4308db32c5)
- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.CastSpell`](ZH-TW-Runtime-Helpers-C#helper-cd6399ec010df0cb)
- [`ToClassicUOCastIndex`](ZH-TW-Runtime-Helpers-6#helper-6396faf76b8c66a5)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3982`.

`public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map)`

**結果:** `int[]`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            var (passable, z) = CheckWorldStepCore(currentX, currentY, currentZ, destinationX, destinationY, map, default);
            return new[] { passable ? 1 : 0, z };
        });
```


<a id="helper-385eb9360b147d46"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`

執行所示呼叫及狀態更新。

**參數:** `int actionIndex, int id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1649`.

`public void ClientMarkChar(int actionIndex, int id)`

**結果:** `void`.

**條件:**

- `actionIndex is 1 or 3`
- `actionIndex is 2 or 3`
- `actionIndex < 1 || actionIndex > 3`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.LastTargetInfo.SetEntity`
- [`Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:211`.

`public string ClientPath`

**結果:** `string`.

**呼叫:**

—

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string ClientPath => CUOEnviroment.ExecutablePath;
```


<a id="helper-3e7af55ca025133f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`

執行所示呼叫及狀態更新。

**參數:** `int[] types, int[] colors, int[] containers, bool recursive`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2900`.

`public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)`

**結果:** `int`.

**條件:**

- `!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](ZH-TW-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- [`BuildFindIdentityMask`](ZH-TW-Runtime-Helpers-9#helper-96667aa95b5e28a8)
- [`ResolveFindRange`](ZH-TW-Runtime-Helpers-A#helper-aa4f8d1550616c58)
- [`MatchesFindIdentity`](ZH-TW-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](ZH-TW-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindContainer`](ZH-TW-Runtime-Helpers-F#helper-f7bc54d369cf0f6d)
- [`RegisterFound`](ZH-TW-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](ZH-TW-Runtime-Helpers-B#helper-b4cf216551555e4d))
- [`MatchesFindMobile`](ZH-TW-Runtime-Helpers-0#helper-087a9041e28ceb07) ([2](ZH-TW-Runtime-Helpers-8#helper-8ebb5cf079577d68))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                HashSet<ushort> wantedTypes = BuildFindIdentityMask(types);
                HashSet<ushort> wantedColors = BuildFindIdentityMask(colors);
                ReadOnlySpan<int> wantedContainers = containers is { Length: > 0 } ? containers : [-1];
                int effectiveRange = ResolveFindRange(State.FindDistance);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes))
                        continue;

                    foreach (int container in wantedContainers)
                    {
                        if (!MatchesFindContainer(item, container, effectiveRange, recursive))
                            continue;

                        RegisterFound(item);
                        break;
                    }
                }

                if (wantedContainers.Contains(1))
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

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4231`.

`public int GetAutoSellDelay()`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetAutoSellDelay() => Invoke(() => GameplaySettings.BackNewbieAutoSellDelay);
```


<a id="helper-37c73cf1b3760623"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4239`.

`public string[] GetBuffBarInfo()`

**結果:** `string[]`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `string.Join`
- `Math.Max`
- `Array.Empty<string>`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons?.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```


<a id="helper-352001114b04db6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`

執行所示呼叫及狀態更新。

**參數:** `int index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3257`.

`public string[] GetGumpButtonsDescription(int index)`

**結果:** `string[]`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](ZH-TW-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `Array.Empty<string>`
- `Descendants(gump)

                .Where(IsButtonControl).Select(DescribeControl).ToArray`
- `Descendants(gump)

                .Where(IsButtonControl).Select`
- `Descendants(gump)

                .Where`
- `Descendants`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2343`.

`public string GetJournalText(int index)`

**結果:** `string`.

**呼叫:**

- [`GetJournalEntry`](ZH-TW-Runtime-Helpers-0#helper-069b2f817f2b56ea)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index) => GetJournalEntry(index)?.Text ?? string.Empty;
```


<a id="helper-3063d097ac255001"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`

執行所示呼叫及狀態更新。

**參數:** `int x, int y, int map`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3968`.

`public int GetSurfaceZ(int x, int y, int map)`

**結果:** `int`.

**條件:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land land`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145)
- `_world.Map.GetTile`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int group, int tileId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4110`.

`public string GetTileDataName(int group, int tileId)`

**結果:** `string`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandCount)
                return Client.UO.FileManager.TileData.GetLand(tileId).Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticCount)
                return Client.UO.FileManager.TileData.GetStatic(tileId).Name ?? string.Empty;
            return string.Empty;
        });
```


<a id="helper-3381bc5a5da7d9bf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`

執行所示呼叫及狀態更新。

**參數:** `int x, int y, int map, int tileStart, int tileEnd, string uoPath`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4137`.

`public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath)`

**結果:** `int[]`.

**條件:**

- `_world.Map == null || map != _world.MapIndex`
- `tile.Graphic < tileStart || tile.Graphic > tileEnd`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145)
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int LastStatus`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int LastStatus => Invoke(() => unchecked((int)_world.LastStatus));
```


<a id="helper-3233fd8bd13bf59f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:186`.

`public int Mana`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Mana => Invoke(() => CurrentPlayer?.Mana ?? 0);
```


<a id="helper-3e5bed6dcd51e7e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`

執行所示呼叫及狀態更新。

**參數:** `int delayMs, int quantity, int type, int price, int destination, int x, int y, int z`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1595`.

`public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.CancelVendorPrices`
- `_manager.MassMover.Configure`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:188`.

`public int MaxWeight`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int MaxWeight => Invoke(() => CurrentPlayer?.WeightMax ?? 0);
```


<a id="helper-325b0fc7a7004202"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`

執行所示呼叫及狀態更新。

**參數:** `int direction, int speed`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1957`.

`public void MoveBoat(int direction, int speed)`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.BoatMovingManager.MoveRequest`
- `Math.Max`
- `Math.Min`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void MoveBoat(int direction, int speed) => Invoke(() =>

            _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))));
```


<a id="helper-36856a299c9b6306"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`

執行所示呼叫及狀態更新。

**參數:** `string filePath`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2202`.

`public void OpenIDE(string filePath)`

**結果:** `void`.

**呼叫:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.Combine`
- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`BadNewbieScriptEditorGump.Open`](ZH-TW-Runtime-Helpers-B#helper-b8575291c9fbd169)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(string filePath)

        {

            string requested = string.IsNullOrWhiteSpace(filePath)

                ? null

                : Path.IsPathRooted(filePath) ? filePath : Path.Combine(_manager.AutoloadPath, filePath);

            Invoke(() => BadNewbieScriptEditorGump.Open(_world, requested));

        }
```


<a id="helper-37aafedad230a938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`

執行所示呼叫及狀態更新。

**參數:** `int x, int y`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1681`.

`public void RClick(int x, int y)`

**結果:** `void`.

**呼叫:**

- [`WarpMouse`](ZH-TW-Runtime-Helpers-0#helper-0e0bf4a306794619)
- [`MouseButton`](ZH-TW-Runtime-Helpers-1#helper-1914c007988b35a2)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => RunWindowAction(new(DetachedRendererAction.RightClick, x, y), () =>
        {
            WarpMouse(x, y);
            MouseButton(0x0008, 0x0010);
        });
```


<a id="helper-317327557b75a109"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4158`.

`public void RemoveUserStatic(int id)`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.RemoveUserStatic`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void RemoveUserStatic(int id) => Invoke(() => _manager.RemoveUserStatic(id));
```


<a id="helper-33453f381be53e7c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`

執行所示呼叫及狀態更新。

**參數:** `string command`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4644`.

`private static GameController RequireGameView(string command)`

**結果:** `GameController`.

**呼叫:**

—

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static GameController RequireGameView(string command) => Client.Game

            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```


<a id="helper-3d375a1f8be97ca8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`

執行所示呼叫及狀態更新。

**參數:** `string abilityNameOrId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2597`.

`public int ResolveAbility(string abilityNameOrId)`

**結果:** `int`.

**呼叫:**

- [`ResolveClassicUOAbilityId`](ZH-TW-Runtime-Helpers-B#helper-b083f7323bfa4e89)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```


<a id="helper-3323251b48c006f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`

執行所示呼叫及狀態更新。

**參數:** `string spellNameOrId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2549`.

`internal static int ResolveClassicUOSpellId(string spellNameOrId)`

**結果:** `int`.

**條件:**

- `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`
- `normalized.Length == 0`
- `NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized`

**呼叫:**

- `(spellNameOrId ?? string.Empty).Trim`
- `int.TryParse`
- `SpellDefinition.FullIndexGetSpell`
- `NormalizeSpellName`
- `EnumerateClassicUOSpells`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int value`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4232`.

`public void SetAutoSellDelay(int value)`

**結果:** `void`.

**條件:**

- `GameplaySettings == null`
- `_csharpState != null`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Clamp`
- `PersistGameplaySettings`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int length`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4248`.

`public void SetJournalLength(int length)`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.SetJournalLength`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```


<a id="helper-3943568c1fcaa32b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:632`.

`public int StealthCnt()`

**結果:** `int`.

**條件:**

- `player == null || !player.IsHidden`
- `_lastStealthX >= 0 && _lastStealthY >= 0`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Max`
- `Math.Abs`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1959`.

`public void StopBoat()`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.BoatMovingManager.MoveRequest`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void StopBoat() => Invoke(() =>

            _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0));
```


<a id="helper-316ddc6a2743f0f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`

執行所示呼叫及狀態更新。

**參數:** `int x, int y`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4257`.

`public void Track(int x, int y)`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.CharacterPanels.SetArrow`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Track(int x, int y) => Invoke(() =>
        {
            _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y);
            _world.UoAssist.DetachedView?.ProjectRendererState(new(DetachedRendererAction.Track, x, y));
        });
```


<a id="helper-30d163f0a3f82410"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`

執行所示呼叫及狀態更新。

**參數:** `int windowIndex`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:678`.

`public string TradeName(int windowIndex)`

**結果:** `string`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindTrade`](ZH-TW-Runtime-Helpers-B#helper-bb9b4edebd52ec71)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string TradeName(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-300738f8b2e1d3f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1774`.

`public void UsePrimaryAbility()`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UsePrimaryAbility`](ZH-TW-Runtime-Helpers-2#helper-22a8303679c3cd2e)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UsePrimaryAbility() => Invoke(() => GameActions.UsePrimaryAbility(_world));
```


<a id="helper-3d478c40d0adc9f0"></a>
## `ClassicUO.Game.Scenes.LoginScene.ResolveReconnectPassword`

執行所示呼叫及狀態更新。

**參數:** `string account`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs:339`.

`internal static string ResolveReconnectPassword(string account)`

**結果:** `string`.

**條件:**

- `_hasCachedCredentials

                && string.Equals(account, _cachedAccount, StringComparison.Ordinal)`
- `string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal)`

**呼叫:**

- `string.Equals`
- `Crypter.Decrypt`

內部實作程式碼，不能作為獨立腳本執行。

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
## `ClassicUO.Game.UI.Gumps.WorldMapGump.RemoveBadNewbieMapFigure`

執行所示呼叫及狀態更新。

**參數:** `int figureId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:96`.

`internal static int RemoveBadNewbieMapFigure(int figureId)`

**結果:** `int`.

**呼叫:**

- `_badnewbieMapFigures.Remove`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
internal static int RemoveBadNewbieMapFigure(int figureId) => _badnewbieMapFigures.Remove(figureId) ? 1 : 0;
```


<a id="helper-30ca52745a44fe4b"></a>
## `ClassicUO.Game.UI.Gumps.BadNewbieTextWindowGump.Show`

執行所示呼叫及狀態更新。

**參數:** `World world, IReadOnlyList<string> lines`

**來源:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieTextWindowGump.cs:52`.

`internal static BadNewbieTextWindowGump Show(World world, IReadOnlyList<string> lines)`

**結果:** `BadNewbieTextWindowGump`.

**條件:**

- `gump == null || gump.IsDisposed`

**呼叫:**

- `UIManager.Add`
- `gump.SetLines`
- `gump.SetInScreen`
- `gump.BringOnTop`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
internal static BadNewbieTextWindowGump Show(World world, IReadOnlyList<string> lines)
        {
            BadNewbieTextWindowGump gump = Find(world);
            if (gump == null || gump.IsDisposed)
            {
                gump = new BadNewbieTextWindowGump(world);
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

執行所示呼叫及狀態更新。

**參數:** `Item obj`

**來源:** `Project_Full/src/ClassicUO.Client/Game/World.cs:723`.

`public void RemoveItemFromContainer(Item obj)`

**結果:** `void`.

**條件:**

- `containerSerial != 0xFFFF_FFFF`
- `SerialHelper.IsMobile(containerSerial)`
- `SerialHelper.IsItem(containerSerial)`
- `container != null`

**呼叫:**

- [`SerialHelper.IsMobile`](ZH-TW-Runtime-Helpers-6#helper-63ed1fa127b36fd3)
- `UIManager.GetGump<PaperDollGump>`
- `.RequestUpdateContents`
- [`SerialHelper.IsItem`](ZH-TW-Runtime-Helpers-E#helper-e74b2c6236acd8dc)
- `UIManager.GetGump<ContainerGump>`
- [`Get`](ZH-TW-Runtime-Helpers-2#helper-2db077d0d3fe1cb0)
- `container.Remove`
- `obj.RemoveFromTile`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `string name, int argumentCount`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public int ApiSignatureExists(string name, int argumentCount)`

**結果:** `int`.

**呼叫:**

- `metadata.NativeSubrutineExists`
- [`NormalizeApiName`](ZH-TW-Runtime-Helpers-6#helper-64f147eab42c6214)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```


<a id="helper-326cd9f5f9963fb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`

執行所示呼叫及狀態更新。

**參數:** `string kind, int serial, int graphic, int x, int y, int z, int hue, int group`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6573`.

`private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)`

**結果:** `InjectionValue`.

**呼叫:**

- [`bridge.GetTileDataProperties`](ZH-TW-Runtime-Helpers-D#helper-dd27d1460f41acd4)
- `Array.Empty<int>`
- [`bridge.GetTileFlags`](ZH-TW-Runtime-Helpers-E#helper-ee188dc314ab1eb5)
- [`bridge.GetTileDataName`](ZH-TW-Runtime-Helpers-3#helper-3b3a2e4bb1083701)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `InjectionValue spellName, InjectionValue target`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6110`.

`private int CastAtTarget(InjectionValue spellName, InjectionValue target)`

**結果:** `int`.

**條件:**

- `!spellId.HasValue`
- `targetSerial <= 0`
- `accepted != 0`

**呼叫:**

- [`ConvertSpellName`](ZH-TW-Runtime-Helpers-7#helper-7443d91d56d78e93)
- [`SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))
- [`WaitTargetObject`](ZH-TW-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](ZH-TW-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](ZH-TW-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](ZH-TW-Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`bridge.Cast`](ZH-TW-Runtime-Helpers-3#helper-3ca1db594292222e)
- [`Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94)
- [`bridge.CancelTarget`](ZH-TW-Runtime-Helpers-9#helper-9022a5fcc749b807)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2144`.

`private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)`

**結果:** `bool`.

**條件:**

- `fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue`
- `twice > -dy`
- `twice < dx`
- `state.BadLocations.Contains(x + "," + y)`

**呼叫:**

- `Math.Abs`
- `state.BadLocations.Contains`
- [`bridge.CheckWorldStep`](ZH-TW-Runtime-Helpers-3#helper-3c55a22e7586f433)
- [`bridge.CheckLosCell`](ZH-TW-Runtime-Helpers-2#helper-291d8d111c8c766d)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `InjectionValue[] values`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2391`.

`private int CompactStepQ(InjectionValue[] values)`

**結果:** `int`.

**條件:**

- `values == null || values.Length < 2 || values.Length > 5`
- `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`
- `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`
- `state.MoveOpenDoor != 0`

**呼叫:**

- [`bridge.IsOnline`](ZH-TW-Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ToBoolean`](ZH-TW-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- `Math.Max`
- [`bridge.TryOpenDoorForStep`](ZH-TW-Runtime-Helpers-B#helper-b3fbce0c537d7d22)
- [`bridge.OpenDoor`](ZH-TW-Runtime-Helpers-D#helper-ddf8ee58689cc375)
- [`bridge.StepQueued`](ZH-TW-Runtime-Helpers-0#helper-0dc4740f8b32d2ac)
- [`bridge.StepControlled`](ZH-TW-Runtime-Helpers-A#helper-a52b827070bd7eea)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `InjectionValue type, InjectionValue color, InjectionValue container`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5464`.

`public int Count(InjectionValue type, InjectionValue color, InjectionValue container)`

**結果:** `int`.

**呼叫:**

- [`Count`](ZH-TW-Runtime-Helpers-3#helper-3a9452d01780895a) ([2](ZH-TW-Runtime-Helpers-6#helper-65026387df1d63d1) · [3](ZH-TW-Runtime-Helpers-7#helper-73a4608ab82c8f8d) · [4](ZH-TW-Runtime-Helpers-8#helper-86286c7d9d442e61))
- [`ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertContainer`](ZH-TW-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](ZH-TW-Runtime-Helpers-E#helper-e8f71ea40db7e56e))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```


<a id="helper-35cf24539e81de11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`

檢查下列條件並回傳所示結果。

**參數:** `index`, `fields`, `figureText`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1238`.

`bool TryMapFigureArg(int index, out int[] fields, out string figureText)`

**結果:** `bool`.

**結果:** `false`; `true`.

**呼叫:** `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `(value.String ?? string.Empty).Split`, `raw.Select(part => new InjectionValue(part)).ToArray`, `raw.Select`, [`NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#helper-f7c6a60c5d22cc91), [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), `parts[10].ToString`.

**條件:** `index >= arguments.Length`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String`; `parts.Length < 9`.

**呼叫:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(parts[i].String, out fields[i])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(parts[i])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(parts[9].String, out fields[9])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(parts[9])`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `parts[10].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2).

內部實作程式碼，不能作為獨立腳本執行。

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

完整程式碼位於來源檔案，下方為精確節錄。

<a id="helper-32ffd4a835a5d606"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1616`.

**結果:** `new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](ZH-TW-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-3cd9c5950d82e4d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1899`.

**結果:** `new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](ZH-TW-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<a id="helper-3c581e99cee5b27f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1724`.

**結果:** `new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](ZH-TW-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-306d12871cfc2393"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1687`.

**結果:** `InjectionValue.Unit`.

**條件:** `bridge is IApiGumpAccess gumpAccess`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](ZH-TW-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-370b10fb1e8f9df6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1570`.

**結果:** `new InjectionValue(bridge.Dexterity)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ZH-TW-Runtime-Helpers-F#helper-f76f5f03e7989549): [`bridge.Dexterity`](ZH-TW-Runtime-Helpers-F#helper-f76f5f03e7989549).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<a id="helper-302da9162eb9d8ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1694`.

**結果:** `new InjectionValue(bridge.DragItem(Arg(0), Arg(1)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](ZH-TW-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<a id="helper-37f9ac3837ce0734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1695`.

**結果:** `new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](ZH-TW-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-32658dbfd60faba1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1465`.

**結果:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](ZH-TW-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3787d50e993604b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1676`.

**結果:** `new InjectionValue(bridge.GetGumpCount())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](ZH-TW-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<a id="helper-3dea6746a82d7400"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1525`.

**結果:** `new InjectionValue(value)).ToArray())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](ZH-TW-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-30b91a6684eafd46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1413`.

**結果:** `new InjectionValue(state.RunMountTimer)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<a id="helper-360b98374ee0570c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1587`.

**結果:** `new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](ZH-TW-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<a id="helper-3ee46aa96884a1b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1467`.

**結果:** `new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ZH-TW-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3cd57e690d4f6d37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1350`.

**結果:** `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)))`.

**條件:** `arguments.Length > 3`; `arguments.Length > 2`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](ZH-TW-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

內部實作程式碼，不能作為獨立腳本執行。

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

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1776`.

**結果:** `new InjectionValue(bridge.InParty())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](ZH-TW-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<a id="helper-31ceefd5d2745d00"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1591`.

**結果:** `new InjectionValue(bridge.IsHouse(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](ZH-TW-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<a id="helper-3168d49df456227a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2122`.

**結果:** `new InjectionValue(GetJournalText(Arg(0)))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](ZH-TW-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a id="helper-30302ce04e3fb103"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1571`.

**結果:** `new InjectionValue(bridge.MaxMana)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](ZH-TW-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): [`bridge.MaxMana`](ZH-TW-Runtime-Helpers-7#helper-761d2d1a6c5d63f8).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<a id="helper-3eee58472c3d56a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1991`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](ZH-TW-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-375a2e2749cb27c5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1812`.

**結果:** `new InjectionValue(removed)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](ZH-TW-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

內部實作程式碼，不能作為獨立腳本執行。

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

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1707`.

**結果:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](ZH-TW-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](ZH-TW-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<a id="helper-30393936340ab850"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3086`.

**條件:** `arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](ZH-TW-Runtime-Helpers-F#helper-fd3614fee3c8d926): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](ZH-TW-Runtime-Helpers-A#helper-ab39ba7d19f5ec47): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2).

內部實作程式碼，不能作為獨立腳本執行。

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

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3174`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ZH-TW-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<a id="helper-3a60414d2527c7fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3129`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](ZH-TW-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<a id="helper-3990a714d447d5bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3184`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<a id="helper-37309b211b6d5c48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3207`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](ZH-TW-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<a id="helper-33895f859f1c4a3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3053`.

**條件:** `arguments.Length >= 2`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](ZH-TW-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ZH-TW-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](ZH-TW-Runtime-Helpers-6#helper-66c382322d6c1cea).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a id="helper-37310f1df27789e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

回傳下列表達式的值。

**參數:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionOrKind`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3879`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)`

**結果:** `int`.

**結果:** `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

**呼叫:** [`FindMobile`](ZH-TW-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](ZH-TW-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](ZH-TW-Runtime-Helpers-8#helper-82c664293d06153a) · [4](ZH-TW-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](ZH-TW-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](ZH-TW-Runtime-Helpers-D#helper-d9141fe30e2b7e6a)).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](ZH-TW-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)

            => FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"));
```

<a id="helper-380ec0ced0eb342f"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

執行所示呼叫及狀態更新。

**參數:** `int type, int color, int containerId`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4818`.

`public string FindType(int type, int color, int containerId)`

**結果:** `string`.

**呼叫:**

- [`FindType`](ZH-TW-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](ZH-TW-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](ZH-TW-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](ZH-TW-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](ZH-TW-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](ZH-TW-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](ZH-TW-Runtime-Helpers-8#helper-8060738c230a8785) · [8](ZH-TW-Runtime-Helpers-8#helper-8df9db3f1df05390))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId)

            => FindType(type, color, containerId, -1, false);
```


<a id="helper-3927ec42cdd5cad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFlags`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3996`.

`public int GetFlags(InjectionValue id)`

**結果:** `int`.

**呼叫:**

- [`bridge.GetFlags`](ZH-TW-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce)
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```


<a id="helper-3a7f7a6a10f3a52f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3832`.

`public string GetGraphics(int id)`

**結果:** `string`.

**呼叫:**

- [`bridge.GetGraphics`](ZH-TW-Runtime-Helpers-2#helper-25bd7917ecaf6417)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```


<a id="helper-3483b7adf5b7a959"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue x, InjectionValue y, InjectionValue map`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6425`.

`public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)`

**結果:** `InjectionValue`.

**呼叫:**

- [`ToArray`](ZH-TW-Runtime-Helpers-C#helper-c195d1df47f93812)
- [`bridge.GetLandscapeTile`](ZH-TW-Runtime-Helpers-C#helper-cf7e778e683274b1)
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-3d1ad995edb94a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

執行所示呼叫及狀態更新。

**參數:** `string id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3815`.

`public int GetNotoriety(string id)`

**結果:** `int`.

**呼叫:**

- [`GetNotoriety`](ZH-TW-Runtime-Helpers-2#helper-233922806957f2b4) ([2](ZH-TW-Runtime-Helpers-3#helper-3d1ad995edb94a90))
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```


<a id="helper-3bb5c75fbeec5653"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3960`.

`public int GetPing()`

**結果:** `int`.

**呼叫:**

- [`bridge.GetPing`](ZH-TW-Runtime-Helpers-7#helper-7899f3921eaa1062) ([2](ZH-TW-Runtime-Helpers-F#helper-fb7713c0209f6d32))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```


<a id="helper-379443e621178acc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetShopList`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6590`.

`public InjectionValue GetShopList()`

**結果:** `InjectionValue`.

**呼叫:**

- `(bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray`
- `(bridge.GetShopList() ?? Array.Empty<string>()).Select`
- [`bridge.GetShopList`](ZH-TW-Runtime-Helpers-B#helper-b861abcc841afd40)
- `Array.Empty<string>`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```


<a id="helper-387ce7e60dc28bc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3775`.

`public int GetX()`

**結果:** `int`.

**呼叫:**

- [`GetX`](ZH-TW-Runtime-Helpers-2#helper-27cc446e7a443f4f) ([2](ZH-TW-Runtime-Helpers-3#helper-387ce7e60dc28bc5) · [3](ZH-TW-Runtime-Helpers-D#helper-d2824ca78fc824ed))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```


<a id="helper-3488b2e2badf1f09"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMineTile`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue x, InjectionValue y`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3530`.

`public int IsMineTile(InjectionValue x, InjectionValue y)`

**結果:** `int`.

**呼叫:**

- [`bridge.IsMineTile`](ZH-TW-Runtime-Helpers-5#helper-51970045b9265b56)
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-3926f7f50155d8c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMoving`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3987`.

`public int IsMoving()`

**結果:** `int`.

**呼叫:**

- [`bridge.IsMoving`](ZH-TW-Runtime-Helpers-F#helper-f441b7694ce5c2a7)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```


<a id="helper-390b4557b5fb67a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOn`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3743`.

`public void MoveOn()`

**結果:** `void`.

**呼叫:**

- [`bridge.EnableMove`](ZH-TW-Runtime-Helpers-4#helper-4522f6fec946a11c)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```


<a id="helper-32a7e0e316faee7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`

執行所示呼叫及狀態更新。

**參數:** `string handler`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6312`.

`private static string NormalizeLegacyEventHandler(string handler)`

**結果:** `string`.

**條件:**

- `value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**呼叫:**

- `(handler ?? string.Empty).Trim`
- `value.StartsWith`
- `value.Substring(5).Trim`
- `value.Substring`
- `value.Substring(6).Trim`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `InjectionValue type`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4154`.

`private int ResolveType(InjectionValue type)`

**結果:** `int`.

**條件:**

- `type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic)`

**呼叫:**

- `state.Types.TryGet`
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int result, string pattern, bool ignoreCase`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5730`.

`private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)`

**結果:** `void`.

**條件:**

- `selectedJournalEntry != null`

**呼叫:**

- [`SelectJournalEntry`](ZH-TW-Runtime-Helpers-F#helper-f235666fb4823fd4)
- `reader.ReadJournalSearchResult`
- [`ReadJournalSnapshot`](ZH-TW-Runtime-Helpers-F#helper-f57873b3e2886c31)
- [`FindJournalPatternId`](ZH-TW-Runtime-Helpers-F#helper-f79bf12bbaa43b6e)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3448`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)`

**結果:** `int`.

**呼叫:**

- [`bridge.SendGumpSelect`](ZH-TW-Runtime-Helpers-1#helper-1e8f154c5b817182) ([2](ZH-TW-Runtime-Helpers-7#helper-7f6262f238ee69ed) · [3](ZH-TW-Runtime-Helpers-8#helper-8489c61cbb8d66e4) · [4](ZH-TW-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4))
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `Math.Max`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-3d406969f53fec95"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetClassMask`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue[] args`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:71`.

`private int SetClassMask(InjectionValue[] args)`

**結果:** `int`.

**條件:**

- `groups.Any(group => group.All(forbidden.Contains))`

**呼叫:**

- [`ReadClassName`](ZH-TW-Runtime-Helpers-F#helper-f745a2499208f808)
- `required.Array.Any`
- `required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray`
- `required.Array.Select`
- [`ReadEquipmentGroup`](ZH-TW-Runtime-Helpers-E#helper-e006074de6c0411e)
- `groups.Any`
- `group.All`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `name`, `equipSet`, `supportedLayers`, `successMessage`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5885`.

`private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)`

**結果:** `void`.

**呼叫:** `equipSet.Set`, [`GetEquips`](ZH-TW-Runtime-Helpers-9#helper-9cc85319d5610697), [`SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97).

**呼叫:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ZH-TW-Runtime-Helpers-7#helper-7a1287893d4f497e): `equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetEquips`](ZH-TW-Runtime-Helpers-9#helper-9cc85319d5610697): `GetEquips(supportedLayers)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(successMessage)`.

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4576`.

`public void SetReceivingContainer(int id)`

**結果:** `void`.

**條件:**

- `id <= 0`

**呼叫:**

- [`bridge.UnsetReceivingContainer`](ZH-TW-Runtime-Helpers-7#helper-77f7bed12f84aed1)
- [`bridge.SetReceivingContainer`](ZH-TW-Runtime-Helpers-D#helper-dea455047ce3c896)

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `InjectionValue windowIndex`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3517`.

`public int TradeCheck(InjectionValue windowIndex)`

**結果:** `int`.

**呼叫:**

- [`bridge.TradeCheck`](ZH-TW-Runtime-Helpers-F#helper-fb1485e00b69450c)
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```


<a id="helper-3e1aa8178a082c81"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeContainer`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue windowIndex`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3514`.

`public string TradeContainer(InjectionValue windowIndex)`

**結果:** `string`.

**呼叫:**

- [`NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`bridge.TradeContainer`](ZH-TW-Runtime-Helpers-2#helper-278d1f2efa1df76b)
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```


<a id="helper-3ebd18055033b48c"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkill`

執行所示呼叫及狀態更新。

**參數:** `string skillName`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6005`.

`public int UseSkill(string skillName)`

**結果:** `int`.

**呼叫:**

- [`UseSkillCore`](ZH-TW-Runtime-Helpers-F#helper-fdd3c128357cc5f2)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```


<a id="helper-313e2091bc968b14"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1135`.

**結果:** `bridge.GetDir(bridge.Self)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](ZH-TW-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-3bed05febef9b825"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4912`.

`values`

**結果:** `values`.

**呼叫:** [`FindFilteredMobileSerial`](ZH-TW-Runtime-Helpers-1#helper-10f9deb95a1e9e5b), [`CombineMask`](ZH-TW-Runtime-Helpers-5#helper-50412d5dfdef672e), [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), [`bridge.GetFindVertical`](ZH-TW-Runtime-Helpers-4#helper-47e84a41a8f0c276).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](ZH-TW-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](ZH-TW-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](ZH-TW-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a id="helper-3b33ff494f4be826"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:379`.

`values`

**結果:** `values`.

**呼叫:** [`FindMobile`](ZH-TW-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](ZH-TW-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](ZH-TW-Runtime-Helpers-8#helper-82c664293d06153a) · [4](ZH-TW-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](ZH-TW-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](ZH-TW-Runtime-Helpers-D#helper-d9141fe30e2b7e6a)).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](ZH-TW-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-349450745b0ef0ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4855`.

`values`

**結果:** `values`.

**結果:** `new InjectionValue(CompactFindNotoriety(values))`.

**呼叫:** [`CompactFindNotoriety`](ZH-TW-Runtime-Helpers-F#helper-fd1bfe16034773e2).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](ZH-TW-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a id="helper-382e3a79cf31bede"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1123`.

**結果:** `bridge.ColdResistance`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](ZH-TW-Runtime-Helpers-7#helper-7be00ad6a37ef491): [`bridge.ColdResistance`](ZH-TW-Runtime-Helpers-7#helper-7be00ad6a37ef491).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-32d7aea6182bd4ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**結果:** `bridge.Intelligence`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ZH-TW-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](ZH-TW-Runtime-Helpers-0#helper-0a24187e0c144474).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-32bc987b795fa389"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**結果:** `serial`.

**結果:** `bridge.GetLocked(serial)`.

**呼叫:** [`bridge.GetLocked`](ZH-TW-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ZH-TW-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-3745760ae2b1009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:966`.

`values`

**結果:** `values`.

**結果:** `CompactGetPathArray3D(values)`.

**呼叫:** [`CompactGetPathArray3D`](ZH-TW-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](ZH-TW-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a id="helper-3e83ff8d4824923d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1131`.

**結果:** `bridge.WorldNumber`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](ZH-TW-Runtime-Helpers-4#helper-420b99a36e4f00e2).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

<a id="helper-32330721e3724d05"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1149`.

**結果:** `bridge.GetName(bridge.Self)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

<a id="helper-3f96de6c201325eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1136`.

**結果:** `bridge.GetNotoriety(bridge.Self)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](ZH-TW-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-301bc1ded0b9d173"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:29`.

`args`

**結果:** `args`.

**結果:** `new InjectionValue(SetClassMask(args))`.

**呼叫:** [`SetClassMask`](ZH-TW-Runtime-Helpers-3#helper-3d406969f53fec95).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](ZH-TW-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a id="helper-38bcdd043d862343"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼叫:** `getter`, [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d)).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-3e35189ea9b694e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**結果:** `getter(bridge.Self)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-3af2b32770c25baa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

回傳下列表達式的值。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼叫:** `getter`, [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d)).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-340ac0ae7b240ab4"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue value`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:19`.

`public static int ToInt(InjectionValue value)`

**結果:** `int`.

**呼叫:**

- [`ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `string name`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:13`.

`public static string ValidateName(string name)`

**結果:** `string`.

**條件:**

- `key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase)`

**呼叫:**

- `(name ?? string.Empty).Trim`
- `key.Any`
- `key.Contains`
- [`NumberConversions.TryStr2Int`](ZH-TW-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `key.Equals`

內部實作程式碼，不能作為獨立腳本執行。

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

執行所示呼叫及狀態更新。

**參數:** `string name`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:108`.

`public string Get(string name)`

**結果:** `string`.

**呼叫:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- [`Snapshot`](ZH-TW-Runtime-Helpers-A#helper-a3b47afdacf8e42b)
- `values.TryGetValue`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string Get(string name)

        {

            ArgumentException.ThrowIfNullOrWhiteSpace(name);

            var values = Snapshot();

            return values.TryGetValue(name, out var value) ? value : "N/A";

        }
```
