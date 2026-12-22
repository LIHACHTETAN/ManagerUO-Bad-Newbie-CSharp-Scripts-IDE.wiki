[Українська](Runtime-Helpers-4) · [Русский](RU-Runtime-Helpers-4) · [English](EN-Runtime-Helpers-4) · [Deutsch](DE-Runtime-Helpers-4) · [Français](FR-Runtime-Helpers-4) · [Italiano](IT-Runtime-Helpers-4) · [Español](ES-Runtime-Helpers-4) · [繁體中文](ZH-TW-Runtime-Helpers-4) · [日本語](JA-Runtime-Helpers-4) · [한국어](KO-Runtime-Helpers-4)

# 輔助函式 4

內部實作程式碼，不能作為獨立腳本執行。

<a id="helper-4e1b1aa3fcc543de"></a>
## `ClassicUO.CSharp.CSharpCallbacks.EventName`

執行所示呼叫及狀態更新。

**參數:** `object? value`

**來源:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:377`.

`private static string EventName(object? value)`

**結果:** `string`.

**呼叫:**

- `(Convert.ToString(value) ?? "").Trim`
- `Convert.ToString`
- `name.StartsWith`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static string EventName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        return name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name;
    }
```


<a id="helper-44b170b4329ed744"></a>
## `ClassicUO.Game.GameActions.Print`

執行所示呼叫及狀態更新。

**參數:** `world`, `entity`, `message`, `hue`, `type`, `font`, `unicode`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:527`.

`public static void Print(
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )`

**結果:** `void`.

**呼叫:** [`NormalizeLocalDisplayFont`](ZH-TW-Runtime-Helpers-D#helper-de5905c7df93a0ae).

**呼叫:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](ZH-TW-Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void Print
        (
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )
        {
            using var journalOrigin = CreateLocalPrintJournalContext();
            NormalizeLocalDisplayFont(message, ref font, ref unicode);
            DispatchPrint(world, entity, message, hue, type, font, unicode);
        }
```

<a id="helper-4571d957b849e02a"></a>
## `ClassicUO.Game.GameActions.RequestPartyLootState`

執行所示呼叫及狀態更新。

**參數:** `bool isLootable`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:601`.

`public static void RequestPartyLootState(bool isLootable)`

**結果:** `void`.

**呼叫:**

- `Socket.Send_PartyChangeLootTypeRequest`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyLootState(bool isLootable)
        {
            Socket.Send_PartyChangeLootTypeRequest(isLootable);
        }
```


<a id="helper-4b7402d2aadcd519"></a>
## `ClassicUO.Game.GameActions.UseSkill`

執行所示呼叫及狀態更新。

**參數:** `int index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:858`.

`public static void UseSkill(int index)`

**結果:** `void`.

**條件:**

- `index >= 0`

**呼叫:**

- `Socket.Send_UseSkill`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public static void UseSkill(int index)
        {
            if (index >= 0)
            {
                LastSkillIndex = index;
                Socket.Send_UseSkill(index);
            }
        }
```


<a id="helper-47521b8be5519992"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`

執行所示呼叫及狀態更新。

**參數:** `int enabled`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:628`.

`public void AlwaysRun(int enabled)`

**結果:** `void`.

**條件:**

- `ProfileManager.CurrentProfile == null`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145)
- [`ProfileManager.SaveCurrentProfile`](ZH-TW-Runtime-Helpers-9#helper-9be8ea55ee371758)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => State.AlwaysRun = enabled != 0;
```


<a id="helper-42378e27d1bdc949"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`

執行所示呼叫及狀態更新。

**參數:** `int x, int y, Func<GameObject, bool> predicate`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4495`.

`private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)`

**結果:** `bool`.

**條件:**

- `_world.Map == null`
- `predicate(tile)`

**呼叫:**

- `_world.Map.GetTile`
- `predicate`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)

        {

            if (_world.Map == null)

                return false;

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (predicate(tile))

                    return true;

            }

            return false;

        }
```


<a id="helper-4db928076a593dac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2186`.

`public void BookClearText()`

**結果:** `void`.

**條件:**

- `book == null`
- `!book.BadNewbieTryClearText()`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](ZH-TW-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTryClearText`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void BookClearText() => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookClearText: no open book."); return; }

            if (!book.BadNewbieTryClearText())

                Error("UO.BookClearText: the open book is read-only.");

        });
```


<a id="helper-49eba810446d32e3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`

執行所示呼叫及狀態更新。

**參數:** `string title, string author`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2165`.

`public void BookSetHeader(string title, string author)`

**結果:** `void`.

**條件:**

- `book == null`
- `!book.BadNewbieTrySetHeader(title, author)`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](ZH-TW-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](ZH-TW-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTrySetHeader`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void BookSetHeader(string title, string author) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetHeader: no open book."); return; }

            if (!book.BadNewbieTrySetHeader(title, author))

                Error("UO.BookSetHeader: the open book is read-only or cannot be edited.");

        });
```


<a id="helper-44335a6fff696da5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:654`.

`public int CanChangeName(int id)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```


<a id="helper-475068583e9a6c9f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`

執行所示呼叫及狀態更新。

**參數:** `int tradeNumber`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:310`.

`public int CancelTrade(int tradeNumber)`

**結果:** `int`.

**條件:**

- `gump == null`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](ZH-TW-Runtime-Helpers-5#helper-5bafb347c49475d6)
- `gump.Dispose`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int CancelTrade(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            if (gump == null) return 0;

            // The session trade owns cancellation, independently of its view.

            gump.Dispose();

            return 1;

        });
```


<a id="helper-4093f957f4a9f620"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:731`.

`public void ClearMenuHooks()`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```


<a id="helper-40ed9d7a0d4279ba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`

回傳下列表達式的值。

**參數:** `gump`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3289`.

`bool MatchesType(Gump gump)`

**結果:** `bool`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
bool MatchesType(Gump gump) => uiWindowType switch

            {

                0 => gump is PaperDollGump,

                1 => gump is StatusGumpBase,

                2 => gump is ProfileGump,

                3 => gump is ContainerGump,

                _ => false

            };
```

<a id="helper-4f3ffd1ca16b0ca3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`

執行所示呼叫及狀態更新。

**參數:** `int group, long value`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4092`.

`public string[] ConvertTileFlags(int group, long value)`

**結果:** `string[]`.

**條件:**

- `group != 1 && group != 2`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Array.Empty<string>`
- `Enum.GetValues<TileFlag>()

                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)

                .Select(flag => flag.ToString())

                .ToArray`
- `Enum.GetValues<TileFlag>()

                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)

                .Select`
- `Enum.GetValues<TileFlag>()

                .Where`
- `Enum.GetValues<TileFlag>`
- `flag.ToString`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>

        {

            if (group != 1 && group != 2) return Array.Empty<string>();

            ulong flags = unchecked((ulong)value);

            return Enum.GetValues<TileFlag>()

                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)

                .Select(flag => flag.ToString())

                .ToArray();

        });
