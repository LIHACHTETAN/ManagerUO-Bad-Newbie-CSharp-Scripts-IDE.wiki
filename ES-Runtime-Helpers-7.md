[Українська](Runtime-Helpers-7) · [Русский](RU-Runtime-Helpers-7) · [English](EN-Runtime-Helpers-7) · [Deutsch](DE-Runtime-Helpers-7) · [Français](FR-Runtime-Helpers-7) · [Italiano](IT-Runtime-Helpers-7) · [Español](ES-Runtime-Helpers-7) · [繁體中文](ZH-TW-Runtime-Helpers-7) · [日本語](JA-Runtime-Helpers-7) · [한국어](KO-Runtime-Helpers-7)

# Funciones auxiliares 7

Código interno de implementación; no es un script independiente.

<a id="helper-70d5a8bfb8058b88"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:468`.

**Resultado:** `true`.

**Llamadas:**
- [`ClassicUO.CSharp.CSharpCallbacks.IsRunning`](ES-Runtime-Helpers-B#helper-b47230c0e087c395): `IsRunning(runningName)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

<a id="helper-7695f77f11e1d761"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:482`.

`when Length== 1:
                string routine = Convert.ToString(arguments[0]) ?? ""`

**Resultado:** `when`.

**Llamadas:** `Convert.ToString`.

**Llamadas:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](ES-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(routine)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Cancel`](ES-Runtime-Helpers-2#helper-26fe27ab5990004a): `Cancel(routine)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

<a id="helper-7d7058e815357301"></a>
## `ClassicUO.CSharp.CSharpCallbacks.HandlerName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `object? value`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:382`.

`private static string HandlerName(object? value)`

**Resultado:** `string`.

**Condiciones:**

- `name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**Llamadas:**

- `(Convert.ToString(value) ?? "").Trim`
- `Convert.ToString`
- `name.StartsWith`
- `name[5..].Trim`
- `name[6..].Trim`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int page, string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2172`.

`public void BookSetPageText(int page, string text)`

**Resultado:** `void`.

**Condiciones:**

- `book == null`
- `!book.BadNewbieTrySetPageText(page, text)`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GetOpenBook`](ES-Runtime-Helpers-0#helper-04a957769c196b55)
- [`Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145)
- `book.BadNewbieTrySetPageText`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1740`.

`public void Bow()`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.EmoteAction`](ES-Runtime-Helpers-5#helper-55d79fed3ee50496)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```


<a id="helper-75da68b15225de74"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:732`.

`public void CloseMenu()`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ServerMenus.Snapshot`
- `menu.CancelForBadNewbie`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CloseMenu() => Invoke(() =>

        {

            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())

                menu.CancelForBadNewbie();

        });
```


<a id="helper-7be00ad6a37ef491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:194`.

`public int ColdResistance`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int ColdResistance => Invoke(() => CurrentPlayer?.ColdResistance ?? 0);
```


<a id="helper-7643275ba2824145"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string message`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4267`.

`public void Error(string message)`

**Resultado:** `void`.

**Llamadas:**

- [`ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Error(string message) => ReportStatus(message);
```


<a id="helper-79059a23d493a690"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2634`.

`public int FindCount()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => _findCount;
```


<a id="helper-7a3c45512ac91231"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int FindItem`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindItem => _findItem;
```


<a id="helper-70ac09ef1e1fcf41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int notoriety`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3051`.

`public int FindNotoriety(int type, int notoriety)`

**Resultado:** `int`.

**Condiciones:**

- `mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player

                        || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type

                        || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety

                        || mobile.Distance > State.FindDistance

                        || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](ES-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`
