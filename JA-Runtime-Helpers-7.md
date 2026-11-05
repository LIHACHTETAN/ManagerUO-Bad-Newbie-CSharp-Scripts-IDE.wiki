[Українська](Runtime-Helpers-7) · [Русский](RU-Runtime-Helpers-7) · [English](EN-Runtime-Helpers-7) · [Deutsch](DE-Runtime-Helpers-7) · [Français](FR-Runtime-Helpers-7) · [Italiano](IT-Runtime-Helpers-7) · [Español](ES-Runtime-Helpers-7) · [繁體中文](ZH-TW-Runtime-Helpers-7) · [日本語](JA-Runtime-Helpers-7) · [한국어](KO-Runtime-Helpers-7)

# 補助関数 7

内部実装のコードです。単独のスクリプトとして実行できません。

<a id="helper-70d5a8bfb8058b88"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:412`.

**結果:** `true`.

**呼び出し:**
- [`ClassicUO.CSharp.CSharpCallbacks.IsRunning`](JA-Runtime-Helpers-B#classicuocsharpcsharpcallbacksisrunning): `IsRunning(runningName)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

<a id="helper-7695f77f11e1d761"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:426`.

`when Length== 1:
                string routine = Convert.ToString(arguments[0]) ?? ""`

**結果:** `when`.

**呼び出し:** `Convert.ToString`.

**呼び出し:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](JA-Runtime-Helpers-8#classicuocsharpcsharpcallbacksexists): `Exists(routine)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Cancel`](JA-Runtime-Helpers-2#classicuocsharpcsharpcallbackscancel): `Cancel(routine)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

<a id="helper-7d7058e815357301"></a>
## `ClassicUO.CSharp.CSharpCallbacks.HandlerName`

示された呼び出しと状態更新を実行します。

**引数:** `object? value`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:335`.

`private static string HandlerName(object? value)`

**結果:** `string`.

**条件:**

- `name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**呼び出し:**

- `(Convert.ToString(value) ?? "").Trim`
- `Convert.ToString`
- `name.StartsWith`
- `name[5..].Trim`
- `name[6..].Trim`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string HandlerName(object? value)
    {
        string name = (Convert.ToString(value) ?? "").Trim();
        if (name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)) return name[5..].Trim();
        if (name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)) return name[6..].Trim();
        return name;
    }
```


<a id="helper-73460fb3f74c0e45"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`

示された呼び出しと状態更新を実行します。

**引数:** `int page, string text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2001`.

`public void BookSetPageText(int page, string text)`

**結果:** `void`.

**条件:**

- `book == null`
- `!book.YokoTrySetPageText(page, text)`

**呼び出し:**

- `Invoke`
- `GetOpenBook`
- `Error`
- `book.YokoTrySetPageText`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void BookSetPageText(int page, string text) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetPageText: no open book."); return; }

            if (!book.YokoTrySetPageText(page, text))

                Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long.");

        });
```


<a id="helper-7e1c42317e683b25"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1581`.

`public void Bow()`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `GameActions.EmoteAction`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```


<a id="helper-75da68b15225de74"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:701`.

`public void CloseMenu()`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_world.ServerMenus.Snapshot`
- `menu.CancelForYoko`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CloseMenu() => Invoke(() =>

        {

            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())

                menu.CancelForYoko();

        });
```


<a id="helper-7be00ad6a37ef491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:168`.

`public int ColdResistance`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ColdResistance => Invoke(() => CurrentPlayer?.ColdResistance ?? 0);
```


<a id="helper-7643275ba2824145"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`

示された呼び出しと状態更新を実行します。

**引数:** `string message`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3986`.

`public void Error(string message)`

**結果:** `void`.

**呼び出し:**

- `ReportStatus`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Error(string message) => ReportStatus(message);
```


<a id="helper-79059a23d493a690"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2482`.

`public int FindCount()`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindCount() => _findCount;
```


<a id="helper-7a3c45512ac91231"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:139`.

`public int FindItem`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindItem => _findItem;
```


<a id="helper-70ac09ef1e1fcf41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int notoriety`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2876`.

`public int FindNotoriety(int type, int notoriety)`

**結果:** `int`.

**条件:**

- `mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player

                        || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type

                        || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety

                        || mobile.Distance > State.FindDistance

                        || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical`

**呼び出し:**

- `Invoke`
- `ResetFindResults`
- `State.IgnoreTypeLists.FilterFor`
- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- `Math.Abs`
- `RegisterFound`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindNotoriety(int type, int notoriety)

        {

            return Invoke(() =>

            {

                ResetFindResults();

                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);

                foreach (Mobile mobile in _world.Mobiles.Values)

                {

                    if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player

                        || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type

                        || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety

                        || mobile.Distance > State.FindDistance

                        || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical)

                    {

                        continue;

                    }

                    RegisterFound(mobile);

                }

                return _findItem;

            });

        }
```


<a id="helper-7e99ac1c31c5224d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:184`.

`public int GameServerPort`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GameServerPort => Settings.GlobalSettings.Port;
```


<a id="helper-7b13f416bc6d88d7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:234`.

`public int GetHP(int id)`

**結果:** `int`.

**呼び出し:**

- `WithEntity`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```


<a id="helper-7a1aaaf8940159a3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:627`.

`public int GetLocked(int id)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_world.Get`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```


<a id="helper-7899f3921eaa1062"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:344`.

`public int GetPing()`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetPing() => NetClient.Socket.Statistics.ServerPing;
```


<a id="helper-75e15a29cf70d31f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`

示された呼び出しと状態更新を実行します。

**引数:** `buffer`, `offset`, `value`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3351`.

`static void Write32(byte[] buffer, int offset, int value)`

**結果:** `void`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
static void Write32(byte[] buffer, int offset, int value)

            {

                buffer[offset] = (byte)value;

                buffer[offset + 1] = (byte)(value >> 8);

                buffer[offset + 2] = (byte)(value >> 16);

                buffer[offset + 3] = (byte)(value >> 24);

            }
```

<a id="helper-7448292fe0f6224a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`

示された呼び出しと状態更新を実行します。

**引数:** `int tradeNumber`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:267`.

`public string GetTradeOpponentName(int tradeNumber)`

**結果:** `string`.

**呼び出し:**

- `Invoke`
- `FindNumberedTrade`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetTradeOpponentName(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-7213a8dbb9051512"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes`

