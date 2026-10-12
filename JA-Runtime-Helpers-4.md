[uk](Runtime-Helpers-4) · [ru](RU-Runtime-Helpers-4) · [en](EN-Runtime-Helpers-4) · [de](DE-Runtime-Helpers-4) · [fr](FR-Runtime-Helpers-4) · [it](IT-Runtime-Helpers-4) · [es](ES-Runtime-Helpers-4) · [zh-tw](ZH-TW-Runtime-Helpers-4) · [ja](JA-Runtime-Helpers-4) · [ko](KO-Runtime-Helpers-4)

# 補助関数 4

内部実装のコードです。単独のスクリプトとして実行できません。

<a id="helper-4e1b1aa3fcc543de"></a>
## `ClassicUO.CSharp.CSharpCallbacks.EventName`

以下の式の値を返します。

**引数:** `value`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:330`.

`private static string EventName(object? value)`

**結果:** `string`.

**結果:** `name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name`.

**呼び出し:** `(Convert.ToString(value) ?? "").Trim`, `Convert.ToString`, `name.StartsWith`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string EventName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        return name.StartsWith("ev", StringComparison.OrdinalIgnoreCase) ? name[2..] : name;
    }
```

<a id="helper-44b170b4329ed744"></a>
## `ClassicUO.Game.GameActions.Print`

示された呼び出しと状態更新を実行します。

**引数:** `world`, `entity`, `message`, `hue`, `type`, `font`, `unicode`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:510`.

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

**呼び出し:** `NormalizeLocalDisplayFont`, `world.MessageManager.HandleMessage`.

**呼び出し:**
- [`ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`](JA-Runtime-Helpers-D#helper-de5905c7df93a0ae): `NormalizeLocalDisplayFont(message, ref font, ref unicode)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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
            NormalizeLocalDisplayFont(message, ref font, ref unicode);

            world.MessageManager.HandleMessage
            (
                entity,
                message,
                entity != null ? entity.Name : "System",
                hue,
                type,
                font,
                entity == null ? TextType.SYSTEM : TextType.OBJECT,
                unicode,
                Settings.GlobalSettings.Language
            );
        }
```

<a id="helper-4571d957b849e02a"></a>
## `ClassicUO.Game.GameActions.RequestPartyLootState`

示された呼び出しと状態更新を実行します。

**引数:** `isLootable`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:569`.

`public static void RequestPartyLootState(bool isLootable)`

**結果:** `void`.

**呼び出し:** `Socket.Send_PartyChangeLootTypeRequest`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyLootState(bool isLootable)
        {
            Socket.Send_PartyChangeLootTypeRequest(isLootable);
        }
```

<a id="helper-4b7402d2aadcd519"></a>
## `ClassicUO.Game.GameActions.UseSkill`

示された呼び出しと状態更新を実行します。

**引数:** `index`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:822`.

`public static void UseSkill(int index)`

**結果:** `void`.

**呼び出し:** `Socket.Send_UseSkill`.

**条件:** `index >= 0`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `enabled`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:586`.

`public void AlwaysRun(int enabled)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.AlwaysRun: no active profile"); return; } ProfileManager.CurrentProfile.AlwaysRun = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (ProfileManager.CurrentProfile == null) { Error("UO.AlwaysRun: no active profile"); return; } ProfileManager.CurrentProfile.AlwaysRun = enabled != 0; ProfileManager.SaveCurrentProfile(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.AlwaysRun: no active profile")`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](JA-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AlwaysRun(int enabled) => Invoke(() =>

        {

            if (ProfileManager.CurrentProfile == null)

            {

                Error("UO.AlwaysRun: no active profile");

                return;

            }



            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;

            ProfileManager.SaveCurrentProfile();

        });
```

<a id="helper-42378e27d1bdc949"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`

以下の条件を確認し、示された結果を返します。

**引数:** `x`, `y`, `predicate`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3882`.

`private bool AnyTileAt(int x, int y, Func<GameObject, bool> predicate)`

**結果:** `bool`.

**結果:** `false`; `true`.

**呼び出し:** `_world.Map.GetTile`, `predicate`.

**条件:** `_world.Map == null`; `predicate(tile)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1788`.

`public void BookClearText()`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookClearText: no open book."); return; } if (!book.YokoTryClearText()) Error("UO.BookClearText: the open book is read-only."); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookClearText: no open book."); return; } if (!book.YokoTryClearText()) Error("UO.BookClearText: the open book is read-only."); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](JA-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookClearText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookClearText: the open book is read-only.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void BookClearText() => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookClearText: no open book."); return; }

            if (!book.YokoTryClearText())

                Error("UO.BookClearText: the open book is read-only.");

        });
```

<a id="helper-49eba810446d32e3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`

示された呼び出しと状態更新を実行します。

**引数:** `title`, `author`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1767`.

`public void BookSetHeader(string title, string author)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetHeader: no open book."); return; } if (!book.YokoTrySetHeader(title, author)) Error("UO.BookSetHeader: the open book is read-only or cannot be edited."); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetHeader: no open book."); return; } if (!book.YokoTrySetHeader(title, author)) Error("UO.BookSetHeader: the open book is read-only or cannot be edited."); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](JA-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetHeader: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetHeader: the open book is read-only or cannot be edited.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void BookSetHeader(string title, string author) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetHeader: no open book."); return; }

            if (!book.YokoTrySetHeader(title, author))

                Error("UO.BookSetHeader: the open book is read-only or cannot be edited.");

        });
