[Українська](Runtime-Helpers-4) · [Русский](RU-Runtime-Helpers-4) · [English](EN-Runtime-Helpers-4) · [Deutsch](DE-Runtime-Helpers-4) · [Français](FR-Runtime-Helpers-4) · [Italiano](IT-Runtime-Helpers-4) · [Español](ES-Runtime-Helpers-4) · [繁體中文](ZH-TW-Runtime-Helpers-4) · [日本語](JA-Runtime-Helpers-4) · [한국어](KO-Runtime-Helpers-4)

# Fonctions auxiliaires 4

Code interne de l’implémentation ; ce n’est pas un script autonome.

<a id="helper-4e1b1aa3fcc543de"></a>
## `ClassicUO.CSharp.CSharpCallbacks.EventName`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `object? value`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:377`.

`private static string EventName(object? value)`

**Résultat:** `string`.

**Appels:**

- `(Convert.ToString(value) ?? "").Trim`
- `Convert.ToString`
- `name.StartsWith`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string EventName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        return name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name;
    }
```


<a id="helper-44b170b4329ed744"></a>
## `ClassicUO.Game.GameActions.Print`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `world`, `entity`, `message`, `hue`, `type`, `font`, `unicode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:527`.

`public static void Print(
            World world,
            Entity entity,
            string message,
            ushort hue = 946,
            MessageType type = MessageType.Regular,
            byte font = 3,
            bool unicode = true
        )`

**Résultat:** `void`.

**Appels:** [`NormalizeLocalDisplayFont`](FR-Runtime-Helpers-D#helper-de5905c7df93a0ae).

**Appels:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](FR-Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `bool isLootable`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:601`.

`public static void RequestPartyLootState(bool isLootable)`

**Résultat:** `void`.

**Appels:**

- `Socket.Send_PartyChangeLootTypeRequest`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyLootState(bool isLootable)
        {
            Socket.Send_PartyChangeLootTypeRequest(isLootable);
        }
```


<a id="helper-4b7402d2aadcd519"></a>
## `ClassicUO.Game.GameActions.UseSkill`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:858`.

`public static void UseSkill(int index)`

**Résultat:** `void`.

**Conditions:**

- `index >= 0`

**Appels:**

- `Socket.Send_UseSkill`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:628`.

`public void AlwaysRun(int enabled)`

**Résultat:** `void`.

**Conditions:**

- `ProfileManager.CurrentProfile == null`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145)
- [`ProfileManager.SaveCurrentProfile`](FR-Runtime-Helpers-9#helper-9be8ea55ee371758)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => State.AlwaysRun = enabled != 0;
```


<a id="helper-42378e27d1bdc949"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int x, int y, Func<GameObject, bool> predicate`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4495`.

`private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)`

**Résultat:** `bool`.

**Conditions:**

- `_world.Map == null`
- `predicate(tile)`

**Appels:**

- `_world.Map.GetTile`
- `predicate`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2186`.

`public void BookClearText()`

**Résultat:** `void`.

**Conditions:**

- `book == null`
- `!book.BadNewbieTryClearText()`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](FR-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTryClearText`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string title, string author`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2165`.

`public void BookSetHeader(string title, string author)`

**Résultat:** `void`.

**Conditions:**

