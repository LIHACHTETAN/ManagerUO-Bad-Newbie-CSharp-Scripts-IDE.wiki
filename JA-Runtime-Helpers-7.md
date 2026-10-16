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
- [`ClassicUO.CSharp.CSharpCallbacks.IsRunning`](JA-Runtime-Helpers-B#helper-b47230c0e087c395): `IsRunning(runningName)`.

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
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](JA-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(routine)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Cancel`](JA-Runtime-Helpers-2#helper-26fe27ab5990004a): `Cancel(routine)`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `value`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:335`.

`private static string HandlerName(object? value)`

**結果:** `string`.

**結果:** `name[5..].Trim()`; `name[6..].Trim()`; `name`.

**呼び出し:** `(Convert.ToString(value) ?? "").Trim`, `Convert.ToString`, `name.StartsWith`, `name[5..].Trim`, `name[6..].Trim`.

**条件:** `name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`; `name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`.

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

**引数:** `page`, `text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1979`.

`public void BookSetPageText(int page, string text)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetPageText: no open book."); return; } if (!book.YokoTrySetPageText(page, text)) Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long."); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetPageText: no open book."); return; } if (!book.YokoTrySetPageText(page, text)) Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long."); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](JA-Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetPageText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long.")`.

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

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1577`.

`public void Bow()`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.EmoteAction("bow"))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.EmoteAction("bow"))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.GameActions.EmoteAction`](JA-Runtime-Helpers-5#helper-55d79fed3ee50496): `GameActions.EmoteAction("bow")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

<a id="helper-75da68b15225de74"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:700`.

`public void CloseMenu()`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { foreach (SessionMenu menu in _world.ServerMenus.Snapshot()) menu.CancelForYoko(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { foreach (SessionMenu menu in _world.ServerMenus.Snapshot()) menu.CancelForYoko(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。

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

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:167`.

`public int ColdResistance`

**結果:** `int`.

**結果:** `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ColdResistance => Invoke(() => CurrentPlayer?.ColdResistance ?? 0);
```

<a id="helper-7643275ba2824145"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`

示された呼び出しと状態更新を実行します。

**引数:** `message`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3905`.

`public void Error(string message)`

**結果:** `void`.

**呼び出し:** `ReportStatus`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](JA-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus(message)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Error(string message) => ReportStatus(message);
```

<a id="helper-79059a23d493a690"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2460`.

`public int FindCount()`

**結果:** `int`.

**結果:** `_findCount`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindCount() => _findCount;
```

<a id="helper-7a3c45512ac91231"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:138`.

`public int FindItem`

**結果:** `int`.

**結果:** `_findItem`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindItem => _findItem;
```

<a id="helper-70ac09ef1e1fcf41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`

以下の式の値を返します。

**引数:** `type`, `notoriety`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2854`.

`public int FindNotoriety(int type, int notoriety)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); foreach (Mobile mobile in _world.Mobiles.Values) { if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety || mobile.Distance > State.FindDistance || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical) { continue; } RegisterFound(mobile); } return _findItem; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); foreach (Mobile mobile in _world.Mobiles.Values) { if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety || mobile.Distance > State.FindDistance || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical) { continue; } RegisterFound(mobile); } return _findItem; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](JA-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. オーバーロード候補です。ソースは選択された候補を確定していません。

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

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:183`.

`public int GameServerPort`

**結果:** `int`.

**結果:** `Settings.GlobalSettings.Port`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GameServerPort => Settings.GlobalSettings.Port;
```

<a id="helper-7b13f416bc6d88d7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetHP(int id)`

**結果:** `int`.

**結果:** `WithEntity(id, e => e.Hits)`.

**呼び出し:** `WithEntity`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](JA-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Hits)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

<a id="helper-7a1aaaf8940159a3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:626`.

`public int GetLocked(int id)`

**結果:** `int`.

**結果:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.World.Get`](JA-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

<a id="helper-7899f3921eaa1062"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:343`.

`public int GetPing()`

**結果:** `int`.

**結果:** `NetClient.Socket.Statistics.ServerPing`.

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

以下の式の値を返します。