```

<a id="helper-44335a6fff696da5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:622`.

`public int CanChangeName(int id)`

**結果:** `int`.

**結果:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.World.Get`](JA-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsRenamable == true ? 1 : 0);
```

<a id="helper-475068583e9a6c9f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`

以下の式の値を返します。

**引数:** `tradeNumber`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:272`.

`public int CancelTrade(int tradeNumber)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; // The session trade owns cancellation, independently of its view. gump.Dispose(); return 1; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; // The session trade owns cancellation, independently of its view. gump.Dispose(); return 1; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](JA-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:694`.

`public void ClearMenuHooks()`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearMenuHooks)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearMenuHooks)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

<a id="helper-40ed9d7a0d4279ba"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`

以下の式の値を返します。

**引数:** `gump`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2865`.

`bool MatchesType(Gump gump)`

**結果:** `bool`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `group`, `value`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3499`.

`public string[] ConvertTileFlags(int group, long value)`

**結果:** `string[]`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group != 1 && group != 2) return Array.Empty<string>(); ulong flags = unchecked((ulong)value); return Enum.GetValues<TileFlag>() .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag) .Select(flag => flag.ToString()) .ToArray(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group != 1 && group != 2) return Array.Empty<string>(); ulong flags = unchecked((ulong)value); return Enum.GetValues<TileFlag>() .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag) .Select(flag => flag.ToString()) .ToArray(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `enabled`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3280`.

`public void EnableMove(bool enabled)`

**結果:** `void`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

<a id="helper-43e7c07e39ca820d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`

以下の式の値を返します。

**引数:** `x`, `y`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2671`.

`public int FindAtCoord(int x, int y)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); if (_world.Player == null || _world.Player.IsDestroyed || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue) return 0; foreach (Item item in _world.Items.Values) { // Contained/equipped items store gump or equipment coordinates, // which must never match a query for a world cell. if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)) RegisterFound(item); } foreach (Mobile mobile in _world.Mobiles.Values) { if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)) RegisterFound(mobile); } return _findItem; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); if (_world.Player == null || _world.Player.IsDestroyed || (uint)x > ushort.MaxValue || (uint)y > ushort.MaxValue) return 0; foreach (Item item in _world.Items.Values) { // Contained/equipped items store gump or equipment coordinates, // which must never match a query for a world cell. if (item.OnGround && !item.IsDestroyed && item.X == x && item.Y == y && !State.IgnoredSerials.Contains(unchecked((int)item.Serial)) && !ignoredTypes.Matches(item.Graphic, item.Hue)) RegisterFound(item); } foreach (Mobile mobile in _world.Mobiles.Values) { if (!mobile.IsDestroyed && mobile.X == x && mobile.Y == y && !State.IgnoredSerials.Contains(unchecked((int)mobile.Serial)) && !ignoredTypes.Matches(mobile.Graphic, mobile.Hue)) RegisterFound(mobile); } return _findItem; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](JA-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(item)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(item)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `entity`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1033`.

`private static string FormatObjectInfo(Entity entity)`

**結果:** `string`.

**呼び出し:** `entity.GetType`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string FormatObjectInfo(Entity entity)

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

            return entity switch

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

        }
```

<a id="helper-49a0c99032e6375c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:227`.

`public int GetDistance(int id)`

**結果:** `int`.

**結果:** `WithEntity(id, e => e.Distance)`.

**呼び出し:** `WithEntity`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](JA-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Distance)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

<a id="helper-47e84a41a8f0c276"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:201`.

`public int GetFindVertical()`

**結果:** `int`.

**結果:** `State.FindVertical`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFindVertical() => State.FindVertical;
```

<a id="helper-4f25c3323732446c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`

以下の式の値を返します。

