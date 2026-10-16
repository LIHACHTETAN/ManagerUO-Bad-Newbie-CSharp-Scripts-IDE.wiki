[Українська](Runtime-Helpers-7) · [Русский](RU-Runtime-Helpers-7) · [English](EN-Runtime-Helpers-7) · [Deutsch](DE-Runtime-Helpers-7) · [Français](FR-Runtime-Helpers-7) · [Italiano](IT-Runtime-Helpers-7) · [Español](ES-Runtime-Helpers-7) · [繁體中文](ZH-TW-Runtime-Helpers-7) · [日本語](JA-Runtime-Helpers-7) · [한국어](KO-Runtime-Helpers-7)

# Допоміжні функції 7

Внутрішній код реалізації, не самостійний скрипт.

<a id="helper-70d5a8bfb8058b88"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:412`.

**Результат:** `true`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.IsRunning`](Runtime-Helpers-B#helper-b47230c0e087c395): `IsRunning(runningName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "FunRunning":
                string runningName = Convert.ToString(arguments[0]) ?? "";
                result = IsRunning(runningName) || events is ICSharpScriptHost runningHost && runningHost.IsCSharpScriptRunning(runningName) ? 1 : 0;
                return true;
```

<a id="helper-7695f77f11e1d761"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:426`.

`when Length== 1:
                string routine = Convert.ToString(arguments[0]) ?? ""`

**Результат:** `when`.

**Виклики:** `Convert.ToString`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(routine)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Cancel`](Runtime-Helpers-2#helper-26fe27ab5990004a): `Cancel(routine)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

<a id="helper-7d7058e815357301"></a>
## `ClassicUO.CSharp.CSharpCallbacks.HandlerName`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `value`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:335`.

`private static string HandlerName(object? value)`

**Результат:** `string`.

**Результат:** `name[5..].Trim()`; `name[6..].Trim()`; `name`.

**Виклики:** `(Convert.ToString(value) ?? "").Trim`, `Convert.ToString`, `name.StartsWith`, `name[5..].Trim`, `name[6..].Trim`.

**Умови:** `name.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`; `name.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `page`, `text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1979`.

`public void BookSetPageText(int page, string text)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetPageText: no open book."); return; } if (!book.YokoTrySetPageText(page, text)) Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long."); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionBook book = GetOpenBook(); if (book == null) { Error("UO.BookSetPageText: no open book."); return; } if (!book.YokoTrySetPageText(page, text)) Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long."); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetOpenBook`](Runtime-Helpers-0#helper-04a957769c196b55): `GetOpenBook()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetPageText: no open book.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.BookSetPageText: invalid page, read-only book, too many lines, or a line is too long.")`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1577`.

`public void Bow()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.EmoteAction("bow"))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.EmoteAction("bow"))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.EmoteAction`](Runtime-Helpers-5#helper-55d79fed3ee50496): `GameActions.EmoteAction("bow")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

<a id="helper-75da68b15225de74"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:700`.

`public void CloseMenu()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { foreach (SessionMenu menu in _world.ServerMenus.Snapshot()) menu.CancelForYoko(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { foreach (SessionMenu menu in _world.ServerMenus.Snapshot()) menu.CancelForYoko(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseMenu() => Invoke(() =>

        {

            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())

                menu.CancelForYoko();

        });
```

<a id="helper-7be00ad6a37ef491"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:167`.

`public int ColdResistance`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.ColdResistance ?? 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ColdResistance => Invoke(() => CurrentPlayer?.ColdResistance ?? 0);
```

<a id="helper-7643275ba2824145"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`

Виконує показані виклики та оновлення стану.

**Параметри:** `message`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3905`.

`public void Error(string message)`

**Результат:** `void`.

**Виклики:** `ReportStatus`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus(message)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Error(string message) => ReportStatus(message);
```

<a id="helper-79059a23d493a690"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2460`.

`public int FindCount()`

**Результат:** `int`.

**Результат:** `_findCount`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => _findCount;
```

<a id="helper-7a3c45512ac91231"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:138`.

`public int FindItem`

**Результат:** `int`.

**Результат:** `_findItem`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindItem => _findItem;
```

<a id="helper-70ac09ef1e1fcf41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNotoriety`

Повертає значення виразу нижче.

**Параметри:** `type`, `notoriety`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2854`.

`public int FindNotoriety(int type, int notoriety)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); foreach (Mobile mobile in _world.Mobiles.Values) { if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety || mobile.Distance > State.FindDistance || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical) { continue; } RegisterFound(mobile); } return _findItem; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); foreach (Mobile mobile in _world.Mobiles.Values) { if (mobile.IsDestroyed || State.IgnoredSerials.Contains((int)mobile.Serial) || ignoredTypes.Matches(mobile.Graphic, mobile.Hue) || mobile == _world.Player || type >= 0 && type != 0xFFFF && mobile.Graphic != (ushort)type || notoriety >= 0 && (int)mobile.NotorietyFlag != notoriety || mobile.Distance > State.FindDistance || _world.Player != null && Math.Abs(mobile.Z - _world.Player.Z) > State.FindVertical) { continue; } RegisterFound(mobile); } return _findItem; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:183`.

`public int GameServerPort`

**Результат:** `int`.

**Результат:** `Settings.GlobalSettings.Port`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GameServerPort => Settings.GlobalSettings.Port;
```

<a id="helper-7b13f416bc6d88d7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:233`.

`public int GetHP(int id)`

**Результат:** `int`.

**Результат:** `WithEntity(id, e => e.Hits)`.

**Виклики:** `WithEntity`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Hits)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

