[Українська](Runtime-Helpers-4) · [Русский](RU-Runtime-Helpers-4) · [English](EN-Runtime-Helpers-4) · [Deutsch](DE-Runtime-Helpers-4) · [Français](FR-Runtime-Helpers-4) · [Italiano](IT-Runtime-Helpers-4) · [Español](ES-Runtime-Helpers-4) · [繁體中文](ZH-TW-Runtime-Helpers-4) · [日本語](JA-Runtime-Helpers-4) · [한국어](KO-Runtime-Helpers-4)

# Допоміжні функції 4

Внутрішній код реалізації, не самостійний скрипт.

<a id="helper-4e1b1aa3fcc543de"></a>
## `ClassicUO.CSharp.CSharpCallbacks.EventName`

Виконує показані виклики та оновлення стану.

**Параметри:** `object? value`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:377`.

`private static string EventName(object? value)`

**Результат:** `string`.

**Виклики:**

- `(Convert.ToString(value) ?? "").Trim`
- `Convert.ToString`
- `name.StartsWith`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string EventName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        return name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name;
    }
```


<a id="helper-44b170b4329ed744"></a>
## `ClassicUO.Game.GameActions.Print`

Виконує показані виклики та оновлення стану.

**Параметри:** `world`, `entity`, `message`, `hue`, `type`, `font`, `unicode`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:527`.

`public static void Print(
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )`

**Результат:** `void`.

**Виклики:** [`NormalizeLocalDisplayFont`](Runtime-Helpers-D#helper-de5905c7df93a0ae).

**Виклики:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `bool isLootable`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:601`.

`public static void RequestPartyLootState(bool isLootable)`

**Результат:** `void`.

**Виклики:**

- `Socket.Send_PartyChangeLootTypeRequest`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyLootState(bool isLootable)
        {
            Socket.Send_PartyChangeLootTypeRequest(isLootable);
        }
```


<a id="helper-4b7402d2aadcd519"></a>
## `ClassicUO.Game.GameActions.UseSkill`

Виконує показані виклики та оновлення стану.

**Параметри:** `int index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:858`.

`public static void UseSkill(int index)`

**Результат:** `void`.

**Умови:**

- `index >= 0`

**Виклики:**

- `Socket.Send_UseSkill`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int enabled`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:628`.

`public void AlwaysRun(int enabled)`

**Результат:** `void`.

**Умови:**

- `ProfileManager.CurrentProfile == null`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](Runtime-Helpers-7#helper-7643275ba2824145)
- [`ProfileManager.SaveCurrentProfile`](Runtime-Helpers-9#helper-9be8ea55ee371758)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => State.AlwaysRun = enabled != 0;
```


<a id="helper-42378e27d1bdc949"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`

Виконує показані виклики та оновлення стану.

**Параметри:** `int x, int y, Func<GameObject, bool> predicate`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4495`.

`private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)`

**Результат:** `bool`.

**Умови:**

- `_world.Map == null`
- `predicate(tile)`

**Виклики:**

- `_world.Map.GetTile`
- `predicate`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2186`.

`public void BookClearText()`

**Результат:** `void`.

**Умови:**

- `book == null`
- `!book.BadNewbieTryClearText()`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTryClearText`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string title, string author`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2165`.

`public void BookSetHeader(string title, string author)`

**Результат:** `void`.

**Умови:**

- `book == null`
- `!book.BadNewbieTrySetHeader(title, author)`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTrySetHeader`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:654`.

`public int CanChangeName(int id)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```


<a id="helper-475068583e9a6c9f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`

Виконує показані виклики та оновлення стану.

**Параметри:** `int tradeNumber`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:310`.

`public int CancelTrade(int tradeNumber)`

**Результат:** `int`.

**Умови:**

- `gump == null`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](Runtime-Helpers-5#helper-5bafb347c49475d6)
- `gump.Dispose`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:731`.

`public void ClearMenuHooks()`

**Результат:** `void`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```


<a id="helper-40ed9d7a0d4279ba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`

Повертає значення виразу нижче.

**Параметри:** `gump`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3289`.

`bool MatchesType(Gump gump)`

**Результат:** `bool`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int group, long value`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4092`.

`public string[] ConvertTileFlags(int group, long value)`

**Результат:** `string[]`.

**Умови:**

- `group != 1 && group != 2`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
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

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `bool enabled`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3796`.