```


<a id="helper-4522f6fec946a11c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`

執行所示呼叫及狀態更新。

**參數:** `bool enabled`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3796`.

`public void EnableMove(bool enabled)`

**結果:** `void`.

**呼叫:**

—

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```


<a id="helper-43e7c07e39ca820d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`

執行所示呼叫及狀態更新。

**參數:** `int x, int y`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3073`.

`public int FindAtCoord(int x, int y)`

**結果:** `int`.

**條件:**

- `_world.Player == null || _world.Player.IsDestroyed

                    || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue`
- `item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)`
- `!mobile.IsDestroyed && mobile.X == x && mobile.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](ZH-TW-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- [`RegisterFound`](ZH-TW-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](ZH-TW-Runtime-Helpers-B#helper-b4cf216551555e4d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int FindAtCoord(int x, int y)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                if (_world.Player == null || _world.Player.IsDestroyed

                    || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue)

                    return 0;



                foreach (Item item in _world.Items.Values)

                {

                    // Contained/equipped items store gump or equipment coordinates,

                    // which must never match a query for a world cell.

                    if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue))

                        RegisterFound(item);

                }

                foreach (Mobile mobile in _world.Mobiles.Values)

                {

                    if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue))

                        RegisterFound(mobile);

                }

                return _findItem;

            });

        }
```


<a id="helper-497af8d342ce4659"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatObjectInfo`

執行所示呼叫及狀態更新。

**參數:** `Entity entity`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1289`.

`private string FormatObjectInfo(Entity entity)`

**結果:** `string`.

**條件:**

- `_world.OPL.TryGetNameAndData(entity.Serial, out string tooltipName, out string tooltipData)`

**呼叫:**

- `entity.GetType`
- `extra.AppendLine().AppendLine`
- `extra.AppendLine`
- `extra.Append`
- `FormatAvailableScalars`
- `_world.OPL.TryGetNameAndData`
- `(tooltipData ?? string.Empty).Split`
- `line.TrimEnd`
- `_world.Items.Values.Where`
- `extra.ToString`

完整程式碼位於來源檔案，下方為精確節錄。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private string FormatObjectInfo(Entity entity)
        {
            string common = $"ObjectType={entity.GetType().Name}\n"
                + $"ID/Serial=0x{entity.Serial:X8}\n"
                + $"Graphic/Type=0x{entity.Graphic:X4} ({entity.Graphic})\n"
                + $"Hue/Colour=0x{entity.Hue:X4} ({entity.Hue})\n"
                + $"Name={entity.Name ?? string.Empty}\n"
                + $"X={entity.X} Y={entity.Y} Z={entity.Z}\n"
                + $"PriorityZ={entity.PriorityZ}\n"
                + $"Distance={entity.Distance}\n"
                + $"AllowedToDraw={entity.AllowedToDraw}\n"
                + $"AlphaHue={entity.AlphaHue}\n"
                + $"Flags={entity.Flags}";
            string details = entity switch
            {
                Item item => common
                    + $"\nHP={item.Hits}/{item.HitsMax}"
                    + $"\nQuantity/Amount={item.Amount}"
                    + $"\nContainer=0x{item.Container:X8} ({item.Container})"
                    + $"\nLayer={item.Layer}"
                    + $"\nPrice={item.Price}"
                    + $"\nDirection={item.Direction}"
                    + $"\nIsCoins={item.IsCoin}"
                    + $"\nIsMulti={item.IsMulti}"
                    + $"\nMultiGraphic=0x{item.MultiGraphic:X4}"
                    + $"\nMovable={((item.Flags & Flags.Movable) != 0)}",
                Mobile mobile => common
                    + $"\nTitle={mobile.Title ?? string.Empty}"
                    + $"\nHP={mobile.Hits}/{mobile.HitsMax}"
                    + $"\nMana={mobile.Mana}/{mobile.ManaMax}"
                    + $"\nStamina={mobile.Stamina}/{mobile.StaminaMax}"
                    + $"\nNotoriety={mobile.NotorietyFlag}"
                    + $"\nSpeedMode={mobile.SpeedMode}"
                    + $"\nRace={mobile.Race}"
                    + $"\nDirection={mobile.Direction}"
                    + $"\nIsRenamable={mobile.IsRenamable}"
                    + $"\nIsDead={mobile.IsDead}"
                    + $"\nIsHidden={mobile.IsHidden}"
                    + $"\nIsDrivingBoat={mobile.IsDrivingBoat}"
                    + $"\nIsMounted={mobile.IsMounted}",
                _ => common
            };
            var extra = new StringBuilder(details);
            extra.AppendLine().AppendLine("Map=" + _world.MapIndex);
            extra.Append(FormatAvailableScalars("Object", entity));
            if (_world.OPL.TryGetNameAndData(entity.Serial, out string tooltipName, out string tooltipData))
            {
                extra.AppendLine("Tooltip.Name=" + tooltipName);
                int index = 0;
                foreach (string line in (tooltipData ?? string.Empty).Split('\n'))
                    extra.AppendLine("Tooltip." + index++ + ".Text=" + line.TrimEnd('\r'));
            }
            else extra.AppendLine("Tooltip.Cached=False");
            int child = 0;
            foreach (Item contained in _world.Items.Values.Where(item => !item.IsDestroyed && item.Container == entity.Serial))
            {
                extra.AppendLine($"Child.{child}.Serial=0x{contained.Serial:X8}");
                extra.AppendLine($"Child.{child}.Type=0x{contained.Graphic:X4}");
                extra.AppendLine($"Child.{child}.Layer={contained.Layer}");
                extra.AppendLine($"Child.{child}.Name={contained.Name ?? string.Empty}");
                child++;
            }
            extra.AppendLine("Children.Count=" + child);
            return extra.ToString();
        }
```


<a id="helper-49a0c99032e6375c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:265`.

`public int GetDistance(int id)`

**結果:** `int`.

**呼叫:**

- [`WithEntity`](ZH-TW-Runtime-Helpers-0#helper-06e8b3836a504850)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```


<a id="helper-47e84a41a8f0c276"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetFindVertical()`

**結果:** `int`.

**呼叫:**

—

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetFindVertical() => State.FindVertical;
```


<a id="helper-4f25c3323732446c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`

執行所示呼叫及狀態更新。

**參數:** `int tradeNumber, int containerNumber`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:287`.

`public int GetTradeContainer(int tradeNumber, int containerNumber)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](ZH-TW-Runtime-Helpers-5#helper-5bafb347c49475d6)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetTradeContainer(int tradeNumber, int containerNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return containerNumber == 1 ? (int)(gump?.ID1 ?? 0)

                : containerNumber == 2 ? (int)(gump?.ID2 ?? 0)

                : 0;

        });