**引数:** `tradeNumber`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:266`.

`public string GetTradeOpponentName(int tradeNumber)`

**結果:** `string`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return gump?.OpponentName ?? string.Empty; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return gump?.OpponentName ?? string.Empty; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](JA-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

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

以下の式の値を返します。

**引数:** `pattern`, `startTime`, `endTime`, `limit`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2108`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**結果:** `int`.

**結果:** `FindJournal(pattern, start, end, limit, false, true)`.

**呼び出し:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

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

以下の式の値を返します。

**引数:** `pattern`, `startTime`, `endTime`, `limit`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2122`.

`public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**結果:** `int`.

**結果:** `FindJournal(pattern, start, end, limit, true, true)`.

**呼び出し:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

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

以下の式の値を返します。

**引数:** `x`, `y`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:675`.

`public int IsWaterTile(int x, int y)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`](JA-Runtime-Helpers-4#helper-42378e27d1bdc949): `AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Land land ? land.TileData.IsWet

                : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length

                    && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0);
```

<a id="helper-7ed422daabc82f70"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:141`.

`public int LastCorpse`

**結果:** `int`.

**結果:** `Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0))`.

**呼び出し:** `Invoke`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int LastCorpse => Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0));
```

<a id="helper-761d2d1a6c5d63f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int MaxMana`

**結果:** `int`.

**結果:** `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MaxMana => Invoke(() => CurrentPlayer?.ManaMax ?? 0);
```

<a id="helper-7261a5608a571268"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`

以下の式の値を返します。

**引数:** `sourceContainerId`, `type`, `color`, `targetContainerId`, `x`, `y`, `z`, `delayMs`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1451`.

`public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)`

**結果:** `int`.

**結果:** `MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0`.

**呼び出し:** `MoveContainerItems`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)

            => MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0;
```

<a id="helper-7b5a3501085f9747"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:173`.

`public int Race`

**結果:** `int`.

**結果:** `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

<a id="helper-75060c8b443810f6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`

示された呼び出しと状態更新を実行します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3098`.

`public void SelectGump(int id)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id); if (_selectedServerGump == null && id >= 0 && id < gumps.Count) { _selectedServerGump = gumps[id]; } if (_selectedServerGump == null) { Error($"UO.SelectGump: gump {id} was not found"); } })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id); if (_selectedServerGump == null && id >= 0 && id < gumps.Count) { _selectedServerGump = gumps[id]; } if (_selectedServerGump == null) { Error($"UO.SelectGump: gump {id} was not found"); } })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](JA-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](JA-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SelectGump: gump {id} was not found")`.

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

以下の式の値を返します。

**引数:** `gumpIndex`, `triggerId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2966`.

`public int SendGumpSelect(int gumpIndex, int triggerId)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex); return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found"); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex); return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found"); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](JA-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](JA-Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found")`.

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

**引数:** `type`, `color`, `quantity`, `maxPrice`, `name`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3824`.

`public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`](JA-Runtime-Helpers-0#helper-02c417b4faec279a): `SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name) =>

            Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name));
```

<a id="helper-75867d3798246055"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`

以下の式の値を返します。

**引数:** `figureId`, `kind`, `coord`, `x1`, `y1`, `x2`, `y2`, `brushColor`, `brushStyle`, `color`, `worldNum`, `text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2529`.

`public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**結果:** `int`.

**結果:** `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.UI.Gumps.WorldMapGump.SetYokoMapFigure`](JA-Runtime-Helpers-E#helper-e126081b55dfc6ea): `WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

            => Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```

<a id="helper-7a9010838e65ce91"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`

示された呼び出しと状態更新を実行します。

**引数:** `enabled`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:316`.

`public void SetPauseScriptOnDisconnectStatus(int enabled)`

**結果:** `void`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetPauseScriptOnDisconnectStatus(int enabled) => _manager.PauseScriptsOnDisconnect = enabled != 0;
```

<a id="helper-754697a929f033e8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`

以下の式の値を返します。