示された呼び出しと状態更新を実行します。

**引数:** `string pattern, int startTime, int endTime, int limit`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2130`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**結果:** `int`.

**呼び出し:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- `FindJournal`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, false, true);

        }
```


<a id="helper-70412d60af616687"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalSystemBetweenTimes`

示された呼び出しと状態更新を実行します。

**引数:** `string pattern, int startTime, int endTime, int limit`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2144`.

`public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**結果:** `int`.

**呼び出し:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- `FindJournal`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, true, true);

        }
```


<a id="helper-7c40fe2ad071ff48"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:676`.

`public int IsWaterTile(int x, int y)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `AnyTileAt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Land land ? land.TileData.IsWet

                : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length

                    && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0);
```


<a id="helper-7ed422daabc82f70"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:142`.

`public int LastCorpse`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault`
- `_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy`
- `_world.Items.Values.Where`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int LastCorpse => Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0));
```


<a id="helper-761d2d1a6c5d63f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:166`.

`public int MaxMana`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MaxMana => Invoke(() => CurrentPlayer?.ManaMax ?? 0);
```


<a id="helper-7261a5608a571268"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`

示された呼び出しと状態更新を実行します。

**引数:** `int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1455`.

`public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)`

**結果:** `int`.

**呼び出し:**

- `MoveContainerItems`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)

            => MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0;
```


<a id="helper-7b5a3501085f9747"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:174`.

`public int Race`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```


<a id="helper-75060c8b443810f6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3132`.

`public void SelectGump(int id)`

**結果:** `void`.

**条件:**

- `_selectedServerGump == null && id >= 0 && id < gumps.Count`
- `_selectedServerGump == null`

**呼び出し:**

- `Invoke`
- `ServerGumpsUnsafe`
- `gumps.FirstOrDefault`
- `Error`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SelectGump(int id) => Invoke(() =>

        {

            List<Gump> gumps = ServerGumpsUnsafe();

            _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id);

            if (_selectedServerGump == null && id >= 0 && id < gumps.Count)

            {

                _selectedServerGump = gumps[id];

            }

            if (_selectedServerGump == null)

            {

                Error($"UO.SelectGump: gump {id} was not found");

            }

        });
```


<a id="helper-7f6262f238ee69ed"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

示された呼び出しと状態更新を実行します。

**引数:** `int gumpIndex, int triggerId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3000`.

`public int SendGumpSelect(int gumpIndex, int triggerId)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`
- `SendGumpButtonUnsafe`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);

            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");

        });
```


<a id="helper-726bf434367a64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int color, int quantity, int maxPrice, string name`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3905`.

`public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `SetAutoShopRule`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name) =>
            Invoke(() => SetAutoShopRule(GameplaySettings?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name));
```


<a id="helper-75867d3798246055"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`

示された呼び出しと状態更新を実行します。

**引数:** `int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2551`.

`public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `WorldMapGump.SetYokoMapFigure`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

            => Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```


<a id="helper-7a9010838e65ce91"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`

UO.YokoPauseScriptsOnDisconnect の数値互換別名です。0 で無効、0 以外の整数でこの実行について有効にします。GUI 設定、他の実行の既定値、他の所有者は変更しません。 これは接続切断時の方針であり、手動の一時停止・再開コマンドではありません。接続状態と現在の一時停止状態は別々に確認してください。

**引数:** `int enabled`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:345`.

`public void SetPauseScriptOnDisconnectStatus(int enabled)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `WriteGameplaySetting`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetPauseScriptOnDisconnectStatus(int enabled) => Invoke(() => WriteGameplaySetting("YokoPauseScriptsOnDisconnect", new InjectionValue(enabled != 0 ? 1 : 0)));
```


<a id="helper-754697a929f033e8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`

示された呼び出しと状態更新を実行します。

**引数:** `string pattern`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4073`.

`private static string[] SplitPatterns(string pattern)`

**結果:** `string[]`.

**呼び出し:**

- `(pattern ?? string.Empty).Split`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string[] SplitPatterns(string pattern) => (pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
```


<a id="helper-78aa6e9faffa305f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int x, int y, int z`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:855`.

`public void TargetToTile(int type, int x, int y, int z)`

**結果:** `void`.

**条件:**

- `_world.TargetManager.IsServerTarget`

**呼び出し:**

- `Invoke`
- `_world.TargetManager.Target`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>

        {

            if (_world.TargetManager.IsServerTarget)

                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);

        });
```


<a id="helper-7ea4efb7a9a3052c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`

示された呼び出しと状態更新を実行します。

**引数:** `string text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1979`.

`public void TextPrint(string text)`

**結果:** `void`.

**条件:**

- `_textWindow.Count >= MaxTextWindowLines`

**呼び出し:**

- `_textWindow.RemoveRange`
- `_textWindow.Add`
- `Invoke`
- `YokoTextWindowGump.Show`
- `ReportStatus`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text)

        {

            if (_textWindow.Count >= MaxTextWindowLines)

                _textWindow.RemoveRange(0,

                    _textWindow.Count - MaxTextWindowLines + 1);

            _textWindow.Add(text ?? string.Empty);

            _textWindowOpen = true;

            Invoke(() =>

            {

                YokoTextWindowGump.Show(_world, _textWindow);

                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");

            });

        }
```


<a id="helper-77d599ee68442880"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryProbeServerPing`

示された呼び出しと状態更新を実行します。

**引数:** `int timeoutMs, out int pingMs`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:348`.

`private bool TryProbeServerPing(int timeoutMs, out int pingMs)`

**結果:** `bool`.

**条件:**

- `!_world.InGame || !NetClient.Socket.IsConnected`
- `request.Token < 0`
- `NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation`
- `timeout == 0`

**呼び出し:**

- `Math.Max`
- `Invoke`
- `NetClient.Socket.Statistics.SendPingProbe`
- `NetClient.Socket.Statistics.GetPingEchoGeneration`
- `Wait`
- `Math.Min`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private bool TryProbeServerPing(int timeoutMs, out int pingMs)

        {

            int timeout = Math.Max(0, timeoutMs);

            (int Token, int Generation) request = Invoke(() =>

            {

                if (!_world.InGame || !NetClient.Socket.IsConnected)

                    return (-1, -1);



                return NetClient.Socket.Statistics.SendPingProbe();

            });



            if (request.Token < 0)

            {

                pingMs = -1;

                return false;

            }



            long deadline = Environment.TickCount64 + timeout;

            do

            {

                if (NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation)

                {

                    pingMs = NetClient.Socket.Statistics.ServerPing;

                    return pingMs >= 0;

                }



                if (timeout == 0)

                    break;



                long remaining = deadline - Environment.TickCount64;

                if (remaining <= 0)

                    break;



                Wait((int)Math.Min(10, remaining));

            }

            while (true);



            pingMs = -1;

            return false;

        }
```