```


<a id="helper-4df1b57a54e32332"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:652`.

`public int GetYellowBar(int id)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```


<a id="helper-4279efbf302dcf28"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`

執行所示呼叫及狀態更新。

**參數:** `int id`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:616`.

`public int Hidden(int id)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```


<a id="helper-44f3cc04fa63cc80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`

執行所示呼叫及狀態更新。

**參數:** `int spellId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2847`.

`public int IsActiveSpell(int spellId)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ActiveSpellIcons.IsActive`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int IsActiveSpell(int spellId) => Invoke(() =>

            spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0);
```


<a id="helper-4f578f760acfda3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

執行所示呼叫及狀態更新。

**參數:** `int id, int amount, int targetContainerId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1451`.

`public int MoveItem(int id, int amount, int targetContainerId)`

**結果:** `int`.

**條件:**

- `destination == 0`
- `moved && State.GrabDelay > 0`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.FindItemByLayer`
- [`TryMoveItemRequest`](ZH-TW-Runtime-Helpers-6#helper-6b38f21c5f61455d)
- [`Wait`](ZH-TW-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int MoveItem(int id, int amount, int targetContainerId)

        {

            bool moved = Invoke(() =>

            {

                // Keep the implicit grab-bag default for bridge callers, but never

                // silently redirect an explicitly requested missing destination.

                int destination = targetContainerId;

                if (destination == 0)

                    destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0);

                if (destination == 0)

                    destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0);

                return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0);

            });

            if (moved && State.GrabDelay > 0)

            {

                Wait(State.GrabDelay);

            }

            return moved ? 1 : 0;

        }
```


<a id="helper-4c0cced5e4e97076"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`

執行所示呼叫及狀態更新。

**參數:** `int layer, int mobileId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:306`.

`public int ObjAtLayerEx(int layer, int mobileId)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- `.FindItemByLayer`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayerEx(int layer, int mobileId) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```


<a id="helper-4dd2b45d8ec7b8b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1894`.

`public void PartyDeclineInvite()`

**結果:** `void`.

**條件:**

- `_world.Party.Inviter == 0`

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_PartyDecline`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void PartyDeclineInvite() => Invoke(() =>

        {

            if (_world.Party.Inviter == 0) return;

            NetClient.Socket.Send_PartyDecline(_world.Party.Inviter);

            _world.Party.Inviter = 0;

        });
```


<a id="helper-41a6467268a37a5e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`

執行所示呼叫及狀態更新。

**參數:** `string msg`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2215`.

`public void Print(string msg)`

**結果:** `void`.

**呼叫:**

- [`PrintClientMessage`](ZH-TW-Runtime-Helpers-9#helper-96ad213a51cad3f5)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Print(string msg) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg);
```


<a id="helper-4ae64a5b7df51418"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`

執行所示呼叫及狀態更新。

**參數:** `string text`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:157`.

`private void ReportStatus(string text)`

**結果:** `void`.

**呼叫:**

- `_manager.SetStatus`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private void ReportStatus(string text) => _manager.SetStatus(text, _scriptKey);
```


<a id="helper-40bf33ad295e7cf3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`

執行所示呼叫及狀態更新。

**參數:** `int skillId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2458`.

`public int SkillBaseVal(int skillId)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SkillBaseVal(int skillId) => Invoke(() =>

        {

            int index = skillId - 1;

            return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length

                ? _world.Player.Skills[index].BaseFixed

                : 0;

        });
```


<a id="helper-46786296a80d20dd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillVal`

執行所示呼叫及狀態更新。

**參數:** `int skillId`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2451`.

`public int SkillVal(int skillId)`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int SkillVal(int skillId) => Invoke(() =>

        {

            int index = skillId - 1;

            return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length

                ? _world.Player.Skills[index].ValueFixed

                : 0;

        });
```


<a id="helper-488d2e1c9f8a315a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2195`.

`public void TextClear()`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void TextClear() => Invoke(() => _world.InfoTextWindow.Clear(_world));
```


<a id="helper-4686b5dd3eb62057"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1775`.

`public void UseSecondaryAbility()`

**結果:** `void`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UseSecondaryAbility`](ZH-TW-Runtime-Helpers-B#helper-b9fcdf6fcf0df505)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UseSecondaryAbility() => Invoke(() => GameActions.UseSecondaryAbility(_world));
```


<a id="helper-4cef1158a04f6ad1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`

執行所示呼叫及狀態更新。

