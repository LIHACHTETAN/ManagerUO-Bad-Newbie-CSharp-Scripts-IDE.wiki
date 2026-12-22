[Українська](Runtime-Helpers-7) · [Русский](RU-Runtime-Helpers-7) · [English](EN-Runtime-Helpers-7) · [Deutsch](DE-Runtime-Helpers-7) · [Français](FR-Runtime-Helpers-7) · [Italiano](IT-Runtime-Helpers-7) · [Español](ES-Runtime-Helpers-7) · [繁體中文](ZH-TW-Runtime-Helpers-7) · [日本語](JA-Runtime-Helpers-7) · [한국어](KO-Runtime-Helpers-7)

# Helper functions 7

Internal implementation code; this is not a standalone script.

<a id="helper-70d5a8bfb8058b88"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:468`.

**Result:** `true`.

**Calls:**
- [`ClassicUO.CSharp.CSharpCallbacks.IsRunning`](EN-Runtime-Helpers-B#helper-b47230c0e087c395): `IsRunning(runningName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

<a id="helper-7695f77f11e1d761"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:482`.

`when Length== 1:
                string routine = Convert.ToString(arguments[0]) ?? ""`

**Result:** `when`.

**Calls:** `Convert.ToString`.

**Calls:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](EN-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(routine)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Cancel`](EN-Runtime-Helpers-2#helper-26fe27ab5990004a): `Cancel(routine)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

<a id="helper-7d7058e815357301"></a>
## `ClassicUO.CSharp.CSharpCallbacks.HandlerName`

Performs the displayed calls and state updates.

**Parameters:** `object? value`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:382`.

`private static string HandlerName(object? value)`

**Result:** `string`.

**Conditions:**

- `name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**Calls:**

- `(Convert.ToString(value) ?? "").Trim`
- `Convert.ToString`
- `name.StartsWith`
- `name[5..].Trim`
- `name[6..].Trim`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int page, string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2172`.

`public void BookSetPageText(int page, string text)`

**Result:** `void`.

**Conditions:**

- `book == null`
- `!book.BadNewbieTrySetPageText(page, text)`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](EN-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTrySetPageText`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void BookSetPageText(int page, string text) => Invoke(() =>

        {

            ISessionBook book = GetOpenBook();

            if (book == null) { Error("UO.BookSetPageText: no open book."); return; }

            if (!book.BadNewbieTrySetPageText(page, text))

                Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long.");

        });
```


<a id="helper-7e1c42317e683b25"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1740`.

`public void Bow()`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.EmoteAction`](EN-Runtime-Helpers-5#helper-55d79fed3ee50496)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```


<a id="helper-75da68b15225de74"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:732`.

`public void CloseMenu()`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ServerMenus.Snapshot`
- `menu.CancelForBadNewbie`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CloseMenu() => Invoke(() =>

        {

            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())

                menu.CancelForBadNewbie();

        });
```


<a id="helper-7be00ad6a37ef491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:194`.

`public int ColdResistance`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ColdResistance => Invoke(() => CurrentPlayer?.ColdResistance ?? 0);
```


<a id="helper-7643275ba2824145"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`

Performs the displayed calls and state updates.

**Parameters:** `string message`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4267`.

`public void Error(string message)`

**Result:** `void`.

**Calls:**

- [`ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Error(string message) => ReportStatus(message);
```


<a id="helper-79059a23d493a690"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2634`.

`public int FindCount()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => _findCount;
```


<a id="helper-7a3c45512ac91231"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int FindItem`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindItem => _findItem;
```


<a id="helper-70ac09ef1e1fcf41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`

Performs the displayed calls and state updates.