<a id="helper-77f7bed12f84aed1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1305`.

`public void UnsetReceivingContainer()`

**結果:** `void`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```


<a id="helper-712e0fa86f80746d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:778`.

`public void UseObject(int id)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `GameActions.DoubleClick`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id) => Invoke(() => {
            using var movement = CurrentPlayer?.Pathfinder?.BindScriptMovement(State);
            GameActions.DoubleClick(_world, (uint)id);
        });
```


<a id="helper-7f3960604d6a8f53"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`

示された呼び出しと状態更新を実行します。

**引数:** `string name, bool oneShot = false`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:107`.

`public static void OverrideLastCharacter(string name, bool oneShot = false)`

**結果:** `void`.

**呼び出し:**

- `string.IsNullOrEmpty`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static void OverrideLastCharacter(string name, bool oneShot = false)
        {
            LastCharacterNameOverride = name ?? string.Empty;
            LastCharacterNameOverrideOneShot = oneShot && !string.IsNullOrEmpty(LastCharacterNameOverride);
        }
```


<a id="helper-71c69994389db7f5"></a>
## `ClassicUO.Game.Managers.UIManager.GetGump`

示された呼び出しと状態更新を実行します。

**引数:** `uint? serial = null`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:277`.

`public static T GetGump<T>(uint? serial = null)`

**結果:** `T`.

**条件:**

- `serial.HasValue`
- `!c.IsDisposed && c.LocalSerial == serial.Value && c is T t`
- `!c.IsDisposed && c is T t`

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static T GetGump<T>(uint? serial = null) where T : Control
        {
            if (serial.HasValue)
            {
                for (LinkedListNode<Gump> last = Gumps.Last; last != null; last = last.Previous)
                {
                    Control c = last.Value;

                    if (!c.IsDisposed && c.LocalSerial == serial.Value && c is T t)
                    {
                        return t;
                    }
                }
            }
            else
            {
                for (LinkedListNode<Gump> first = Gumps.First; first != null; first = first.Next)
                {
                    Control c = first.Value;

                    if (!c.IsDisposed && c is T t)
                    {
                        return t;
                    }
                }
            }

            return null;
        }
```


<a id="helper-702ffdfad01fe639"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.AppendIdeOutput`

示された呼び出しと状態更新を実行します。

**引数:** `string scriptKey, string text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:679`.

`internal void AppendIdeOutput(string scriptKey, string text)`

**結果:** `void`.

**呼び出し:**

- `_ideToolBuffers.AppendOutput`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void AppendIdeOutput(string scriptKey, string text, bool alreadyInJournal = false) =>
            _ideToolBuffers.AppendOutput(scriptKey, text, alreadyInJournal);
```


<a id="helper-7540976776b4b53b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetPendingTargetSerials`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3347`.

`internal int[] GetPendingTargetSerials()`

**結果:** `int[]`.

**呼び出し:**

- `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray`
- `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select`
- `_pendingTargets.ToArray().Where`
- `_pendingTargets.ToArray`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal int[] GetPendingTargetSerials() =>

            // Zero denotes a queued tile/cancellation. Waiting() and timed casts

            // need to count these entries as well as object serials.

            _pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray();
```


<a id="helper-72227f05419d5088"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`

示された呼び出しと状態更新を実行します。

**引数:** `Func<T> callback, CancellationToken cancellationToken`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3459`.

`internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)`

**結果:** `T`.

**条件:**

- `callback == null`
- `Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId`
- `cancellationToken.IsCancellationRequested`

**呼び出し:**

- `nameof`
- `cancellationToken.ThrowIfCancellationRequested`
- `Volatile.Read`
- `callback`
- `EnqueueMainThreadAction`
- `result.TrySetCanceled`
- `result.TrySetResult`
- `result.TrySetException`
- `result.Task.Wait`
- `result.Task.GetAwaiter().GetResult`
- `result.Task.GetAwaiter`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)

        {

            if (callback == null)

                throw new ArgumentNullException(nameof(callback));

            cancellationToken.ThrowIfCancellationRequested();

            if (Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId)

                return callback();



            var result = new TaskCompletionSource<T>(TaskCreationOptions.RunContinuationsAsynchronously);

            EnqueueMainThreadAction(() =>

            {

                if (cancellationToken.IsCancellationRequested)

                {

                    result.TrySetCanceled(cancellationToken);

                    return;

                }



                try

                {

                    result.TrySetResult(callback());

                }

                catch (Exception ex)

                {

                    result.TrySetException(ex);

                }

            }, () => result.TrySetCanceled());



            result.Task.Wait(cancellationToken);

            return result.Task.GetAwaiter().GetResult();

        }
```


<a id="helper-7beb168b26946777"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.MarkRuntimeStateChanged`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3806`.

`private void MarkRuntimeStateChanged()`

**結果:** `void`.

**呼び出し:**

- `Interlocked.Increment`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void MarkRuntimeStateChanged() =>

            Interlocked.Increment(ref _runtimeStateRevision);
```


<a id="helper-7f8e9cdda7f8f815"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`

示された呼び出しと状態更新を実行します。

**引数:** `uint serial, CancellationToken owner = default`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3287`.

`internal void QueueTarget(uint serial, CancellationToken owner = default)`

**結果:** `void`.

**呼び出し:**

- `owner.ThrowIfCancellationRequested`
- `_pendingTargets.Enqueue`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void QueueTarget(uint serial, CancellationToken owner = default)

        {

            lock (_pendingTargetLock)

            {

                owner.ThrowIfCancellationRequested();

                _pendingTargets.Enqueue(new PendingTarget(serial, owner));

            }

        }