- `Math.Abs`
- [`RegisterFound`](ES-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](ES-Runtime-Helpers-B#helper-b4cf216551555e4d))

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:210`.

`public int GameServerPort`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GameServerPort => Settings.GlobalSettings.Port;
```


<a id="helper-7b13f416bc6d88d7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:266`.

`public int GetHP(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`WithEntity`](ES-Runtime-Helpers-0#helper-06e8b3836a504850)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```


<a id="helper-7a1aaaf8940159a3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:653`.

`public int GetLocked(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```


<a id="helper-7899f3921eaa1062"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:376`.

`public int GetPing()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => NetClient.Socket.Statistics.ServerPing;
```


<a id="helper-75e15a29cf70d31f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `buffer`, `offset`, `value`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3919`.

`static void Write32(byte[] buffer, int offset, int value)`

**Resultado:** `void`.

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int tradeNumber`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:299`.

`public string GetTradeOpponentName(int tradeNumber)`

**Resultado:** `string`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](ES-Runtime-Helpers-5#helper-5bafb347c49475d6)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetTradeOpponentName(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-7213a8dbb9051512"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern, int startTime, int endTime, int limit`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2294`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Resultado:** `int`.

**Llamadas:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- [`FindJournal`](ES-Runtime-Helpers-A#helper-abbe6621ced40f26)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern, int startTime, int endTime, int limit`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2308`.

`public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Resultado:** `int`.

**Llamadas:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- [`FindJournal`](ES-Runtime-Helpers-A#helper-abbe6621ced40f26)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int x, int y`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:702`.

`public int IsWaterTile(int x, int y)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`AnyTileAt`](ES-Runtime-Helpers-4#helper-42378e27d1bdc949)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>
            tile is Land land ? land.TileData.IsWet
                : tile.Graphic < Client.UO.FileManager.TileData.StaticCount
                    && Client.UO.FileManager.TileData.GetStatic(tile.Graphic).IsWet) ? 1 : 0);
```


<a id="helper-7ed422daabc82f70"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:168`.

`public int LastCorpse`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault`
- `_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy`
- `_world.Items.Values.Where`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastCorpse => Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0));
```


<a id="helper-761d2d1a6c5d63f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:192`.

`public int MaxMana`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MaxMana => Invoke(() => CurrentPlayer?.ManaMax ?? 0);
```


<a id="helper-7261a5608a571268"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1601`.

`public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)`

**Resultado:** `int`.

**Llamadas:**

- [`MoveContainerItems`](ES-Runtime-Helpers-C#helper-c56729f69408ad67)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)

            => MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0;
```


<a id="helper-7b5a3501085f9747"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:200`.

`public int Race`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```


<a id="helper-75060c8b443810f6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3323`.

`public void SelectGump(int id)`

**Resultado:** `void`.

**Condiciones:**

- `_selectedServerGump == null && id >= 0 && id < gumps.Count`
- `_selectedServerGump == null`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `gumps.FirstOrDefault`
- [`Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int gumpIndex, int triggerId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3184`.

`public int SendGumpSelect(int gumpIndex, int triggerId)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- [`SendGumpButtonUnsafe`](ES-Runtime-Helpers-C#helper-ca8591b9bc40b00a)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);

            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");

        });
```


<a id="helper-726bf434367a64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int color, int quantity, int maxPrice, string name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4171`.

`public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SetAutoShopRule`](ES-Runtime-Helpers-0#helper-02c417b4faec279a)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name) =>
            Invoke(() => SetAutoShopRule(GameplaySettings?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name));
```


<a id="helper-75867d3798246055"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2704`.

`public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`WorldMapGump.SetBadNewbieMapFigure`](ES-Runtime-Helpers-E#helper-e126081b55dfc6ea)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

            => Invoke(() => WorldMapGump.SetBadNewbieMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```


<a id="helper-7a9010838e65ce91"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`

Alias numérico compatible de UO.PauseScriptsOnDisconnect: 0 desactiva la política y un entero distinto de cero la activa para esta ejecución. Las preferencias de la interfaz, los valores predeterminados de otras ejecuciones y los demás propietarios no cambian. Esta política controla la pérdida de conexión; no es un comando manual de Pausa/Reanudar. Consulte por separado la conexión y el estado de pausa actual.

**Parámetros:** `int enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:349`.

`public void SetPauseScriptOnDisconnectStatus(int enabled)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `WriteGameplaySetting`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetPauseScriptOnDisconnectStatus(int enabled) => Invoke(() => WriteGameplaySetting("PauseScriptsOnDisconnect", new InjectionValue(enabled != 0 ? 1 : 0)));
```


<a id="helper-754697a929f033e8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4359`.

`private static string[] SplitPatterns(string pattern)`

**Resultado:** `string[]`.

**Llamadas:**

- `(pattern ?? string.Empty).Split`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitPatterns(string pattern) => (pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
```


<a id="helper-78aa6e9faffa305f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int x, int y, int z`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:889`.

`public void TargetToTile(int type, int x, int y, int z)`

**Resultado:** `void`.

**Condiciones:**

- `_world.TargetManager.IsServerTarget`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.Target`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>

        {

            if (_world.TargetManager.IsServerTarget)

                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);

        });
```


<a id="helper-7ea4efb7a9a3052c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2153`.

`public void TextPrint(string text)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => Invoke(() =>
        {
            _world.InfoTextWindow.Append(_world, text);
            ReportStatus($"UO.TextPrint: {_world.InfoTextWindow.Count} line(s) visible");
        });
```


<a id="helper-77d599ee68442880"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryProbeServerPing`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int timeoutMs, out int pingMs`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:380`.

`private bool TryProbeServerPing(int timeoutMs, out int pingMs)`

**Resultado:** `bool`.

**Condiciones:**

- `!_world.InGame || !NetClient.Socket.IsConnected`
- `request.Token < 0`
- `NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation`
- `timeout == 0`

**Llamadas:**

- `Math.Max`
- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Statistics.SendPingProbe`
- `NetClient.Socket.Statistics.GetPingEchoGeneration`
- [`Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1445`.

`public void UnsetReceivingContainer()`

**Resultado:** `void`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```


<a id="helper-712e0fa86f80746d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:809`.

`public void UseObject(int id)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.DoubleClick`](ES-Runtime-Helpers-5#helper-5745986541241ad9)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id) => Invoke(() => {
            using var movement = CurrentPlayer?.Pathfinder?.BindScriptMovement(State);
            GameActions.DoubleClick(_world, (uint)id);
        });