**引数:** `pattern`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3992`.

`private static string[] SplitPatterns(string pattern)`

**結果:** `string[]`.

**結果:** `(pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)`.

**呼び出し:** `(pattern ?? string.Empty).Split`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string[] SplitPatterns(string pattern) => (pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
```

<a id="helper-78aa6e9faffa305f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`

示された呼び出しと状態更新を実行します。

**引数:** `type`, `x`, `y`, `z`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:854`.

`public void TargetToTile(int type, int x, int y, int z)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.TargetManager.IsServerTarget) _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.TargetManager.IsServerTarget) _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z); })`. オーバーロード候補です。ソースは選択された候補を確定していません。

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

**引数:** `text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1957`.

`public void TextPrint(string text)`

**結果:** `void`.

**呼び出し:** `_textWindow.RemoveRange`, `_textWindow.Add`, `Invoke`.

**条件:** `_textWindow.Count >= MaxTextWindowLines`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible"); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible"); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](JA-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](JA-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible")`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `timeoutMs`, `pingMs`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:347`.

`private bool TryProbeServerPing(int timeoutMs, out int pingMs)`

**結果:** `bool`.

**結果:** `false`; `pingMs >= 0`.

**呼び出し:** `Math.Max`, `Invoke`, `NetClient.Socket.Statistics.GetPingEchoGeneration`, `Wait`, `Math.Min`.

**条件:** `request.Token < 0`; `NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation`; `timeout == 0`; `remaining <= 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected) return (-1, -1); return NetClient.Socket.Statistics.SendPingProbe(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected) return (-1, -1); return NetClient.Socket.Statistics.SendPingProbe(); })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait((int)Math.Min(10, remaining))`.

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

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1301`.

`public void UnsetReceivingContainer()`

**結果:** `void`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

<a id="helper-712e0fa86f80746d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`

示された呼び出しと状態更新を実行します。

**引数:** `id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:777`.

`public void UseObject(int id)`