<a id="helper-7a1aaaf8940159a3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:626`.

`public int GetLocked(int id)`

**Результат:** `int`.

**Результат:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

<a id="helper-7899f3921eaa1062"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:343`.

`public int GetPing()`

**Результат:** `int`.

**Результат:** `NetClient.Socket.Statistics.ServerPing`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => NetClient.Socket.Statistics.ServerPing;
```

<a id="helper-75e15a29cf70d31f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write32`

Виконує показані виклики та оновлення стану.

**Параметри:** `buffer`, `offset`, `value`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3351`.

`static void Write32(byte[] buffer, int offset, int value)`

**Результат:** `void`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `tradeNumber`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:266`.

`public string GetTradeOpponentName(int tradeNumber)`

**Результат:** `string`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return gump?.OpponentName ?? string.Empty; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); return gump?.OpponentName ?? string.Empty; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetTradeOpponentName(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            return gump?.OpponentName ?? string.Empty;

        });
```

<a id="helper-7213a8dbb9051512"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes`

Повертає значення виразу нижче.

**Параметри:** `pattern`, `startTime`, `endTime`, `limit`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2108`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Результат:** `int`.

**Результат:** `FindJournal(pattern, start, end, limit, false, true)`.

**Виклики:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `pattern`, `startTime`, `endTime`, `limit`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2122`.

`public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Результат:** `int`.

**Результат:** `FindJournal(pattern, start, end, limit, true, true)`.

**Виклики:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `x`, `y`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:675`.

`public int IsWaterTile(int x, int y)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AnyTileAt`](Runtime-Helpers-4#helper-42378e27d1bdc949): `AnyTileAt(x, y, tile => tile is Land land ? land.TileData.IsWet : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(int x, int y) => Invoke(() => AnyTileAt(x, y, tile =>

            tile is Land land ? land.TileData.IsWet

                : tile.Graphic < Client.UO.FileManager.TileData.StaticData.Length

                    && Client.UO.FileManager.TileData.StaticData[tile.Graphic].IsWet) ? 1 : 0);
```

<a id="helper-7ed422daabc82f70"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:141`.

`public int LastCorpse`

**Результат:** `int`.

**Результат:** `Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0))`.

**Виклики:** `Invoke`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int LastCorpse => Invoke(() => (int)(_world.Items.Values.Where(i => i.IsCorpse && !i.IsDestroyed).OrderBy(i => i.Distance).FirstOrDefault()?.Serial ?? 0));
```

<a id="helper-761d2d1a6c5d63f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int MaxMana`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.ManaMax ?? 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MaxMana => Invoke(() => CurrentPlayer?.ManaMax ?? 0);
```

<a id="helper-7261a5608a571268"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`

Повертає значення виразу нижче.

**Параметри:** `sourceContainerId`, `type`, `color`, `targetContainerId`, `x`, `y`, `z`, `delayMs`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1451`.

`public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)`

**Результат:** `int`.

**Результат:** `MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0`.

**Виклики:** `MoveContainerItems`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItems(int sourceContainerId, int type, int color, int targetContainerId, int x, int y, int z, int delayMs)

            => MoveContainerItems(sourceContainerId, type, color, targetContainerId, x, y, z, delayMs).Sent > 0 ? 1 : 0;
```

<a id="helper-7b5a3501085f9747"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:173`.

`public int Race`

**Результат:** `int`.

**Результат:** `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)(CurrentPlayer?.Race ?? 0))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

<a id="helper-75060c8b443810f6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3098`.

`public void SelectGump(int id)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id); if (_selectedServerGump == null && id >= 0 && id < gumps.Count) { _selectedServerGump = gumps[id]; } if (_selectedServerGump == null) { Error($"UO.SelectGump: gump {id} was not found"); } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); _selectedServerGump = gumps.FirstOrDefault(g => g.LocalSerial == (uint)id || g.ServerSerial == (uint)id); if (_selectedServerGump == null && id >= 0 && id < gumps.Count) { _selectedServerGump = gumps[id]; } if (_selectedServerGump == null) { Error($"UO.SelectGump: gump {id} was not found"); } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SelectGump: gump {id} was not found")`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `gumpIndex`, `triggerId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2966`.

`public int SendGumpSelect(int gumpIndex, int triggerId)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex); return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found"); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex); return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found"); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);

            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");

        });
```

<a id="helper-726bf434367a64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`

Виконує показані виклики та оновлення стану.

**Параметри:** `type`, `color`, `quantity`, `maxPrice`, `name`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3824`.

`public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`](Runtime-Helpers-0#helper-02c417b4faec279a): `SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetAutoBuyRule(int type, int color, int quantity, int maxPrice, string name) =>

            Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoBuyRules, true, type, color, quantity, maxPrice, name));