**參數:** `int type, int color`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:873`.

`public int UseType(int type, int color)`

**結果:** `int`.

**條件:**

- `id != 0`

**呼叫:**

- [`FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`UseObject`](ZH-TW-Runtime-Helpers-7#helper-712e0fa86f80746d)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color)

        {

            int id = FindType(type, color, -1, State.FindDistance, true);

            if (id != 0)

                UseObject(id);

            return id;

        }
```


<a id="helper-4f492f6405e8fa07"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`

執行所示呼叫及狀態更新。

**參數:** `params string[] parameters`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3598`.

`public void WaitMenu(params string[] parameters)`

**結果:** `void`.

**條件:**

- `parameters == null`

**呼叫:**

- `_manager.AddMenuHook`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(params string[] parameters)
        {
            if (parameters == null)
                return;
            var owner = CaptureMenuHookOwner();
            Invoke(() =>
            {
                for (int i = 0; i + 1 < parameters.Length; i += 2)
                    _manager.AddMenuHook(parameters[i], parameters[i + 1], false, owner);
            });
        }
```


<a id="helper-420b99a36e4f00e2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:203`.

`public int WorldNumber`

**結果:** `int`.

**呼叫:**

- [`Invoke`](ZH-TW-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ZH-TW-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WorldNumber => Invoke(() => _world.MapIndex);
```


<a id="helper-4c86e11fb38a9bef"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.AddUserStatic`

執行所示呼叫及狀態更新。

**參數:** `int id, int graphic, int x, int y, int z, int hue, int map`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:967`.

`internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**結果:** `void`.

**條件:**

- `id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue

                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue`

**呼叫:**

- `Math.Clamp`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            var item = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
            lock (_userStaticsLock)
            {
                var tiles = _userStaticsByTile;
                if (_userStaticsById.TryGetValue(id, out var previous))
                    tiles = RemoveUserStaticFromTile(tiles, previous);

                _userStaticsById[id] = item;
                var items = tiles.TryGetValue(item.Tile, out var existing) ? existing.Add(item) : ImmutableArray.Create(item);
                Volatile.Write(ref _userStaticsByTile, tiles.SetItem(item.Tile, items));
            }
        }
```


<a id="helper-42ecb33ecbdede57"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.ClearGumpAutomation`

執行所示呼叫及狀態更新。

**參數:** `string selector = null`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieGumpAutomation.cs:75`.

`internal void ClearGumpAutomation(string selector = null)`

**結果:** `void`.

**呼叫:**

- `_gumpAutoControls.RemoveAll`
- [`MatchesProcedureSelector`](ZH-TW-Runtime-Helpers-D#helper-d42f2d802205411c)
- `_gumpAutoButtons.RemoveAll`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
internal void ClearGumpAutomation(string selector = null)

        {

            lock (_gumpAutomationLock)

            {

                _gumpAutoControls.RemoveAll(h => selector == null || MatchesProcedureSelector(selector, h.ScriptKey));

                _gumpAutoButtons.RemoveAll(h => selector == null || MatchesProcedureSelector(selector, h.ScriptKey));

            }

        }
```


<a id="helper-43cc0afe706581d3"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetScriptState`

執行所示呼叫及狀態更新。

**參數:** `int index`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3193`.

`internal int GetScriptState(int index)`

**結果:** `int`.

**呼叫:**

- [`ElementAt`](ZH-TW-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](ZH-TW-Runtime-Helpers-5#helper-5a80738326fc1656)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
internal int GetScriptState(int index)

        {

            BadNewbieRunningScript script = ElementAt(RunningScripts(), index);

            return script == null ? 0 : script.IsPaused ? 2 : 1;

        }
```


<a id="helper-48ca1c395b352c73"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.IsRunning`

執行所示呼叫及狀態更新。

**參數:** `string key`

**來源:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:2488`.

`public bool IsRunning(string key)`

**結果:** `bool`.

**呼叫:**

- [`FindProcedure`](ZH-TW-Runtime-Helpers-D#helper-d3eae68c6c4c13a8)
- `_running.TryGetValue`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public bool IsRunning(string key)

        {

            BadNewbieProcedureInfo procedure = FindProcedure(key);

            return procedure != null

                && _running.TryGetValue(procedure.Key, out BadNewbieRunningScript script)

                && !script.Cancellation.IsCancellationRequested;

        }
```


<a id="helper-457dcf1a45c0dae1"></a>
## `ClassicUO.Game.UI.Gumps.Gump.Dispose`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:54`.

`public override void Dispose()`

**結果:** `void`.

**條件:**

- `SessionState is { } state`
- `it != null && it.Opened`

**呼叫:**

- `state.Dispose`
- `World.Items.Get`
- `base.Dispose`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public override void Dispose()
        {
            if (SessionState is { } state)
            {
                state.Dispose();
                return;
            }
            Item it = World.Items.Get(LocalSerial);

            if (it != null && it.Opened)
            {
                it.Opened = false;
            }

            base.Dispose();
        }
```


<a id="helper-43a601d890170d61"></a>
## `InjectionScript.Runtime.InjectionApi.GetWord`

執行所示呼叫及狀態更新。

**參數:** `string value,int wordIndex,string delimiter`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:42`.

`private static string GetWord(string value,int wordIndex,string delimiter)`

**結果:** `string`.

**呼叫:**

- [`SplitWords`](ZH-TW-Runtime-Helpers-6#helper-64929a41121b2aea)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```


<a id="helper-4166d51365284e2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

執行所示呼叫及狀態更新。

**參數:** `int color, string msg`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5589`.

`public void CharPrint(int color, string msg)`

**結果:** `void`.

**呼叫:**

- [`CharPrint`](ZH-TW-Runtime-Helpers-2#helper-23b284b581d4eff4) ([2](ZH-TW-Runtime-Helpers-4#helper-4166d51365284e2d) · [3](ZH-TW-Runtime-Helpers-C#helper-c6b2d2eeab816add) · [4](ZH-TW-Runtime-Helpers-E#helper-e6466a2cd818449b))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```


<a id="helper-49dc839cfccb5dba"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue name`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4132`.

`public void Click(InjectionValue name)`

**結果:** `void`.

**呼叫:**

- [`ObjectChecked`](ZH-TW-Runtime-Helpers-E#helper-e3fd377b33eb7902)
- [`Click`](ZH-TW-Runtime-Helpers-4#helper-49dc839cfccb5dba) ([2](ZH-TW-Runtime-Helpers-C#helper-c3c0e744ec0ddecc))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```


<a id="helper-4dcd733ce7a28781"></a>
## `InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue[] values, List<int> buttons, int depth = 0`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3276`.

`private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)`

**結果:** `void`.

**條件:**

- `depth > 32`
- `value.Kind == InjectionValueKind.Array`
- `value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(','))`
- `buttons.Count > 256`

**呼叫:**

- [`CollectGumpButtons`](ZH-TW-Runtime-Helpers-4#helper-4dcd733ce7a28781)
- `value.String.Contains`
- `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`
- `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`
- `value.String.Split`
- `part.Trim`
- `buttons.Add`
- `NumberConversions.ToInt`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)

        {

            if (depth > 32) throw new NativeSubrutineException("UO.WaitGump button arrays are nested too deeply.");

            foreach (InjectionValue value in values)

            {

                if (value.Kind == InjectionValueKind.Array) CollectGumpButtons(value.Array, buttons, depth + 1);

                else if (value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(',')))

                    CollectGumpButtons(value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray(), buttons, depth + 1);

                else buttons.Add(NumberConversions.ToInt(value));

                if (buttons.Count > 256) throw new NativeSubrutineException("UO.WaitGump accepts at most 256 buttons.");

            }

        }
```


<a id="helper-41e73c232bfdd3f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ContainerOf`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue name`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3839`.

`public string ContainerOf(InjectionValue name)`

**結果:** `string`.

**條件:**

- `TryGetObject(name, out int id)`
- `containerId < 0`

**呼叫:**

- [`TryGetObject`](ZH-TW-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](ZH-TW-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`bridge.ContainerOf`](ZH-TW-Runtime-Helpers-6#helper-63d13feedcdef39f)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```


<a id="helper-465000504b0a8abf"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1865`.

**結果:** `new InjectionValue(liveText)`; `new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`.

**條件:** `!string.IsNullOrEmpty(liveText)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](ZH-TW-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<a id="helper-48e2e9ffdaced83c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2083`.

**結果:** `new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](ZH-TW-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<a id="helper-496cd933fe013ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1461`.

**結果:** `new InjectionValue(bridge.FindQuantity())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](ZH-TW-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<a id="helper-4b08700f5a626ef4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1618`.

**結果:** `new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](ZH-TW-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-423bfec096c42647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1961`.

**結果:** `new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ZH-TW-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ZH-TW-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ZH-TW-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<a id="helper-41bd3a14bc8cc243"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1657`.

**結果:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](ZH-TW-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<a id="helper-413947896508f798"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1661`.

**結果:** `new InjectionValue(bridge.GetStatLockState(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](ZH-TW-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<a id="helper-4d5a2ca7814a1250"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1504`.

`new []`

**結果:** `[]`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](ZH-TW-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<a id="helper-4f826a5e374c9f15"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1756`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](ZH-TW-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<a id="helper-4f9734a5644faf2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1325`.

**結果:** `new InjectionValue(bridge.IsNpc(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](ZH-TW-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<a id="helper-4229dc78479af25d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1374`.

**結果:** `new InjectionValue(bridge.LastStatus)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](ZH-TW-Runtime-Helpers-3#helper-39519c232bd67abc): [`bridge.LastStatus`](ZH-TW-Runtime-Helpers-3#helper-39519c232bd67abc).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<a id="helper-4af8e6f6754d7046"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1630`.

**結果:** `new InjectionValue(bridge.CanChangeName(Arg(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](ZH-TW-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<a id="helper-4bd96a4eb4b62879"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1702`.

**結果:** `new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](ZH-TW-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(7)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<a id="helper-4716b8fce85d4337"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1583`.

**結果:** `new InjectionValue(bridge.Race)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](ZH-TW-Runtime-Helpers-7#helper-7b5a3501085f9747): [`bridge.Race`](ZH-TW-Runtime-Helpers-7#helper-7b5a3501085f9747).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<a id="helper-4fdf839bc9bfac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1849`.

`(removed) RemoveUserStatic(id)`

**結果:** `(removed)`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](ZH-TW-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "removeuserstatic":

                {

                    int id = Arg(0);

                    bool removed = state.UserStatics.Remove(id);

                    if (removed) bridge.RemoveUserStatic(id);

                    return new InjectionValue(removed ? 1 : 0);

                }
```

<a id="helper-4a108fd7c54cfdd3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1664`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](ZH-TW-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-4467855f6896290e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2066`.

**結果:** `InjectionValue.Unit`.

**條件:** `string.IsNullOrWhiteSpace(Text(1))`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](ZH-TW-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "seteventproc":

                {

                    if (string.IsNullOrWhiteSpace(Text(1)))

                        SetEvent(arguments[0], InjectionValue.False);

                    else

                        SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1]);

                    return InjectionValue.Unit;

                }
```

<a id="helper-47b70857e0a94d46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1758`.

**結果:** `InjectionValue.Unit`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](ZH-TW-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<a id="helper-4b1bdd32ce5382e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1633`.

**結果:** `new InjectionValue(bridge.UseVirtue(Text(0)))`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](ZH-TW-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ZH-TW-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<a id="helper-44f2ee4f5c0a76b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3026`.

**條件:** `arguments.Length == 0`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](ZH-TW-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](ZH-TW-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](ZH-TW-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ZH-TW-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a id="helper-42b888ecdbe82df7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3218`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](ZH-TW-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<a id="helper-4d33b58c3cd2975f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3052`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](ZH-TW-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<a id="helper-42d2b3d13c72f52c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

此分支僅處理指定的命令名稱。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3222`.

**條件:** `arguments.Length > 0`.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](ZH-TW-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ZH-TW-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](ZH-TW-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a id="helper-4fd7b8a00bff2d01"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindAnyType`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue distanceValue, InjectionValue typeMask`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5294`.

`private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)`

**結果:** `int`.

**條件:**

- `types.Count == 0`

**呼叫:**

- [`ResolveCompactDistance`](ZH-TW-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`ParseTypeMask`](ZH-TW-Runtime-Helpers-F#helper-fa5b876104294249)
- [`bridge.GetIgnoreList`](ZH-TW-Runtime-Helpers-F#helper-f63415c959555d7e)
- `state.IgnoreTypeLists.FilterFor`
- `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id)

                .FirstOrDefault`
- `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy`
- `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy`
- `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where`
- `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where`
- `bridge.GetMobiles()

                .Where`
- `bridge.GetMobiles`
- `ignored.Contains`
- `MatchesIgnoredType`
- `bridge.GetDistance`
- `types.Contains`
- `bridge.GetGraphics`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)

        {

            int distance = ResolveCompactDistance(distanceValue);

            HashSet<int> types = ParseTypeMask(typeMask);

            if (types.Count == 0)

                return 0;

            var ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            return bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id)

                .FirstOrDefault();

        }
```


<a id="helper-49efc3e18f25c476"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5430`.

`public int FindCount()`

**結果:** `int`.

**呼叫:**

- [`bridge.FindCount`](ZH-TW-Runtime-Helpers-7#helper-79059a23d493a690)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```


<a id="helper-4c39f6d71e8788ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

執行所示呼叫及狀態更新。

**參數:** `int type, int color, int containerId, int range, bool recursive`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4837`.

`public string FindType(int type, int color, int containerId, int range, bool recursive)`

**結果:** `string`.

**條件:**

- `result == 0`

**呼叫:**

- [`bridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId, int range, bool recursive)

        {

            var result = bridge.FindType(type, color, containerId, range, recursive);

            if (result == 0)

                return string.Empty;



            return NumberConversions.ToHex(result);

        }
```


<a id="helper-49b7f200a40f5edb"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetColor`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3835`.

`public string GetColor(InjectionValue id)`

**結果:** `string`.

**呼叫:**

- [`NumberConversions.ToHex`](ZH-TW-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](ZH-TW-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`bridge.GetColor`](ZH-TW-Runtime-Helpers-1#helper-1ed7aa08d9d714bb)
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```


<a id="helper-46bac35298d35e8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id1, InjectionValue x2, InjectionValue y2`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3798`.

`public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)`

**結果:** `int`.

**呼叫:**

- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))
- [`bridge.GetX`](ZH-TW-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](ZH-TW-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`GetDistance`](ZH-TW-Runtime-Helpers-0#helper-04a2b27154ce40ba) ([2](ZH-TW-Runtime-Helpers-2#helper-2a64e54479f50ccb) · [3](ZH-TW-Runtime-Helpers-4#helper-46bac35298d35e8b) · [4](ZH-TW-Runtime-Helpers-8#helper-8ed60f2ac11541bb) · [5](ZH-TW-Runtime-Helpers-A#helper-a277787ed3cf56a0))
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)

        {

            var obj1 = GetObject(id1);

            int x1 = bridge.GetX(obj1);

            int y1 = bridge.GetY(obj1);



            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));

        }