```


<a id="helper-7709df549ab14e0e"></a>
## `ClassicUO.Game.UI.Gumps.Gump.OnButtonClick`

示された呼び出しと状態更新を実行します。

**引数:** `int buttonID`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:142`.

`public override void OnButtonClick(int buttonID)`

**結果:** `void`.

**条件:**

- `SessionState is { } state`
- `!IsDisposed && (LocalSerial != 0 || ServerSerial != 0)`
- `CanMove`

**呼び出し:**

- `state.OnButtonClick`
- `switches.Add`
- `entries.Add`
- `GameActions.ReplyGump`
- `switches.ToArray`
- `entries.ToArray`
- `UIManager.SavePosition`
- `UIManager.RemovePosition`
- `Dispose`

完全なコードはソースファイルにあります。以下は正確な抜粋です。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public override void OnButtonClick(int buttonID)
        {
            if (SessionState is { } state)
            {
                state.OnButtonClick(buttonID);
                return;
            }
            if (!IsDisposed && (LocalSerial != 0 || ServerSerial != 0))
// …
                if (CanMove)
// …
                else
                {
                    UIManager.RemovePosition(ServerSerial);
                }

                Dispose();
            }
        }
```


<a id="helper-783a446417259bc1"></a>
## `ClassicUO.Game.World.ResolveProfileServerName`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/World.cs:258`.

`internal string ResolveProfileServerName()`

**結果:** `string`.

**条件:**

- `string.IsNullOrWhiteSpace(_profileServerIdentity)`

**呼び出し:**

- `string.IsNullOrWhiteSpace`
- `Path.Combine`
- `ProfileShardIdentity.Resolve`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal string ResolveProfileServerName()

        {

            if (string.IsNullOrWhiteSpace(_profileServerIdentity))

            {

                string runtimeName = string.IsNullOrWhiteSpace(ServerName) || ServerName == "_"

                    ? Settings.GlobalSettings.LastServerName

                    : ServerName;

                string defaultSettingsPath = Path.Combine(

                    CUOEnviroment.ExecutablePath,

                    Settings.SETTINGS_FILENAME

                );



                _profileServerIdentity = ProfileShardIdentity.Resolve(

                    runtimeName,

                    Settings.GlobalSettings.IP,

                    Settings.GlobalSettings.Port,

                    _selectedProfileShardHost,

                    defaultSettingsPath,

                    authoritativeEndpoint: _sessionAccount != null

                );

            }



            return _profileServerIdentity;

        }
```


<a id="helper-756e27fce6e13197"></a>
## `InjectionScript.Runtime.InjectionApiUO.CheckLag`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue timeout, InjectionValue retries`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3865`.

`public int CheckLag(InjectionValue timeout, InjectionValue retries)`

**結果:** `int`.

**条件:**

- `bridge.CheckLag(timeoutMs) != 0`

**呼び出し:**

- `Math.Max`
- `NumberConversions.ToInt`
- `bridge.CheckLag`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```


<a id="helper-7b246506ce8aa342"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue[] values`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4969`.

`private InjectionValue CompactGetWorldItems(InjectionValue[] values)`

**結果:** `InjectionValue`.

**条件:**

- `values.Length > 3 && !TryResolveWorldItemQueryContainer(values[3], out container)`
- `nearest`

**呼び出し:**

- `ResolveType`
- `NumberConversions.ToInt`
- `ResolveCompactDistance`
- `bridge.GetFindDistance`
- `TryResolveWorldItemQueryContainer`
- `Array.Empty<InjectionValue>`
- `ToBoolean`
- `ResolveCompactMaxZ`
- `bridge.GetFindVertical`
- `bridge.GetContent`
- `bridge.GetWorldItems`
- `bridge.GetIgnoreList`
- `state.IgnoreTypeLists.FilterFor`
- `bridge.GetZ`
- `source

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id =>

                {

                    int distanceObject = container > 0 ? container : id;

                    return distance < 0 || bridge.GetDistance(distanceObject) <= distance;

                })

                .Where`
- `source

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where`
- `source

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where`
- `source

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where`
- `source

                .Where`
- `ignored.Contains`
- `MatchesIgnoredType`
- `bridge.GetGraphics`
- `bridge.GetColor`
- `bridge.GetDistance`
- `Math.Abs`
- `filtered.OrderBy(id => bridge.GetDistance(container > 0 ? container : id)).ThenBy`
- `filtered.OrderBy`
- `filtered.Select(id => new InjectionValue(id)).ToArray`
- `filtered.Select`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetWorldItems(InjectionValue[] values)

        {

            int type = values.Length > 0 ? ResolveType(values[0]) : -1;

            int color = values.Length > 1 ? NumberConversions.ToInt(values[1]) : -1;

            int distance = values.Length > 2 ? ResolveCompactDistance(values[2]) : bridge.GetFindDistance();

            int container = 0;

            if (values.Length > 3 && !TryResolveWorldItemQueryContainer(values[3], out container))

                return new InjectionValue(Array.Empty<InjectionValue>());

            bool nearest = values.Length > 4 && ToBoolean(values[4]);

            int maxZ = values.Length > 5 ? ResolveCompactMaxZ(values[5]) : bridge.GetFindVertical();



            IEnumerable<int> source = container > 0 ? bridge.GetContent(container) : bridge.GetWorldItems();

            HashSet<int> ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);

            int selfZ = bridge.GetZ(bridge.Self);



            IEnumerable<int> filtered = source

                .Where(id => (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id =>

                {

                    int distanceObject = container > 0 ? container : id;

                    return distance < 0 || bridge.GetDistance(distanceObject) <= distance;

                })

                .Where(id =>

                {

                    int zObject = container > 0 ? container : id;

                    return maxZ < 0 || Math.Abs(bridge.GetZ(zObject) - selfZ) <= maxZ;

                });



            if (nearest)

                filtered = filtered.OrderBy(id => bridge.GetDistance(container > 0 ? container : id)).ThenBy(id => id);



            return new InjectionValue(filtered.Select(id => new InjectionValue(id)).ToArray());

        }
```


<a id="helper-7443d91d56d78e93"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`

示された呼び出しと状態更新を実行します。