**結果:** `void`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.DoubleClick(_world, (uint)id))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.DoubleClick(_world, (uint)id))`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.GameActions.DoubleClick`](JA-Runtime-Helpers-5#helper-5745986541241ad9): `GameActions.DoubleClick(_world, (uint)id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

<a id="helper-7f3960604d6a8f53"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`

示された呼び出しと状態更新を実行します。

**引数:** `name`, `oneShot`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:107`.

`public static void OverrideLastCharacter(string name, bool oneShot = false)`

**結果:** `void`.

**呼び出し:** `string.IsNullOrEmpty`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `serial`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:277`.

`public static T GetGump<T>(uint? serial = null)`

**結果:** `T`.

**結果:** `t`; `null`.

**条件:** `serial.HasValue`; `!c.IsDisposed && c.LocalSerial == serial.Value && c is T t`; `!c.IsDisposed && c is T t`.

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

**引数:** `scriptKey`, `text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:679`.

`internal void AppendIdeOutput(string scriptKey, string text)`

**結果:** `void`.

**呼び出し:** `_ideToolBuffers.AppendOutput`.

**呼び出し:**
- [`ClassicUO.Game.Managers.YokoIdeToolBuffers.AppendOutput`](JA-Runtime-Helpers-6#helper-6910f60fa9266472): `_ideToolBuffers.AppendOutput(scriptKey, text)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void AppendIdeOutput(string scriptKey, string text) =>
            _ideToolBuffers.AppendOutput(scriptKey, text);
```

<a id="helper-7540976776b4b53b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetPendingTargetSerials`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3347`.

`internal int[] GetPendingTargetSerials()`

**結果:** `int[]`.

**結果:** `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray()`.

**呼び出し:** `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray`, `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select`, `_pendingTargets.ToArray().Where`, `_pendingTargets.ToArray`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal int[] GetPendingTargetSerials() =>
            // Zero denotes a queued tile/cancellation. Waiting() and timed casts
            // need to count these entries as well as object serials.
            _pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray();
```

<a id="helper-72227f05419d5088"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`

処理をゲームスレッドに渡し、キャンセルを反映します。

**引数:** `callback`, `cancellationToken`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3457`.

`internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)`

**結果:** `T`.

**結果:** `callback()`; `result.Task.GetAwaiter().GetResult()`.

**呼び出し:** `nameof`, `cancellationToken.ThrowIfCancellationRequested`, `Volatile.Read`, `callback`, `EnqueueMainThreadAction`, `result.Task.Wait`, `result.Task.GetAwaiter().GetResult`, `result.Task.GetAwaiter`.

**条件:** `callback == null`; `Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId`.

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

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3804`.

`private void MarkRuntimeStateChanged()`

**結果:** `void`.

**呼び出し:** `Interlocked.Increment`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void MarkRuntimeStateChanged() =>
            Interlocked.Increment(ref _runtimeStateRevision);
```

<a id="helper-7f8e9cdda7f8f815"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`

示された呼び出しと状態更新を実行します。

**引数:** `serial`, `owner`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3287`.

`internal void QueueTarget(uint serial, CancellationToken owner = default)`

**結果:** `void`.

**呼び出し:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.Enqueue`.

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

コードに示す規則に従って引数を解析または解決します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.Client/Game/World.cs:258`.

`internal string ResolveProfileServerName()`

**結果:** `string`.

**結果:** `_profileServerIdentity`.

**呼び出し:** `string.IsNullOrWhiteSpace`, `Path.Combine`, `ProfileShardIdentity.Resolve`.

**条件:** `string.IsNullOrWhiteSpace(_profileServerIdentity)`.

**呼び出し:**
- [`ClassicUO.Configuration.ProfileShardIdentity.Resolve`](JA-Runtime-Helpers-A#helper-a56ae50d7d4259f4): `ProfileShardIdentity.Resolve( runtimeName, Settings.GlobalSettings.IP, Settings.GlobalSettings.Port, _selectedProfileShardHost, defaultSettingsPath, authoritativeEndpoint: _sessionAccount != null )`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `timeout`, `retries`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3847`.

`public int CheckLag(InjectionValue timeout, InjectionValue retries)`

**結果:** `int`.

**結果:** `1`; `0`.

**呼び出し:** `Math.Max`, `NumberConversions.ToInt`, `bridge.CheckLag`.

**条件:** `bridge.CheckLag(timeoutMs) != 0`.

**呼び出し:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(retries)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](JA-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `values`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4951`.

`private InjectionValue CompactGetWorldItems(InjectionValue[] values)`

**結果:** `InjectionValue`.

**結果:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(filtered.Select(id => new InjectionValue(id)).ToArray())`.

**呼び出し:** `ResolveType`, `NumberConversions.ToInt`, `ResolveCompactDistance`, `bridge.GetFindDistance`, `TryResolveWorldItemQueryContainer`, `Array.Empty<InjectionValue>`, `ToBoolean`, `ResolveCompactMaxZ`.

**条件:** `values.Length > 3 && !TryResolveWorldItemQueryContainer(values[3], out container)`; `nearest`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](JA-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](JA-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`](JA-Runtime-Helpers-2#helper-2c708eba7e8f2261): `TryResolveWorldItemQueryContainer(values[3], out container)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](JA-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](JA-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](JA-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](JA-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](JA-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](JA-Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](JA-Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](JA-Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](JA-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](JA-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](JA-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(distanceObject)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(zObject)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](JA-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(container > 0 ? container : id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `spellName`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6614`.

`private int? ConvertSpellName(string spellName)`

**結果:** `int?`.

**結果:** `classicUoSpellId`; `spellId`; `null`.

**呼び出し:** `(spellName ?? string.Empty).Trim().Replace`, `(spellName ?? string.Empty).Trim`, `bridge.ResolveSpell`, `spellNameToSpellId.TryGetValue`, `NumberConversions.TryStr2Int`.

**条件:** `classicUoSpellId > 0`; `spellNameToSpellId.TryGetValue(requested, out var spellId)`; `NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveSpell`](JA-Runtime-Helpers-2#helper-2227732bc31b1be4): `bridge.ResolveSpell(requested)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](JA-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(requested, out spellId)`.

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

以下の式の値を返します。

**引数:** `type`, `color`, `container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5314`.

`public int Count(int type, int color, int container)`

**結果:** `int`.

**結果:** `bridge.Count(type, color, container)`.

**呼び出し:** `bridge.Count`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](JA-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(type, color, container)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int container)

            => bridge.Count(type, color, container);
```

<a id="helper-7f10b330acaf02c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Date`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6027`.

`public int Date()`

**結果:** `int`.

**結果:** `(now.Year % 100) * 10000 + now.Month * 100 + now.Day`.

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

以下の条件を確認し、示された結果を返します。

**引数:** `easyValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2498`.

`private static int DecodeEasyUoId(string easyValue)`

**結果:** `int`.

**結果:** `unchecked((int)value)`.

**呼び出し:** `(easyValue ?? string.Empty).ToUpperInvariant`.

**条件:** `character < 'A' || character > 'Z'`.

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

**引数:** `text`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5500`.

`public void DeleteJournal(InjectionValue text)`

**結果:** `void`.

**呼び出し:** `DeleteJournal`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](JA-Runtime-Helpers-6#helper-64562784cdf6cc56): `DeleteJournal((string)text)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

<a id="helper-799f5b754d15a611"></a>
## `InjectionScript.Runtime.InjectionApiUO.EUO2Inj`

以下の条件を確認し、示された結果を返します。

**引数:** `easyValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3483`.

`public string EUO2Inj(InjectionValue easyValue)`

**結果:** `string`.

**結果:** `NumberConversions.ToHex(unchecked((int)value))`.

**呼び出し:** `easyValue.ToString().ToUpperInvariant`, `easyValue.ToString`, `NumberConversions.ToHex`.

**条件:** `c < 'A' || c > 'Z'`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](JA-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](JA-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](JA-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](JA-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](JA-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](JA-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](JA-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](JA-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](JA-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](JA-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](JA-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](JA-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](JA-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](JA-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](JA-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](JA-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](JA-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](JA-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](JA-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](JA-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](JA-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](JA-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](JA-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<a id="helper-7de8216d2a645787"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

以下の条件を確認し、示された結果を返します。

**引数:** `type`, `color`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4688`.

`public string FindType(InjectionValue type, InjectionValue color)`

**結果:** `string`.

**結果:** `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`; `FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false)`.

**呼び出し:** `color.String.Equals`, `FindType`, `ResolveType`, `ConvertContainer`, `NumberConversions.ToInt`.

**条件:** `color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](JA-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](JA-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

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

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5587`.

`public int GetFoundedTextID()`

**結果:** `int`.

**結果:** `foundedTextId >= 0 ? foundedTextId : 0`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```

<a id="helper-79dc02fd3f22786f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5588`.

`public int GetFoundedTextIndex()`

**結果:** `int`.

**呼び出し:** `reader.FindJournalEntryIndex`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

<a id="helper-7bd938355a6f56f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5590`.

`public string GetFoundedTextSerial()`

**結果:** `string`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

<a id="helper-721b1565cbfbcc77"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3715`.

`public string GetGraphics(string id)`

**結果:** `string`.

**結果:** `GetGraphics(GetObject(id))`.

**呼び出し:** `GetGraphics`, `GetObject`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](JA-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<a id="helper-7472c7736b7b8a35"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

以下の式の値を返します。

**引数:** `identifier`, `key`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3334`.

`public InjectionValue GetGump(string identifier, int key)`

**結果:** `InjectionValue`.

**結果:** `LastGump(identifier, key)`.

**呼び出し:** `LastGump`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](JA-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, key)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

<a id="helper-731645e8f7334e3c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3721`.

`public string GetLayer(InjectionValue id)`

**結果:** `string`.

**結果:** `ConvertLayer(bridge.GetLayer(GetObject(id)))`.

**呼び出し:** `ConvertLayer`, `bridge.GetLayer`, `GetObject`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](JA-Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](JA-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<a id="helper-7a1dc780695f5b7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3875`.

`public int GetRun()`

**結果:** `int`.

**結果:** `bridge.GetRun(bridge.Self)`.

**呼び出し:** `bridge.GetRun`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](JA-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a id="helper-7c2c437d03dd3523"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3667`.

`public int GetZ()`

**結果:** `int`.

**結果:** `GetZ("self")`.

**呼び出し:** `GetZ`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](JA-Runtime-Helpers-F#helper-fec2024fe8a09d3d): `GetZ("self")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a id="helper-752272810a7d883a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3669`.

`public int GetZ(int id)`

**結果:** `int`.

**結果:** `bridge.GetZ(id)`.

**呼び出し:** `bridge.GetZ`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a id="helper-788f5e1f7de35554"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

以下の式の値を返します。

**引数:** `id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4470`.

`public int Grab(InjectionValue id)`

**結果:** `int`.

**結果:** `CompactGrab(new[] { id })`.

**呼び出し:** `CompactGrab`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a id="helper-747b55d2b75aa6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

以下の式の値を返します。

**引数:** `amount`, `id`, `container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4474`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)`

**結果:** `int`.

**結果:** `CompactGrab(new[] { amount, id, container })`.

**呼び出し:** `CompactGrab`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](JA-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { amount, id, container })`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)

            => CompactGrab(new[] { amount, id, container });