```


<a id="helper-40b8dec6b6ee1ad5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

執行所示呼叫及狀態更新。

**參數:** `int gumpId, string identifier`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3460`.

`public InjectionValue GetGump(int gumpId, string identifier)`

**結果:** `InjectionValue`.

**呼叫:**

- [`GetGump`](ZH-TW-Runtime-Helpers-4#helper-40b8dec6b6ee1ad5) ([2](ZH-TW-Runtime-Helpers-7#helper-7472c7736b7b8a35) · [3](ZH-TW-Runtime-Helpers-8#helper-8899db8da108f8f7) · [4](ZH-TW-Runtime-Helpers-9#helper-99db0597cb789c7d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```


<a id="helper-44f0788249c91f56"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLocked`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3998`.

`public int GetLocked(InjectionValue id)`

**結果:** `int`.

**呼叫:**

- [`bridge.GetLocked`](ZH-TW-Runtime-Helpers-7#helper-7a1aaaf8940159a3)
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```


<a id="helper-46d993294172dfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6457`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)`

**結果:** `InjectionValue`.

**條件:**

- `tileIndex < 0 || tileIndex >= statics.Length / 3`

**呼叫:**

- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetStaticTiles`](ZH-TW-Runtime-Helpers-D#helper-dd71c8c75041b3cd)
- `Array.Empty<int>`
- `Array.Empty<InjectionValue>`
- [`BuildWorldTileRecord`](ZH-TW-Runtime-Helpers-3#helper-326cd9f5f9963fb3)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```


<a id="helper-4c708c8122e53c45"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWorldCell`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue x, InjectionValue y`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6434`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)`

**結果:** `InjectionValue`.

**呼叫:**

- [`GetWorldCell`](ZH-TW-Runtime-Helpers-4#helper-4c708c8122e53c45) ([2](ZH-TW-Runtime-Helpers-9#helper-978e46889e86680e))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```


<a id="helper-40017d6d528c3ba6"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

執行所示呼叫及狀態更新。

**參數:** `int key, int count, int delay`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5530`.

`public void KeyPress(int key, int count, int delay)`

**結果:** `void`.

**呼叫:**

- [`bridge.KeyPress`](ZH-TW-Runtime-Helpers-F#helper-f2bbd82ff5829c85)
- [`bridge.Wait`](ZH-TW-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```


<a id="helper-401e20bd202fb9a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastGump`

執行所示呼叫及狀態更新。

**參數:** `string identifier`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3456`.

`public InjectionValue LastGump(string identifier)`

**結果:** `InjectionValue`.

**呼叫:**

- [`LastGump`](ZH-TW-Runtime-Helpers-4#helper-401e20bd202fb9a7) ([2](ZH-TW-Runtime-Helpers-7#helper-7961ca739090ec56))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```


<a id="helper-401eee3cd0f92b94"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id, InjectionValue amount`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4689`.

`public int MoveItem(InjectionValue id, InjectionValue amount)`

**結果:** `int`.

**呼叫:**

- [`CompactMoveItem`](ZH-TW-Runtime-Helpers-5#helper-5dc3c3d9f535fb63)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```


<a id="helper-420f7647ab5de84e"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id, InjectionValue timeout`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4147`.

`public void OpenContainer(InjectionValue id, InjectionValue timeout)`

**結果:** `void`.

**呼叫:**

- [`bridge.OpenContainer`](ZH-TW-Runtime-Helpers-8#helper-84a5017954c13902)
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```


<a id="helper-49017d38d65f4f75"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

執行所示呼叫及狀態更新。

**參數:** `int key, int count`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5526`.

`public void Press(int key, int count)`

**結果:** `void`.

**呼叫:**

- [`KeyPress`](ZH-TW-Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](ZH-TW-Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](ZH-TW-Runtime-Helpers-E#helper-e08ad21e0d20a63d))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```


<a id="helper-4c2c34ebac4ab5a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue msg`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5578`.

`public void Print(InjectionValue msg)`

**結果:** `void`.

**呼叫:**

- [`bridge.Print`](ZH-TW-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833))
- `msg.ToString`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```


<a id="helper-4c8b1074e87c7147"></a>
## `InjectionScript.Runtime.InjectionApiUO.ServerPrint`

執行所示呼叫及狀態更新。

**參數:** `string message`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5575`.

`public void ServerPrint(string message)`

**結果:** `void`.

**呼叫:**

- [`bridge.ServerPrint`](ZH-TW-Runtime-Helpers-A#helper-a346bde8beea23df)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```


<a id="helper-4024f7cce074d2cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

執行所示呼叫及狀態更新。

**參數:** `string name, int value`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3753`.

`public void Set(string name, int value)`

**結果:** `void`.

**條件:**

- `name.Equals("finddistance", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase)`

**呼叫:**

- `name.Equals`
- [`bridge.SetFindDistance`](ZH-TW-Runtime-Helpers-9#helper-9e86f2c1751a8fb7)
- [`bridge.SetGrabDelay`](ZH-TW-Runtime-Helpers-9#helper-99c1232bc8992938)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```


<a id="helper-4a1554e8782dbe71"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`

執行所示呼叫及狀態更新。

**參數:** `int index, string identifier, int id, string value`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2667`.

`private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)`

**結果:** `InjectionValue`.

**呼叫:**

- `access.SetGumpValueAtIndex`
- [`bridge.TrySetGumpValue`](ZH-TW-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)

            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)

                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```


<a id="helper-4dc7a96757270342"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetMulPath`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue pathValue`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6588`.

`public void SetMulPath(InjectionValue pathValue)`

**結果:** `void`.

**呼叫:**

- `pathValue.ToString`

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```


<a id="helper-41d6f60b1ca1b7a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksDead`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3598`.

`public int TicksDead()`

**結果:** `int`.

**條件:**

- `bridge.Dead() != 0 && ticksDead == 0`

**呼叫:**

- [`bridge.Dead`](ZH-TW-Runtime-Helpers-C#helper-c9210c4308db32c5)
- [`Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TicksDead()

        {

            if (bridge.Dead() != 0 && ticksDead == 0)

                ticksDead = Timer();

            return ticksDead;

        }
```


<a id="helper-4e892098d58c7d3b"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCount`

執行所示呼叫及狀態更新。

**參數:** `沒有參數。`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3513`.

`public int TradeCount()`

**結果:** `int`.

**呼叫:**

- [`bridge.TradeCount`](ZH-TW-Runtime-Helpers-0#helper-097b3d17d421b097)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```


<a id="helper-4b34b4cd7f79f627"></a>
## `InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue skillNameOrObjectId`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5808`.

`private void TriggerWaitAction(InjectionValue skillNameOrObjectId)`

**結果:** `void`.

**條件:**

- `skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0`
- `skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon`
- `skillNameOrObjectId.Kind == InjectionValueKind.String`
- `value.Length == 0 || value == "0"`

**呼叫:**

- `Math.Abs`
- `.Trim`
- [`ConvertSkillName`](ZH-TW-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- [`UseSkillCore`](ZH-TW-Runtime-Helpers-F#helper-fdd3c128357cc5f2)
- [`TryGetObject`](ZH-TW-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](ZH-TW-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`UseObject`](ZH-TW-Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](ZH-TW-Runtime-Helpers-9#helper-90cb4c05306cf655))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private void TriggerWaitAction(InjectionValue skillNameOrObjectId)

        {

            if (skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0)

                return;

            if (skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon)

                return;



            if (skillNameOrObjectId.Kind == InjectionValueKind.String)

            {

                string value = skillNameOrObjectId.String?.Trim() ?? string.Empty;

                if (value.Length == 0 || value == "0")

                    return;



                // The native API accepts either a skill name or an object ID in this slot.

                // Prefer a real skill name; otherwise resolve aliases/hex/serial values as objects.

                if (ConvertSkillName(value).HasValue)

                {

                    UseSkillCore(value);

                    return;

                }

            }



            if (TryGetObject(skillNameOrObjectId, out int objectId) && objectId > 0)

                UseObject(objectId);

        }
```


<a id="helper-49cbd857b7f6fb4b"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetDress`

執行所示呼叫及狀態更新。

**參數:** `string name`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5853`.

`public void UnsetDress(string name)`

**結果:** `void`.

**呼叫:**

- `dressSets.Remove`
- [`SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```


<a id="helper-44a32e59a82edc3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

執行所示呼叫及狀態更新。

**參數:** `int abilityId`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6144`.

`public int UseAbility(int abilityId)`

**結果:** `int`.

**呼叫:**

- [`bridge.UseAbility`](ZH-TW-Runtime-Helpers-6#helper-64cbbf3b72112897)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```


<a id="helper-488264956963e523"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue skillName, InjectionValue target`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6025`.

`public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)`

**結果:** `int`.

**條件:**

- `!skillId.HasValue`
- `targetSerial <= 0`
- `accepted == 0`

**呼叫:**

- [`ConvertSkillName`](ZH-TW-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- `skillName.ToString`
- [`SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`GetObject`](ZH-TW-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ZH-TW-Runtime-Helpers-9#helper-93966f714d89546d))
- [`WaitTargetObject`](ZH-TW-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](ZH-TW-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](ZH-TW-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](ZH-TW-Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`bridge.UseSkill`](ZH-TW-Runtime-Helpers-D#helper-de012349ac43ec5f)
- [`bridge.CancelTarget`](ZH-TW-Runtime-Helpers-9#helper-9022a5fcc749b807)
- [`Timer`](ZH-TW-Runtime-Helpers-D#helper-da88028ce0608a94)

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)

        {

            int? skillId = ConvertSkillName(skillName.ToString());

            if (!skillId.HasValue)

            {

                SystemMessage("Unknown action skill name");

                return 0;

            }



            int targetSerial = GetObject(target);

            if (targetSerial <= 0)

            {

                SystemMessage("UO.UseSkill: invalid target.");

                return 0;

            }



            // Target must be trapped before the skill packet/request is emitted.

            WaitTargetObject(targetSerial);

            int accepted = bridge.UseSkill(skillId.Value);

            if (accepted == 0)

            {

                bridge.CancelTarget();

                return 0;

            }

            ticksSkill = Timer();

            return 1;

        }
```


<a id="helper-4664712bde2ea54b"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

執行所示呼叫及狀態更新。

**參數:** `string type, int color`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4189`.

`public int UseType(string type, int color)`

**結果:** `int`.

**呼叫:**

- [`UseType`](ZH-TW-Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](ZH-TW-Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](ZH-TW-Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](ZH-TW-Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](ZH-TW-Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](ZH-TW-Runtime-Helpers-F#helper-f2568455b9f36ecf))
- [`ResolveType`](ZH-TW-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ZH-TW-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```


<a id="helper-4765b1a464e17a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue id, InjectionValue type`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4457`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type)`

**結果:** `void`.

**呼叫:**

- [`WaitTargetObjectType`](ZH-TW-Runtime-Helpers-4#helper-4765b1a464e17a90) ([2](ZH-TW-Runtime-Helpers-8#helper-8cc3fe90ea182ad3))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```


<a id="helper-4cb2d937f897bccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

執行所示呼叫及狀態更新。

**參數:** `int type, int color`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4432`.

`public void WaitTargetType(int type, int color)`

**結果:** `void`.

**條件:**

- `item <= 0`

**呼叫:**

- [`bridge.FindType`](ZH-TW-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`SystemMessage`](ZH-TW-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.CancelNextTarget`](ZH-TW-Runtime-Helpers-1#helper-144c9f8a441eb698)
- [`bridge.WaitTargetObject`](ZH-TW-Runtime-Helpers-8#helper-8632242dbf20d835) ([2](ZH-TW-Runtime-Helpers-F#helper-f8090edc466b00b8))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetType(int type, int color)

        {

            var item = bridge.FindType(type, color, bridge.Backpack, -1, true);

            if (item <= 0)

            {

                SystemMessage("No item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```


<a id="helper-4e33d14c3de6e531"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

執行所示呼叫及狀態更新。

**參數:** `InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3536`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu)`

**結果:** `int`.

**呼叫:**

- [`WaitingForMenu`](ZH-TW-Runtime-Helpers-1#helper-1d8ff5e268bceb82) ([2](ZH-TW-Runtime-Helpers-1#helper-16bd62baa91c74d2) · [3](ZH-TW-Runtime-Helpers-4#helper-4e33d14c3de6e531) · [4](ZH-TW-Runtime-Helpers-6#helper-60bebe6b17e89fb4) · [5](ZH-TW-Runtime-Helpers-C#helper-c266c0e309441c25))

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```


<a id="helper-4dcc541a5551130a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:818`.

`values`

**結果:** `values`.

**呼叫:** [`AddUserStatic`](ZH-TW-Runtime-Helpers-2#helper-2a732a826c4f3400), [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](ZH-TW-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<a id="helper-40c20bfd791b7655"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:38`.

`args`

**結果:** `args`.

**結果:** `new InjectionValue(ClearClassMask(ReadClassName(args[0])))`.

**呼叫:** [`ClearClassMask`](ZH-TW-Runtime-Helpers-0#helper-05e4c63b67c51d20), [`ReadClassName`](ZH-TW-Runtime-Helpers-F#helper-f745a2499208f808).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](ZH-TW-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](ZH-TW-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<a id="helper-4bfb8e5a4900a6cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:423`.

`values`

**結果:** `values`.

**結果:** `CompactFindTypeExtended(values)`.

**呼叫:** [`CompactFindTypeExtended`](ZH-TW-Runtime-Helpers-0#helper-0b7f8cba9a736891).

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](ZH-TW-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a id="helper-431cdec450491481"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`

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

<a id="helper-417c2f66cdb83cef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`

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

<a id="helper-4dfec3eef4a41a42"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`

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

<a id="helper-4d4178d005117dde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1124`.

**結果:** `bridge.PoisonResistance`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](ZH-TW-Runtime-Helpers-C#helper-c53f0f7e6b12691c): [`bridge.PoisonResistance`](ZH-TW-Runtime-Helpers-C#helper-c53f0f7e6b12691c).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-4469d9c3922925cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1140`.

`serial`

**結果:** `serial`.

**結果:** `bridge.Hidden(serial)`.

**呼叫:** [`bridge.Hidden`](ZH-TW-Runtime-Helpers-4#helper-4279efbf302dcf28).

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](ZH-TW-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-48cbd977f7ddfd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:757`.

`values`

**結果:** `values`.

**結果:** ``.

**呼叫:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ZH-TW-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-459ab911d199795e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`

呼叫時執行已儲存的處理函式 delegate。註冊方法在建立 API 時建立此 delegate。

**參數:** 沒有參數。

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1134`.

**結果:** `bridge.GetZ(bridge.Self)`.

**呼叫:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ZH-TW-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ZH-TW-Runtime-Helpers-F#helper-f02aef613d7d9541).

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

<a id="helper-4f59834924636595"></a>
## `InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`

執行所示呼叫及狀態更新。

**參數:** `string command, string[] args`

**來源:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:201`.

`private bool TryHandleLegacyConsoleCommand(string command, string[] args)`

**結果:** `bool`.

**條件:**

- `args.Length > 1`
- `args.Length != 0`
- `args.Length < 1 || args.Length > 2`
- `args.Length > 0`

**呼叫:**

- `command.ToLowerInvariant`
- `Api.UO.UseSkillAtTarget`
- `Api.UO.UseSkill`
- `Api.UO.MoveItem`
- `Api.UO.GetX`
- `Api.UO.GetY`
- `Api.UO.GetZ`
- `Api.UO.SetReceivingContainer`
- `Api.UO.UnsetReceivingContainer`
- [`bridge.RequestInteractiveGrabTarget`](ZH-TW-Runtime-Helpers-9#helper-94efdc1846dbdcf6)
- `Api.UO.Grab`
- [`NumberConversions.ToInt`](ZH-TW-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ZH-TW-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.TargetLast`](ZH-TW-Runtime-Helpers-E#helper-eda7eea71c434f7f)
- [`bridge.AttackLast`](ZH-TW-Runtime-Helpers-3#helper-3762872d9bf17b0c)
- `args[0].Equals`
- `Api.UO.UnsetArm`
- `Api.UO.UnsetDress`
- `Api.UO.Unequip`
- [`bridge.Print`](ZH-TW-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](ZH-TW-Runtime-Helpers-C#helper-c717484eee38f833))
- `Api.UO.GetProfile`
- `Api.UO.UseFromGround`
- [`ToConsoleValue`](ZH-TW-Runtime-Helpers-C#helper-c19541b157b986d7)

完整程式碼位於來源檔案，下方為精確節錄。

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
private bool TryHandleLegacyConsoleCommand(string command, string[] args)
        {
            string name = command.ToLowerInvariant();
            // Reject extra arguments before side effects. These legacy handlers
            // otherwise read only their first argument and silently discard the rest.
            switch (name)
            {
                case "poison": case "drophere": case "setcatchbag":
                case "unsetarm": case "unsetdress": case "reqprofile":
                    if (args.Length > 1)
                        throw new NativeSubrutineException($"Usage: {command} [value]");
                    break;
                case "unsetcatchbag": case "removehat": case "removering":
                case "removeearrings": case "removeneckless": case "version":
                case "help":
                    if (args.Length != 0)
                        throw new NativeSubrutineException($"Usage: {command}");
                    break;
                case "usefromground":
                    if (args.Length < 1 || args.Length > 2)
                        throw new NativeSubrutineException("Usage: usefromground type [color]");
                    break;
            }
            switch (name)
            {
                case "poison":
                    if (args.Length > 0)
                        Api.UO.UseSkillAtTarget(new InjectionValue("Poisoning"), new InjectionValue(args[0]));
                    else
                        Api.UO.UseSkill("Poisoning");
                    return true;
                case "drophere":
                {
                    InjectionValue item = new InjectionValue(args.Length > 0 ? args[0] : "lastobject");
                    Api.UO.MoveItem(item, new InjectionValue(0), new InjectionValue("ground"),
                        new InjectionValue(Api.UO.GetX()), new InjectionValue(Api.UO.GetY()), new InjectionValue(Api.UO.GetZ()));
                    return true;
                }
                case "setcatchbag":
                    Api.UO.SetReceivingContainer(args.Length > 0 ? args[0] : "lastobject");
                    return true;
                case "unsetcatchbag":
                    Api.UO.UnsetReceivingContainer();
                    return true;
                case "grab":
                    if (args.Length == 0)
                    {
                        if (bridge.RequestInteractiveGrabTarget() == 0)
                            throw new NativeSubrutineException("grab without an object is available only as an interactive game-window command.");
                    }
                    else if (args.Length == 1)
                    {
                        Api.UO.Grab(1, args[0]);
                    }
                    else if (args.Length == 2)
                    {
                        Api.UO.Grab(NumberConversions.ToInt(args[0]), args[1]);
                    }
                    else if (args.Length == 3)
                    {
                        Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]));
                    }
                    else if (args.Length == 4)
                    {
                        Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]), new InjectionValue(args[3]));
                    }
                    else
                    {
                        throw new NativeSubrutineException("Usage: grab [object] or grab amount object [container [timeout]]");
                    }
                    return true;
                case "lasttarget":
                    if (args.Length != 0)
                        throw new NativeSubrutineException("Usage: lasttarget");
                    bridge.TargetLast();
                    return true;
                case "attacklast":
                    if (args.Length != 0)
                        throw new NativeSubrutineException("Usage: attacklast");
                    bridge.AttackLast();
                    return true;
                case "attack" when args.Length == 1
                    && args[0].Equals("last", StringComparison.OrdinalIgnoreCase):
                    bridge.AttackLast();
                    return true;
                case "unsetarm":
                    Api.UO.UnsetArm(args.Length > 0 ? args[0] : "default");
                    return true;
                case "unsetdress":
                    Api.UO.UnsetDress(args.Length > 0 ? args[0] : "default");
                    return true;
                case "removehat":
                    Api.UO.Unequip("Hat");
                    return true;
                case "removering":
                    Api.UO.Unequip("Ring");
                    return true;
                case "removeearrings":
                    Api.UO.Unequip("Ear");
                    return true;
                case "removeneckless":
                    Api.UO.Unequip("Neck");
                    return true;
                case "reqprofile":
                    bridge.Print(Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget")));
                    return true;
                case "usefromground":
                    if (args.Length == 0)
                        throw new NativeSubrutineException("Usage: usefromground type [color]");
                    if (args.Length > 1)
                        Api.UO.UseFromGround(ToConsoleValue(args[0]), ToConsoleValue(args[1]));
                    else
                        Api.UO.UseFromGround(ToConsoleValue(args[0]));
                    return true;
                case "version":
                    bridge.Print("ClassicUO — BadNewbie & C# Scripts IDE");
                    return true;
                case "help":
                    bridge.Print("Native UO commands are available through UO.Exec and UO.*. Use C# scripts in Autoload.");
                    return true;
case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    return false;
            }
        }
```