**引数:** `string spellName`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6632`.

`private int? ConvertSpellName(string spellName)`

**結果:** `int?`.

**条件:**

- `classicUoSpellId > 0`
- `spellNameToSpellId.TryGetValue(requested, out var spellId)`
- `NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0`

**呼び出し:**

- `(spellName ?? string.Empty).Trim().Replace`
- `(spellName ?? string.Empty).Trim`
- `bridge.ResolveSpell`
- `spellNameToSpellId.TryGetValue`
- `NumberConversions.TryStr2Int`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private int? ConvertSpellName(string spellName)

        {

            string requested = (spellName ?? string.Empty).Trim().Replace('_', ' ');

            int classicUoSpellId = bridge.ResolveSpell(requested);

            if (classicUoSpellId > 0)

                return classicUoSpellId;



            if (spellNameToSpellId.TryGetValue(requested, out var spellId))

                return spellId;



            if (NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0)

                return spellId;



            return null;

        }
```


<a id="helper-73a4608ab82c8f8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int color, int container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5332`.

`public int Count(int type, int color, int container)`

**結果:** `int`.

**呼び出し:**

- `bridge.Count`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int container)

            => bridge.Count(type, color, container);
```


<a id="helper-7f10b330acaf02c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Date`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6045`.

`public int Date()`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```


<a id="helper-7e2f3bcc3adc75c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`

示された呼び出しと状態更新を実行します。

**引数:** `string easyValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2526`.

`private static int DecodeEasyUoId(string easyValue)`

**結果:** `int`.

**条件:**

- `character < 'A' || character > 'Z'`

**呼び出し:**

- `(easyValue ?? string.Empty).ToUpperInvariant`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static int DecodeEasyUoId(string easyValue)

        {

            uint value = 0;

            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())

            {

                if (character < 'A' || character > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(character - 'A'));

            }

            return unchecked((int)value);

        }
```


<a id="helper-71e8848d1c868570"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteJournal`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue text`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5518`.

`public void DeleteJournal(InjectionValue text)`

**結果:** `void`.

**呼び出し:**

- `DeleteJournal`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```


<a id="helper-799f5b754d15a611"></a>
## `InjectionScript.Runtime.InjectionApiUO.EUO2Inj`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue easyValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3513`.

`public string EUO2Inj(InjectionValue easyValue)`

**結果:** `string`.

**条件:**

- `c < 'A' || c > 'Z'`

**呼び出し:**

- `easyValue.ToString().ToUpperInvariant`
- `easyValue.ToString`
- `NumberConversions.ToHex`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```


<a id="helper-7f1675c567b2c112"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1777`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7b60ca5d159440b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1814`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<a id="helper-7c38c5d10758ead5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1816`.

**結果:** `InjectionValue.True`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeclienthide): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<a id="helper-70cefee220f133ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1241`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgecharprintex): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<a id="helper-75e69258751b6f16"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1315`.

**結果:** `new InjectionValue(bridge.GetAutoReconnect())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](JA-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetautoreconnect): `bridge.GetAutoReconnect()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<a id="helper-7cb9ade25d5acaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1370`.

**結果:** `new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetintelligence): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeintelligence): `bridge.Intelligence`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<a id="helper-7d4fbd6a2829aca8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1564`.

**結果:** `new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a id="helper-773dbe2e8f23effc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1539`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeunignore): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7548cbe7e24542d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1248`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeignore): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-77c6b6b10f4b9960"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1367`.

**結果:** `new InjectionValue(bridge.Exists(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeexists): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<a id="helper-78ff6b4281589647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1640`.

**結果:** `new InjectionValue(Waiting())`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](JA-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuowaiting): `Waiting()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<a id="helper-72b8d5fc64d5e7f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2035`.

**結果:** `new InjectionValue(bridge.JournalMatchCount())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgejournalmatchcount): `bridge.JournalMatchCount()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<a id="helper-7779ba0956bfcc20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1957`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemoveboat): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7784e001c8ba1ba0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1906`.

**結果:** `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](JA-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuosetindexedgumpvalue): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(2)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<a id="helper-7a35ccd56cf11be0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1537`.

**結果:** `new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeobjatlayerex): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<a id="helper-7e84cbf9516be394"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1708`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgepartyacceptinvite): `bridge.PartyAcceptInvite()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<a id="helper-7ce7397bff30c9c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1709`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgepartydeclineinvite): `bridge.PartyDeclineInvite()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<a id="helper-7753cf59007b65e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1707`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgepartyleave): `bridge.PartyLeave()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<a id="helper-770d91d53b0686e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1536`.

**結果:** `new InjectionValue(ReadPredictedCoordinate(3))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<a id="helper-74c7c5f8331e76b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1597`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesetcontextmenuhook): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7ac371d6ed6165e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2863`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliaslegacylist): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](JA-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuolegacylistentrymatches): `LegacyListEntryMatches(value, arguments)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a id="helper-7332653f8ee70df2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2962`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeselectgump): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<a id="helper-785a24104a2d26a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3025`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuounequip): `Unequip("Ring")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<a id="helper-7c2cd0ef9771fda9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2871`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<a id="helper-7de8216d2a645787"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type, InjectionValue color`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4706`.

`public string FindType(InjectionValue type, InjectionValue color)`

**結果:** `string`.

**条件:**

- `color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`

**呼び出し:**

- `color.String.Equals`
- `FindType`
- `ResolveType`
- `ConvertContainer`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```


<a id="helper-74a835b808fee54b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextID`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5605`.

`public int GetFoundedTextID()`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```


<a id="helper-79dc02fd3f22786f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5606`.

`public int GetFoundedTextIndex()`

**結果:** `int`.

**呼び出し:**

- `reader.FindJournalEntryIndex`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```


<a id="helper-7bd938355a6f56f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5608`.

`public string GetFoundedTextSerial()`

**結果:** `string`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```


<a id="helper-721b1565cbfbcc77"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

示された呼び出しと状態更新を実行します。

**引数:** `string id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3733`.

`public string GetGraphics(string id)`

**結果:** `string`.

**呼び出し:**

- `GetGraphics`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```


<a id="helper-7472c7736b7b8a35"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

示された呼び出しと状態更新を実行します。

**引数:** `string identifier, int key`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3364`.

`public InjectionValue GetGump(string identifier, int key)`

**結果:** `InjectionValue`.

**呼び出し:**

- `LastGump`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```


<a id="helper-731645e8f7334e3c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3739`.