```

<a id="helper-77759895f17add8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

以下の式の値を返します。

**引数:** `firstId`, `secondId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3329`.

`public int GumpExists(InjectionValue firstId, InjectionValue secondId)`

**結果:** `int`.

**結果:** `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.

**呼び出し:** `bridge.GumpExists`, `NumberConversions.ToInt`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](JA-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(secondId)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<a id="helper-747d9022e3296b9e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Inj2EUO`

以下の条件を確認し、示された結果を返します。

**引数:** `serialValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3469`.

`public string Inj2EUO(InjectionValue serialValue)`

**結果:** `string`.

**結果:** `"A"`; `result.ToString()`.

**呼び出し:** `NumberConversions.ToInt`, `result.Insert`, `result.ToString`.

**条件:** `value == 0`.

**呼び出し:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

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

以下の式の値を返します。

**引数:** `identifier`, `key`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3332`.

`public InjectionValue LastGump(string identifier, int key)`

**結果:** `InjectionValue`.

**結果:** `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.

**呼び出し:** `ConvertGumpValue`, `bridge.GetGumpValue`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](JA-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](JA-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<a id="helper-700ab046583b1c4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MaxWeight`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4002`.

`public int MaxWeight()`

**結果:** `int`.

**結果:** `bridge.MaxWeight`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](JA-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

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
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](JA-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`](JA-Runtime-Helpers-6#helper-6305c09aff24a0c3): `bridge.MoveTo( x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors, state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier), Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ, optimized, state.MoveBetweenTwoCorners != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](JA-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](JA-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`](JA-Runtime-Helpers-2#helper-2bc0657030c1388e): `IsCurrentRequest()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`](JA-Runtime-Helpers-F#helper-f2b7989475d167a7): `StopOwnRequest()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`](JA-Runtime-Helpers-E#helper-e67ac025750db13c): `bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](JA-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](JA-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3387`.

`public int Picking()`

**結果:** `int`.

**結果:** `bridge.Picking()`.

**呼び出し:** `bridge.Picking`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](JA-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<a id="helper-728aeedd59e7f6e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

以下の条件を確認し、示された結果を返します。

**引数:** `min`, `max`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6045`.

`public int Random(int min, int max)`

**結果:** `int`.

**結果:** `min`; `(int)(min + (long)random.Next((int)count))`; `(int)(min + (long)(sample % (ulong)count))`.

**呼び出し:** `random.Next`, `random.NextBytes`, `BitConverter.ToUInt32`.

**条件:** `min > max`; `min == max`; `count <= int.MaxValue`.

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

コードに示す規則に従って引数を解析または解決します。

**引数:** `value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5199`.

`private int ResolveCompactMaxZ(InjectionValue value)`

**結果:** `int`.

**結果:** `parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed)`.

**呼び出し:** `NumberConversions.ToInt`, `bridge.GetFindVertical`, `Math.Max`.

**呼び出し:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](JA-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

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

**引数:** `message`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5388`.

`public void Say(string message)`

**結果:** `void`.

**呼び出し:** `bridge.Say`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](JA-Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<a id="helper-73e809a5f83cd494"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

以下の式の値を返します。

**引数:** `name`, `quality`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6022`.

`public int Snap(string name, int quality)`

**結果:** `int`.

**結果:** `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

**呼び出し:** `bridge.Snap`, `Math.Max`, `Math.Min`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](JA-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a id="helper-7a14a2c9e3eca7f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

以下の式の値を返します。

**引数:** `name`, `quality`, `includeUi`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6023`.

`public int Snap(string name, int quality, bool includeUi)`

**結果:** `int`.

**結果:** `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi)`.

**呼び出し:** `bridge.Snap`, `Math.Max`, `Math.Min`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](JA-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi);
```

<a id="helper-7815ddb7b91c6fe1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`