```


<a id="helper-7f3960604d6a8f53"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, bool oneShot = false`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:107`.

`public static void OverrideLastCharacter(string name, bool oneShot = false)`

**Resultado:** `void`.

**Llamadas:**

- `string.IsNullOrEmpty`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void OverrideLastCharacter(string name, bool oneShot = false)
        {
            LastCharacterNameOverride = name ?? string.Empty;
            LastCharacterNameOverrideOneShot = oneShot && !string.IsNullOrEmpty(LastCharacterNameOverride);
        }
```


<a id="helper-71c69994389db7f5"></a>
## `ClassicUO.Game.Managers.UIManager.GetGump`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `uint? serial = null`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:367`.

`public static T GetGump<T>(uint? serial = null)`

**Resultado:** `T`.

**Condiciones:**

- `serial.HasValue`
- `!c.IsDisposed && c.LocalSerial == serial.Value && c is T t`
- `!c.IsDisposed && c is T t`

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string scriptKey, string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:876`.

`internal void AppendIdeOutput(string scriptKey, string text)`

**Resultado:** `void`.

**Llamadas:**

- `_ideToolBuffers.AppendOutput`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void AppendIdeOutput(string scriptKey, string text, bool alreadyInJournal = false) =>
            _ideToolBuffers.AppendOutput(scriptKey, text, alreadyInJournal);
```


<a id="helper-7540976776b4b53b"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetPendingTargetSerials`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3826`.

`internal int[] GetPendingTargetSerials()`

**Resultado:** `int[]`.

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Func<T> callback, CancellationToken cancellationToken`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3962`.

`internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)`

**Resultado:** `T`.

**Condiciones:**

- `callback == null`
- `Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId`
- `cancellationToken.IsCancellationRequested`

**Llamadas:**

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

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4332`.

`private void MarkRuntimeStateChanged()`

**Resultado:** `void`.

**Llamadas:**

- `Interlocked.Increment`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void MarkRuntimeStateChanged() =>

            Interlocked.Increment(ref _runtimeStateRevision);
```