`public string GetLayer(InjectionValue id)`

**結果:** `string`.

**呼び出し:**

- `ConvertLayer`
- `bridge.GetLayer`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```


<a id="helper-7a1dc780695f5b7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3893`.

`public int GetRun()`

**結果:** `int`.

**呼び出し:**

- `bridge.GetRun`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```


<a id="helper-7c2c437d03dd3523"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3685`.

`public int GetZ()`

**結果:** `int`.

**呼び出し:**

- `GetZ`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```


<a id="helper-752272810a7d883a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3687`.

`public int GetZ(int id)`

**結果:** `int`.

**呼び出し:**

- `bridge.GetZ`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```


<a id="helper-788f5e1f7de35554"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4488`.

`public int Grab(InjectionValue id)`

**結果:** `int`.

**呼び出し:**

- `CompactGrab`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```


<a id="helper-747b55d2b75aa6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue amount, InjectionValue id, InjectionValue container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4492`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)`

**結果:** `int`.

**呼び出し:**

- `CompactGrab`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)

            => CompactGrab(new[] { amount, id, container });
```


<a id="helper-77759895f17add8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue firstId, InjectionValue secondId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3359`.

`public int GumpExists(InjectionValue firstId, InjectionValue secondId)`

**結果:** `int`.

**呼び出し:**

- `bridge.GumpExists`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```


<a id="helper-747d9022e3296b9e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Inj2EUO`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue serialValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3499`.

`public string Inj2EUO(InjectionValue serialValue)`

**結果:** `string`.

**条件:**

- `value == 0`

**呼び出し:**

- `NumberConversions.ToInt`
- `result.Insert`
- `result.ToString`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string Inj2EUO(InjectionValue serialValue)

        {

            uint value = unchecked((uint)NumberConversions.ToInt(serialValue));

            if (value == 0)

                return "A";

            var result = new StringBuilder();

            while (value > 0)

            {

                result.Insert(0, (char)('A' + value % 26));

                value /= 26;

            }

            return result.ToString();

        }
```


<a id="helper-7961ca739090ec56"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastGump`

示された呼び出しと状態更新を実行します。

**引数:** `string identifier, int key`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3362`.

`public InjectionValue LastGump(string identifier, int key)`

**結果:** `InjectionValue`.

**呼び出し:**

- `ConvertGumpValue`
- `bridge.GetGumpValue`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```


<a id="helper-700ab046583b1c4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MaxWeight`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4020`.

`public int MaxWeight()`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```


<a id="helper-7749288b170cd1b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`

以下の条件を確認し、示された結果を返します。

**引数:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`, `timeoutMs`, `maxSteps`, `maxDistance`, `avoidMobiles`, `openDoorsOverride`, `stopOnStuck`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2099`.

`private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,

            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)`

**結果:** `int`.

**結果:** `0`; `1`.

**呼び出し:** `PortablePathSearch.ValidPoint`, `bridge.IsOnline`, `Math.Max`, `Math.Min`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`, `Math.Abs`.

**条件:** `!PortablePathSearch.ValidPoint(x, y, z)`; `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.

**呼び出し:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `PortablePathSearch.ValidPoint(x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgemoveto): `bridge.MoveTo( x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors, state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier), Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ, optimized, state.MoveBetweenTwoCorners != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgestopmoving): `bridge.StopMoving()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgemove): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuomovetocanonicaliscurrentrequest): `IsCurrentRequest()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuomovetocanonicalstopownrequest): `StopOwnRequest()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeinvokestepcallback): `bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgewait): `bridge.Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,
            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,
            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)
        {
            if (!PortablePathSearch.ValidPoint(x, y, z)) return 0;
            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                return 0;
            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                return 0;

// …
            if (!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)) return 0;
// …
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return 0;
            if (requestedDistance <= safeAccuracy && Math.Abs(z - currentZ) <= safeAccuracyZ)
                return 1;
// …
            if (started == 0)
                return 0;
// …
                if (ownership == null) bridge.StopMoving();
// …
                if (!IsCurrentRequest()) return 0;
                if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
// …
                    return 0;
// …
                if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
// …
                    return 0;
// …
                if (timeoutMs > 0 && (timeSource.Now - startedAt).TotalMilliseconds >= timeoutMs)
// …
                    return 0;
// …
                if (moved)
// …
                    if (!string.IsNullOrWhiteSpace(stepCallback)
// …
                        return 0;
// …
                    if (maxSteps > 0 && observedSteps >= maxSteps
// …
                        return 0;
// …
                else if (stopOnStuck && bridge is IApiPathPlanningState planning && planning.IsPathPlanning())
// …
                else if (stopOnStuck && (timeSource.Now - lastProgressAt).TotalMilliseconds >= 1000d)
// …
                    return 0;
// …
            if (!IsCurrentRequest()) return 0;
// …
            if ((currentX != lastX || currentY != lastY || currentZ != lastZ)
// …
```

完全なコードはソースファイルにあります。以下は正確な抜粋です。

<a id="helper-7252ce62bf60c66b"></a>
## `InjectionScript.Runtime.InjectionApiUO.Picking`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3417`.

`public int Picking()`

**結果:** `int`.

**呼び出し:**

- `bridge.Picking`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```


<a id="helper-728aeedd59e7f6e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

示された呼び出しと状態更新を実行します。

**引数:** `int min, int max`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6063`.

`public int Random(int min, int max)`

**結果:** `int`.

**条件:**

- `min > max`
- `min == max`
- `count <= int.MaxValue`

**呼び出し:**

- `random.Next`
- `random.NextBytes`
- `BitConverter.ToUInt32`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Random(int min, int max)

        {

            if (min > max)

                throw new NativeSubrutineException("UO.Random(min, max): min must not exceed max.");

            if (min == max) return min;

            long count = (long)max - min + 1;

            lock (randomSync)

            {

                if (count <= int.MaxValue)

                    return (int)(min + (long)random.Next((int)count));



                // Inclusive Int32.MaxValue and the full signed range must not

                // overflow. Rejection avoids modulo bias; reuse the four bytes.

                const ulong domain = 1UL << 32;

                ulong limit = domain - domain % (ulong)count;

                uint sample;

                do

                {

                    random.NextBytes(randomRangeBytes);

                    sample = BitConverter.ToUInt32(randomRangeBytes, 0);

                } while (sample >= limit);

                return (int)(min + (long)(sample % (ulong)count));

            }

        }