以下の条件を確認し、示された結果を返します。

**引数:** `recording`, `name`, `arguments`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2739`.

`private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)`

**結果:** `bool`.

**結果:** `false`; `!string.IsNullOrWhiteSpace(name)`.

**呼び出し:** `Array.Empty<InjectionValue>`, `string.IsNullOrWhiteSpace`, `recording.Split`, `fields[0].Equals`, `DecodeRecordingText`, `Math.Max`, `TryDeserializeRecordedValue`.

**条件:** `string.IsNullOrWhiteSpace(recording)`; `fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)`; `!TryDeserializeRecordedValue(fields[index], out values[index - 2])`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeRecordingText`](JA-Runtime-Helpers-F#helper-fe62b19e041044cb): `DecodeRecordingText(fields[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`](JA-Runtime-Helpers-A#helper-a8d69e725c1f48c7): `TryDeserializeRecordedValue(fields[index], out values[index - 2])`.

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

以下の式の値を返します。

**引数:** `type`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4181`.

`public int UseFromGround(InjectionValue type)`

**結果:** `int`.

**結果:** `UseFromGround(type, new InjectionValue(-1))`.

**呼び出し:** `UseFromGround`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](JA-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a id="helper-781ec0078ea6e9dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

示された呼び出しと状態更新を実行します。

**引数:** `id1`, `id2`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4276`.

`public void WaitTargetObject(int id1, int id2)`

**結果:** `void`.

**呼び出し:** `bridge.WaitTargetObject`, `Timer`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(id1, id2)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](JA-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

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

**引数:** `startTime`, `maxDelay`, `text`, `equals`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5519`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)`

**結果:** `void`.

**呼び出し:** `WaitingForJournalText`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](JA-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](JA-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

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
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](JA-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](JA-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](JA-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](JA-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7bf19327e53cb5e6"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`

以下の条件を確認し、示された結果を返します。

**引数:** `name`, `argumentValues`, `subrutineDefinition`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:34`.

`public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)`

**結果:** `bool`.

**結果:** `false`; `true`; `subrutineDefinition != null`.

**呼び出し:** `byName.TryGetValue`, `argumentValues.ToArray`, `arities.TryGetValue`, `StringComparer.OrdinalIgnoreCase.Compare`, `candidate.GetSignature`, `wildcard.GetSignature`.

**条件:** `!byName.TryGetValue(name, out var arities)`; `!arities.TryGetValue(arguments.Count, out var overloads)`; `kind == InjectionValueKind.Any`; `kind == arguments[i].Kind`.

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
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(finishX, finishY, finishZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](JA-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(startX, startY)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](JA-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(x, y)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](JA-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(x, y, z.Value)`.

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

以下の式の値を返します。

**引数:** `name`, `graphic`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:30`.

`public bool TryGet(string name, out int graphic)`

**結果:** `bool`.

**結果:** `values.TryGetValue((name ?? string.Empty).Trim(), out graphic)`.

**呼び出し:** `values.TryGetValue`, `(name ?? string.Empty).Trim`.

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

**引数:** `name`, `value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:16`.

`public void Set(string name, T value)`

**結果:** `void`.

**呼び出し:** `items.ContainsKey`, `items.Add`, `.Invoke`.

**条件:** `!items.ContainsKey(name)`; `notify`.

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