**引数:** `tradeNumber`, `containerNumber`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:249`.

`public int GetTradeContainer(int tradeNumber, int containerNumber)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return containerNumber == 1 ? (int)(gump?.ID1 ?? 0) : containerNumber == 2 ? (int)(gump?.ID2 ?? 0) : 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return containerNumber == 1 ? (int)(gump?.ID1 ?? 0) : containerNumber == 2 ? (int)(gump?.ID2 ?? 0) : 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](JA-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:620`.

`public int GetYellowBar(int id)`

**結果:** `int`.

**結果:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.World.Get`](JA-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

<a id="helper-4279efbf302dcf28"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:582`.

`public int Hidden(int id)`

**結果:** `int`.

**結果:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.World.Get`](JA-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

<a id="helper-44f3cc04fa63cc80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`

以下の式の値を返します。

**引数:** `spellId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2467`.

`public int IsActiveSpell(int spellId)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsActiveSpell(int spellId) => Invoke(() =>

            spellId > 0 && spellId <= ushort.MaxValue && _world.ActiveSpellIcons.IsActive((ushort)spellId) ? 1 : 0);
```

<a id="helper-4f578f760acfda3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

以下の条件を確認し、示された結果を返します。

**引数:** `id`, `amount`, `targetContainerId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1140`.

`public int MoveItem(int id, int amount, int targetContainerId)`

**結果:** `int`.

**結果:** `moved ? 1 : 0`.

**呼び出し:** `Invoke`, `Wait`.

**条件:** `moved && State.GrabDelay > 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { // Keep the implicit grab-bag default for bridge callers, but never // silently redirect an explicitly requested missing destination. int destination = targetContainerId; if (destination == 0) destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0); if (destination == 0) destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0); return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { // Keep the implicit grab-bag default for bridge callers, but never // silently redirect an explicitly requested missing destination. int destination = targetContainerId; if (destination == 0) destination = (int)(ProfileManager.CurrentProfile?.GrabBagSerial ?? 0); if (destination == 0) destination = (int)(_world.Player?.FindItemByLayer(Layer.Backpack)?.Serial ?? 0); return destination != 0 && TryMoveItemRequest(id, amount, destination, -1, -1, 0); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](JA-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest(id, amount, destination, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `layer`, `mobileId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:268`.

`public int ObjAtLayerEx(int layer, int mobileId)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.World.Get`](JA-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)mobileId))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayerEx(int layer, int mobileId) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)((_world.Get(unchecked((uint)mobileId)) as Mobile)?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```

<a id="helper-4dd2b45d8ec7b8b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1549`.

`public void PartyDeclineInvite()`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Party.Inviter == 0) return; NetClient.Socket.Send_PartyDecline(_world.Party.Inviter); _world.Party.Inviter = 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Party.Inviter == 0) return; NetClient.Socket.Send_PartyDecline(_world.Party.Inviter); _world.Party.Inviter = 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `msg`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1826`.

`public void Print(string msg)`

**結果:** `void`.

**呼び出し:** `PrintClientMessage`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`](JA-Runtime-Helpers-9#helper-96ad213a51cad3f5): `PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Print(string msg) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, msg);
```

<a id="helper-4ae64a5b7df51418"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`

示された呼び出しと状態更新を実行します。

**引数:** `text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:126`.

`private void ReportStatus(string text)`

**結果:** `void`.

**呼び出し:** `_manager.SetStatus`.

**呼び出し:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetStatus`](JA-Runtime-Helpers-6#helper-6b9eab740c7de9ea): `_manager.SetStatus(text, _scriptKey)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void ReportStatus(string text) => _manager.SetStatus(text, _scriptKey);
```

<a id="helper-40bf33ad295e7cf3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SkillBaseVal`

以下の式の値を返します。

**引数:** `skillId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2079`.

`public int SkillBaseVal(int skillId)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].BaseFixed : 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].BaseFixed : 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `skillId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2072`.

`public int SkillVal(int skillId)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].ValueFixed : 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { int index = skillId - 1; return _world.Player?.Skills != null && index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index].ValueFixed : 0; })`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1797`.

`public void TextClear()`

**結果:** `void`.

**呼び出し:** `_textWindow.Clear`, `Invoke`.

**条件:** `_textWindowOpen`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => YokoTextWindowGump.Show(_world, _textWindow))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => YokoTextWindowGump.Show(_world, _textWindow))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](JA-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void TextClear()

        {

            _textWindow.Clear();

            if (_textWindowOpen)

                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));

        }
```

<a id="helper-4686b5dd3eb62057"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1444`.

`public void UseSecondaryAbility()`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.UseSecondaryAbility(_world))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.UseSecondaryAbility(_world))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.GameActions.UseSecondaryAbility`](JA-Runtime-Helpers-B#helper-b9fcdf6fcf0df505): `GameActions.UseSecondaryAbility(_world)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UseSecondaryAbility() => Invoke(() => GameActions.UseSecondaryAbility(_world));
```

<a id="helper-4cef1158a04f6ad1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`

以下の条件を確認し、示された結果を返します。