```


<a id="helper-7bea7bf982fd78fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5217`.

`private int ResolveCompactMaxZ(InjectionValue value)`

**結果:** `int`.

**呼び出し:**

- `NumberConversions.ToInt`
- `bridge.GetFindVertical`
- `Math.Max`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactMaxZ(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed);

        }
```


<a id="helper-768e8e197d391cd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Say`

示された呼び出しと状態更新を実行します。

**引数:** `string message`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5406`.

`public void Say(string message)`

**結果:** `void`.

**呼び出し:**

- `bridge.Say`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```


<a id="helper-73e809a5f83cd494"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

示された呼び出しと状態更新を実行します。

**引数:** `string name, int quality`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6040`.

`public int Snap(string name, int quality)`

**結果:** `int`.

**呼び出し:**

- `bridge.Snap`
- `Math.Max`
- `Math.Min`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```


<a id="helper-7a14a2c9e3eca7f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

示された呼び出しと状態更新を実行します。

**引数:** `string name, int quality, bool includeUi`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6041`.

`public int Snap(string name, int quality, bool includeUi)`

**結果:** `int`.

**呼び出し:**

- `bridge.Snap`
- `Math.Max`
- `Math.Min`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi);
```


<a id="helper-7815ddb7b91c6fe1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`

示された呼び出しと状態更新を実行します。

**引数:** `string recording, out string name, out InjectionValue[] arguments`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2767`.

`private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)`

**結果:** `bool`.

**条件:**

- `string.IsNullOrWhiteSpace(recording)`
- `fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)`
- `!TryDeserializeRecordedValue(fields[index], out values[index - 2])`

**呼び出し:**

- `Array.Empty<InjectionValue>`
- `string.IsNullOrWhiteSpace`
- `recording.Split`
- `fields[0].Equals`
- `DecodeRecordingText`
- `Math.Max`
- `TryDeserializeRecordedValue`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)

        {

            name = string.Empty;

            arguments = Array.Empty<InjectionValue>();

            if (string.IsNullOrWhiteSpace(recording)) return false;



            string[] fields = recording.Split(new[] { '\t' }, StringSplitOptions.None);

            if (fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)) return false;

            try

            {

                name = DecodeRecordingText(fields[1]);

                var values = new InjectionValue[Math.Max(0, fields.Length - 2)];

                for (int index = 2; index < fields.Length; index++)

                    if (!TryDeserializeRecordedValue(fields[index], out values[index - 2])) return false;

                arguments = values;

                return !string.IsNullOrWhiteSpace(name);

            }

            catch (FormatException)

            {

                name = string.Empty;

                arguments = Array.Empty<InjectionValue>();

                return false;

            }

        }
```


<a id="helper-7c3322fdf58085fd"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseFromGround`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4199`.

`public int UseFromGround(InjectionValue type)`

**結果:** `int`.

**呼び出し:**

- `UseFromGround`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```


<a id="helper-781ec0078ea6e9dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

示された呼び出しと状態更新を実行します。

**引数:** `int id1, int id2`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4294`.

`public void WaitTargetObject(int id1, int id2)`

**結果:** `void`.

**呼び出し:**

- `bridge.WaitTargetObject`
- `Timer`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            bridge.WaitTargetObject(id1, id2);

            ticksTarget = Timer();

        }
```


<a id="helper-7079f0ee6b874760"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

示された呼び出しと状態更新を実行します。

**引数:** `int startTime, int maxDelay, string text, int equals`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5537`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)`

**結果:** `void`.

**呼び出し:**

- `WaitingForJournalText`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```


<a id="helper-79ad20afd9049d96"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:404`.

`values`

**結果:** `values`.

**結果:** `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

**呼び出し:** `CompactFindType`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuocompactfindtype): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a id="helper-7919b7b812b312c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:856`.

`values`

**結果:** `values`.

**呼び出し:** `follow.Follow`, `GetObject`, `NumberConversions.ToInt`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[2])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a id="helper-7f5e154982b75158"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1067`.

`serial`

**結果:** `serial`.

**結果:** `bridge.Flying(serial)`.

**呼び出し:** `bridge.Flying`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeflying): `bridge.Flying(serial)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-71dd229996974103"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1034`.

**結果:** `bridge.MaxWeight`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemaxweight): `bridge.MaxWeight`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

<a id="helper-7d51d3220950c429"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**結果:** `bridge.Strength`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](JA-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgestrength): `bridge.Strength`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-792afe6d25ddc95a"></a>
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

<a id="helper-7cd04e3477019c82"></a>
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

<a id="helper-77179be6b00a1085"></a>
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

<a id="helper-7bf19327e53cb5e6"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`

示された呼び出しと状態更新を実行します。

**引数:** `string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:34`.

`public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)`

**結果:** `bool`.

**条件:**

- `!byName.TryGetValue(name, out var arities)`
- `!arities.TryGetValue(arguments.Count, out var overloads)`
- `kind == InjectionValueKind.Any`
- `kind == arguments[i].Kind`

**呼び出し:**

- `byName.TryGetValue`
- `argumentValues.ToArray`
- `arities.TryGetValue`
- `StringComparer.OrdinalIgnoreCase.Compare`
- `candidate.GetSignature`
- `wildcard.GetSignature`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)
        {
            subrutineDefinition = null;
            // A script procedure is not a native. Avoid scanning the entire API
            // (over 1600 registrations) twice for every ordinary helper call.
            if (!byName.TryGetValue(name, out var arities)) return false;
            var arguments = argumentValues as IReadOnlyList<InjectionValue> ?? argumentValues.ToArray();
            if (!arities.TryGetValue(arguments.Count, out var overloads)) return false;
            NativeSubrutineDefinition allAny = null, wildcard = null;
            int bestWildcardCount = int.MaxValue;
            foreach (var candidate in overloads)
            {
                bool compatible = true, exact = true;
                int anyCount = 0;
                for (int i = 0; i < arguments.Count; i++)
                {
                    var kind = candidate.ParameterKinds[i];
                    if (kind == InjectionValueKind.Any) anyCount++;
                    if (kind == arguments[i].Kind) continue;
                    exact = false;
                    if (kind != InjectionValueKind.Any) { compatible = false; break; }
                }
                if (exact && compatible) { subrutineDefinition = candidate; return true; }
                if (!compatible) continue;
                if (anyCount == arguments.Count) { allAny = candidate; continue; }
                if (anyCount < bestWildcardCount || (anyCount == bestWildcardCount
                    && StringComparer.OrdinalIgnoreCase.Compare(candidate.GetSignature(), wildcard.GetSignature()) < 0))
                { wildcard = candidate; bestWildcardCount = anyCount; }
            }
            // Preserve existing dispatch precedence: exact, all-Any adapter,
            // then the most specific mixed signature with its stable tie-break.
            subrutineDefinition = allAny ?? wildcard;
            return subrutineDefinition != null;
        }
```