`public void EnableMove(bool enabled)`

**Результат:** `void`.

**Виклики:**

—

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```


<a id="helper-43e7c07e39ca820d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`

Виконує показані виклики та оновлення стану.

**Параметри:** `int x, int y`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3073`.

`public int FindAtCoord(int x, int y)`

**Результат:** `int`.

**Умови:**

- `_world.Player == null || _world.Player.IsDestroyed

                    || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue`
- `item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)`
- `!mobile.IsDestroyed && mobile.X == x && mobile.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- [`RegisterFound`](Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](Runtime-Helpers-B#helper-b4cf216551555e4d))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Entity entity`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1289`.

`private string FormatObjectInfo(Entity entity)`

**Результат:** `string`.

**Умови:**

- `_world.OPL.TryGetNameAndData(entity.Serial, out string tooltipName, out string tooltipData)`

**Виклики:**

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

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:265`.

`public int GetDistance(int id)`

**Результат:** `int`.

**Виклики:**

- [`WithEntity`](Runtime-Helpers-0#helper-06e8b3836a504850)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```


<a id="helper-47e84a41a8f0c276"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetFindVertical()`

**Результат:** `int`.

**Виклики:**

—

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFindVertical() => State.FindVertical;
```


<a id="helper-4f25c3323732446c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`

Виконує показані виклики та оновлення стану.

**Параметри:** `int tradeNumber, int containerNumber`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:287`.

`public int GetTradeContainer(int tradeNumber, int containerNumber)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](Runtime-Helpers-5#helper-5bafb347c49475d6)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:652`.

`public int GetYellowBar(int id)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```


<a id="helper-4279efbf302dcf28"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:616`.

`public int Hidden(int id)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```


<a id="helper-44f3cc04fa63cc80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`

Виконує показані виклики та оновлення стану.

**Параметри:** `int spellId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2847`.

`public int IsActiveSpell(int spellId)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ActiveSpellIcons.IsActive`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsActiveSpell(int spellId) => Invoke(() =>

            spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0);
```


<a id="helper-4f578f760acfda3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id, int amount, int targetContainerId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1451`.

`public int MoveItem(int id, int amount, int targetContainerId)`

**Результат:** `int`.

**Умови:**

- `destination == 0`
- `moved && State.GrabDelay > 0`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.FindItemByLayer`
- [`TryMoveItemRequest`](Runtime-Helpers-6#helper-6b38f21c5f61455d)
- [`Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int layer, int mobileId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:306`.

`public int ObjAtLayerEx(int layer, int mobileId)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- `.FindItemByLayer`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayerEx(int layer, int mobileId) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```


<a id="helper-4dd2b45d8ec7b8b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1894`.

`public void PartyDeclineInvite()`

**Результат:** `void`.

**Умови:**

- `_world.Party.Inviter == 0`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_PartyDecline`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string msg`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2215`.

`public void Print(string msg)`

**Результат:** `void`.

**Виклики:**

- [`PrintClientMessage`](Runtime-Helpers-9#helper-96ad213a51cad3f5)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(string msg) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg);
```


<a id="helper-4ae64a5b7df51418"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`

Виконує показані виклики та оновлення стану.

**Параметри:** `string text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:157`.

`private void ReportStatus(string text)`

**Результат:** `void`.

**Виклики:**

- `_manager.SetStatus`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private void ReportStatus(string text) => _manager.SetStatus(text, _scriptKey);
```


<a id="helper-40bf33ad295e7cf3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`

Виконує показані виклики та оновлення стану.

**Параметри:** `int skillId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2458`.

`public int SkillBaseVal(int skillId)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int skillId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2451`.

`public int SkillVal(int skillId)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2195`.

`public void TextClear()`

**Результат:** `void`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => Invoke(() => _world.InfoTextWindow.Clear(_world));
```


<a id="helper-4686b5dd3eb62057"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1775`.

`public void UseSecondaryAbility()`

**Результат:** `void`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UseSecondaryAbility`](Runtime-Helpers-B#helper-b9fcdf6fcf0df505)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UseSecondaryAbility() => Invoke(() => GameActions.UseSecondaryAbility(_world));
```


<a id="helper-4cef1158a04f6ad1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`

Виконує показані виклики та оновлення стану.

**Параметри:** `int type, int color`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:873`.

`public int UseType(int type, int color)`

**Результат:** `int`.

**Умови:**

- `id != 0`

**Виклики:**

- [`FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `params string[] parameters`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3598`.

`public void WaitMenu(params string[] parameters)`

**Результат:** `void`.

**Умови:**

- `parameters == null`

**Виклики:**

- `_manager.AddMenuHook`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:203`.

`public int WorldNumber`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WorldNumber => Invoke(() => _world.MapIndex);
```


<a id="helper-4c86e11fb38a9bef"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.AddUserStatic`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id, int graphic, int x, int y, int z, int hue, int map`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:967`.

`internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**Результат:** `void`.

**Умови:**

- `id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue

                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue`

**Виклики:**

- `Math.Clamp`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string selector = null`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieGumpAutomation.cs:75`.

`internal void ClearGumpAutomation(string selector = null)`

**Результат:** `void`.

**Виклики:**

- `_gumpAutoControls.RemoveAll`
- [`MatchesProcedureSelector`](Runtime-Helpers-D#helper-d42f2d802205411c)
- `_gumpAutoButtons.RemoveAll`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int index`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3193`.

`internal int GetScriptState(int index)`

**Результат:** `int`.

**Виклики:**

- [`ElementAt`](Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](Runtime-Helpers-5#helper-5a80738326fc1656)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptState(int index)

        {

            BadNewbieRunningScript script = ElementAt(RunningScripts(), index);

            return script == null ? 0 : script.IsPaused ? 2 : 1;

        }
```


<a id="helper-48ca1c395b352c73"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.IsRunning`

Виконує показані виклики та оновлення стану.

**Параметри:** `string key`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:2488`.

`public bool IsRunning(string key)`

**Результат:** `bool`.

**Виклики:**

- [`FindProcedure`](Runtime-Helpers-D#helper-d3eae68c6c4c13a8)
- `_running.TryGetValue`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:54`.

`public override void Dispose()`

**Результат:** `void`.

**Умови:**

- `SessionState is { } state`
- `it != null && it.Opened`

**Виклики:**

- `state.Dispose`
- `World.Items.Get`
- `base.Dispose`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string value,int wordIndex,string delimiter`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:42`.

`private static string GetWord(string value,int wordIndex,string delimiter)`

**Результат:** `string`.

**Виклики:**

- [`SplitWords`](Runtime-Helpers-6#helper-64929a41121b2aea)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```


<a id="helper-4166d51365284e2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Виконує показані виклики та оновлення стану.

**Параметри:** `int color, string msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5589`.

`public void CharPrint(int color, string msg)`

**Результат:** `void`.

**Виклики:**

- [`CharPrint`](Runtime-Helpers-2#helper-23b284b581d4eff4) ([2](Runtime-Helpers-4#helper-4166d51365284e2d) · [3](Runtime-Helpers-C#helper-c6b2d2eeab816add) · [4](Runtime-Helpers-E#helper-e6466a2cd818449b))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```


<a id="helper-49dc839cfccb5dba"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue name`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4132`.

`public void Click(InjectionValue name)`

**Результат:** `void`.

**Виклики:**

- [`ObjectChecked`](Runtime-Helpers-E#helper-e3fd377b33eb7902)
- [`Click`](Runtime-Helpers-4#helper-49dc839cfccb5dba) ([2](Runtime-Helpers-C#helper-c3c0e744ec0ddecc))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```


<a id="helper-4dcd733ce7a28781"></a>
## `InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue[] values, List<int> buttons, int depth = 0`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3276`.

`private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)`

**Результат:** `void`.

**Умови:**

- `depth > 32`
- `value.Kind == InjectionValueKind.Array`
- `value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(','))`
- `buttons.Count > 256`

**Виклики:**

- [`CollectGumpButtons`](Runtime-Helpers-4#helper-4dcd733ce7a28781)
- `value.String.Contains`
- `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`
- `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`
- `value.String.Split`
- `part.Trim`
- `buttons.Add`
- `NumberConversions.ToInt`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue name`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3839`.

`public string ContainerOf(InjectionValue name)`

**Результат:** `string`.

**Умови:**

- `TryGetObject(name, out int id)`
- `containerId < 0`

**Виклики:**

- [`TryGetObject`](Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`bridge.ContainerOf`](Runtime-Helpers-6#helper-63d13feedcdef39f)

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1865`.

**Результат:** `new InjectionValue(liveText)`; `new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`.

**Умови:** `!string.IsNullOrEmpty(liveText)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2083`.

**Результат:** `new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<a id="helper-496cd933fe013ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1461`.

**Результат:** `new InjectionValue(bridge.FindQuantity())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<a id="helper-4b08700f5a626ef4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1618`.

**Результат:** `new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-423bfec096c42647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1961`.

**Результат:** `new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<a id="helper-41bd3a14bc8cc243"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1657`.

**Результат:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<a id="helper-413947896508f798"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1661`.

**Результат:** `new InjectionValue(bridge.GetStatLockState(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<a id="helper-4d5a2ca7814a1250"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1504`.

`new []`

**Результат:** `[]`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1756`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<a id="helper-4f9734a5644faf2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1325`.

**Результат:** `new InjectionValue(bridge.IsNpc(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<a id="helper-4229dc78479af25d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1374`.

**Результат:** `new InjectionValue(bridge.LastStatus)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](Runtime-Helpers-3#helper-39519c232bd67abc): [`bridge.LastStatus`](Runtime-Helpers-3#helper-39519c232bd67abc).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<a id="helper-4af8e6f6754d7046"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1630`.

**Результат:** `new InjectionValue(bridge.CanChangeName(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<a id="helper-4bd96a4eb4b62879"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1702`.

**Результат:** `new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(7)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<a id="helper-4716b8fce85d4337"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1583`.

**Результат:** `new InjectionValue(bridge.Race)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](Runtime-Helpers-7#helper-7b5a3501085f9747): [`bridge.Race`](Runtime-Helpers-7#helper-7b5a3501085f9747).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<a id="helper-4fdf839bc9bfac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1849`.

`(removed) RemoveUserStatic(id)`

**Результат:** `(removed)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1664`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-4467855f6896290e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2066`.

**Результат:** `InjectionValue.Unit`.

**Умови:** `string.IsNullOrWhiteSpace(Text(1))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1758`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<a id="helper-4b1bdd32ce5382e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1633`.

**Результат:** `new InjectionValue(bridge.UseVirtue(Text(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<a id="helper-44f2ee4f5c0a76b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3026`.

**Умови:** `arguments.Length == 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3218`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<a id="helper-4d33b58c3cd2975f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3052`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<a id="helper-42d2b3d13c72f52c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3222`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a id="helper-4fd7b8a00bff2d01"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindAnyType`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue distanceValue, InjectionValue typeMask`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5294`.

`private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)`

**Результат:** `int`.

**Умови:**

- `types.Count == 0`

**Виклики:**

- [`ResolveCompactDistance`](Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`ParseTypeMask`](Runtime-Helpers-F#helper-fa5b876104294249)
- [`bridge.GetIgnoreList`](Runtime-Helpers-F#helper-f63415c959555d7e)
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

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5430`.

`public int FindCount()`

**Результат:** `int`.

**Виклики:**

- [`bridge.FindCount`](Runtime-Helpers-7#helper-79059a23d493a690)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```


<a id="helper-4c39f6d71e8788ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Виконує показані виклики та оновлення стану.

**Параметри:** `int type, int color, int containerId, int range, bool recursive`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4837`.

`public string FindType(int type, int color, int containerId, int range, bool recursive)`

**Результат:** `string`.

**Умови:**

- `result == 0`

**Виклики:**

- [`bridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`NumberConversions.ToHex`](Runtime-Helpers-6#helper-622a4c7af2221548) ([2](Runtime-Helpers-C#helper-ca6d04a4be1afbf0))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3835`.

`public string GetColor(InjectionValue id)`

**Результат:** `string`.

**Виклики:**

- [`NumberConversions.ToHex`](Runtime-Helpers-6#helper-622a4c7af2221548) ([2](Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`bridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb)
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```


<a id="helper-46bac35298d35e8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id1, InjectionValue x2, InjectionValue y2`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3798`.

`public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)`

**Результат:** `int`.

**Виклики:**

- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))
- [`bridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`GetDistance`](Runtime-Helpers-0#helper-04a2b27154ce40ba) ([2](Runtime-Helpers-2#helper-2a64e54479f50ccb) · [3](Runtime-Helpers-4#helper-46bac35298d35e8b) · [4](Runtime-Helpers-8#helper-8ed60f2ac11541bb) · [5](Runtime-Helpers-A#helper-a277787ed3cf56a0))
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int gumpId, string identifier`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3460`.

`public InjectionValue GetGump(int gumpId, string identifier)`

**Результат:** `InjectionValue`.

**Виклики:**

- [`GetGump`](Runtime-Helpers-4#helper-40b8dec6b6ee1ad5) ([2](Runtime-Helpers-7#helper-7472c7736b7b8a35) · [3](Runtime-Helpers-8#helper-8899db8da108f8f7) · [4](Runtime-Helpers-9#helper-99db0597cb789c7d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```


<a id="helper-44f0788249c91f56"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLocked`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3998`.

`public int GetLocked(InjectionValue id)`

**Результат:** `int`.

**Виклики:**

- [`bridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3)
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```


<a id="helper-46d993294172dfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6457`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)`

**Результат:** `InjectionValue`.

**Умови:**

- `tileIndex < 0 || tileIndex >= statics.Length / 3`

**Виклики:**

- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetStaticTiles`](Runtime-Helpers-D#helper-dd71c8c75041b3cd)
- `Array.Empty<int>`
- `Array.Empty<InjectionValue>`
- [`BuildWorldTileRecord`](Runtime-Helpers-3#helper-326cd9f5f9963fb3)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue x, InjectionValue y`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6434`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)`

**Результат:** `InjectionValue`.

**Виклики:**

- [`GetWorldCell`](Runtime-Helpers-4#helper-4c708c8122e53c45) ([2](Runtime-Helpers-9#helper-978e46889e86680e))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```


<a id="helper-40017d6d528c3ba6"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Виконує показані виклики та оновлення стану.

**Параметри:** `int key, int count, int delay`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5530`.

`public void KeyPress(int key, int count, int delay)`

**Результат:** `void`.

**Виклики:**

- [`bridge.KeyPress`](Runtime-Helpers-F#helper-f2bbd82ff5829c85)
- [`bridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string identifier`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3456`.

`public InjectionValue LastGump(string identifier)`

**Результат:** `InjectionValue`.

**Виклики:**

- [`LastGump`](Runtime-Helpers-4#helper-401e20bd202fb9a7) ([2](Runtime-Helpers-7#helper-7961ca739090ec56))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```


<a id="helper-401eee3cd0f92b94"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id, InjectionValue amount`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4689`.

`public int MoveItem(InjectionValue id, InjectionValue amount)`

**Результат:** `int`.

**Виклики:**

- [`CompactMoveItem`](Runtime-Helpers-5#helper-5dc3c3d9f535fb63)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```


<a id="helper-420f7647ab5de84e"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id, InjectionValue timeout`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4147`.

`public void OpenContainer(InjectionValue id, InjectionValue timeout)`

**Результат:** `void`.

**Виклики:**

- [`bridge.OpenContainer`](Runtime-Helpers-8#helper-84a5017954c13902)
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```


<a id="helper-49017d38d65f4f75"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Виконує показані виклики та оновлення стану.

**Параметри:** `int key, int count`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5526`.

`public void Press(int key, int count)`

**Результат:** `void`.

**Виклики:**

- [`KeyPress`](Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](Runtime-Helpers-E#helper-e08ad21e0d20a63d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```


<a id="helper-4c2c34ebac4ab5a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5578`.

`public void Print(InjectionValue msg)`

**Результат:** `void`.

**Виклики:**

- [`bridge.Print`](Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](Runtime-Helpers-C#helper-c717484eee38f833))
- `msg.ToString`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```


<a id="helper-4c8b1074e87c7147"></a>
## `InjectionScript.Runtime.InjectionApiUO.ServerPrint`

Виконує показані виклики та оновлення стану.

**Параметри:** `string message`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5575`.

`public void ServerPrint(string message)`

**Результат:** `void`.

**Виклики:**

- [`bridge.ServerPrint`](Runtime-Helpers-A#helper-a346bde8beea23df)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```


<a id="helper-4024f7cce074d2cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

Виконує показані виклики та оновлення стану.

**Параметри:** `string name, int value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3753`.

`public void Set(string name, int value)`

**Результат:** `void`.

**Умови:**

- `name.Equals("finddistance", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase)`

**Виклики:**

- `name.Equals`
- [`bridge.SetFindDistance`](Runtime-Helpers-9#helper-9e86f2c1751a8fb7)
- [`bridge.SetGrabDelay`](Runtime-Helpers-9#helper-99c1232bc8992938)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int index, string identifier, int id, string value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2667`.

`private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)`

**Результат:** `InjectionValue`.

**Виклики:**

- `access.SetGumpValueAtIndex`
- [`bridge.TrySetGumpValue`](Runtime-Helpers-A#helper-aafcb33b7ea9e8f8)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)

            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)

                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```


<a id="helper-4dc7a96757270342"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetMulPath`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue pathValue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6588`.

`public void SetMulPath(InjectionValue pathValue)`

**Результат:** `void`.

**Виклики:**

- `pathValue.ToString`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```


<a id="helper-41d6f60b1ca1b7a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksDead`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3598`.

`public int TicksDead()`

**Результат:** `int`.

**Умови:**

- `bridge.Dead() != 0 && ticksDead == 0`

**Виклики:**

- [`bridge.Dead`](Runtime-Helpers-C#helper-c9210c4308db32c5)
- [`Timer`](Runtime-Helpers-D#helper-da88028ce0608a94)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3513`.

`public int TradeCount()`

**Результат:** `int`.

**Виклики:**

- [`bridge.TradeCount`](Runtime-Helpers-0#helper-097b3d17d421b097)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```


<a id="helper-4b34b4cd7f79f627"></a>
## `InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue skillNameOrObjectId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5808`.

`private void TriggerWaitAction(InjectionValue skillNameOrObjectId)`

**Результат:** `void`.

**Умови:**

- `skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0`
- `skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon`
- `skillNameOrObjectId.Kind == InjectionValueKind.String`
- `value.Length == 0 || value == "0"`

**Виклики:**

- `Math.Abs`
- `.Trim`
- [`ConvertSkillName`](Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- [`UseSkillCore`](Runtime-Helpers-F#helper-fdd3c128357cc5f2)
- [`TryGetObject`](Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`UseObject`](Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](Runtime-Helpers-9#helper-90cb4c05306cf655))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string name`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5853`.

`public void UnsetDress(string name)`

**Результат:** `void`.

**Виклики:**

- `dressSets.Remove`
- [`SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```


<a id="helper-44a32e59a82edc3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Виконує показані виклики та оновлення стану.

**Параметри:** `int abilityId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6144`.

`public int UseAbility(int abilityId)`

**Результат:** `int`.

**Виклики:**

- [`bridge.UseAbility`](Runtime-Helpers-6#helper-64cbbf3b72112897)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```


<a id="helper-488264956963e523"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue skillName, InjectionValue target`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6025`.

`public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)`

**Результат:** `int`.

**Умови:**

- `!skillId.HasValue`
- `targetSerial <= 0`
- `accepted == 0`

**Виклики:**

- [`ConvertSkillName`](Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- `skillName.ToString`
- [`SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))
- [`WaitTargetObject`](Runtime-Helpers-0#helper-07761552562c6d2e) ([2](Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`bridge.UseSkill`](Runtime-Helpers-D#helper-de012349ac43ec5f)
- [`bridge.CancelTarget`](Runtime-Helpers-9#helper-9022a5fcc749b807)
- [`Timer`](Runtime-Helpers-D#helper-da88028ce0608a94)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string type, int color`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4189`.

`public int UseType(string type, int color)`

**Результат:** `int`.

**Виклики:**

- [`UseType`](Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](Runtime-Helpers-F#helper-f2568455b9f36ecf))
- [`ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4) ([2](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```


<a id="helper-4765b1a464e17a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id, InjectionValue type`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4457`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type)`

**Результат:** `void`.

**Виклики:**

- [`WaitTargetObjectType`](Runtime-Helpers-4#helper-4765b1a464e17a90) ([2](Runtime-Helpers-8#helper-8cc3fe90ea182ad3))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```


<a id="helper-4cb2d937f897bccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Виконує показані виклики та оновлення стану.

**Параметри:** `int type, int color`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4432`.

`public void WaitTargetType(int type, int color)`

**Результат:** `void`.

**Умови:**

- `item <= 0`

**Виклики:**

- [`bridge.FindType`](Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.CancelNextTarget`](Runtime-Helpers-1#helper-144c9f8a441eb698)
- [`bridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835) ([2](Runtime-Helpers-F#helper-f8090edc466b00b8))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3536`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu)`

**Результат:** `int`.

**Виклики:**

- [`WaitingForMenu`](Runtime-Helpers-1#helper-1d8ff5e268bceb82) ([2](Runtime-Helpers-1#helper-16bd62baa91c74d2) · [3](Runtime-Helpers-4#helper-4e33d14c3de6e531) · [4](Runtime-Helpers-6#helper-60bebe6b17e89fb4) · [5](Runtime-Helpers-C#helper-c266c0e309441c25))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```


<a id="helper-4dcc541a5551130a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:818`.

`values`

**Результат:** `values`.

**Виклики:** [`AddUserStatic`](Runtime-Helpers-2#helper-2a732a826c4f3400), [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<a id="helper-40c20bfd791b7655"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:38`.

`args`

**Результат:** `args`.

**Результат:** `new InjectionValue(ClearClassMask(ReadClassName(args[0])))`.

**Виклики:** [`ClearClassMask`](Runtime-Helpers-0#helper-05e4c63b67c51d20), [`ReadClassName`](Runtime-Helpers-F#helper-f745a2499208f808).

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<a id="helper-4bfb8e5a4900a6cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:423`.

`values`

**Результат:** `values`.

**Результат:** `CompactFindTypeExtended(values)`.

**Виклики:** [`CompactFindTypeExtended`](Runtime-Helpers-0#helper-0b7f8cba9a736891).

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a id="helper-431cdec450491481"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.GetLocked(serial)`.

**Виклики:** [`bridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-417c2f66cdb83cef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1136`.

**Результат:** `bridge.GetNotoriety(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-4dfec3eef4a41a42"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.GetLocked(serial)`.

**Виклики:** [`bridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-4d4178d005117dde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1124`.

**Результат:** `bridge.PoisonResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c): [`bridge.PoisonResistance`](Runtime-Helpers-C#helper-c53f0f7e6b12691c).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-4469d9c3922925cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1140`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.Hidden(serial)`.

**Виклики:** [`bridge.Hidden`](Runtime-Helpers-4#helper-4279efbf302dcf28).

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-48cbd977f7ddfd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:757`.

`values`

**Результат:** `values`.

**Результат:** ``.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-459ab911d199795e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1134`.

**Результат:** `bridge.GetZ(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

<a id="helper-4f59834924636595"></a>
## `InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`

Виконує показані виклики та оновлення стану.

**Параметри:** `string command, string[] args`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:201`.

`private bool TryHandleLegacyConsoleCommand(string command, string[] args)`

**Результат:** `bool`.

**Умови:**

- `args.Length > 1`
- `args.Length != 0`
- `args.Length < 1 || args.Length > 2`
- `args.Length > 0`

**Виклики:**

- `command.ToLowerInvariant`
- `Api.UO.UseSkillAtTarget`
- `Api.UO.UseSkill`
- `Api.UO.MoveItem`
- `Api.UO.GetX`
- `Api.UO.GetY`
- `Api.UO.GetZ`
- `Api.UO.SetReceivingContainer`
- `Api.UO.UnsetReceivingContainer`
- [`bridge.RequestInteractiveGrabTarget`](Runtime-Helpers-9#helper-94efdc1846dbdcf6)
- `Api.UO.Grab`
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.TargetLast`](Runtime-Helpers-E#helper-eda7eea71c434f7f)
- [`bridge.AttackLast`](Runtime-Helpers-3#helper-3762872d9bf17b0c)
- `args[0].Equals`
- `Api.UO.UnsetArm`
- `Api.UO.UnsetDress`
- `Api.UO.Unequip`
- [`bridge.Print`](Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](Runtime-Helpers-C#helper-c717484eee38f833))
- `Api.UO.GetProfile`
- `Api.UO.UseFromGround`
- [`ToConsoleValue`](Runtime-Helpers-C#helper-c19541b157b986d7)

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

Внутрішній код реалізації, не самостійний скрипт.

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