```

<a id="helper-75867d3798246055"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`

Повертає значення виразу нижче.

**Параметри:** `figureId`, `kind`, `coord`, `x1`, `y1`, `x2`, `y2`, `brushColor`, `brushStyle`, `color`, `worldNum`, `text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2529`.

`public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Результат:** `int`.

**Результат:** `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.UI.Gumps.WorldMapGump.SetYokoMapFigure`](Runtime-Helpers-E#helper-e126081b55dfc6ea): `WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int SetMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

            => Invoke(() => WorldMapGump.SetYokoMapFigure(figureId, kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text));
```

<a id="helper-7a9010838e65ce91"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetPauseScriptOnDisconnectStatus`

Виконує показані виклики та оновлення стану.

**Параметри:** `enabled`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:316`.

`public void SetPauseScriptOnDisconnectStatus(int enabled)`

**Результат:** `void`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetPauseScriptOnDisconnectStatus(int enabled) => _manager.PauseScriptsOnDisconnect = enabled != 0;
```

<a id="helper-754697a929f033e8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SplitPatterns`

Повертає значення виразу нижче.

**Параметри:** `pattern`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3992`.

`private static string[] SplitPatterns(string pattern)`

**Результат:** `string[]`.

**Результат:** `(pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)`.

**Виклики:** `(pattern ?? string.Empty).Split`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitPatterns(string pattern) => (pattern ?? string.Empty).Split('|', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
```

<a id="helper-78aa6e9faffa305f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`

Виконує показані виклики та оновлення стану.

**Параметри:** `type`, `x`, `y`, `z`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:854`.

`public void TargetToTile(int type, int x, int y, int z)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.TargetManager.IsServerTarget) _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.TargetManager.IsServerTarget) _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>

        {

            if (_world.TargetManager.IsServerTarget)

                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);

        });
```

<a id="helper-7ea4efb7a9a3052c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`

Виконує показані виклики та оновлення стану.

**Параметри:** `text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1957`.

`public void TextPrint(string text)`

**Результат:** `void`.

**Виклики:** `_textWindow.RemoveRange`, `_textWindow.Add`, `Invoke`.

**Умови:** `_textWindow.Count >= MaxTextWindowLines`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible"); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible"); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible")`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `timeoutMs`, `pingMs`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:347`.

`private bool TryProbeServerPing(int timeoutMs, out int pingMs)`

**Результат:** `bool`.

**Результат:** `false`; `pingMs >= 0`.

**Виклики:** `Math.Max`, `Invoke`, `NetClient.Socket.Statistics.GetPingEchoGeneration`, `Wait`, `Math.Min`.

**Умови:** `request.Token < 0`; `NetClient.Socket.Statistics.GetPingEchoGeneration((byte)request.Token) != request.Generation`; `timeout == 0`; `remaining <= 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected) return (-1, -1); return NetClient.Socket.Statistics.SendPingProbe(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected) return (-1, -1); return NetClient.Socket.Statistics.SendPingProbe(); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait((int)Math.Min(10, remaining))`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1301`.

`public void UnsetReceivingContainer()`

**Результат:** `void`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

<a id="helper-712e0fa86f80746d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:777`.