<a id="helper-7985caf31d158bf7"></a>
## `InjectionScript.Runtime.PortablePathSearch.Find`

以下の条件を確認し、示された結果を返します。

**引数:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `accuracy`, `accuracyZ`, `maxSteps`, `diagonal`, `checkStep`, `checkCancellation`, `scheduleSlice`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:26`.

`internal static (int X, int Y, int Z)[] Find(

            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,

            int accuracy, int accuracyZ, int maxSteps, bool diagonal,

            Func<int, int, int, int, int, int?> checkStep, Action checkCancellation, Action<Action> scheduleSlice)`

**結果:** `(int X, int Y, int Z)[]`.

**結果:** `empty`; `result`.

**呼び出し:** `Array.Empty<(int, int, int)>`, `ValidPoint`, `Comparer<Node>.Create`, `Math.Min`, `Estimate`, `open.Add`, `checkCancellation`, `scheduleSlice`.

**条件:** `!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ)`; `start.Estimate > limit`.

**呼び出し:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `ValidPoint(finishX, finishY, finishZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](JA-Runtime-Helpers-F#injectionscriptruntimeportablepathsearchfindestimate): `Estimate(startX, startY)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](JA-Runtime-Helpers-F#injectionscriptruntimeportablepathsearchfindestimate): `Estimate(x, y)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#injectionscriptruntimeportablepathsearchvalidpoint): `ValidPoint(x, y, z.Value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal static (int X, int Y, int Z)[] Find(
            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int accuracy, int accuracyZ, int maxSteps, bool diagonal,
            Func<int, int, int, int, int, int?> checkStep, Action checkCancellation, Action<Action> scheduleSlice)
        {
            var empty = Array.Empty<(int, int, int)>();
            if (!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ))
                return empty;

            int Estimate(int x, int y)
// …
                return diagonal ? Math.Max(dx, dy) : dx + dy;
// …
                if (order == 0) order = a.Estimate.CompareTo(b.Estimate);
                return order == 0 ? a.Order.CompareTo(b.Order) : order;
// …
            if (start.Estimate > limit) return empty;
// …
                    if (sliceNodes > 1 && Stopwatch.GetTimestamp() - sliceStarted >= Stopwatch.Frequency / 1000)
                        return;
// …
                    if (best[current.Point] != current) continue;
// …
                    if (current.Estimate == 0 && Math.Abs(finishZ - p.Z) <= accuracyZ)
// …
                        return;
// …
                    if (expanded++ >= ExpansionLimit) { completed = true; return; }
                    if (current.Steps >= limit) continue;
// …
                        if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue) continue;
// …
                        if (steps + estimate > limit) continue;
// …
                        if (!z.HasValue || !ValidPoint(x, y, z.Value)) continue;
// …
                        if (best.TryGetValue(key, out Node previous) && previous.Steps <= steps) continue;
// …
                        if (previous != null) open.Remove(previous);
// …
            return result;
// …
```

完全なコードはソースファイルにあります。以下は正確な抜粋です。

<a id="helper-76408205f9d00dfc"></a>
## `InjectionScript.Runtime.State.NamedTypes.TryGet`

示された呼び出しと状態更新を実行します。

**引数:** `string name, out int graphic`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:30`.

`public bool TryGet(string name, out int graphic)`

**結果:** `bool`.

**呼び出し:**

- `values.TryGetValue`
- `(name ?? string.Empty).Trim`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out int graphic)
        {
            lock (gate) return values.TryGetValue((name ?? string.Empty).Trim(), out graphic);
        }
```


<a id="helper-7a1287893d4f497e"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Set`

示された呼び出しと状態更新を実行します。

**引数:** `string name, T value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:16`.

`public void Set(string name, T value)`

**結果:** `void`.

**条件:**

- `!items.ContainsKey(name)`
- `notify`

**呼び出し:**

- `items.ContainsKey`
- `items.Add`
- `.Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, T value)

        {

            bool notify = true;



            lock (itemsLock)

            {

                if (!items.ContainsKey(name))

                {

                    items.Add(name, value);

                    notify = true;

                }

                else

                    items[name] = value;

            }



            if (notify)

                KeyAdded?.Invoke(name);

        }
```

<a id="helper-7c10a0538c670815"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CountDirectItems`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int color, int containerId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2926`.

`public int CountDirectItems(int type, int color, int containerId)`

**結果:** `int`.

**条件:**

- `MatchesFindIdentity(item, type, color, ignoredTypes)
                    && MatchesFindContainer(item, containerId, range, false)`
- `IsGroundFindContainer(containerId)`
- `MatchesFindMobile(mobile, type, color, range, ignoredTypes)`

**呼び出し:**

- `Invoke`
- `State.IgnoreTypeLists.FilterFor`
- `ResolveFindRange`
- `MatchesFindIdentity`
- `MatchesFindContainer`
- `Math.Max`
- `IsGroundFindContainer`
- `MatchesFindMobile`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CountDirectItems(int type, int color, int containerId) => Invoke(() =>
        {
            IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
            int range = ResolveFindRange(State.FindDistance);
            int quantity = 0;
            foreach (Item item in _world.Items.Values)
                if (MatchesFindIdentity(item, type, color, ignoredTypes)
                    && MatchesFindContainer(item, containerId, range, false))
                    quantity = checked(quantity + Math.Max(1, (int)item.Amount));
            if (IsGroundFindContainer(containerId))
                foreach (Mobile mobile in _world.Mobiles.Values)
                    if (MatchesFindMobile(mobile, type, color, range, ignoredTypes))
                        quantity = checked(quantity + 1);
            return quantity;
        });
```