**Parameters:** `int type, int notoriety`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3051`.

`public int FindNotoriety(int type, int notoriety)`

**Result:** `int`.

**Conditions:**

- `mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player

                        || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type

                        || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety

                        || mobile.Distance > State.FindDistance

                        || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](EN-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- `Math.Abs`
- [`RegisterFound`](EN-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](EN-Runtime-Helpers-B#helper-b4cf216551555e4d))

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:210`.

`public int GameServerPort`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GameServerPort => Settings.GlobalSettings.Port;
```


<a id="helper-7b13f416bc6d88d7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:266`.

`public int GetHP(int id)`

**Result:** `int`.

**Calls:**

- [`WithEntity`](EN-Runtime-Helpers-0#helper-06e8b3836a504850)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```


<a id="helper-7a1aaaf8940159a3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:653`.

`public int GetLocked(int id)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```


<a id="helper-7899f3921eaa1062"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:376`.

`public int GetPing()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => NetClient.Socket.Statistics.ServerPing;
```


<a id="helper-75e15a29cf70d31f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`

Performs the displayed calls and state updates.

**Parameters:** `buffer`, `offset`, `value`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3919`.

`static void Write32(byte[] buffer, int offset, int value)`

**Result:** `void`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int tradeNumber`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:299`.

`public string GetTradeOpponentName(int tradeNumber)`

**Result:** `string`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](EN-Runtime-Helpers-5#helper-5bafb347c49475d6)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetTradeOpponentName(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-7213a8dbb9051512"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes`

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int startTime, int endTime, int limit`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2294`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Result:** `int`.

**Calls:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- [`FindJournal`](EN-Runtime-Helpers-A#helper-abbe6621ced40f26)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string pattern, int startTime, int endTime, int limit`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2308`.

`public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Result:** `int`.

**Calls:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- [`FindJournal`](EN-Runtime-Helpers-A#helper-abbe6621ced40f26)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:702`.

`public int IsWaterTile(int x, int y)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`AnyTileAt`](EN-Runtime-Helpers-4#helper-42378e27d1bdc949)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>
            tile is Land land ? land.TileData.IsWet
                : tile.Graphic < Client.UO.FileManager.TileData.StaticCount
                    && Client.UO.FileManager.TileData.GetStatic(tile.Graphic).IsWet) ? 1 : 0);
```


<a id="helper-7ed422daabc82f70"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:168`.

`public int LastCorpse`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault`
- `_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy`
- `_world.Items.Values.Where`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int LastCorpse => Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0));
```


<a id="helper-761d2d1a6c5d63f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:192`.

`public int MaxMana`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MaxMana => Invoke(() => CurrentPlayer?.ManaMax ?? 0);
```


<a id="helper-7261a5608a571268"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`

Performs the displayed calls and state updates.

**Parameters:** `int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1601`.

`public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)`

**Result:** `int`.

**Calls:**

- [`MoveContainerItems`](EN-Runtime-Helpers-C#helper-c56729f69408ad67)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)

            => MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0;
```


<a id="helper-7b5a3501085f9747"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:200`.

`public int Race`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```


<a id="helper-75060c8b443810f6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3323`.

`public void SelectGump(int id)`

**Result:** `void`.

**Conditions:**

- `_selectedServerGump == null && id >= 0 && id < gumps.Count`
- `_selectedServerGump == null`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `gumps.FirstOrDefault`
- [`Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int gumpIndex, int triggerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3184`.

`public int SendGumpSelect(int gumpIndex, int triggerId)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- [`SendGumpButtonUnsafe`](EN-Runtime-Helpers-C#helper-ca8591b9bc40b00a)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);

            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");

        });
```


<a id="helper-726bf434367a64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`

Performs the displayed calls and state updates.

**Parameters:** `int type, int color, int quantity, int maxPrice, string name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4171`.

`public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name)`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SetAutoShopRule`](EN-Runtime-Helpers-0#helper-02c417b4faec279a)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name) =>
            Invoke(() => SetAutoShopRule(GameplaySettings?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name));
```


<a id="helper-75867d3798246055"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`

Performs the displayed calls and state updates.

**Parameters:** `int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2704`.

`public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`WorldMapGump.SetBadNewbieMapFigure`](EN-Runtime-Helpers-E#helper-e126081b55dfc6ea)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

            => Invoke(() => WorldMapGump.SetBadNewbieMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```


<a id="helper-7a9010838e65ce91"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`

Numeric compatibility alias of UO.PauseScriptsOnDisconnect: 0 disables the policy and a nonzero integer enables it for this execution. It leaves GUI preferences, defaults for other runs and other owners unchanged. This controls behavior on connection loss; it is not a manual Pause/Resume command. Read connection state and the current paused state separately.

**Parameters:** `int enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:349`.

`public void SetPauseScriptOnDisconnectStatus(int enabled)`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `WriteGameplaySetting`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetPauseScriptOnDisconnectStatus(int enabled) => Invoke(() => WriteGameplaySetting("PauseScriptsOnDisconnect", new InjectionValue(enabled != 0 ? 1 : 0)));
```


<a id="helper-754697a929f033e8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`

Performs the displayed calls and state updates.

**Parameters:** `string pattern`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4359`.

`private static string[] SplitPatterns(string pattern)`

**Result:** `string[]`.

**Calls:**

- `(pattern ?? string.Empty).Split`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitPatterns(string pattern) => (pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
```


<a id="helper-78aa6e9faffa305f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`

Performs the displayed calls and state updates.

**Parameters:** `int type, int x, int y, int z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:889`.

`public void TargetToTile(int type, int x, int y, int z)`

**Result:** `void`.

**Conditions:**

- `_world.TargetManager.IsServerTarget`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.Target`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>

        {

            if (_world.TargetManager.IsServerTarget)

                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);

        });
```


<a id="helper-7ea4efb7a9a3052c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`

Performs the displayed calls and state updates.

**Parameters:** `string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2153`.

`public void TextPrint(string text)`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => Invoke(() =>
        {
            _world.InfoTextWindow.Append(_world, text);
            ReportStatus($"UO.TextPrint: {_world.InfoTextWindow.Count} line(s) visible");
        });
```


<a id="helper-77d599ee68442880"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryProbeServerPing`

Performs the displayed calls and state updates.

**Parameters:** `int timeoutMs, out int pingMs`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:380`.

`private bool TryProbeServerPing(int timeoutMs, out int pingMs)`

**Result:** `bool`.

**Conditions:**

- `!_world.InGame || !NetClient.Socket.IsConnected`
- `request.Token < 0`
- `NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation`
- `timeout == 0`

**Calls:**

- `Math.Max`
- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Statistics.SendPingProbe`
- `NetClient.Socket.Statistics.GetPingEchoGeneration`
- [`Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1445`.

`public void UnsetReceivingContainer()`

**Result:** `void`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```


<a id="helper-712e0fa86f80746d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:809`.

`public void UseObject(int id)`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.DoubleClick`](EN-Runtime-Helpers-5#helper-5745986541241ad9)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id) => Invoke(() => {
            using var movement = CurrentPlayer?.Pathfinder?.BindScriptMovement(State);
            GameActions.DoubleClick(_world, (uint)id);
        });
```


<a id="helper-7f3960604d6a8f53"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`

Performs the displayed calls and state updates.

**Parameters:** `string name, bool oneShot = false`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:107`.

`public static void OverrideLastCharacter(string name, bool oneShot = false)`

**Result:** `void`.

**Calls:**

- `string.IsNullOrEmpty`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void OverrideLastCharacter(string name, bool oneShot = false)
        {
            LastCharacterNameOverride = name ?? string.Empty;
            LastCharacterNameOverrideOneShot = oneShot && !string.IsNullOrEmpty(LastCharacterNameOverride);
        }
```


<a id="helper-71c69994389db7f5"></a>
## `ClassicUO.Game.Managers.UIManager.GetGump`

Performs the displayed calls and state updates.

**Parameters:** `uint? serial = null`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:367`.

`public static T GetGump<T>(uint? serial = null)`

**Result:** `T`.

**Conditions:**

- `serial.HasValue`
- `!c.IsDisposed && c.LocalSerial == serial.Value && c is T t`
- `!c.IsDisposed && c is T t`

**Calls:**

—

Internal implementation code; this is not a standalone script.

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
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.AppendIdeOutput`

Performs the displayed calls and state updates.

**Parameters:** `string scriptKey, string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:876`.

`internal void AppendIdeOutput(string scriptKey, string text)`

**Result:** `void`.

**Calls:**

- `_ideToolBuffers.AppendOutput`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void AppendIdeOutput(string scriptKey, string text, bool alreadyInJournal = false) =>
            _ideToolBuffers.AppendOutput(scriptKey, text, alreadyInJournal);
```


<a id="helper-7540976776b4b53b"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetPendingTargetSerials`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3826`.

`internal int[] GetPendingTargetSerials()`

**Result:** `int[]`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal int[] GetPendingTargetSerials()
        {
            // Zero denotes a queued tile or cancellation.
            lock (_pendingTargetLock)
                return _pendingTargets.Where(t => !t.Owner.IsCancellationRequested)
                    .Select(t => (int)t.Serial).ToArray();
        }
```


<a id="helper-72227f05419d5088"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.InvokeOnGameThread`

Performs the displayed calls and state updates.

**Parameters:** `Func<T> callback, CancellationToken cancellationToken`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3962`.

`internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)`

**Result:** `T`.

**Conditions:**

- `callback == null`
- `Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId`
- `cancellationToken.IsCancellationRequested`

**Calls:**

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

Internal implementation code; this is not a standalone script.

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
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.MarkRuntimeStateChanged`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4332`.

`private void MarkRuntimeStateChanged()`

**Result:** `void`.

**Calls:**

- `Interlocked.Increment`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void MarkRuntimeStateChanged() =>

            Interlocked.Increment(ref _runtimeStateRevision);
```


<a id="helper-7f8e9cdda7f8f815"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.QueueTarget`

Performs the displayed calls and state updates.

**Parameters:** `uint serial, CancellationToken owner = default`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3755`.

`internal void QueueTarget(uint serial, CancellationToken owner = default)`

**Result:** `void`.

**Calls:**

- `owner.ThrowIfCancellationRequested`
- `_pendingTargets.Enqueue`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int buttonID`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:144`.

`public override void OnButtonClick(int buttonID)`

**Result:** `void`.

**Conditions:**

- `SessionState is { } state`
- `!IsDisposed && (LocalSerial != 0 || ServerSerial != 0)`
- `CanMove`

**Calls:**

- `state.OnButtonClick`
- `switches.Add`
- `entries.Add`
- [`GameActions.ReplyGump`](EN-Runtime-Helpers-5#helper-5c6fbbe504e8a953)
- `switches.ToArray`
- `entries.ToArray`
- `UIManager.SavePosition`
- `UIManager.RemovePosition`
- [`Dispose`](EN-Runtime-Helpers-4#helper-457dcf1a45c0dae1)

The source file contains the complete code; exact excerpts follow.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/World.cs:366`.

`internal string ResolveProfileServerName()`

**Result:** `string`.

**Conditions:**

- `string.IsNullOrWhiteSpace(_profileServerIdentity)`

**Calls:**

- `string.IsNullOrWhiteSpace`
- `Path.Combine`
- [`ProfileShardIdentity.Resolve`](EN-Runtime-Helpers-A#helper-a56ae50d7d4259f4)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue timeout, InjectionValue retries`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3963`.

`public int CheckLag(InjectionValue timeout, InjectionValue retries)`

**Result:** `int`.

**Conditions:**

- `bridge.CheckLag(timeoutMs) != 0`

**Calls:**

- `Math.Max`
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.CheckLag`](EN-Runtime-Helpers-C#helper-c0511d537dcbec22)

Internal implementation code; this is not a standalone script.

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

Collects loaded item IDs. Applies the filters and ignore rules, reads each required ground distance once, and checks container distance and height once for its contents.

**Parameters**

`values` (`type`, `color`, `distance`, `container`, `nearest`, `maxZ`)

**Result**

An array of item IDs. An empty array indicates no match or an unavailable container.

**Source**

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5066`

Internal implementation

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetWorldItems(InjectionValue[] values) =>
            ReadWorldQuery(() => ReadWorldItems(values));
```

<a id="helper-7443d91d56d78e93"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`

Performs the displayed calls and state updates.

**Parameters:** `string spellName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6766`.

`private int? ConvertSpellName(string spellName)`

**Result:** `int?`.

**Conditions:**

- `classicUoSpellId > 0`
- `spellNameToSpellId.TryGetValue(requested, out var spellId)`
- `NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0`

**Calls:**

- `(spellName ?? string.Empty).Trim().Replace`
- `(spellName ?? string.Empty).Trim`
- [`bridge.ResolveSpell`](EN-Runtime-Helpers-2#helper-2227732bc31b1be4)
- `spellNameToSpellId.TryGetValue`
- [`NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int type, int color, int container`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5466`.

`public int Count(int type, int color, int container)`

**Result:** `int`.

**Calls:**

- [`bridge.Count`](EN-Runtime-Helpers-B#helper-b5c773b691289aa8)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int container)

            => bridge.Count(type, color, container);
```


<a id="helper-7f10b330acaf02c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Date`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6179`.

`public int Date()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```


<a id="helper-7e2f3bcc3adc75c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`

Performs the displayed calls and state updates.

**Parameters:** `string easyValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2616`.

`private static int DecodeEasyUoId(string easyValue)`

**Result:** `int`.

**Conditions:**

- `character < 'A' || character > 'Z'`

**Calls:**

- `(easyValue ?? string.Empty).ToUpperInvariant`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue text`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5652`.

`public void DeleteJournal(InjectionValue text)`

**Result:** `void`.

**Calls:**

- [`DeleteJournal`](EN-Runtime-Helpers-6#helper-64562784cdf6cc56) ([2](EN-Runtime-Helpers-7#helper-71e8848d1c868570) · [3](EN-Runtime-Helpers-9#helper-9e196c36580c027b))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```


<a id="helper-799f5b754d15a611"></a>
## `InjectionScript.Runtime.InjectionApiUO.EUO2Inj`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue easyValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3621`.

`public string EUO2Inj(InjectionValue easyValue)`

**Result:** `string`.

**Conditions:**

- `c < 'A' || c > 'Z'`

**Calls:**

- `easyValue.ToString().ToUpperInvariant`
- `easyValue.ToString`
- [`NumberConversions.ToHex`](EN-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))

Internal implementation code; this is not a standalone script.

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

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1858`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7b60ca5d159440b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1895`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](EN-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<a id="helper-7c38c5d10758ead5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1897`.

**Result:** `InjectionValue.True`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](EN-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<a id="helper-70cefee220f133ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1317`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](EN-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<a id="helper-75e69258751b6f16"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1391`.

**Result:** `new InjectionValue(bridge.GetAutoReconnect())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](EN-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<a id="helper-7cb9ade25d5acaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1446`.

**Result:** `new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](EN-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](EN-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](EN-Runtime-Helpers-0#helper-0a24187e0c144474).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<a id="helper-7d4fbd6a2829aca8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1642`.

**Result:** `new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a id="helper-773dbe2e8f23effc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1617`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](EN-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7548cbe7e24542d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1324`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](EN-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-77c6b6b10f4b9960"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1443`.

**Result:** `new InjectionValue(bridge.Exists(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](EN-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<a id="helper-78ff6b4281589647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1718`.

**Result:** `new InjectionValue(Waiting())`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](EN-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<a id="helper-72b8d5fc64d5e7f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2124`.

**Result:** `new InjectionValue(bridge.JournalMatchCount())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](EN-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<a id="helper-7779ba0956bfcc20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2044`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](EN-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7784e001c8ba1ba0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1993`.

**Result:** `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](EN-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<a id="helper-7a35ccd56cf11be0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1615`.

**Result:** `new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](EN-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<a id="helper-7e84cbf9516be394"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1789`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](EN-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<a id="helper-7ce7397bff30c9c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1790`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](EN-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<a id="helper-7753cf59007b65e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1788`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](EN-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<a id="helper-770d91d53b0686e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1614`.

**Result:** `new InjectionValue(ReadPredictedCoordinate(3))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](EN-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<a id="helper-74c7c5f8331e76b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1675`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](EN-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7ac371d6ed6165e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3011`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](EN-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](EN-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a id="helper-7332653f8ee70df2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3114`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](EN-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<a id="helper-785a24104a2d26a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3177`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<a id="helper-7c2cd0ef9771fda9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3019`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<a id="helper-7de8216d2a645787"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type, InjectionValue color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4803`.

`public string FindType(InjectionValue type, InjectionValue color)`

**Result:** `string`.

**Conditions:**

- `color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`

**Calls:**

- `color.String.Equals`
- [`FindType`](EN-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](EN-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](EN-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](EN-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](EN-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](EN-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](EN-Runtime-Helpers-8#helper-8060738c230a8785) · [8](EN-Runtime-Helpers-8#helper-8df9db3f1df05390))
- [`ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4) ([2](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`ConvertContainer`](EN-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](EN-Runtime-Helpers-E#helper-e8f71ea40db7e56e))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5739`.

`public int GetFoundedTextID()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```


<a id="helper-79dc02fd3f22786f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5740`.

`public int GetFoundedTextIndex()`

**Result:** `int`.

**Calls:**

- `reader.FindJournalEntryIndex`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```


<a id="helper-7bd938355a6f56f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5742`.

`public string GetFoundedTextSerial()`

**Result:** `string`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```


<a id="helper-721b1565cbfbcc77"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Performs the displayed calls and state updates.

**Parameters:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3831`.

`public string GetGraphics(string id)`

**Result:** `string`.

**Calls:**

- [`GetGraphics`](EN-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f) ([2](EN-Runtime-Helpers-7#helper-721b1565cbfbcc77) · [3](EN-Runtime-Helpers-F#helper-f963441b411eda08))
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```


<a id="helper-7472c7736b7b8a35"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Performs the displayed calls and state updates.

**Parameters:** `string identifier, int key`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3459`.

`public InjectionValue GetGump(string identifier, int key)`

**Result:** `InjectionValue`.

**Calls:**

- [`LastGump`](EN-Runtime-Helpers-4#helper-401e20bd202fb9a7) ([2](EN-Runtime-Helpers-7#helper-7961ca739090ec56))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```


<a id="helper-731645e8f7334e3c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3837`.

`public string GetLayer(InjectionValue id)`

**Result:** `string`.

**Calls:**

- [`ConvertLayer`](EN-Runtime-Helpers-6#helper-690790caec713dac) ([2](EN-Runtime-Helpers-F#helper-f2f5e82fcd56a770))
- [`bridge.GetLayer`](EN-Runtime-Helpers-A#helper-a622243a4c42b56c)
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```


<a id="helper-7a1dc780695f5b7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3991`.

`public int GetRun()`

**Result:** `int`.

**Calls:**

- [`bridge.GetRun`](EN-Runtime-Helpers-A#helper-a10a815b62b6f713)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```


<a id="helper-7c2c437d03dd3523"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3783`.

`public int GetZ()`

**Result:** `int`.

**Calls:**

- [`GetZ`](EN-Runtime-Helpers-7#helper-7c2c437d03dd3523) ([2](EN-Runtime-Helpers-7#helper-752272810a7d883a) · [3](EN-Runtime-Helpers-F#helper-fec2024fe8a09d3d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```


<a id="helper-752272810a7d883a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3785`.

`public int GetZ(int id)`

**Result:** `int`.

**Calls:**

- [`bridge.GetZ`](EN-Runtime-Helpers-2#helper-281c6b26a9278cf2)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```


<a id="helper-788f5e1f7de35554"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4585`.

`public int Grab(InjectionValue id)`

**Result:** `int`.

**Calls:**

- [`CompactGrab`](EN-Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```


<a id="helper-747b55d2b75aa6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue amount, InjectionValue id, InjectionValue container`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4589`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)`

**Result:** `int`.

**Calls:**

- [`CompactGrab`](EN-Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)

            => CompactGrab(new[] { amount, id, container });
```


<a id="helper-77759895f17add8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue firstId, InjectionValue secondId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3454`.

`public int GumpExists(InjectionValue firstId, InjectionValue secondId)`

**Result:** `int`.

**Calls:**

- [`bridge.GumpExists`](EN-Runtime-Helpers-E#helper-e77a925469838189)
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```


<a id="helper-747d9022e3296b9e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Inj2EUO`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue serialValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3607`.

`public string Inj2EUO(InjectionValue serialValue)`

**Result:** `string`.

**Conditions:**

- `value == 0`

**Calls:**

- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `result.Insert`
- `result.ToString`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `string identifier, int key`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3457`.

`public InjectionValue LastGump(string identifier, int key)`

**Result:** `InjectionValue`.

**Calls:**

- [`ConvertGumpValue`](EN-Runtime-Helpers-B#helper-b45c2c620d345f06)
- [`bridge.GetGumpValue`](EN-Runtime-Helpers-1#helper-194482a749b7eca4)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```


<a id="helper-700ab046583b1c4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MaxWeight`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4118`.

`public int MaxWeight()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```


<a id="helper-7749288b170cd1b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`

Checks the conditions below and returns the displayed result.

**Parameters:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`, `timeoutMs`, `maxSteps`, `maxDistance`, `avoidMobiles`, `openDoorsOverride`, `stopOnStuck`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2189`.

`private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,

            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)`

**Result:** `int`.

**Result:** `0`; `1`.

**Calls:** [`PortablePathSearch.ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3), [`bridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7), `Math.Max`, `Math.Min`, `Math.Abs`.

**Conditions:** `!PortablePathSearch.ValidPoint(x, y, z)`; `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.

**Calls:**

- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`](EN-Runtime-Helpers-6#helper-6305c09aff24a0c3): `bridge.MoveTo( x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors, state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier), Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ, optimized, state.MoveBetweenTwoCorners != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](EN-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](EN-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`](EN-Runtime-Helpers-2#helper-2bc0657030c1388e): `IsCurrentRequest()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`](EN-Runtime-Helpers-F#helper-f2b7989475d167a7): `StopOwnRequest()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`](EN-Runtime-Helpers-E#helper-e67ac025750db13c): `bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](EN-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](EN-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Internal implementation code; this is not a standalone script.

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

            int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
            int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
            var ownership = bridge as IApiMovementOwnershipBridge;
            (int X, int Y, int Z) ReadPosition() => ReadMovementPosition(ownership);
            var (currentX, currentY, currentZ) = ReadPosition();
            if (!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)) return 0;
            int startX = currentX;
            int startY = currentY;
            int requestedDistance = Math.Max(Math.Abs(x - startX), Math.Abs(y - startY));
            if (state.LimitMove > 0 && requestedDistance > state.LimitMove)
                return 0;
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return 0;
            if (requestedDistance <= safeAccuracy && Math.Abs(z - currentZ) <= safeAccuracyZ)
                return 1;

            bool openDoors = openDoorsOverride ?? (state.MoveOpenDoor != 0);
            // Stealth's moveThroughNPC is a stamina threshold, including zero
            // (always attempt a push), rather than an on/off flag.
            bool throughNpcs = avoidMobiles.HasValue ? !avoidMobiles.Value : bridge.Stamina >= state.MoveThroughNpc;
            int started = bridge.MoveTo(
                x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors,
                state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier),
                Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ,
                optimized, state.MoveBetweenTwoCorners != 0);
            if (started == 0)
                return 0;

            long requestId = ownership?.LastMovementRequestId ?? 0;
            bool IsCurrentRequest() => ownership == null || ownership.IsMovementRequestCurrent(requestId);
            void StopOwnRequest()
            {
                if (ownership == null) bridge.StopMoving();
                else ownership.StopMovementRequest(requestId);
            }

            DateTime startedAt = timeSource.Now;
            DateTime lastProgressAt = startedAt;
            int lastX = currentX;
            int lastY = currentY;
            int lastZ = currentZ;
            int observedSteps = 0;
            while (ownership?.IsMovementRequestActive(requestId) ?? (bridge.Move() != 0))
            {
                if (!IsCurrentRequest()) return 0;
                if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                {
                    StopOwnRequest();
                    return 0;
                }
                if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                {
                    StopOwnRequest();
                    return 0;
                }
                if (timeoutMs > 0 && (timeSource.Now - startedAt).TotalMilliseconds >= timeoutMs)
                {
                    StopOwnRequest();
                    return 0;
                }

                (currentX, currentY, currentZ) = ReadPosition();
                bool moved = currentX != lastX || currentY != lastY || currentZ != lastZ;
                if (moved)
                {
                    observedSteps++;
                    lastProgressAt = timeSource.Now;
                    if (!string.IsNullOrWhiteSpace(stepCallback)
                        && bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ) == 0)
                    {
                        StopOwnRequest();
                        return 0;
                    }
                    if (maxSteps > 0 && observedSteps >= maxSteps
                        && (Math.Max(Math.Abs(x - currentX), Math.Abs(y - currentY)) > safeAccuracy
                            || Math.Abs(z - currentZ) > safeAccuracyZ))
                    {
                        StopOwnRequest();
                        return 0;
                    }
                }
                else if (stopOnStuck && bridge is IApiPathPlanningState planning && planning.IsPathPlanning())
                {
                    // A bounded A* search can span frames without moving. Its
                    // explicit timeout still applies, but it is not a blocked step.
                    lastProgressAt = timeSource.Now;
                }
                else if (stopOnStuck && (timeSource.Now - lastProgressAt).TotalMilliseconds >= 1000d)
                {
                    StopOwnRequest();
                    return 0;
                }
                lastX = currentX;
                lastY = currentY;
                lastZ = currentZ;
                bridge.Wait(5);
            }

            if (!IsCurrentRequest()) return 0;
            (currentX, currentY, currentZ) = ReadPosition();
            if ((currentX != lastX || currentY != lastY || currentZ != lastZ)
                && !string.IsNullOrWhiteSpace(stepCallback)
                && bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ) == 0)
                return 0;

            return IsCurrentRequest() && Math.Max(Math.Abs(x - currentX), Math.Abs(y - currentY)) <= safeAccuracy
                && Math.Abs(z - currentZ) <= safeAccuracyZ ? 1 : 0;
        }
```

The source file contains the complete code; exact excerpts follow.

<a id="helper-7252ce62bf60c66b"></a>
## `InjectionScript.Runtime.InjectionApiUO.Picking`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3512`.

`public int Picking()`

**Result:** `int`.

**Calls:**

- [`bridge.Picking`](EN-Runtime-Helpers-A#helper-a3ba5525b22895dd)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```


<a id="helper-728aeedd59e7f6e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

Performs the displayed calls and state updates.

**Parameters:** `int min, int max`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6197`.

`public int Random(int min, int max)`

**Result:** `int`.

**Conditions:**

- `min > max`
- `min == max`
- `count <= int.MaxValue`

**Calls:**

- `random.Next`
- `random.NextBytes`
- `BitConverter.ToUInt32`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5351`.

`private int ResolveCompactMaxZ(InjectionValue value)`

**Result:** `int`.

**Calls:**

- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetFindVertical`](EN-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- `Math.Max`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactMaxZ(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed);

        }
```


<a id="helper-768e8e197d391cd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Say`

Performs the displayed calls and state updates.

**Parameters:** `string message`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5540`.

`public void Say(string message)`

**Result:** `void`.

**Calls:**

- [`bridge.Say`](EN-Runtime-Helpers-8#helper-8bd8b705484ddc52) ([2](EN-Runtime-Helpers-F#helper-f3521d4999bb4b41))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```


<a id="helper-73e809a5f83cd494"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Performs the displayed calls and state updates.

**Parameters:** `string name, int quality`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6174`.

`public int Snap(string name, int quality)`

**Result:** `int`.

**Calls:**

- [`bridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840)
- `Math.Max`
- `Math.Min`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```


<a id="helper-7a14a2c9e3eca7f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Performs the displayed calls and state updates.

**Parameters:** `string name, int quality, bool includeUi`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6175`.

`public int Snap(string name, int quality, bool includeUi)`

**Result:** `int`.

**Calls:**

- [`bridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840)
- `Math.Max`
- `Math.Min`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi);
```


<a id="helper-7815ddb7b91c6fe1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`

Performs the displayed calls and state updates.

**Parameters:** `string recording, out string name, out InjectionValue[] arguments`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2861`.

`private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)`

**Result:** `bool`.

**Conditions:**

- `string.IsNullOrWhiteSpace(recording)`
- `fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)`
- `!TryDeserializeRecordedValue(fields[index], out values[index - 2])`

**Calls:**

- `Array.Empty<InjectionValue>`
- `string.IsNullOrWhiteSpace`
- `recording.Split`
- `fields[0].Equals`
- [`DecodeRecordingText`](EN-Runtime-Helpers-F#helper-fe62b19e041044cb)
- `Math.Max`
- [`TryDeserializeRecordedValue`](EN-Runtime-Helpers-A#helper-a8d69e725c1f48c7)

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4297`.

`public int UseFromGround(InjectionValue type)`

**Result:** `int`.

**Calls:**

- [`UseFromGround`](EN-Runtime-Helpers-7#helper-7c3322fdf58085fd) ([2](EN-Runtime-Helpers-E#helper-e10d286d9d9c23d5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```


<a id="helper-781ec0078ea6e9dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Performs the displayed calls and state updates.

**Parameters:** `int id1, int id2`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4392`.

`public void WaitTargetObject(int id1, int id2)`

**Result:** `void`.

**Calls:**

- [`bridge.WaitTargetObject`](EN-Runtime-Helpers-8#helper-8632242dbf20d835) ([2](EN-Runtime-Helpers-F#helper-f8090edc466b00b8))
- [`Timer`](EN-Runtime-Helpers-D#helper-da88028ce0608a94)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            bridge.WaitTargetObject(id1, id2);

            ticksTarget = Timer();

        }
```


<a id="helper-7079f0ee6b874760"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Performs the displayed calls and state updates.

**Parameters:** `int startTime, int maxDelay, string text, int equals`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5671`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)`

**Result:** `void`.

**Calls:**

- [`WaitingForJournalText`](EN-Runtime-Helpers-6#helper-60c509d6f676290f) ([2](EN-Runtime-Helpers-7#helper-7079f0ee6b874760) · [3](EN-Runtime-Helpers-A#helper-a2530ebebb1f3490) · [4](EN-Runtime-Helpers-C#helper-ce2381fc2620aeb5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```


<a id="helper-79ad20afd9049d96"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:409`.

`values`

**Result:** `values`.

**Result:** `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

**Calls:** [`CompactFindType`](EN-Runtime-Helpers-D#helper-d2dcfa8f8037ede2).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](EN-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a id="helper-7919b7b812b312c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:891`.

`values`

**Result:** `values`.

**Calls:** `follow.Follow`, [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d)), [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a id="helper-7f5e154982b75158"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1146`.

`serial`

**Result:** `serial`.

**Result:** `bridge.Flying(serial)`.

**Calls:** [`bridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4).

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-71dd229996974103"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1034`.

**Result:** `bridge.MaxWeight`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](EN-Runtime-Helpers-3#helper-3b0194126ceaafa7): [`bridge.MaxWeight`](EN-Runtime-Helpers-3#helper-3b0194126ceaafa7).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

<a id="helper-7d51d3220950c429"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Result:** `bridge.Strength`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](EN-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](EN-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-792afe6d25ddc95a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7cd04e3477019c82"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-77179be6b00a1085"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7bf19327e53cb5e6"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`

Performs the displayed calls and state updates.

**Parameters:** `string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:34`.

`public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)`

**Result:** `bool`.

**Conditions:**

- `!byName.TryGetValue(name, out var arities)`
- `!arities.TryGetValue(arguments.Count, out var overloads)`
- `kind == InjectionValueKind.Any`
- `kind == arguments[i].Kind`

**Calls:**

- `byName.TryGetValue`
- `argumentValues.ToArray`
- `arities.TryGetValue`
- `StringComparer.OrdinalIgnoreCase.Compare`
- `candidate.GetSignature`
- `wildcard.GetSignature`

Internal implementation code; this is not a standalone script.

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

Checks the conditions below and returns the displayed result.

**Parameters:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `accuracy`, `accuracyZ`, `maxSteps`, `diagonal`, `checkStep`, `checkCancellation`, `scheduleSlice`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:22`.

`internal static (int X, int Y, int Z)[] Find(
            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int accuracy, int accuracyZ, int maxSteps, bool diagonal,
            CheckStep checkStep, Action checkCancellation, Action<Action> scheduleSlice)`

**Result:** `(int X, int Y, int Z)[]`.

**Result:** `empty`; `result`.

**Calls:** `Array.Empty<(int, int, int)>`, [`ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3), `Estimate`, `checkCancellation`, `scheduleSlice`.

**Conditions:** `!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ)`.

**Calls:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(finishX, finishY, finishZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](EN-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(startX, startY)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](EN-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(x, y)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](EN-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(x, y, z.Value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static (int X, int Y, int Z)[] Find(
            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int accuracy, int accuracyZ, int maxSteps, bool diagonal,
            CheckStep checkStep, Action checkCancellation, Action<Action> scheduleSlice)
        {
            var empty = Array.Empty<(int, int, int)>();
            if (!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ))
                return empty;

            int Estimate(int x, int y)
            {
                int dx = Math.Max(0, Math.Abs(finishX - x) - accuracy);
                int dy = Math.Max(0, Math.Abs(finishY - y) - accuracy);
                return diagonal ? Math.Max(dx, dy) : dx + dy;
            }

            int limit = maxSteps > 0 ? maxSteps : int.MaxValue;
            int startEstimate = Estimate(startX, startY);
            if (startEstimate > limit) return empty;

            var start = (startX, startY, startZ);
            var nodes = new List<Node> { new Node(start, 0, -1) };
            var best = new Dictionary<(int, int, int), int> { [start] = 0 };
            // Indices preserve insertion order for equal costs, and an improved
            // candidate leaves its older queue entry to be skipped when popped.
            var open = new PriorityQueue<int, (int Cost, int Estimate, int Order)>();
            open.Enqueue(0, (startEstimate, startEstimate, 0));
            bool completed = false;
            var result = empty;
            void AdvanceSlice()
            {
                long sliceStarted = Stopwatch.GetTimestamp();
                int sliceNodes = 0;
                Span<short> cardinalHeights = stackalloc short[4];
                while (open.Count != 0 && sliceNodes++ < 32)
                {
                    if (sliceNodes > 1 && Stopwatch.GetTimestamp() - sliceStarted >= Stopwatch.Frequency / 1000)
                        return;
                    if (!open.TryDequeue(out int currentIndex, out var priority))
                        break;
                    Node current = nodes[currentIndex];
                    var p = current.Point;
                    if (best[p] != currentIndex) continue;
                    if (priority.Estimate == 0 && Math.Abs(finishZ - p.Z) <= accuracyZ)
                    {
                        result = new (int, int, int)[current.Steps + 1];
                        for (int index = currentIndex; index >= 0;)
                        {
                            Node node = nodes[index];
                            result[node.Steps] = node.Point;
                            index = node.ParentIndex;
                        }
                        completed = true;
                        return;
                    }
                    if (current.Steps >= limit) continue;
                    cardinalHeights.Fill(short.MinValue);
                    for (int direction = 0; direction < 8; direction += diagonal ? 1 : 2)
                    {
                        int x = p.X + Dx[direction], y = p.Y + Dy[direction];
                        if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue) continue;
                        int estimate = Estimate(x, y), steps = current.Steps + 1;
                        if (steps + estimate > limit) continue;
                        int? z = checkStep(p.X, p.Y, p.Z, x, y, cardinalHeights);
                        if (!z.HasValue || !ValidPoint(x, y, z.Value)) continue;
                        var key = (x, y, z.Value);
                        if (best.TryGetValue(key, out int previousIndex) && nodes[previousIndex].Steps <= steps)
                            continue;
                        int nextIndex = nodes.Count;
                        nodes.Add(new Node(key, steps, currentIndex));
                        best[key] = nextIndex;
                        open.Enqueue(nextIndex, (steps + estimate, estimate, nextIndex));
                    }
                }
            }
            while (open.Count != 0 && !completed)
            {
                checkCancellation();
                scheduleSlice(AdvanceSlice);
            }
            return result;
        }
```

The source file contains the complete code; exact excerpts follow.

<a id="helper-76408205f9d00dfc"></a>
## `InjectionScript.Runtime.State.NamedTypes.TryGet`

Performs the displayed calls and state updates.

**Parameters:** `string name, out int graphic`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:30`.

`public bool TryGet(string name, out int graphic)`

**Result:** `bool`.

**Calls:**

- `values.TryGetValue`
- `(name ?? string.Empty).Trim`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out int graphic)
        {
            lock (gate) return values.TryGetValue((name ?? string.Empty).Trim(), out graphic);
        }
```


<a id="helper-7a1287893d4f497e"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Set`

Performs the displayed calls and state updates.

**Parameters:** `string name, T value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:16`.

`public void Set(string name, T value)`

**Result:** `void`.

**Conditions:**

- `!items.ContainsKey(name)`
- `notify`

**Calls:**

- `items.ContainsKey`
- `items.Add`
- `.Invoke`

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `int type, int color, int containerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3101`.

`public int CountDirectItems(int type, int color, int containerId)`

**Result:** `int`.

**Conditions:**

- `IsGroundFindContainer(containerId)`
- `MatchesFindMobile(mobile, type, color, range, ignoredTypes)`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `State.IgnoreTypeLists.FilterFor`
- [`ResolveFindRange`](EN-Runtime-Helpers-A#helper-aa4f8d1550616c58)
- [`MatchesFindIdentity`](EN-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](EN-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindContainer`](EN-Runtime-Helpers-F#helper-f7bc54d369cf0f6d)
- `Math.Max`
- [`IsGroundFindContainer`](EN-Runtime-Helpers-5#helper-5a85861b5f11b03a)
- [`MatchesFindMobile`](EN-Runtime-Helpers-0#helper-087a9041e28ceb07) ([2](EN-Runtime-Helpers-8#helper-8ebb5cf079577d68))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CountDirectItems(int type, int color, int containerId) => Invoke(() =>
        {
            IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
            int range = ResolveFindRange(State.FindDistance);
            bool directContainer = containerId > 1;
            int quantity = 0;
            foreach (Item item in _world.Items.Values)
            {
                if (directContainer && item?.Container != (uint)containerId)
                    continue;
                if (MatchesFindIdentity(item, type, color, ignoredTypes)
                    && (directContainer || MatchesFindContainer(item, containerId, range, false)))
                    quantity = checked(quantity + Math.Max(1, (int)item.Amount));
            }
            if (IsGroundFindContainer(containerId))
                foreach (Mobile mobile in _world.Mobiles.Values)
                    if (MatchesFindMobile(mobile, type, color, range, ignoredTypes))
                        quantity = checked(quantity + 1);
            return quantity;
        });
```