- `book == null`
- `!book.BadNewbieTrySetHeader(title, author)`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](FR-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](FR-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTrySetHeader`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:654`.

`public int CanChangeName(int id)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```


<a id="helper-475068583e9a6c9f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int tradeNumber`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:310`.

`public int CancelTrade(int tradeNumber)`

**Résultat:** `int`.

**Conditions:**

- `gump == null`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](FR-Runtime-Helpers-5#helper-5bafb347c49475d6)
- `gump.Dispose`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:731`.

`public void ClearMenuHooks()`

**Résultat:** `void`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```


<a id="helper-40ed9d7a0d4279ba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `gump`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3289`.

`bool MatchesType(Gump gump)`

**Résultat:** `bool`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int group, long value`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4092`.

`public string[] ConvertTileFlags(int group, long value)`

**Résultat:** `string[]`.

**Conditions:**

- `group != 1 && group != 2`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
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

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `bool enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3796`.

`public void EnableMove(bool enabled)`

**Résultat:** `void`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```


<a id="helper-43e7c07e39ca820d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3073`.

`public int FindAtCoord(int x, int y)`

**Résultat:** `int`.

**Conditions:**

- `_world.Player == null || _world.Player.IsDestroyed

                    || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue`
- `item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)`
- `!mobile.IsDestroyed && mobile.X == x && mobile.Y == y

                        && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](FR-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- [`RegisterFound`](FR-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](FR-Runtime-Helpers-B#helper-b4cf216551555e4d))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Entity entity`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1289`.

`private string FormatObjectInfo(Entity entity)`

**Résultat:** `string`.

**Conditions:**

- `_world.OPL.TryGetNameAndData(entity.Serial, out string tooltipName, out string tooltipData)`

**Appels:**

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

Le fichier source contient le code complet ; les extraits exacts suivent.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:265`.

`public int GetDistance(int id)`

**Résultat:** `int`.

**Appels:**

- [`WithEntity`](FR-Runtime-Helpers-0#helper-06e8b3836a504850)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```


<a id="helper-47e84a41a8f0c276"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetFindVertical()`

**Résultat:** `int`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetFindVertical() => State.FindVertical;
```


<a id="helper-4f25c3323732446c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int tradeNumber, int containerNumber`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:287`.

`public int GetTradeContainer(int tradeNumber, int containerNumber)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](FR-Runtime-Helpers-5#helper-5bafb347c49475d6)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:652`.

`public int GetYellowBar(int id)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```


<a id="helper-4279efbf302dcf28"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:616`.

`public int Hidden(int id)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```


<a id="helper-44f3cc04fa63cc80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int spellId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2847`.

`public int IsActiveSpell(int spellId)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ActiveSpellIcons.IsActive`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int IsActiveSpell(int spellId) => Invoke(() =>

            spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0);
```


<a id="helper-4f578f760acfda3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id, int amount, int targetContainerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1451`.

`public int MoveItem(int id, int amount, int targetContainerId)`

**Résultat:** `int`.

**Conditions:**

- `destination == 0`
- `moved && State.GrabDelay > 0`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.FindItemByLayer`
- [`TryMoveItemRequest`](FR-Runtime-Helpers-6#helper-6b38f21c5f61455d)
- [`Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int layer, int mobileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:306`.

`public int ObjAtLayerEx(int layer, int mobileId)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- `.FindItemByLayer`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayerEx(int layer, int mobileId) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```


<a id="helper-4dd2b45d8ec7b8b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1894`.

`public void PartyDeclineInvite()`

**Résultat:** `void`.

**Conditions:**

- `_world.Party.Inviter == 0`

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_PartyDecline`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string msg`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2215`.

`public void Print(string msg)`

**Résultat:** `void`.

**Appels:**

- [`PrintClientMessage`](FR-Runtime-Helpers-9#helper-96ad213a51cad3f5)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Print(string msg) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg);
```


<a id="helper-4ae64a5b7df51418"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:157`.

`private void ReportStatus(string text)`

**Résultat:** `void`.

**Appels:**

- `_manager.SetStatus`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void ReportStatus(string text) => _manager.SetStatus(text, _scriptKey);
```


<a id="helper-40bf33ad295e7cf3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int skillId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2458`.

`public int SkillBaseVal(int skillId)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int skillId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2451`.

`public int SkillVal(int skillId)`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2195`.

`public void TextClear()`

**Résultat:** `void`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => Invoke(() => _world.InfoTextWindow.Clear(_world));
```


<a id="helper-4686b5dd3eb62057"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1775`.

`public void UseSecondaryAbility()`

**Résultat:** `void`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UseSecondaryAbility`](FR-Runtime-Helpers-B#helper-b9fcdf6fcf0df505)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void UseSecondaryAbility() => Invoke(() => GameActions.UseSecondaryAbility(_world));
```


<a id="helper-4cef1158a04f6ad1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int type, int color`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:873`.

`public int UseType(int type, int color)`

**Résultat:** `int`.

**Conditions:**

- `id != 0`

**Appels:**

- [`FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`UseObject`](FR-Runtime-Helpers-7#helper-712e0fa86f80746d)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `params string[] parameters`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3598`.

`public void WaitMenu(params string[] parameters)`

**Résultat:** `void`.

**Conditions:**

- `parameters == null`

**Appels:**

- `_manager.AddMenuHook`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:203`.

`public int WorldNumber`

**Résultat:** `int`.

**Appels:**

- [`Invoke`](FR-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](FR-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int WorldNumber => Invoke(() => _world.MapIndex);
```


<a id="helper-4c86e11fb38a9bef"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.AddUserStatic`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id, int graphic, int x, int y, int z, int hue, int map`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:967`.

`internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**Résultat:** `void`.

**Conditions:**

- `id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue

                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue`

**Appels:**

- `Math.Clamp`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string selector = null`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieGumpAutomation.cs:75`.

`internal void ClearGumpAutomation(string selector = null)`

**Résultat:** `void`.

**Appels:**

- `_gumpAutoControls.RemoveAll`
- [`MatchesProcedureSelector`](FR-Runtime-Helpers-D#helper-d42f2d802205411c)
- `_gumpAutoButtons.RemoveAll`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3193`.

`internal int GetScriptState(int index)`

**Résultat:** `int`.

**Appels:**

- [`ElementAt`](FR-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](FR-Runtime-Helpers-5#helper-5a80738326fc1656)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptState(int index)

        {

            BadNewbieRunningScript script = ElementAt(RunningScripts(), index);

            return script == null ? 0 : script.IsPaused ? 2 : 1;

        }
```


<a id="helper-48ca1c395b352c73"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.IsRunning`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:2488`.

`public bool IsRunning(string key)`

**Résultat:** `bool`.

**Appels:**

- [`FindProcedure`](FR-Runtime-Helpers-D#helper-d3eae68c6c4c13a8)
- `_running.TryGetValue`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:54`.

`public override void Dispose()`

**Résultat:** `void`.

**Conditions:**

- `SessionState is { } state`
- `it != null && it.Opened`

**Appels:**

- `state.Dispose`
- `World.Items.Get`
- `base.Dispose`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string value,int wordIndex,string delimiter`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:42`.

`private static string GetWord(string value,int wordIndex,string delimiter)`

**Résultat:** `string`.

**Appels:**

- [`SplitWords`](FR-Runtime-Helpers-6#helper-64929a41121b2aea)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```


<a id="helper-4166d51365284e2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int color, string msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5589`.

`public void CharPrint(int color, string msg)`

**Résultat:** `void`.

**Appels:**

- [`CharPrint`](FR-Runtime-Helpers-2#helper-23b284b581d4eff4) ([2](FR-Runtime-Helpers-4#helper-4166d51365284e2d) · [3](FR-Runtime-Helpers-C#helper-c6b2d2eeab816add) · [4](FR-Runtime-Helpers-E#helper-e6466a2cd818449b))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```


<a id="helper-49dc839cfccb5dba"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4132`.

`public void Click(InjectionValue name)`

**Résultat:** `void`.

**Appels:**

- [`ObjectChecked`](FR-Runtime-Helpers-E#helper-e3fd377b33eb7902)
- [`Click`](FR-Runtime-Helpers-4#helper-49dc839cfccb5dba) ([2](FR-Runtime-Helpers-C#helper-c3c0e744ec0ddecc))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```


<a id="helper-4dcd733ce7a28781"></a>
## `InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue[] values, List<int> buttons, int depth = 0`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3276`.

`private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)`

**Résultat:** `void`.

**Conditions:**

- `depth > 32`
- `value.Kind == InjectionValueKind.Array`
- `value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(','))`
- `buttons.Count > 256`

**Appels:**

- [`CollectGumpButtons`](FR-Runtime-Helpers-4#helper-4dcd733ce7a28781)
- `value.String.Contains`
- `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`
- `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`
- `value.String.Split`
- `part.Trim`
- `buttons.Add`
- `NumberConversions.ToInt`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3839`.

`public string ContainerOf(InjectionValue name)`

**Résultat:** `string`.

**Conditions:**

- `TryGetObject(name, out int id)`
- `containerId < 0`

**Appels:**

- [`TryGetObject`](FR-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`bridge.ContainerOf`](FR-Runtime-Helpers-6#helper-63d13feedcdef39f)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1865`.

**Résultat:** `new InjectionValue(liveText)`; `new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`.

**Conditions:** `!string.IsNullOrEmpty(liveText)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](FR-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2083`.

**Résultat:** `new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](FR-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<a id="helper-496cd933fe013ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1461`.

**Résultat:** `new InjectionValue(bridge.FindQuantity())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](FR-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<a id="helper-4b08700f5a626ef4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1618`.

**Résultat:** `new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](FR-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-423bfec096c42647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1961`.

**Résultat:** `new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](FR-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](FR-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](FR-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<a id="helper-41bd3a14bc8cc243"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1657`.

**Résultat:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](FR-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<a id="helper-413947896508f798"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1661`.

**Résultat:** `new InjectionValue(bridge.GetStatLockState(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](FR-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<a id="helper-4d5a2ca7814a1250"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1504`.

`new []`

**Résultat:** `[]`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](FR-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1756`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](FR-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<a id="helper-4f9734a5644faf2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1325`.

**Résultat:** `new InjectionValue(bridge.IsNpc(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](FR-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<a id="helper-4229dc78479af25d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1374`.

**Résultat:** `new InjectionValue(bridge.LastStatus)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](FR-Runtime-Helpers-3#helper-39519c232bd67abc): [`bridge.LastStatus`](FR-Runtime-Helpers-3#helper-39519c232bd67abc).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<a id="helper-4af8e6f6754d7046"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1630`.

**Résultat:** `new InjectionValue(bridge.CanChangeName(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](FR-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<a id="helper-4bd96a4eb4b62879"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1702`.

**Résultat:** `new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](FR-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(7)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<a id="helper-4716b8fce85d4337"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1583`.

**Résultat:** `new InjectionValue(bridge.Race)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](FR-Runtime-Helpers-7#helper-7b5a3501085f9747): [`bridge.Race`](FR-Runtime-Helpers-7#helper-7b5a3501085f9747).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<a id="helper-4fdf839bc9bfac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1849`.

`(removed) RemoveUserStatic(id)`

**Résultat:** `(removed)`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](FR-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1664`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](FR-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-4467855f6896290e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2066`.

**Résultat:** `InjectionValue.Unit`.

**Conditions:** `string.IsNullOrWhiteSpace(Text(1))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](FR-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](FR-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1758`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](FR-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<a id="helper-4b1bdd32ce5382e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1633`.

**Résultat:** `new InjectionValue(bridge.UseVirtue(Text(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](FR-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<a id="helper-44f2ee4f5c0a76b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3026`.

**Conditions:** `arguments.Length == 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](FR-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](FR-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](FR-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3218`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](FR-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<a id="helper-4d33b58c3cd2975f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3052`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](FR-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<a id="helper-42d2b3d13c72f52c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3222`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](FR-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a id="helper-4fd7b8a00bff2d01"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindAnyType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue distanceValue, InjectionValue typeMask`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5294`.

`private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)`

**Résultat:** `int`.

**Conditions:**

- `types.Count == 0`

**Appels:**

- [`ResolveCompactDistance`](FR-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`ParseTypeMask`](FR-Runtime-Helpers-F#helper-fa5b876104294249)
- [`bridge.GetIgnoreList`](FR-Runtime-Helpers-F#helper-f63415c959555d7e)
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

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5430`.

`public int FindCount()`

**Résultat:** `int`.

**Appels:**

- [`bridge.FindCount`](FR-Runtime-Helpers-7#helper-79059a23d493a690)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```


<a id="helper-4c39f6d71e8788ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int type, int color, int containerId, int range, bool recursive`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4837`.

`public string FindType(int type, int color, int containerId, int range, bool recursive)`

**Résultat:** `string`.

**Conditions:**

- `result == 0`

**Appels:**

- [`bridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`NumberConversions.ToHex`](FR-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3835`.

`public string GetColor(InjectionValue id)`

**Résultat:** `string`.

**Appels:**

- [`NumberConversions.ToHex`](FR-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](FR-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`bridge.GetColor`](FR-Runtime-Helpers-1#helper-1ed7aa08d9d714bb)
- [`GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](FR-Runtime-Helpers-9#helper-93966f714d89546d))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```


<a id="helper-46bac35298d35e8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id1, InjectionValue x2, InjectionValue y2`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3798`.

`public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)`

**Résultat:** `int`.

**Appels:**

- [`GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](FR-Runtime-Helpers-9#helper-93966f714d89546d))
- [`bridge.GetX`](FR-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](FR-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`GetDistance`](FR-Runtime-Helpers-0#helper-04a2b27154ce40ba) ([2](FR-Runtime-Helpers-2#helper-2a64e54479f50ccb) · [3](FR-Runtime-Helpers-4#helper-46bac35298d35e8b) · [4](FR-Runtime-Helpers-8#helper-8ed60f2ac11541bb) · [5](FR-Runtime-Helpers-A#helper-a277787ed3cf56a0))
- [`NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int gumpId, string identifier`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3460`.

`public InjectionValue GetGump(int gumpId, string identifier)`

**Résultat:** `InjectionValue`.

**Appels:**

- [`GetGump`](FR-Runtime-Helpers-4#helper-40b8dec6b6ee1ad5) ([2](FR-Runtime-Helpers-7#helper-7472c7736b7b8a35) · [3](FR-Runtime-Helpers-8#helper-8899db8da108f8f7) · [4](FR-Runtime-Helpers-9#helper-99db0597cb789c7d))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```


<a id="helper-44f0788249c91f56"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLocked`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3998`.

`public int GetLocked(InjectionValue id)`

**Résultat:** `int`.

**Appels:**

- [`bridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3)
- [`GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](FR-Runtime-Helpers-9#helper-93966f714d89546d))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```


<a id="helper-46d993294172dfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6457`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)`

**Résultat:** `InjectionValue`.

**Conditions:**

- `tileIndex < 0 || tileIndex >= statics.Length / 3`

**Appels:**

- [`NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetStaticTiles`](FR-Runtime-Helpers-D#helper-dd71c8c75041b3cd)
- `Array.Empty<int>`
- `Array.Empty<InjectionValue>`
- [`BuildWorldTileRecord`](FR-Runtime-Helpers-3#helper-326cd9f5f9963fb3)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue x, InjectionValue y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6434`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)`

**Résultat:** `InjectionValue`.

**Appels:**

- [`GetWorldCell`](FR-Runtime-Helpers-4#helper-4c708c8122e53c45) ([2](FR-Runtime-Helpers-9#helper-978e46889e86680e))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```


<a id="helper-40017d6d528c3ba6"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int key, int count, int delay`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5530`.

`public void KeyPress(int key, int count, int delay)`

**Résultat:** `void`.

**Appels:**

- [`bridge.KeyPress`](FR-Runtime-Helpers-F#helper-f2bbd82ff5829c85)
- [`bridge.Wait`](FR-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string identifier`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3456`.

`public InjectionValue LastGump(string identifier)`

**Résultat:** `InjectionValue`.

**Appels:**

- [`LastGump`](FR-Runtime-Helpers-4#helper-401e20bd202fb9a7) ([2](FR-Runtime-Helpers-7#helper-7961ca739090ec56))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```


<a id="helper-401eee3cd0f92b94"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id, InjectionValue amount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4689`.

`public int MoveItem(InjectionValue id, InjectionValue amount)`

**Résultat:** `int`.

**Appels:**

- [`CompactMoveItem`](FR-Runtime-Helpers-5#helper-5dc3c3d9f535fb63)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```


<a id="helper-420f7647ab5de84e"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id, InjectionValue timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4147`.

`public void OpenContainer(InjectionValue id, InjectionValue timeout)`

**Résultat:** `void`.

**Appels:**

- [`bridge.OpenContainer`](FR-Runtime-Helpers-8#helper-84a5017954c13902)
- [`GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](FR-Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```


<a id="helper-49017d38d65f4f75"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int key, int count`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5526`.

`public void Press(int key, int count)`

**Résultat:** `void`.

**Appels:**

- [`KeyPress`](FR-Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](FR-Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](FR-Runtime-Helpers-E#helper-e08ad21e0d20a63d))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```


<a id="helper-4c2c34ebac4ab5a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5578`.

`public void Print(InjectionValue msg)`

**Résultat:** `void`.

**Appels:**

- [`bridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](FR-Runtime-Helpers-C#helper-c717484eee38f833))
- `msg.ToString`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```


<a id="helper-4c8b1074e87c7147"></a>
## `InjectionScript.Runtime.InjectionApiUO.ServerPrint`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string message`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5575`.

`public void ServerPrint(string message)`

**Résultat:** `void`.

**Appels:**

- [`bridge.ServerPrint`](FR-Runtime-Helpers-A#helper-a346bde8beea23df)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```


<a id="helper-4024f7cce074d2cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name, int value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3753`.

`public void Set(string name, int value)`

**Résultat:** `void`.

**Conditions:**

- `name.Equals("finddistance", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase)`

**Appels:**

- `name.Equals`
- [`bridge.SetFindDistance`](FR-Runtime-Helpers-9#helper-9e86f2c1751a8fb7)
- [`bridge.SetGrabDelay`](FR-Runtime-Helpers-9#helper-99c1232bc8992938)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int index, string identifier, int id, string value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2667`.

`private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)`

**Résultat:** `InjectionValue`.

**Appels:**

- `access.SetGumpValueAtIndex`
- [`bridge.TrySetGumpValue`](FR-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)

            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)

                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```


<a id="helper-4dc7a96757270342"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetMulPath`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue pathValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6588`.

`public void SetMulPath(InjectionValue pathValue)`

**Résultat:** `void`.

**Appels:**

- `pathValue.ToString`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```


<a id="helper-41d6f60b1ca1b7a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksDead`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3598`.

`public int TicksDead()`

**Résultat:** `int`.

**Conditions:**

- `bridge.Dead() != 0 && ticksDead == 0`

**Appels:**

- [`bridge.Dead`](FR-Runtime-Helpers-C#helper-c9210c4308db32c5)
- [`Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3513`.

`public int TradeCount()`

**Résultat:** `int`.

**Appels:**

- [`bridge.TradeCount`](FR-Runtime-Helpers-0#helper-097b3d17d421b097)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```


<a id="helper-4b34b4cd7f79f627"></a>
## `InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue skillNameOrObjectId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5808`.

`private void TriggerWaitAction(InjectionValue skillNameOrObjectId)`

**Résultat:** `void`.

**Conditions:**

- `skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0`
- `skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon`
- `skillNameOrObjectId.Kind == InjectionValueKind.String`
- `value.Length == 0 || value == "0"`

**Appels:**

- `Math.Abs`
- `.Trim`
- [`ConvertSkillName`](FR-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- [`UseSkillCore`](FR-Runtime-Helpers-F#helper-fdd3c128357cc5f2)
- [`TryGetObject`](FR-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](FR-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`UseObject`](FR-Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](FR-Runtime-Helpers-9#helper-90cb4c05306cf655))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5853`.

`public void UnsetDress(string name)`

**Résultat:** `void`.

**Appels:**

- `dressSets.Remove`
- [`SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```


<a id="helper-44a32e59a82edc3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int abilityId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6144`.

`public int UseAbility(int abilityId)`

**Résultat:** `int`.

**Appels:**

- [`bridge.UseAbility`](FR-Runtime-Helpers-6#helper-64cbbf3b72112897)

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```


<a id="helper-488264956963e523"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue skillName, InjectionValue target`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6025`.

`public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)`

**Résultat:** `int`.

**Conditions:**

- `!skillId.HasValue`
- `targetSerial <= 0`
- `accepted == 0`

**Appels:**

- [`ConvertSkillName`](FR-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- `skillName.ToString`
- [`SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`GetObject`](FR-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](FR-Runtime-Helpers-9#helper-93966f714d89546d))
- [`WaitTargetObject`](FR-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](FR-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](FR-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](FR-Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`bridge.UseSkill`](FR-Runtime-Helpers-D#helper-de012349ac43ec5f)
- [`bridge.CancelTarget`](FR-Runtime-Helpers-9#helper-9022a5fcc749b807)
- [`Timer`](FR-Runtime-Helpers-D#helper-da88028ce0608a94)

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string type, int color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4189`.

`public int UseType(string type, int color)`

**Résultat:** `int`.

**Appels:**

- [`UseType`](FR-Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](FR-Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](FR-Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](FR-Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](FR-Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](FR-Runtime-Helpers-F#helper-f2568455b9f36ecf))
- [`ResolveType`](FR-Runtime-Helpers-3#helper-315706dd791672f4) ([2](FR-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```


<a id="helper-4765b1a464e17a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id, InjectionValue type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4457`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type)`

**Résultat:** `void`.

**Appels:**

- [`WaitTargetObjectType`](FR-Runtime-Helpers-4#helper-4765b1a464e17a90) ([2](FR-Runtime-Helpers-8#helper-8cc3fe90ea182ad3))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```


<a id="helper-4cb2d937f897bccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int type, int color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4432`.

`public void WaitTargetType(int type, int color)`

**Résultat:** `void`.

**Conditions:**

- `item <= 0`

**Appels:**

- [`bridge.FindType`](FR-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`SystemMessage`](FR-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.CancelNextTarget`](FR-Runtime-Helpers-1#helper-144c9f8a441eb698)
- [`bridge.WaitTargetObject`](FR-Runtime-Helpers-8#helper-8632242dbf20d835) ([2](FR-Runtime-Helpers-F#helper-f8090edc466b00b8))

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3536`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu)`

**Résultat:** `int`.

**Appels:**

- [`WaitingForMenu`](FR-Runtime-Helpers-1#helper-1d8ff5e268bceb82) ([2](FR-Runtime-Helpers-1#helper-16bd62baa91c74d2) · [3](FR-Runtime-Helpers-4#helper-4e33d14c3de6e531) · [4](FR-Runtime-Helpers-6#helper-60bebe6b17e89fb4) · [5](FR-Runtime-Helpers-C#helper-c266c0e309441c25))

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```


<a id="helper-4dcc541a5551130a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:818`.

`values`

**Résultat:** `values`.

**Appels:** [`AddUserStatic`](FR-Runtime-Helpers-2#helper-2a732a826c4f3400), [`NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](FR-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<a id="helper-40c20bfd791b7655"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:38`.

`args`

**Résultat:** `args`.

**Résultat:** `new InjectionValue(ClearClassMask(ReadClassName(args[0])))`.

**Appels:** [`ClearClassMask`](FR-Runtime-Helpers-0#helper-05e4c63b67c51d20), [`ReadClassName`](FR-Runtime-Helpers-F#helper-f745a2499208f808).

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](FR-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](FR-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<a id="helper-4bfb8e5a4900a6cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:423`.

`values`

**Résultat:** `values`.

**Résultat:** `CompactFindTypeExtended(values)`.

**Appels:** [`CompactFindTypeExtended`](FR-Runtime-Helpers-0#helper-0b7f8cba9a736891).

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](FR-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a id="helper-431cdec450491481"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.GetLocked(serial)`.

**Appels:** [`bridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-417c2f66cdb83cef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1136`.

**Résultat:** `bridge.GetNotoriety(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](FR-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-4dfec3eef4a41a42"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.GetLocked(serial)`.

**Appels:** [`bridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](FR-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-4d4178d005117dde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1124`.

**Résultat:** `bridge.PoisonResistance`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](FR-Runtime-Helpers-C#helper-c53f0f7e6b12691c): [`bridge.PoisonResistance`](FR-Runtime-Helpers-C#helper-c53f0f7e6b12691c).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-4469d9c3922925cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1140`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.Hidden(serial)`.

**Appels:** [`bridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28).

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](FR-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-48cbd977f7ddfd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:757`.

`values`

**Résultat:** `values`.

**Résultat:** ``.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](FR-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-459ab911d199795e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1134`.

**Résultat:** `bridge.GetZ(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](FR-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](FR-Runtime-Helpers-F#helper-f02aef613d7d9541).

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

<a id="helper-4f59834924636595"></a>
## `InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string command, string[] args`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:201`.

`private bool TryHandleLegacyConsoleCommand(string command, string[] args)`

**Résultat:** `bool`.

**Conditions:**

- `args.Length > 1`
- `args.Length != 0`
- `args.Length < 1 || args.Length > 2`
- `args.Length > 0`

**Appels:**

- `command.ToLowerInvariant`
- `Api.UO.UseSkillAtTarget`
- `Api.UO.UseSkill`
- `Api.UO.MoveItem`
- `Api.UO.GetX`
- `Api.UO.GetY`
- `Api.UO.GetZ`
- `Api.UO.SetReceivingContainer`
- `Api.UO.UnsetReceivingContainer`
- [`bridge.RequestInteractiveGrabTarget`](FR-Runtime-Helpers-9#helper-94efdc1846dbdcf6)
- `Api.UO.Grab`
- [`NumberConversions.ToInt`](FR-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](FR-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.TargetLast`](FR-Runtime-Helpers-E#helper-eda7eea71c434f7f)
- [`bridge.AttackLast`](FR-Runtime-Helpers-3#helper-3762872d9bf17b0c)
- `args[0].Equals`
- `Api.UO.UnsetArm`
- `Api.UO.UnsetDress`
- `Api.UO.Unequip`
- [`bridge.Print`](FR-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](FR-Runtime-Helpers-C#helper-c717484eee38f833))
- `Api.UO.GetProfile`
- `Api.UO.UseFromGround`
- [`ToConsoleValue`](FR-Runtime-Helpers-C#helper-c19541b157b986d7)

Le fichier source contient le code complet ; les extraits exacts suivent.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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