<a id="helper-7f8e9cdda7f8f815"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.QueueTarget`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `uint serial, CancellationToken owner = default`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3755`.

`internal void QueueTarget(uint serial, CancellationToken owner = default)`

**Resultado:** `void`.

**Llamadas:**

- `owner.ThrowIfCancellationRequested`
- `_pendingTargets.Enqueue`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int buttonID`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:144`.

`public override void OnButtonClick(int buttonID)`

**Resultado:** `void`.

**Condiciones:**

- `SessionState is { } state`
- `!IsDisposed && (LocalSerial != 0 || ServerSerial != 0)`
- `CanMove`

**Llamadas:**

- `state.OnButtonClick`
- `switches.Add`
- `entries.Add`
- [`GameActions.ReplyGump`](ES-Runtime-Helpers-5#helper-5c6fbbe504e8a953)
- `switches.ToArray`
- `entries.ToArray`
- `UIManager.SavePosition`
- `UIManager.RemovePosition`
- [`Dispose`](ES-Runtime-Helpers-4#helper-457dcf1a45c0dae1)

El archivo de origen contiene el código completo; siguen extractos exactos.

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/World.cs:366`.

`internal string ResolveProfileServerName()`

**Resultado:** `string`.

**Condiciones:**

- `string.IsNullOrWhiteSpace(_profileServerIdentity)`

**Llamadas:**

- `string.IsNullOrWhiteSpace`
- `Path.Combine`
- [`ProfileShardIdentity.Resolve`](ES-Runtime-Helpers-A#helper-a56ae50d7d4259f4)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue timeout, InjectionValue retries`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3963`.

`public int CheckLag(InjectionValue timeout, InjectionValue retries)`

**Resultado:** `int`.

**Condiciones:**

- `bridge.CheckLag(timeoutMs) != 0`

**Llamadas:**

- `Math.Max`
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.CheckLag`](ES-Runtime-Helpers-C#helper-c0511d537dcbec22)

Código interno de implementación; no es un script independiente.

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

Recopila los ID de los objetos cargados y aplica filtros y exclusiones. Lee una sola vez la distancia de cada objeto en el suelo. Comprueba la distancia y altura del contenedor una vez para todo su contenido.

**Parámetros**

`values` (`type`, `color`, `distance`, `container`, `nearest`, `maxZ`)

**Resultado**

Matriz de ID de objetos. Una matriz vacía indica que no hay coincidencias o que el contenedor no está disponible.

**Origen**

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5066`

Implementación interna

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetWorldItems(InjectionValue[] values) =>
            ReadWorldQuery(() => ReadWorldItems(values));
```

<a id="helper-7443d91d56d78e93"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string spellName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6766`.

`private int? ConvertSpellName(string spellName)`

**Resultado:** `int?`.

**Condiciones:**

- `classicUoSpellId > 0`
- `spellNameToSpellId.TryGetValue(requested, out var spellId)`
- `NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0`

**Llamadas:**

- `(spellName ?? string.Empty).Trim().Replace`
- `(spellName ?? string.Empty).Trim`
- [`bridge.ResolveSpell`](ES-Runtime-Helpers-2#helper-2227732bc31b1be4)
- `spellNameToSpellId.TryGetValue`
- [`NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int color, int container`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5466`.

`public int Count(int type, int color, int container)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.Count`](ES-Runtime-Helpers-B#helper-b5c773b691289aa8)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int container)

            => bridge.Count(type, color, container);
```


<a id="helper-7f10b330acaf02c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Date`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6179`.

`public int Date()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```


<a id="helper-7e2f3bcc3adc75c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string easyValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2616`.

`private static int DecodeEasyUoId(string easyValue)`

**Resultado:** `int`.

**Condiciones:**

- `character < 'A' || character > 'Z'`

**Llamadas:**

- `(easyValue ?? string.Empty).ToUpperInvariant`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue text`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5652`.

`public void DeleteJournal(InjectionValue text)`

**Resultado:** `void`.

**Llamadas:**

- [`DeleteJournal`](ES-Runtime-Helpers-6#helper-64562784cdf6cc56) ([2](ES-Runtime-Helpers-7#helper-71e8848d1c868570) · [3](ES-Runtime-Helpers-9#helper-9e196c36580c027b))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```


<a id="helper-799f5b754d15a611"></a>
## `InjectionScript.Runtime.InjectionApiUO.EUO2Inj`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue easyValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3621`.

`public string EUO2Inj(InjectionValue easyValue)`

**Resultado:** `string`.

**Condiciones:**

- `c < 'A' || c > 'Z'`

**Llamadas:**

- `easyValue.ToString().ToUpperInvariant`
- `easyValue.ToString`
- [`NumberConversions.ToHex`](ES-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))

Código interno de implementación; no es un script independiente.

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

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1858`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7b60ca5d159440b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1895`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](ES-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<a id="helper-7c38c5d10758ead5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1897`.

**Resultado:** `InjectionValue.True`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](ES-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<a id="helper-70cefee220f133ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1317`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](ES-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<a id="helper-75e69258751b6f16"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1391`.

**Resultado:** `new InjectionValue(bridge.GetAutoReconnect())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](ES-Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<a id="helper-7cb9ade25d5acaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1446`.

**Resultado:** `new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](ES-Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](ES-Runtime-Helpers-0#helper-0a24187e0c144474).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<a id="helper-7d4fbd6a2829aca8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1642`.

**Resultado:** `new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a id="helper-773dbe2e8f23effc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1617`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](ES-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7548cbe7e24542d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1324`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ES-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-77c6b6b10f4b9960"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1443`.

**Resultado:** `new InjectionValue(bridge.Exists(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](ES-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<a id="helper-78ff6b4281589647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1718`.

**Resultado:** `new InjectionValue(Waiting())`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](ES-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<a id="helper-72b8d5fc64d5e7f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2124`.

**Resultado:** `new InjectionValue(bridge.JournalMatchCount())`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](ES-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<a id="helper-7779ba0956bfcc20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2044`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](ES-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7784e001c8ba1ba0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1993`.

**Resultado:** `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](ES-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<a id="helper-7a35ccd56cf11be0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1615`.

**Resultado:** `new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](ES-Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<a id="helper-7e84cbf9516be394"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1789`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](ES-Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<a id="helper-7ce7397bff30c9c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1790`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](ES-Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<a id="helper-7753cf59007b65e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1788`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](ES-Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<a id="helper-770d91d53b0686e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1614`.

**Resultado:** `new InjectionValue(ReadPredictedCoordinate(3))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<a id="helper-74c7c5f8331e76b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1675`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](ES-Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7ac371d6ed6165e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3011`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](ES-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a id="helper-7332653f8ee70df2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3114`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](ES-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<a id="helper-785a24104a2d26a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3177`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](ES-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<a id="helper-7c2cd0ef9771fda9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3019`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<a id="helper-7de8216d2a645787"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type, InjectionValue color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4803`.

`public string FindType(InjectionValue type, InjectionValue color)`

**Resultado:** `string`.

**Condiciones:**

- `color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`

**Llamadas:**

- `color.String.Equals`
- [`FindType`](ES-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](ES-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](ES-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](ES-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](ES-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](ES-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](ES-Runtime-Helpers-8#helper-8060738c230a8785) · [8](ES-Runtime-Helpers-8#helper-8df9db3f1df05390))
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`ConvertContainer`](ES-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](ES-Runtime-Helpers-E#helper-e8f71ea40db7e56e))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5739`.

`public int GetFoundedTextID()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```


<a id="helper-79dc02fd3f22786f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5740`.

`public int GetFoundedTextIndex()`

**Resultado:** `int`.

**Llamadas:**

- `reader.FindJournalEntryIndex`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```


<a id="helper-7bd938355a6f56f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5742`.

`public string GetFoundedTextSerial()`

**Resultado:** `string`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```


<a id="helper-721b1565cbfbcc77"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3831`.

`public string GetGraphics(string id)`

**Resultado:** `string`.

**Llamadas:**

- [`GetGraphics`](ES-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f) ([2](ES-Runtime-Helpers-7#helper-721b1565cbfbcc77) · [3](ES-Runtime-Helpers-F#helper-f963441b411eda08))
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```


<a id="helper-7472c7736b7b8a35"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string identifier, int key`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3459`.

`public InjectionValue GetGump(string identifier, int key)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- [`LastGump`](ES-Runtime-Helpers-4#helper-401e20bd202fb9a7) ([2](ES-Runtime-Helpers-7#helper-7961ca739090ec56))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```


<a id="helper-731645e8f7334e3c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3837`.

`public string GetLayer(InjectionValue id)`

**Resultado:** `string`.

**Llamadas:**

- [`ConvertLayer`](ES-Runtime-Helpers-6#helper-690790caec713dac) ([2](ES-Runtime-Helpers-F#helper-f2f5e82fcd56a770))
- [`bridge.GetLayer`](ES-Runtime-Helpers-A#helper-a622243a4c42b56c)
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```


<a id="helper-7a1dc780695f5b7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3991`.

`public int GetRun()`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.GetRun`](ES-Runtime-Helpers-A#helper-a10a815b62b6f713)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```


<a id="helper-7c2c437d03dd3523"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3783`.

`public int GetZ()`

**Resultado:** `int`.

**Llamadas:**

- [`GetZ`](ES-Runtime-Helpers-7#helper-7c2c437d03dd3523) ([2](ES-Runtime-Helpers-7#helper-752272810a7d883a) · [3](ES-Runtime-Helpers-F#helper-fec2024fe8a09d3d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```


<a id="helper-752272810a7d883a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3785`.

`public int GetZ(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```


<a id="helper-788f5e1f7de35554"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4585`.

`public int Grab(InjectionValue id)`

**Resultado:** `int`.

**Llamadas:**

- [`CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```


<a id="helper-747b55d2b75aa6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue amount, InjectionValue id, InjectionValue container`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4589`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)`

**Resultado:** `int`.

**Llamadas:**

- [`CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)

            => CompactGrab(new[] { amount, id, container });
```


<a id="helper-77759895f17add8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue firstId, InjectionValue secondId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3454`.

`public int GumpExists(InjectionValue firstId, InjectionValue secondId)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.GumpExists`](ES-Runtime-Helpers-E#helper-e77a925469838189)
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```


<a id="helper-747d9022e3296b9e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Inj2EUO`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue serialValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3607`.

`public string Inj2EUO(InjectionValue serialValue)`

**Resultado:** `string`.

**Condiciones:**

- `value == 0`

**Llamadas:**

- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `result.Insert`
- `result.ToString`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string identifier, int key`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3457`.

`public InjectionValue LastGump(string identifier, int key)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- [`ConvertGumpValue`](ES-Runtime-Helpers-B#helper-b45c2c620d345f06)
- [`bridge.GetGumpValue`](ES-Runtime-Helpers-1#helper-194482a749b7eca4)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```


<a id="helper-700ab046583b1c4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MaxWeight`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4118`.

`public int MaxWeight()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```


<a id="helper-7749288b170cd1b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`, `timeoutMs`, `maxSteps`, `maxDistance`, `avoidMobiles`, `openDoorsOverride`, `stopOnStuck`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2189`.

`private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,

            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)`

**Resultado:** `int`.

**Resultado:** `0`; `1`.

**Llamadas:** [`PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3), [`bridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7), `Math.Max`, `Math.Min`, `Math.Abs`.

**Condiciones:** `!PortablePathSearch.ValidPoint(x, y, z)`; `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.

**Llamadas:**

- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`](ES-Runtime-Helpers-6#helper-6305c09aff24a0c3): `bridge.MoveTo( x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors, state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier), Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ, optimized, state.MoveBetweenTwoCorners != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](ES-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](ES-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`](ES-Runtime-Helpers-2#helper-2bc0657030c1388e): `IsCurrentRequest()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`](ES-Runtime-Helpers-F#helper-f2b7989475d167a7): `StopOwnRequest()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`](ES-Runtime-Helpers-E#helper-e67ac025750db13c): `bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Código interno de implementación; no es un script independiente.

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

El archivo de origen contiene el código completo; siguen extractos exactos.

<a id="helper-7252ce62bf60c66b"></a>
## `InjectionScript.Runtime.InjectionApiUO.Picking`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3512`.

`public int Picking()`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.Picking`](ES-Runtime-Helpers-A#helper-a3ba5525b22895dd)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```


<a id="helper-728aeedd59e7f6e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int min, int max`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6197`.

`public int Random(int min, int max)`

**Resultado:** `int`.

**Condiciones:**

- `min > max`
- `min == max`
- `count <= int.MaxValue`

**Llamadas:**

- `random.Next`
- `random.NextBytes`
- `BitConverter.ToUInt32`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5351`.

`private int ResolveCompactMaxZ(InjectionValue value)`

**Resultado:** `int`.

**Llamadas:**

- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetFindVertical`](ES-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- `Math.Max`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactMaxZ(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed);

        }
```


<a id="helper-768e8e197d391cd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Say`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string message`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5540`.

`public void Say(string message)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.Say`](ES-Runtime-Helpers-8#helper-8bd8b705484ddc52) ([2](ES-Runtime-Helpers-F#helper-f3521d4999bb4b41))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```


<a id="helper-73e809a5f83cd494"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, int quality`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6174`.

`public int Snap(string name, int quality)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.Snap`](ES-Runtime-Helpers-2#helper-2a14269a99e31840)
- `Math.Max`
- `Math.Min`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```


<a id="helper-7a14a2c9e3eca7f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, int quality, bool includeUi`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6175`.

`public int Snap(string name, int quality, bool includeUi)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.Snap`](ES-Runtime-Helpers-2#helper-2a14269a99e31840)
- `Math.Max`
- `Math.Min`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi);
```


<a id="helper-7815ddb7b91c6fe1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string recording, out string name, out InjectionValue[] arguments`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2861`.

`private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)`

**Resultado:** `bool`.

**Condiciones:**

- `string.IsNullOrWhiteSpace(recording)`
- `fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)`
- `!TryDeserializeRecordedValue(fields[index], out values[index - 2])`

**Llamadas:**

- `Array.Empty<InjectionValue>`
- `string.IsNullOrWhiteSpace`
- `recording.Split`
- `fields[0].Equals`
- [`DecodeRecordingText`](ES-Runtime-Helpers-F#helper-fe62b19e041044cb)
- `Math.Max`
- [`TryDeserializeRecordedValue`](ES-Runtime-Helpers-A#helper-a8d69e725c1f48c7)

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4297`.

`public int UseFromGround(InjectionValue type)`

**Resultado:** `int`.

**Llamadas:**

- [`UseFromGround`](ES-Runtime-Helpers-7#helper-7c3322fdf58085fd) ([2](ES-Runtime-Helpers-E#helper-e10d286d9d9c23d5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```


<a id="helper-781ec0078ea6e9dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id1, int id2`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4392`.

`public void WaitTargetObject(int id1, int id2)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835) ([2](ES-Runtime-Helpers-F#helper-f8090edc466b00b8))
- [`Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            bridge.WaitTargetObject(id1, id2);

            ticksTarget = Timer();

        }
```


<a id="helper-7079f0ee6b874760"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int startTime, int maxDelay, string text, int equals`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5671`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)`

**Resultado:** `void`.

**Llamadas:**

- [`WaitingForJournalText`](ES-Runtime-Helpers-6#helper-60c509d6f676290f) ([2](ES-Runtime-Helpers-7#helper-7079f0ee6b874760) · [3](ES-Runtime-Helpers-A#helper-a2530ebebb1f3490) · [4](ES-Runtime-Helpers-C#helper-ce2381fc2620aeb5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```


<a id="helper-79ad20afd9049d96"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:409`.

`values`

**Resultado:** `values`.

**Resultado:** `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

**Llamadas:** [`CompactFindType`](ES-Runtime-Helpers-D#helper-d2dcfa8f8037ede2).

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](ES-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a id="helper-7919b7b812b312c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:891`.

`values`

**Resultado:** `values`.

**Llamadas:** `follow.Follow`, [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d)), [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a id="helper-7f5e154982b75158"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1146`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.Flying(serial)`.

**Llamadas:** [`bridge.Flying`](ES-Runtime-Helpers-E#helper-eb9172be848e2db4).

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](ES-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-71dd229996974103"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1034`.

**Resultado:** `bridge.MaxWeight`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](ES-Runtime-Helpers-3#helper-3b0194126ceaafa7): [`bridge.MaxWeight`](ES-Runtime-Helpers-3#helper-3b0194126ceaafa7).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

<a id="helper-7d51d3220950c429"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Resultado:** `bridge.Strength`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-792afe6d25ddc95a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7cd04e3477019c82"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-77179be6b00a1085"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7bf19327e53cb5e6"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:34`.

`public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)`

**Resultado:** `bool`.

**Condiciones:**

- `!byName.TryGetValue(name, out var arities)`
- `!arities.TryGetValue(arguments.Count, out var overloads)`
- `kind == InjectionValueKind.Any`
- `kind == arguments[i].Kind`

**Llamadas:**

- `byName.TryGetValue`
- `argumentValues.ToArray`
- `arities.TryGetValue`
- `StringComparer.OrdinalIgnoreCase.Compare`
- `candidate.GetSignature`
- `wildcard.GetSignature`

Código interno de implementación; no es un script independiente.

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

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `accuracy`, `accuracyZ`, `maxSteps`, `diagonal`, `checkStep`, `checkCancellation`, `scheduleSlice`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:22`.

`internal static (int X, int Y, int Z)[] Find(
            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int accuracy, int accuracyZ, int maxSteps, bool diagonal,
            CheckStep checkStep, Action checkCancellation, Action<Action> scheduleSlice)`

**Resultado:** `(int X, int Y, int Z)[]`.

**Resultado:** `empty`; `result`.

**Llamadas:** `Array.Empty<(int, int, int)>`, [`ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3), `Estimate`, `checkCancellation`, `scheduleSlice`.

**Condiciones:** `!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ)`.

**Llamadas:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(finishX, finishY, finishZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](ES-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(startX, startY)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](ES-Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(x, y)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](ES-Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(x, y, z.Value)`.

Código interno de implementación; no es un script independiente.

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

El archivo de origen contiene el código completo; siguen extractos exactos.

<a id="helper-76408205f9d00dfc"></a>
## `InjectionScript.Runtime.State.NamedTypes.TryGet`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, out int graphic`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:30`.

`public bool TryGet(string name, out int graphic)`

**Resultado:** `bool`.

**Llamadas:**

- `values.TryGetValue`
- `(name ?? string.Empty).Trim`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out int graphic)
        {
            lock (gate) return values.TryGetValue((name ?? string.Empty).Trim(), out graphic);
        }
```


<a id="helper-7a1287893d4f497e"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Set`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, T value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:16`.

`public void Set(string name, T value)`

**Resultado:** `void`.

**Condiciones:**

- `!items.ContainsKey(name)`
- `notify`

**Llamadas:**

- `items.ContainsKey`
- `items.Add`
- `.Invoke`

Código interno de implementación; no es un script independiente.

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

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type, int color, int containerId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3101`.

`public int CountDirectItems(int type, int color, int containerId)`

**Resultado:** `int`.

**Condiciones:**

- `IsGroundFindContainer(containerId)`
- `MatchesFindMobile(mobile, type, color, range, ignoredTypes)`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `State.IgnoreTypeLists.FilterFor`
- [`ResolveFindRange`](ES-Runtime-Helpers-A#helper-aa4f8d1550616c58)
- [`MatchesFindIdentity`](ES-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](ES-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindContainer`](ES-Runtime-Helpers-F#helper-f7bc54d369cf0f6d)
- `Math.Max`
- [`IsGroundFindContainer`](ES-Runtime-Helpers-5#helper-5a85861b5f11b03a)
- [`MatchesFindMobile`](ES-Runtime-Helpers-0#helper-087a9041e28ceb07) ([2](ES-Runtime-Helpers-8#helper-8ebb5cf079577d68))

Código interno de implementación; no es un script independiente.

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