`public void UseObject(int id)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.DoubleClick(_world, (uint)id))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.DoubleClick(_world, (uint)id))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.DoubleClick`](Runtime-Helpers-5#helper-5745986541241ad9): `GameActions.DoubleClick(_world, (uint)id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

<a id="helper-7f3960604d6a8f53"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.OverrideLastCharacter`

Виконує показані виклики та оновлення стану.

**Параметри:** `name`, `oneShot`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:107`.

`public static void OverrideLastCharacter(string name, bool oneShot = false)`

**Результат:** `void`.

**Виклики:** `string.IsNullOrEmpty`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public static void OverrideLastCharacter(string name, bool oneShot = false)
        {
            LastCharacterNameOverride = name ?? string.Empty;
            LastCharacterNameOverrideOneShot = oneShot && !string.IsNullOrEmpty(LastCharacterNameOverride);
        }
```

<a id="helper-71c69994389db7f5"></a>
## `ClassicUO.Game.Managers.UIManager.GetGump`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:277`.

`public static T GetGump<T>(uint? serial = null)`

**Результат:** `T`.

**Результат:** `t`; `null`.

**Умови:** `serial.HasValue`; `!c.IsDisposed && c.LocalSerial == serial.Value && c is T t`; `!c.IsDisposed && c is T t`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `scriptKey`, `text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:679`.

`internal void AppendIdeOutput(string scriptKey, string text)`

**Результат:** `void`.

**Виклики:** `_ideToolBuffers.AppendOutput`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoIdeToolBuffers.AppendOutput`](Runtime-Helpers-6#helper-6910f60fa9266472): `_ideToolBuffers.AppendOutput(scriptKey, text)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal void AppendIdeOutput(string scriptKey, string text) =>
            _ideToolBuffers.AppendOutput(scriptKey, text);
```

<a id="helper-7540976776b4b53b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetPendingTargetSerials`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3347`.

`internal int[] GetPendingTargetSerials()`

**Результат:** `int[]`.

**Результат:** `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray()`.

**Виклики:** `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray`, `_pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select`, `_pendingTargets.ToArray().Where`, `_pendingTargets.ToArray`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal int[] GetPendingTargetSerials() =>
            // Zero denotes a queued tile/cancellation. Waiting() and timed casts
            // need to count these entries as well as object serials.
            _pendingTargets.ToArray().Where(t => !t.Owner.IsCancellationRequested).Select(t => (int)t.Serial).ToArray();
```

<a id="helper-72227f05419d5088"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`

Передає роботу в ігровий потік і враховує скасування.

**Параметри:** `callback`, `cancellationToken`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3457`.

`internal T InvokeOnGameThread<T>(Func<T> callback, CancellationToken cancellationToken)`

**Результат:** `T`.

**Результат:** `callback()`; `result.Task.GetAwaiter().GetResult()`.

**Виклики:** `nameof`, `cancellationToken.ThrowIfCancellationRequested`, `Volatile.Read`, `callback`, `EnqueueMainThreadAction`, `result.Task.Wait`, `result.Task.GetAwaiter().GetResult`, `result.Task.GetAwaiter`.

**Умови:** `callback == null`; `Volatile.Read(ref _gameThreadId) == Environment.CurrentManagedThreadId`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3804`.

`private void MarkRuntimeStateChanged()`

**Результат:** `void`.

**Виклики:** `Interlocked.Increment`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private void MarkRuntimeStateChanged() =>
            Interlocked.Increment(ref _runtimeStateRevision);
```

<a id="helper-7f8e9cdda7f8f815"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.QueueTarget`

Виконує показані виклики та оновлення стану.

**Параметри:** `serial`, `owner`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3287`.

`internal void QueueTarget(uint serial, CancellationToken owner = default)`

**Результат:** `void`.

**Виклики:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.Enqueue`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int buttonID`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/Gump.cs:142`.

`public override void OnButtonClick(int buttonID)`

**Результат:** `void`.

**Умови:**

- `SessionState is { } state`
- `!IsDisposed && (LocalSerial != 0 || ServerSerial != 0)`
- `CanMove`

**Виклики:**

- `state.OnButtonClick`
- `switches.Add`
- `entries.Add`
- `GameActions.ReplyGump`
- `switches.ToArray`
- `entries.ToArray`
- `UIManager.SavePosition`
- `UIManager.RemovePosition`
- `Dispose`

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

Внутрішній код реалізації, не самостійний скрипт.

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

Розбирає або знаходить значення аргументу за правилами, показаними в коді.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/World.cs:258`.

`internal string ResolveProfileServerName()`

**Результат:** `string`.

**Результат:** `_profileServerIdentity`.

**Виклики:** `string.IsNullOrWhiteSpace`, `Path.Combine`, `ProfileShardIdentity.Resolve`.

**Умови:** `string.IsNullOrWhiteSpace(_profileServerIdentity)`.

**Виклики:**
- [`ClassicUO.Configuration.ProfileShardIdentity.Resolve`](Runtime-Helpers-A#helper-a56ae50d7d4259f4): `ProfileShardIdentity.Resolve( runtimeName, Settings.GlobalSettings.IP, Settings.GlobalSettings.Port, _selectedProfileShardHost, defaultSettingsPath, authoritativeEndpoint: _sessionAccount != null )`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `timeout`, `retries`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3847`.

`public int CheckLag(InjectionValue timeout, InjectionValue retries)`

**Результат:** `int`.

**Результат:** `1`; `0`.

**Виклики:** `Math.Max`, `NumberConversions.ToInt`, `bridge.CheckLag`.

**Умови:** `bridge.CheckLag(timeoutMs) != 0`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(retries)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4951`.

`private InjectionValue CompactGetWorldItems(InjectionValue[] values)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(filtered.Select(id => new InjectionValue(id)).ToArray())`.

**Виклики:** `ResolveType`, `NumberConversions.ToInt`, `ResolveCompactDistance`, `bridge.GetFindDistance`, `TryResolveWorldItemQueryContainer`, `Array.Empty<InjectionValue>`, `ToBoolean`, `ResolveCompactMaxZ`.

**Умови:** `values.Length > 3 && !TryResolveWorldItemQueryContainer(values[3], out container)`; `nearest`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`](Runtime-Helpers-2#helper-2c708eba7e8f2261): `TryResolveWorldItemQueryContainer(values[3], out container)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[5])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`](Runtime-Helpers-F#helper-f63415c959555d7e): `bridge.GetIgnoreList()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`](Runtime-Helpers-D#helper-dab7f422de5f5bc2): `state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.MatchesIgnoredType`](Runtime-Helpers-5#helper-54cfac5d381f68bc): `MatchesIgnoredType(id, ignoredTypes)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(distanceObject)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(zObject)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(container > 0 ? container : id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `spellName`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6614`.

`private int? ConvertSpellName(string spellName)`

**Результат:** `int?`.

**Результат:** `classicUoSpellId`; `spellId`; `null`.

**Виклики:** `(spellName ?? string.Empty).Trim().Replace`, `(spellName ?? string.Empty).Trim`, `bridge.ResolveSpell`, `spellNameToSpellId.TryGetValue`, `NumberConversions.TryStr2Int`.

**Умови:** `classicUoSpellId > 0`; `spellNameToSpellId.TryGetValue(requested, out var spellId)`; `NumberConversions.TryStr2Int(requested, out spellId) && spellId > 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveSpell`](Runtime-Helpers-2#helper-2227732bc31b1be4): `bridge.ResolveSpell(requested)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(requested, out spellId)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `type`, `color`, `container`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5314`.

`public int Count(int type, int color, int container)`

**Результат:** `int`.

**Результат:** `bridge.Count(type, color, container)`.

**Виклики:** `bridge.Count`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(type, color, container)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Count(int type, int color, int container)

            => bridge.Count(type, color, container);
```

<a id="helper-7f10b330acaf02c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Date`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6027`.

`public int Date()`

**Результат:** `int`.

**Результат:** `(now.Year % 100) * 10000 + now.Month * 100 + now.Day`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Date()

        {

            var now = timeSource.Now;

            return (now.Year % 100) * 10000 + now.Month * 100 + now.Day;

        }
```

<a id="helper-7e2f3bcc3adc75c3"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `easyValue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2498`.

`private static int DecodeEasyUoId(string easyValue)`

**Результат:** `int`.

**Результат:** `unchecked((int)value)`.

**Виклики:** `(easyValue ?? string.Empty).ToUpperInvariant`.

**Умови:** `character < 'A' || character > 'Z'`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `text`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5500`.

`public void DeleteJournal(InjectionValue text)`

**Результат:** `void`.

**Виклики:** `DeleteJournal`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteJournal`](Runtime-Helpers-6#helper-64562784cdf6cc56): `DeleteJournal((string)text)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

<a id="helper-799f5b754d15a611"></a>
## `InjectionScript.Runtime.InjectionApiUO.EUO2Inj`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `easyValue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3483`.

`public string EUO2Inj(InjectionValue easyValue)`

**Результат:** `string`.

**Результат:** `NumberConversions.ToHex(unchecked((int)value))`.

**Виклики:** `easyValue.ToString().ToUpperInvariant`, `easyValue.ToString`, `NumberConversions.ToHex`.

**Умови:** `c < 'A' || c > 'Z'`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1777`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7b60ca5d159440b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1814`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<a id="helper-7c38c5d10758ead5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1816`.

**Результат:** `InjectionValue.True`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<a id="helper-70cefee220f133ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1241`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<a id="helper-75e69258751b6f16"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1315`.

**Результат:** `new InjectionValue(bridge.GetAutoReconnect())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoReconnect`](Runtime-Helpers-9#helper-9f6ecc1ff0f77a59): `bridge.GetAutoReconnect()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

<a id="helper-7cb9ade25d5acaf0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1370`.

**Результат:** `new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`](Runtime-Helpers-D#helper-d4242322ce171f1b): `bridge.GetIntelligence(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getint": return new InjectionValue(arguments.Length > 0 ? bridge.GetIntelligence(Arg(0)) : bridge.Intelligence);
```

<a id="helper-7d4fbd6a2829aca8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1564`.

**Результат:** `new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

<a id="helper-773dbe2e8f23effc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1539`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "ignoreoff": bridge.Unignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-7548cbe7e24542d9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1248`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "ignore": bridge.Ignore(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-77c6b6b10f4b9960"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1367`.

**Результат:** `new InjectionValue(bridge.Exists(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<a id="helper-78ff6b4281589647"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1640`.

**Результат:** `new InjectionValue(Waiting())`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<a id="helper-72b8d5fc64d5e7f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2035`.

**Результат:** `new InjectionValue(bridge.JournalMatchCount())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<a id="helper-7779ba0956bfcc20"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1957`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7784e001c8ba1ba0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1906`.

**Результат:** `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumpcheckbox": return SetIndexedGumpValue(Arg(0), "checkbox", Arg(1), Text(2));
```

<a id="helper-7a35ccd56cf11be0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1537`.

**Результат:** `new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayerEx`](Runtime-Helpers-4#helper-4c0cced5e4e97076): `bridge.ObjAtLayerEx(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "objatlayerex": return new InjectionValue(bridge.ObjAtLayerEx(Arg(0), Arg(1)));
```

<a id="helper-7e84cbf9516be394"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1708`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`](Runtime-Helpers-2#helper-27205c40bd7c2bd4): `bridge.PartyAcceptInvite()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyacceptinvite": bridge.PartyAcceptInvite(); return InjectionValue.Unit;
```

<a id="helper-7ce7397bff30c9c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1709`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyDeclineInvite`](Runtime-Helpers-4#helper-4dd2b45d8ec7b8b8): `bridge.PartyDeclineInvite()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partydeclineinvite": bridge.PartyDeclineInvite(); return InjectionValue.Unit;
```

<a id="helper-7753cf59007b65e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1707`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`](Runtime-Helpers-E#helper-ec77b11e3257b27d): `bridge.PartyLeave()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "partyleave": bridge.PartyLeave(); return InjectionValue.Unit;
```

<a id="helper-770d91d53b0686e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1536`.

**Результат:** `new InjectionValue(ReadPredictedCoordinate(3))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<a id="helper-74c7c5f8331e76b1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1597`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`](Runtime-Helpers-2#helper-2cf5f101752a3007): `bridge.SetContextMenuHook(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "setcontextmenuhook": bridge.SetContextMenuHook(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-7ac371d6ed6165e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2863`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a id="helper-7332653f8ee70df2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2962`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpobject": bridge.SelectGump(Arg(0)); break;
```

<a id="helper-785a24104a2d26a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3025`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "removering": Unequip("Ring"); break;
```

<a id="helper-7c2cd0ef9771fda9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2871`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "selectignorelist": state.SelectedIgnoreList = Text(0).Trim(); break;
```

<a id="helper-7de8216d2a645787"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `type`, `color`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4688`.

`public string FindType(InjectionValue type, InjectionValue color)`

**Результат:** `string`.

**Результат:** `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`; `FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false)`.

**Виклики:** `color.String.Equals`, `FindType`, `ResolveType`, `ConvertContainer`, `NumberConversions.ToInt`.

**Умови:** `color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5587`.

`public int GetFoundedTextID()`

**Результат:** `int`.

**Результат:** `foundedTextId >= 0 ? foundedTextId : 0`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextID() => foundedTextId >= 0 ? foundedTextId : 0;
```

<a id="helper-79dc02fd3f22786f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5588`.

`public int GetFoundedTextIndex()`

**Результат:** `int`.

**Виклики:** `reader.FindJournalEntryIndex`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader

            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

<a id="helper-7bd938355a6f56f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextSerial`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5590`.

`public string GetFoundedTextSerial()`

**Результат:** `string`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextSerial() => selectedJournalEntry != null

            ? $"0x{unchecked((uint)selectedJournalEntry.Serial):X8}" : "0x00000000";
```

<a id="helper-721b1565cbfbcc77"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3715`.

`public string GetGraphics(string id)`

**Результат:** `string`.

**Результат:** `GetGraphics(GetObject(id))`.

**Виклики:** `GetGraphics`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<a id="helper-7472c7736b7b8a35"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGump`

Повертає значення виразу нижче.

**Параметри:** `identifier`, `key`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3334`.

`public InjectionValue GetGump(string identifier, int key)`

**Результат:** `InjectionValue`.

**Результат:** `LastGump(identifier, key)`.

**Виклики:** `LastGump`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

<a id="helper-731645e8f7334e3c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLayer`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3721`.

`public string GetLayer(InjectionValue id)`

**Результат:** `string`.

**Результат:** `ConvertLayer(bridge.GetLayer(GetObject(id)))`.

**Виклики:** `ConvertLayer`, `bridge.GetLayer`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<a id="helper-7a1dc780695f5b7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetRun`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3875`.

`public int GetRun()`

**Результат:** `int`.

**Результат:** `bridge.GetRun(bridge.Self)`.

**Виклики:** `bridge.GetRun`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetRun() => bridge.GetRun(bridge.Self);
```

<a id="helper-7c2c437d03dd3523"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3667`.

`public int GetZ()`

**Результат:** `int`.

**Результат:** `GetZ("self")`.

**Виклики:** `GetZ`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](Runtime-Helpers-F#helper-fec2024fe8a09d3d): `GetZ("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ() => GetZ("self");
```

<a id="helper-752272810a7d883a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3669`.

`public int GetZ(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetZ(id)`.

**Виклики:** `bridge.GetZ`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => bridge.GetZ(id);
```

<a id="helper-788f5e1f7de35554"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4470`.

`public int Grab(InjectionValue id)`

**Результат:** `int`.

**Результат:** `CompactGrab(new[] { id })`.

**Виклики:** `CompactGrab`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a id="helper-747b55d2b75aa6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Повертає значення виразу нижче.

**Параметри:** `amount`, `id`, `container`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4474`.

`public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)`

**Результат:** `int`.

**Результат:** `CompactGrab(new[] { amount, id, container })`.

**Виклики:** `CompactGrab`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { amount, id, container })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue amount, InjectionValue id, InjectionValue container)

            => CompactGrab(new[] { amount, id, container });
```

<a id="helper-77759895f17add8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Повертає значення виразу нижче.

**Параметри:** `firstId`, `secondId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3329`.

`public int GumpExists(InjectionValue firstId, InjectionValue secondId)`

**Результат:** `int`.

**Результат:** `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.

**Виклики:** `bridge.GumpExists`, `NumberConversions.ToInt`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(firstId)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(secondId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue firstId, InjectionValue secondId)

            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

<a id="helper-747d9022e3296b9e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Inj2EUO`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `serialValue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3469`.

`public string Inj2EUO(InjectionValue serialValue)`

**Результат:** `string`.

**Результат:** `"A"`; `result.ToString()`.

**Виклики:** `NumberConversions.ToInt`, `result.Insert`, `result.ToString`.

**Умови:** `value == 0`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serialValue)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `identifier`, `key`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3332`.

`public InjectionValue LastGump(string identifier, int key)`

**Результат:** `InjectionValue`.

**Результат:** `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.

**Виклики:** `ConvertGumpValue`, `bridge.GetGumpValue`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<a id="helper-700ab046583b1c4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MaxWeight`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4002`.

`public int MaxWeight()`

**Результат:** `int`.

**Результат:** `bridge.MaxWeight`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```

<a id="helper-7749288b170cd1b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`, `timeoutMs`, `maxSteps`, `maxDistance`, `avoidMobiles`, `openDoorsOverride`, `stopOnStuck`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2099`.

`private int MoveToCanonical(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

            bool optimized = true, string stepCallback = null, int timeoutMs = 0, int maxSteps = 0,

            int maxDistance = 0, bool? avoidMobiles = null, bool? openDoorsOverride = null, bool stopOnStuck = false)`

**Результат:** `int`.

**Результат:** `0`; `1`.

**Виклики:** `PortablePathSearch.ValidPoint`, `bridge.IsOnline`, `Math.Max`, `Math.Min`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`, `Math.Abs`.

**Умови:** `!PortablePathSearch.ValidPoint(x, y, z)`; `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`; `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`; `!PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.

**Виклики:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `PortablePathSearch.ValidPoint(currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`](Runtime-Helpers-6#helper-6305c09aff24a0c3): `bridge.MoveTo( x, y, z, safeAccuracy, running, state.MoveCheckStamina, openDoors, state.MoveThroughCorner != 0, throughNpcs, Math.Max(1, state.MoveHeuristicMultiplier), Math.Max(0, state.MoveTurnCost), state.MoveExitOnDisconnect != 0, safeAccuracyZ, optimized, state.MoveBetweenTwoCorners != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`](Runtime-Helpers-2#helper-2bc0657030c1388e): `IsCurrentRequest()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`](Runtime-Helpers-F#helper-f2b7989475d167a7): `StopOwnRequest()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`](Runtime-Helpers-E#helper-e67ac025750db13c): `bridge.InvokeStepCallback(stepCallback, currentX, currentY, currentZ)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

<a id="helper-7252ce62bf60c66b"></a>
## `InjectionScript.Runtime.InjectionApiUO.Picking`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3387`.

`public int Picking()`

**Результат:** `int`.

**Результат:** `bridge.Picking()`.

**Виклики:** `bridge.Picking`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Picking() => bridge.Picking();
```

<a id="helper-728aeedd59e7f6e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `min`, `max`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6045`.

`public int Random(int min, int max)`

**Результат:** `int`.

**Результат:** `min`; `(int)(min + (long)random.Next((int)count))`; `(int)(min + (long)(sample % (ulong)count))`.

**Виклики:** `random.Next`, `random.NextBytes`, `BitConverter.ToUInt32`.

**Умови:** `min > max`; `min == max`; `count <= int.MaxValue`.

Внутрішній код реалізації, не самостійний скрипт.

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

Розбирає або знаходить значення аргументу за правилами, показаними в коді.

**Параметри:** `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5199`.

`private int ResolveCompactMaxZ(InjectionValue value)`

**Результат:** `int`.

**Результат:** `parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed)`.

**Виклики:** `NumberConversions.ToInt`, `bridge.GetFindVertical`, `Math.Max`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactMaxZ(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindVertical() : Math.Max(0, parsed);

        }
```

<a id="helper-768e8e197d391cd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Say`

Виконує показані виклики та оновлення стану.

**Параметри:** `message`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5388`.

`public void Say(string message)`

**Результат:** `void`.

**Виклики:** `bridge.Say`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<a id="helper-73e809a5f83cd494"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Повертає значення виразу нижче.

**Параметри:** `name`, `quality`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6022`.

`public int Snap(string name, int quality)`

**Результат:** `int`.

**Результат:** `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

**Виклики:** `bridge.Snap`, `Math.Max`, `Math.Min`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a id="helper-7a14a2c9e3eca7f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Повертає значення виразу нижче.

**Параметри:** `name`, `quality`, `includeUi`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6023`.

`public int Snap(string name, int quality, bool includeUi)`

**Результат:** `int`.

**Результат:** `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi)`.

**Виклики:** `bridge.Snap`, `Math.Max`, `Math.Min`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), includeUi);
```

<a id="helper-7815ddb7b91c6fe1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `recording`, `name`, `arguments`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2739`.

`private static bool TryDeserializeRecordedLegacyAction(string recording, out string name, out InjectionValue[] arguments)`

**Результат:** `bool`.

**Результат:** `false`; `!string.IsNullOrWhiteSpace(name)`.

**Виклики:** `Array.Empty<InjectionValue>`, `string.IsNullOrWhiteSpace`, `recording.Split`, `fields[0].Equals`, `DecodeRecordingText`, `Math.Max`, `TryDeserializeRecordedValue`.

**Умови:** `string.IsNullOrWhiteSpace(recording)`; `fields.Length < 2 || !fields[0].Equals(RecordedLegacyActionPrefix, StringComparison.Ordinal)`; `!TryDeserializeRecordedValue(fields[index], out values[index - 2])`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeRecordingText`](Runtime-Helpers-F#helper-fe62b19e041044cb): `DecodeRecordingText(fields[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`](Runtime-Helpers-A#helper-a8d69e725c1f48c7): `TryDeserializeRecordedValue(fields[index], out values[index - 2])`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** `type`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4181`.

`public int UseFromGround(InjectionValue type)`

**Результат:** `int`.

**Результат:** `UseFromGround(type, new InjectionValue(-1))`.

**Виклики:** `UseFromGround`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a id="helper-781ec0078ea6e9dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Виконує показані виклики та оновлення стану.

**Параметри:** `id1`, `id2`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4276`.

`public void WaitTargetObject(int id1, int id2)`

**Результат:** `void`.

**Виклики:** `bridge.WaitTargetObject`, `Timer`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-F#helper-f8090edc466b00b8): `bridge.WaitTargetObject(id1, id2)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            bridge.WaitTargetObject(id1, id2);

            ticksTarget = Timer();

        }
```

<a id="helper-7079f0ee6b874760"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Виконує показані виклики та оновлення стану.

**Параметри:** `startTime`, `maxDelay`, `text`, `equals`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5519`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)`

**Результат:** `void`.

**Виклики:** `WaitingForJournalText`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)

            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

<a id="helper-79ad20afd9049d96"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindType]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:404`.

`values`

**Результат:** `values`.

**Результат:** `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

**Виклики:** `CompactFindType`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a id="helper-7919b7b812b312c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:856`.

`values`

**Результат:** `values`.

**Виклики:** `follow.Follow`, `GetObject`, `NumberConversions.ToInt`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a id="helper-7f5e154982b75158"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFlying]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1067`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.Flying(serial)`.

**Виклики:** `bridge.Flying`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-71dd229996974103"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxWeight]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1034`.

**Результат:** `bridge.MaxWeight`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxWeight
```

<a id="helper-7d51d3220950c429"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Результат:** `bridge.Strength`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-792afe6d25ddc95a"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7cd04e3477019c82"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-77179be6b00a1085"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-7bf19327e53cb5e6"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `name`, `argumentValues`, `subrutineDefinition`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:34`.

`public bool TryGet(string name, IEnumerable<InjectionValue> argumentValues, out NativeSubrutineDefinition subrutineDefinition)`

**Результат:** `bool`.

**Результат:** `false`; `true`; `subrutineDefinition != null`.

**Виклики:** `byName.TryGetValue`, `argumentValues.ToArray`, `arities.TryGetValue`, `StringComparer.OrdinalIgnoreCase.Compare`, `candidate.GetSignature`, `wildcard.GetSignature`.

**Умови:** `!byName.TryGetValue(name, out var arities)`; `!arities.TryGetValue(arguments.Count, out var overloads)`; `kind == InjectionValueKind.Any`; `kind == arguments[i].Kind`.

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `accuracy`, `accuracyZ`, `maxSteps`, `diagonal`, `checkStep`, `checkCancellation`, `scheduleSlice`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:26`.

`internal static (int X, int Y, int Z)[] Find(

            int startX, int startY, int startZ, int finishX, int finishY, int finishZ,

            int accuracy, int accuracyZ, int maxSteps, bool diagonal,

            Func<int, int, int, int, int, int?> checkStep, Action checkCancellation, Action<Action> scheduleSlice)`

**Результат:** `(int X, int Y, int Z)[]`.

**Результат:** `empty`; `result`.

**Виклики:** `Array.Empty<(int, int, int)>`, `ValidPoint`, `Comparer<Node>.Create`, `Math.Min`, `Estimate`, `open.Add`, `checkCancellation`, `scheduleSlice`.

**Умови:** `!ValidPoint(startX, startY, startZ) || !ValidPoint(finishX, finishY, finishZ)`; `start.Estimate > limit`.

**Виклики:**
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(startX, startY, startZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(finishX, finishY, finishZ)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(startX, startY)`.
- [`InjectionScript.Runtime.PortablePathSearch.Find::Estimate`](Runtime-Helpers-F#helper-f2dd10406166df99): `Estimate(x, y)`.
- [`InjectionScript.Runtime.PortablePathSearch.ValidPoint`](Runtime-Helpers-B#helper-b3a51ac22c8b06b3): `ValidPoint(x, y, z.Value)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

<a id="helper-76408205f9d00dfc"></a>
## `InjectionScript.Runtime.State.NamedTypes.TryGet`

Повертає значення виразу нижче.

**Параметри:** `name`, `graphic`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:30`.

`public bool TryGet(string name, out int graphic)`

**Результат:** `bool`.

**Результат:** `values.TryGetValue((name ?? string.Empty).Trim(), out graphic)`.

**Виклики:** `values.TryGetValue`, `(name ?? string.Empty).Trim`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out int graphic)
        {
            lock (gate) return values.TryGetValue((name ?? string.Empty).Trim(), out graphic);
        }
```

<a id="helper-7a1287893d4f497e"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Set`

Виконує показані виклики та оновлення стану.

**Параметри:** `name`, `value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:16`.

`public void Set(string name, T value)`

**Результат:** `void`.

**Виклики:** `items.ContainsKey`, `items.Add`, `.Invoke`.

**Умови:** `!items.ContainsKey(name)`; `notify`.

Внутрішній код реалізації, не самостійний скрипт.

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