**引数:** `type`, `color`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:817`.

`public int UseType(int type, int color)`

**結果:** `int`.

**結果:** `id`.

**呼び出し:** `FindType`, `UseObject`.

**条件:** `id != 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](JA-Runtime-Helpers-0#helper-045e1b40d9b8d484): `FindType(type, color, -1, State.FindDistance, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#helper-712e0fa86f80746d): `UseObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `parameters`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3126`.

`public void WaitMenu(params string[] parameters)`

**結果:** `void`.

**呼び出し:** `_manager.AddMenuHook`.

**条件:** `parameters == null`.

**呼び出し:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`](JA-Runtime-Helpers-0#helper-0ce17ebbc2147ae8): `_manager.AddMenuHook(parameters[i], parameters[i + 1], false)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(params string[] parameters)

        {

            if (parameters == null)

                return;

            for (int i = 0; i + 1 < parameters.Length; i += 2)

                _manager.AddMenuHook(parameters[i], parameters[i + 1], false);

        }
```

<a id="helper-420b99a36e4f00e2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:171`.

`public int WorldNumber`

**結果:** `int`.

**結果:** `Invoke(() => _world.MapIndex)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.MapIndex)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.MapIndex)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WorldNumber => Invoke(() => _world.MapIndex);
```

<a id="helper-4c86e11fb38a9bef"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AddUserStatic`

示された呼び出しと状態更新を実行します。

**引数:** `id`, `graphic`, `x`, `y`, `z`, `hue`, `map`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:783`.

`internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**結果:** `void`.

**呼び出し:** `Math.Clamp`.

**条件:** `id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

<a id="helper-42ecb33ecbdede57"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ClearGumpAutomation`

示された呼び出しと状態更新を実行します。

**引数:** `selector`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoGumpAutomation.cs:75`.

`internal void ClearGumpAutomation(string selector = null)`

**結果:** `void`.

**呼び出し:** `_gumpAutoControls.RemoveAll`, `_gumpAutoButtons.RemoveAll`.

内部実装のコードです。単独のスクリプトとして実行できません。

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
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptState`

以下の式の値を返します。

**引数:** `index`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2813`.

`internal int GetScriptState(int index)`

**結果:** `int`.

**結果:** `script == null ? 0 : script.IsPaused ? 2 : 1`.

**呼び出し:** `ElementAt`, `RunningScripts`.

**呼び出し:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](JA-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](JA-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal int GetScriptState(int index)
        {
            YokoRunningScript script = ElementAt(RunningScripts(), index);
            return script == null ? 0 : script.IsPaused ? 2 : 1;
        }
```

<a id="helper-48ca1c395b352c73"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.IsRunning`

以下の式の値を返します。

**引数:** `key`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2149`.

`public bool IsRunning(string key)`

**結果:** `bool`.

**呼び出し:** `FindProcedure`, `_running.TryGetValue`.

**呼び出し:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedure`](JA-Runtime-Helpers-D#helper-d3eae68c6c4c13a8): `FindProcedure(key)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public bool IsRunning(string key)
        {
            YokoProcedureInfo procedure = FindProcedure(key);
            return procedure != null
                && _running.TryGetValue(procedure.Key, out YokoRunningScript script)
                && !script.Cancellation.IsCancellationRequested;
        }
```

<a id="helper-457dcf1a45c0dae1"></a>
## `ClassicUO.Game.UI.Gumps.Gump.Dispose`

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:53`.

`public override void Dispose()`

**結果:** `void`.

**呼び出し:** `state.Dispose`, `World.Items.Get`, `base.Dispose`.

**条件:** `SessionState is { } state`; `it != null && it.Opened`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `value`, `wordIndex`, `delimiter`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:42`.

`private static string GetWord(string value,int wordIndex,string delimiter)`

**結果:** `string`.

**結果:** `wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty`.

**呼び出し:** `SplitWords`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](JA-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<a id="helper-4166d51365284e2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

示された呼び出しと状態更新を実行します。

**引数:** `color`, `msg`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5337`.

`public void CharPrint(int color, string msg)`

**結果:** `void`.

**呼び出し:** `CharPrint`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](JA-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a id="helper-49dc839cfccb5dba"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

示された呼び出しと状態更新を実行します。

**引数:** `name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3916`.

`public void Click(InjectionValue name)`

**結果:** `void`.

**呼び出し:** `ObjectChecked`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](JA-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](JA-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<a id="helper-4dcd733ce7a28781"></a>
## `InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`

示された呼び出しと状態更新を実行します。

**引数:** `values`, `buttons`, `depth`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3129`.

`private static void CollectGumpButtons(InjectionValue[] values, List<int> buttons, int depth = 0)`

**結果:** `void`.

**呼び出し:** `CollectGumpButtons`, `value.String.Contains`, `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`, `value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`, `value.String.Split`, `buttons.Add`, `NumberConversions.ToInt`.

**条件:** `depth > 32`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String && (value.String.Contains('|') || value.String.Contains(','))`; `buttons.Count > 256`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](JA-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(value.Array, buttons, depth + 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](JA-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(value.String.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries) .Select(part => new InjectionValue(part.Trim())).ToArray(), buttons, depth + 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の条件を確認し、示された結果を返します。

**引数:** `name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3623`.

`public string ContainerOf(InjectionValue name)`

**結果:** `string`.

**結果:** `"0xFFFFFFFF"`; `$"0x{containerId:X8}"`; `"0x00000000"`.

**呼び出し:** `TryGetObject`, `bridge.ContainerOf`.

**条件:** `TryGetObject(name, out int id)`; `containerId < 0`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](JA-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](JA-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1784`.

**結果:** `new InjectionValue(liveText)`; `new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty)`.

**条件:** `!string.IsNullOrEmpty(liveText)`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](JA-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1996`.

**結果:** `new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](JA-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<a id="helper-496cd933fe013ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1385`.

**結果:** `new InjectionValue(bridge.FindQuantity())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](JA-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<a id="helper-4b08700f5a626ef4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1540`.

**結果:** `new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](JA-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getignorelist":

                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-423bfec096c42647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1874`.

**結果:** `new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](JA-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](JA-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<a id="helper-41bd3a14bc8cc243"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1579`.

**結果:** `new InjectionValue(bridge.GetSkillValue(Text(0), false, true))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](JA-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<a id="helper-413947896508f798"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1583`.

**結果:** `new InjectionValue(bridge.GetStatLockState(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`](JA-Runtime-Helpers-F#helper-f0be3ce657e88344): `bridge.GetStatLockState(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getstatlockstate": return new InjectionValue(bridge.GetStatLockState(Arg(0)));
```

<a id="helper-4d5a2ca7814a1250"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1428`.

`new []`

**結果:** `[]`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](JA-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1678`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](JA-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<a id="helper-4f9734a5644faf2e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1249`.

**結果:** `new InjectionValue(bridge.IsNpc(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](JA-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<a id="helper-4229dc78479af25d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1298`.

**結果:** `new InjectionValue(bridge.LastStatus)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](JA-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<a id="helper-4af8e6f6754d7046"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1552`.

**結果:** `new InjectionValue(bridge.CanChangeName(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](JA-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<a id="helper-4bd96a4eb4b62879"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1624`.

**結果:** `new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](JA-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(7)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<a id="helper-4716b8fce85d4337"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1505`.

**結果:** `new InjectionValue(bridge.Race)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](JA-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "race": return new InjectionValue(bridge.Race);
```

<a id="helper-4fdf839bc9bfac86"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1768`.

`(removed) RemoveUserStatic(id)`

**結果:** `(removed)`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`](JA-Runtime-Helpers-3#helper-317327557b75a109): `bridge.RemoveUserStatic(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1586`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`](JA-Runtime-Helpers-C#helper-c9d10f51d414e453): `bridge.RequestStats(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "requeststats": bridge.RequestStats(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-4467855f6896290e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1979`.

**結果:** `InjectionValue.Unit`.

**条件:** `string.IsNullOrWhiteSpace(Text(1))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](JA-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe): `SetEvent(arguments[0], InjectionValue.False)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](JA-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(arguments[0], InjectionValue.True, InjectionValue.True, arguments[1])`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1680`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](JA-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<a id="helper-4b1bdd32ce5382e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1555`.

**結果:** `new InjectionValue(bridge.UseVirtue(Text(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](JA-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<a id="helper-42d052e9ec1072e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3076`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<a id="helper-44f2ee4f5c0a76b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2878`.

**条件:** `arguments.Length == 0`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](JA-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](JA-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](JA-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3066`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](JA-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<a id="helper-4d33b58c3cd2975f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2904`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](JA-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<a id="helper-42d2b3d13c72f52c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3070`.

**条件:** `arguments.Length > 0`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](JA-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](JA-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a id="helper-4fd7b8a00bff2d01"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindAnyType`

以下の条件を確認し、示された結果を返します。

**引数:** `distanceValue`, `typeMask`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5042`.

`private int FindAnyType(InjectionValue distanceValue, InjectionValue typeMask)`

**結果:** `int`.

**結果:** `0`.

**呼び出し:** `ResolveCompactDistance`, `ParseTypeMask`, `bridge.GetIgnoreList`, `state.IgnoreTypeLists.FilterFor`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id)

                .FirstOrDefault`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy(id => bridge.GetDistance(id)).ThenBy`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => types.Contains(bridge.GetGraphics(id)))

                .OrderBy`, `bridge.GetMobiles()

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where`.

**条件:** `types.Count == 0`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](JA-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`](JA-Runtime-Helpers-F#helper-fa5b876104294249): `ParseTypeMask(typeMask)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](JA-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](JA-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](JA-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](JA-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](JA-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](JA-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5178`.

`public int FindCount()`

**結果:** `int`.

**結果:** `bridge.FindCount()`.

**呼び出し:** `bridge.FindCount`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`](JA-Runtime-Helpers-7#helper-79059a23d493a690): `bridge.FindCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```

<a id="helper-4c39f6d71e8788ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

以下の条件を確認し、示された結果を返します。

**引数:** `type`, `color`, `containerId`, `range`, `recursive`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4622`.

`public string FindType(int type, int color, int containerId, int range, bool recursive)`

**結果:** `string`.

**結果:** `string.Empty`; `NumberConversions.ToHex(result)`.

**呼び出し:** `bridge.FindType`, `NumberConversions.ToHex`.

**条件:** `result == 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](JA-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, containerId, range, recursive)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(result)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3619`.

`public string GetColor(InjectionValue id)`

**結果:** `string`.

**結果:** `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.

**呼び出し:** `NumberConversions.ToHex`, `bridge.GetColor`, `GetObject`.

**呼び出し:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](JA-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<a id="helper-46bac35298d35e8b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

以下の式の値を返します。

**引数:** `id1`, `x2`, `y2`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3582`.

`public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)`

**結果:** `int`.

**結果:** `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.

**呼び出し:** `GetObject`, `bridge.GetX`, `bridge.GetY`, `GetDistance`, `NumberConversions.ToInt`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(obj1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(obj1)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](JA-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x2)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y2)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `gumpId`, `identifier`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3235`.

`public InjectionValue GetGump(int gumpId, string identifier)`

**結果:** `InjectionValue`.

**結果:** `GetGump(gumpId, identifier, -1)`.

**呼び出し:** `GetGump`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGump`](JA-Runtime-Helpers-9#helper-99db0597cb789c7d): `GetGump(gumpId, identifier, -1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

<a id="helper-44f0788249c91f56"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLocked`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3782`.

`public int GetLocked(InjectionValue id)`

**結果:** `int`.

**結果:** `bridge.GetLocked(GetObject(id))`.

**呼び出し:** `bridge.GetLocked`, `GetObject`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<a id="helper-46d993294172dfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

以下の条件を確認し、示された結果を返します。

**引数:** `x`, `y`, `map`, `index`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6205`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)`

**結果:** `InjectionValue`.

**結果:** `new InjectionValue(Array.Empty<InjectionValue>())`.

**呼び出し:** `NumberConversions.ToInt`, `bridge.GetStaticTiles`, `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `BuildWorldTileRecord`.

**条件:** `tileIndex < 0 || tileIndex >= statics.Length / 3`.

**呼び出し:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](JA-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](JA-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `x`, `y`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6182`.

`public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)`

**結果:** `InjectionValue`.

**結果:** `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.

**呼び出し:** `GetWorldCell`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](JA-Runtime-Helpers-9#helper-978e46889e86680e): `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

<a id="helper-40017d6d528c3ba6"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

示された呼び出しと状態更新を実行します。

**引数:** `key`, `count`, `delay`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5278`.

`public void KeyPress(int key, int count, int delay)`

**結果:** `void`.

**呼び出し:** `bridge.KeyPress`, `bridge.Wait`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](JA-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `identifier`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3231`.

`public InjectionValue LastGump(string identifier)`

**結果:** `InjectionValue`.

**結果:** `LastGump(identifier, -1)`.

**呼び出し:** `LastGump`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](JA-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a id="helper-401eee3cd0f92b94"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

以下の式の値を返します。

**引数:** `id`, `amount`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4474`.

`public int MoveItem(InjectionValue id, InjectionValue amount)`

**結果:** `int`.

**結果:** `CompactMoveItem(new[] { id, amount })`.

**呼び出し:** `CompactMoveItem`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](JA-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a id="helper-420f7647ab5de84e"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

示された呼び出しと状態更新を実行します。

**引数:** `id`, `timeout`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3931`.

`public void OpenContainer(InjectionValue id, InjectionValue timeout)`

**結果:** `void`.

**呼び出し:** `bridge.OpenContainer`, `GetObject`, `NumberConversions.ToInt`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](JA-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id, InjectionValue timeout) => bridge.OpenContainer(GetObject(id), NumberConversions.ToInt(timeout));
```

<a id="helper-49017d38d65f4f75"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

示された呼び出しと状態更新を実行します。

**引数:** `key`, `count`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5274`.

`public void Press(int key, int count)`

**結果:** `void`.

**呼び出し:** `KeyPress`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](JA-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a id="helper-4c2c34ebac4ab5a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Print`

示された呼び出しと状態更新を実行します。

**引数:** `msg`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5326`.

`public void Print(InjectionValue msg)`

**結果:** `void`.

**呼び出し:** `bridge.Print`, `msg.ToString`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a id="helper-4c8b1074e87c7147"></a>
## `InjectionScript.Runtime.InjectionApiUO.ServerPrint`

示された呼び出しと状態更新を実行します。

**引数:** `message`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5323`.

`public void ServerPrint(string message)`

**結果:** `void`.

**呼び出し:** `bridge.ServerPrint`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](JA-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<a id="helper-4024f7cce074d2cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

示された呼び出しと状態更新を実行します。

**引数:** `name`, `value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3537`.

`public void Set(string name, int value)`

**結果:** `void`.

**呼び出し:** `name.Equals`, `bridge.SetFindDistance`, `bridge.SetGrabDelay`.

**条件:** `name.Equals("finddistance", StringComparison.OrdinalIgnoreCase)`; `name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase)`; `name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](JA-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](JA-Runtime-Helpers-9#helper-99c1232bc8992938): `bridge.SetGrabDelay(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `index`, `identifier`, `id`, `value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2517`.

`private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)`

**結果:** `InjectionValue`.

**呼び出し:** `access.SetGumpValueAtIndex`, `bridge.TrySetGumpValue`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`](JA-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8): `bridge.TrySetGumpValue(index, identifier, id, value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)

            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)

                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-4dc7a96757270342"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetMulPath`

示された呼び出しと状態更新を実行します。

**引数:** `pathValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6336`.

`public void SetMulPath(InjectionValue pathValue)`

**結果:** `void`.

**呼び出し:** `pathValue.ToString`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `pathValue.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<a id="helper-41d6f60b1ca1b7a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksDead`

以下の条件を確認し、示された結果を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3360`.

`public int TicksDead()`

**結果:** `int`.

**結果:** `ticksDead`.

**呼び出し:** `bridge.Dead`, `Timer`.

**条件:** `bridge.Dead() != 0 && ticksDead == 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](JA-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](JA-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3288`.

`public int TradeCount()`

**結果:** `int`.

**結果:** `bridge.TradeCount()`.

**呼び出し:** `bridge.TradeCount`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](JA-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<a id="helper-4b34b4cd7f79f627"></a>
## `InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`

示された呼び出しと状態更新を実行します。

**引数:** `skillNameOrObjectId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5556`.

`private void TriggerWaitAction(InjectionValue skillNameOrObjectId)`

**結果:** `void`.

**呼び出し:** `Math.Abs`, `.Trim`, `ConvertSkillName`, `UseSkillCore`, `TryGetObject`, `UseObject`.

**条件:** `skillNameOrObjectId.Kind == InjectionValueKind.Integer && skillNameOrObjectId.Integer == 0`; `skillNameOrObjectId.Kind == InjectionValueKind.Decimal && Math.Abs(skillNameOrObjectId.Decimal) < double.Epsilon`; `skillNameOrObjectId.Kind == InjectionValueKind.String`; `value.Length == 0 || value == "0"`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](JA-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](JA-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(value)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](JA-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(skillNameOrObjectId, out int objectId)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](JA-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(objectId)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5601`.

`public void UnsetDress(string name)`

**結果:** `void`.

**呼び出し:** `dressSets.Remove`, `SystemMessage`.

**呼び出し:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](JA-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<a id="helper-44a32e59a82edc3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

以下の式の値を返します。

**引数:** `abilityId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5892`.

`public int UseAbility(int abilityId)`

**結果:** `int`.

**結果:** `bridge.UseAbility(abilityId)`.

**呼び出し:** `bridge.UseAbility`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](JA-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a id="helper-488264956963e523"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`

以下の条件を確認し、示された結果を返します。

**引数:** `skillName`, `target`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5773`.

`public int UseSkillAtTarget(InjectionValue skillName, InjectionValue target)`

**結果:** `int`.

**結果:** `0`; `1`.

**呼び出し:** `ConvertSkillName`, `skillName.ToString`, `SystemMessage`, `GetObject`, `WaitTargetObject`, `bridge.UseSkill`, `bridge.CancelTarget`, `Timer`.

**条件:** `!skillId.HasValue`; `targetSerial <= 0`; `accepted == 0`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`](JA-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7): `ConvertSkillName(skillName.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `skillName.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Unknown action skill name")`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(target)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.UseSkill: invalid target.")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](JA-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(targetSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`](JA-Runtime-Helpers-D#helper-de012349ac43ec5f): `bridge.UseSkill(skillId.Value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](JA-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](JA-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `type`, `color`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3973`.

`public int UseType(string type, int color)`

**結果:** `int`.

**結果:** `UseType(ResolveType(type), color)`.

**呼び出し:** `UseType`, `ResolveType`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](JA-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a id="helper-4765b1a464e17a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`

示された呼び出しと状態更新を実行します。

**引数:** `id`, `type`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4241`.

`public void WaitTargetObjectType(InjectionValue id, InjectionValue type)`

**結果:** `void`.

**呼び出し:** `WaitTargetObjectType`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObjectType`](JA-Runtime-Helpers-8#helper-8cc3fe90ea182ad3): `WaitTargetObjectType(id, type, new InjectionValue(-1))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObjectType(InjectionValue id, InjectionValue type)

            => WaitTargetObjectType(id, type, new InjectionValue(-1));
```

<a id="helper-4cb2d937f897bccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetType`

示された呼び出しと状態更新を実行します。

**引数:** `type`, `color`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4216`.

`public void WaitTargetType(int type, int color)`

**結果:** `void`.

**呼び出し:** `bridge.FindType`, `SystemMessage`, `bridge.CancelNextTarget`, `bridge.WaitTargetObject`.

**条件:** `item <= 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](JA-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](JA-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](JA-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `delay`, `menuCount`, `blockMenu`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3311`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu)`

**結果:** `int`.

**結果:** `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

**呼び出し:** `WaitingForMenu`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](JA-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu) => WaitingForMenu(delay, menuCount, blockMenu, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a id="helper-4dcc541a5551130a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:815`.

`values`

**結果:** `values`.

**呼び出し:** `AddUserStatic`, `NumberConversions.ToInt`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](JA-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<a id="helper-40c20bfd791b7655"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [ClearClassMask]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:38`.

`args`

**結果:** `args`.

**結果:** `new InjectionValue(ClearClassMask(ReadClassName(args[0])))`.

**呼び出し:** `ClearClassMask`, `ReadClassName`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ClearClassMask`](JA-Runtime-Helpers-0#helper-05e4c63b67c51d20): `ClearClassMask(ReadClassName(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadClassName`](JA-Runtime-Helpers-F#helper-f745a2499208f808): `ReadClassName(args[0])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(ClearClassMask(ReadClassName(args[0])))
```

<a id="helper-4bfb8e5a4900a6cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:418`.

`values`

**結果:** `values`.

**結果:** `CompactFindTypeExtended(values)`.

**呼び出し:** `CompactFindTypeExtended`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](JA-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a id="helper-431cdec450491481"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**結果:** `serial`.

**結果:** `bridge.GetLocked(serial)`.

**呼び出し:** `bridge.GetLocked`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-417c2f66cdb83cef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1057`.

**結果:** `bridge.GetNotoriety(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](JA-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-4dfec3eef4a41a42"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**結果:** `serial`.

**結果:** `bridge.GetLocked(serial)`.

**呼び出し:** `bridge.GetLocked`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](JA-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-4d4178d005117dde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**結果:** `bridge.PoisonResistance`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](JA-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-4469d9c3922925cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsHidden]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1061`.

`serial`

**結果:** `serial`.

**結果:** `bridge.Hidden(serial)`.

**呼び出し:** `bridge.Hidden`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](JA-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-48cbd977f7ddfd97"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:754`.

`values`

**結果:** `values`.

**結果:** ``.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](JA-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-459ab911d199795e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Z]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1055`.

**結果:** `bridge.GetZ(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetZ(bridge.Self)
```

<a id="helper-4f59834924636595"></a>
## `InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`

以下の条件を確認し、示された結果を返します。

**引数:** `command`, `args`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:43`.

`private bool TryHandleLegacyConsoleCommand(string command, string[] args)`

**結果:** `bool`.

**結果:** `true`; `false`.

**呼び出し:** `command.ToLowerInvariant`, `bridge.RequestInteractiveHideTarget`, `bridge.ClientHide`, `ToConsoleValue`, `Api.UO.UseSkillAtTarget`, `Api.UO.UseSkill`, `Api.UO.MoveItem`, `Api.UO.GetX`.

**条件:** `args.Length > 1`; `args.Length != 0`; `args.Length < 1 || args.Length > 2`; `args.Length == 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](JA-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](JA-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(ToConsoleValue(args[0]).Integer)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](JA-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](JA-Runtime-Helpers-4#helper-488264956963e523): `Api.UO.UseSkillAtTarget(new InjectionValue("Poisoning"), new InjectionValue(args[0]))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](JA-Runtime-Helpers-3#helper-3ebd18055033b48c): `Api.UO.UseSkill("Poisoning")`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](JA-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `Api.UO.MoveItem(item, new InjectionValue(0), new InjectionValue("ground"), new InjectionValue(Api.UO.GetX()), new InjectionValue(Api.UO.GetY()), new InjectionValue(Api.UO.GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](JA-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `Api.UO.GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](JA-Runtime-Helpers-2#helper-20df63e0a5a77e91): `Api.UO.GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-7#helper-7c2c437d03dd3523): `Api.UO.GetZ()`.
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](JA-Runtime-Helpers-9#helper-9e425a6d23b4daea): `Api.UO.SetReceivingContainer(args.Length > 0 ? args[0] : "lastobject")`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](JA-Runtime-Helpers-6#helper-6e1579df57826268): `Api.UO.UnsetReceivingContainer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](JA-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-2#helper-2a5f4d88b41ec552): `Api.UO.Grab(1, args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-2#helper-2a5f4d88b41ec552): `Api.UO.Grab(NumberConversions.ToInt(args[0]), args[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(args[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-7#helper-747b55d2b75aa6dd): `Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]))`.
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](JA-Runtime-Helpers-5#helper-567496b6d9607570): `Api.UO.Grab(new InjectionValue(args[0]), new InjectionValue(args[1]), new InjectionValue(args[2]), new InjectionValue(args[3]))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`](JA-Runtime-Helpers-E#helper-eda7eea71c434f7f): `bridge.TargetLast()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`](JA-Runtime-Helpers-3#helper-3762872d9bf17b0c): `bridge.AttackLast()`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](JA-Runtime-Helpers-E#helper-e9e9969b9c5d6118): `Api.UO.UnsetArm(args.Length > 0 ? args[0] : "default")`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](JA-Runtime-Helpers-4#helper-49cbd857b7f6fb4b): `Api.UO.UnsetDress(args.Length > 0 ? args[0] : "default")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Hat")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Ring")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Ear")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Api.UO.Unequip("Neck")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](JA-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `Api.UO.GetProfile(new InjectionValue(args.Length > 0 ? args[0] : "lasttarget"))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](JA-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `Api.UO.UseFromGround(ToConsoleValue(args[0]), ToConsoleValue(args[1]))`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](JA-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(args[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](JA-Runtime-Helpers-7#helper-7c3322fdf58085fd): `Api.UO.UseFromGround(ToConsoleValue(args[0]))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print("ClassicUO — Bad Newbie & C# Scripts IDE")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print("Native UO commands are available through UO.Exec and UO.*. Use C# scripts in Autoload.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](JA-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print($"{command}: obsolete native-client patch; ClassicUO does not require it.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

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
// …
                    if (args.Length != 0)
                        throw new NativeSubrutineException($"Usage: {command}");
// …
                    if (args.Length < 1 || args.Length > 2)
                        throw new NativeSubrutineException("Usage: usefromground type [color]");
// …
                    if (args.Length > 1)
                        throw new NativeSubrutineException("Usage: hide [serial]");
                    if (args.Length == 0)
// …
                    return true;
// …
                    if (args.Length > 0)
// …
                    return true;
// …
                    return true;
// …
                    return true;
// …
                    return true;
// …
                    if (args.Length == 0)
// …
                        if (bridge.RequestInteractiveGrabTarget() == 0)
                            throw new NativeSubrutineException("grab without an object is available only as an interactive game-window command.");
// …
                    else if (args.Length == 1)
// …
                    else if (args.Length == 2)
// …
                    else if (args.Length == 3)
// …
                    else if (args.Length == 4)
// …
                        throw new NativeSubrutineException("Usage: grab [object] or grab amount object [container [timeout]]");
// …
                    return true;
// …
                    if (args.Length != 0)
                        throw new NativeSubrutineException("Usage: lasttarget");
// …
                    return true;
// …
                    if (args.Length != 0)
                        throw new NativeSubrutineException("Usage: attacklast");
// …
                    return true;
// …
```

完全なコードはソースファイルにあります。以下は正確な抜粋です。
