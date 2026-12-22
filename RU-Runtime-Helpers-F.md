[Українська](Runtime-Helpers-F) · [Русский](RU-Runtime-Helpers-F) · [English](EN-Runtime-Helpers-F) · [Deutsch](DE-Runtime-Helpers-F) · [Français](FR-Runtime-Helpers-F) · [Italiano](IT-Runtime-Helpers-F) · [Español](ES-Runtime-Helpers-F) · [繁體中文](ZH-TW-Runtime-Helpers-F) · [日本語](JA-Runtime-Helpers-F) · [한국어](KO-Runtime-Helpers-F)

# Вспомогательные функции F

Внутренний код реализации, не самостоятельный скрипт.

<a id="helper-f8f3f61b41dd19dd"></a>
## `ClassicUO.CSharp.CSharpCallbacks.BindWorker`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:111`.

`private IDisposable BindWorker()`

**Результат:** `IDisposable`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private IDisposable BindWorker()
    {
        var previous = Current.Value;
        Current.Value = new Ambient(this, previous);
        return new Release(() => Current.Value = previous);
    }
```


<a id="helper-f59b50a9774532b9"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Subscribe`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string eventName, Func<object?[], Task> handler`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:277`.

`public IDisposable Subscribe(string eventName, Func<object?[], Task> handler)`

**Результат:** `IDisposable`.

**Условия:**

- `events is null`

**Вызовы:**

- `ArgumentNullException.ThrowIfNull`
- [`Verify`](RU-Runtime-Helpers-1#helper-10c404164737c275)
- `events.Subscribe`
- `listeners.Add`
- `source.Dispose`
- [`Remove`](RU-Runtime-Helpers-6#helper-6111a5a7de81740f)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public IDisposable Subscribe(string eventName, Func<object?[], Task> handler)
    {
        ArgumentNullException.ThrowIfNull(handler);
        Verify();
        if (events is null) throw new InvalidOperationException("Client events require a connected C# event source.");
        var source = events.Subscribe(eventName);
        var listener = new Listener(eventName, source, handler);
        try { lock (sync) { Verify(); listeners.Add(listener); Volatile.Write(ref listenerSnapshot, listeners.ToArray()); } }
        catch { source.Dispose(); throw; }
        return new Release(() => Remove(listener));
    }
```


<a id="helper-fcf5fb380fc8cfda"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Trigger`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `StateEvent state`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:448`.

`private void Trigger(StateEvent state)`

**Результат:** `void`.

**Условия:**

- `stateEvents.GetValueOrDefault(state.Name) != state`
- `!state.Repeat`
- `state.Handler.Length == 0`
- `Exists(state.Handler)`

**Вызовы:**

- `stateEvents.GetValueOrDefault`
- [`RemoveState`](RU-Runtime-Helpers-6#helper-63341463bcc61a9e)
- [`Exists`](RU-Runtime-Helpers-8#helper-8072c760856f7bb8)
- [`Start`](RU-Runtime-Helpers-D#helper-dd3e92df29981fde)
- `host.HasCSharpScript`
- `host.ExecuteCSharpScript`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void Trigger(StateEvent state)
    {
        lock (sync) if (stateEvents.GetValueOrDefault(state.Name) != state) return;
        if (!state.Repeat) RemoveState(state.Name);
        if (state.Handler.Length == 0) return;
        if (Exists(state.Handler)) Start(state.Handler);
        else if (events is ICSharpScriptHost host && host.HasCSharpScript(state.Handler))
            host.ExecuteCSharpScript("exec \"" + state.Handler + "\"");
        else throw new ArgumentException($"Register the C# routine or load the C# event script '{state.Handler}' before enabling this handler.");
    }
```


<a id="helper-f8840b96e0fb1e99"></a>
## `ClassicUO.Game.GameActions.ChangeSkillLockStatus`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `ushort skillindex, byte lockstate`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:765`.

`public static void ChangeSkillLockStatus(ushort skillindex, byte lockstate)`

**Результат:** `void`.

**Вызовы:**

- `Socket.Send_SkillStatusChangeRequest`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static void ChangeSkillLockStatus(ushort skillindex, byte lockstate)
        {
            Socket.Send_SkillStatusChangeRequest(skillindex, lockstate);
        }
```


<a id="helper-f82f7b8c0202ae8a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:655`.

`public int CircleTrans()`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```


<a id="helper-fe5fbb7fdda432f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3263`.

`public void CloseClientGump(int id)`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray`
- `ServerGumpsUnsafe().Where`
- [`ServerGumpsUnsafe`](RU-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseClientGump(int id) => Invoke(() =>
        {
            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())
                DisposeServerGump(gump);
        });
```


<a id="helper-f62f9b3c10eabcd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlButtonId`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Control control`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4573`.

`private static int ControlButtonId(Control control)`

**Результат:** `int`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static int ControlButtonId(Control control) => control is Button b ? b.ButtonID : ((SessionGumpControl)control).ButtonId;
```


<a id="helper-fda6a446931d9cc3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2315`.

`public void DeleteJournal()`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal() => Invoke(() =>
        {
            _world.Journal.ClearEntries();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```


<a id="helper-f76f5f03e7989549"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:184`.

`public int Dexterity`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dexterity => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Dexterity : 0);
```


<a id="helper-f0d69cebbaf39a63"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3238`.

`public int GetGumpId(int index)`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](RU-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```


<a id="helper-f63415c959555d7e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3130`.

`public int[] GetIgnoreList()`

**Результат:** `int[]`.

**Вызовы:**

- `State.IgnoredSerials.OrderBy(serial => serial).ToArray`
- `State.IgnoredSerials.OrderBy`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```


<a id="helper-f3d033d016b3d9e6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:274`.

`public int GetMaxStamina(int id)`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxStamina(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.StaminaMax ?? 0);
```


<a id="helper-fb7713c0209f6d32"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int timeoutMs`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:377`.

`public int GetPing(int timeoutMs)`

**Результат:** `int`.

**Вызовы:**

- [`TryProbeServerPing`](RU-Runtime-Helpers-7#helper-77d599ee68442880)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPing(int timeoutMs)

            => TryProbeServerPing(timeoutMs, out int pingMs) ? pingMs : -1;
```


<a id="helper-fb34eeee9450033d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name, bool current, bool cap`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2472`.

`public double GetSkillValue(string name, bool current, bool cap)`

**Результат:** `double`.

**Условия:**

- `skill == null`

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindSkillUnsafe`](RU-Runtime-Helpers-A#helper-ab512bc96574676c)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public double GetSkillValue(string name, bool current, bool cap) => Invoke(() =>

        {

            Skill skill = FindSkillUnsafe(name);

            if (skill == null) return 0d;

            // Convert the protocol's tenths directly to the runtime's Double.

            // Widening Skill.Value/Base/Cap first preserves their Single rounding error.

            return (cap ? skill.CapFixed : current ? skill.ValueFixed : skill.BaseFixed) / 10d;

        });
```


<a id="helper-f0be3ce657e88344"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatLockState`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int stat`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2488`.

`public int GetStatLockState(int stat)`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetStatLockState(int stat) => Invoke(() => stat switch

        {

            0 => (int)(_world.Player?.StrLock ?? Lock.Up),

            1 => (int)(_world.Player?.DexLock ?? Lock.Up),

            2 => (int)(_world.Player?.IntLock ?? Lock.Up),

            _ => -1

        });
```


<a id="helper-f260834213ea44e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip::ReadTooltip`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2767`.

`string ReadTooltip()`

**Результат:** `string`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
string ReadTooltip() => Invoke(() =>

            {

                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))

                    return null;

                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;

                if (string.IsNullOrWhiteSpace(data)) return name;

                return name + Environment.NewLine + data;

            });
```

<a id="helper-f1fa2dac15e6c48d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int objectId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2817`.

`public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)`

**Результат:** `(int ClilocID, string[] Parameters)[]`.

**Условия:**

- `serial == 0`
- `records.Length != 0`
- `Invoke(() => _world.OPL.Contains(serial))`

**Вызовы:**

- `Array.Empty<(int, string[])>`
- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.OPL.GetRecords`
- `ReadRecords`
- `_world.OPL.Contains`
- `_cancellationToken.ThrowIfCancellationRequested`
- `_cancellationToken.WaitHandle.WaitOne`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)

        {

            uint serial = unchecked((uint)objectId);

            if (serial == 0)

                return Array.Empty<(int, string[])>();



            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));

            var records = ReadRecords();

            if (records.Length != 0)

                return records;



            if (Invoke(() => _world.OPL.Contains(serial)))

                return records;

            for (int waited = 0; waited < 120; waited += 10)

            {

                _cancellationToken.ThrowIfCancellationRequested();

                _cancellationToken.WaitHandle.WaitOne(10);

                records = ReadRecords();

                if (records.Length != 0)

                    return records;

            }



            _cancellationToken.ThrowIfCancellationRequested();

            return Array.Empty<(int, string[])>();

        }
```


<a id="helper-f5a53279216a0ff4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2601`.

`public int[] GetWeaponAbilities()`

**Результат:** `int[]`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.Abilities

            .Select(value => (int)((byte)value & 0x7F))

            .Where(value => value > 0)

            .ToArray`
- `.Abilities

            .Select(value => (int)((byte)value & 0x7F))

            .Where`
- `.Abilities

            .Select`
- `Array.Empty<int>`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetWeaponAbilities() => Invoke(() => _world.Player?.Abilities

            .Select(value => (int)((byte)value & 0x7F))

            .Where(value => value > 0)

            .ToArray() ?? Array.Empty<int>());
```


<a id="helper-fdb81d8563a74fac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:263`.

`public int GetY(int id)`

**Результат:** `int`.

**Вызовы:**

- [`WithEntity`](RU-Runtime-Helpers-0#helper-06e8b3836a504850)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => WithEntity(id, e => e.Y);
```


<a id="helper-f754b355dd89436c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string message`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1909`.

`public void GlobalChatSend(string message)`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_ChatMessageCommand`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatSend(string message) => Invoke(() => NetClient.Socket.Send_ChatMessageCommand(message ?? string.Empty));
```


<a id="helper-f1fd2cd2b705b17f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HasDoorAt`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int x, int y, int z, int map`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1750`.

`public int HasDoorAt(int x, int y, int z, int map)`

**Результат:** `int`.

**Условия:**

- `_world.Map == null || map != _world.MapIndex`
- `Math.Abs(tile.Z - z) > 20`
- `tile is Static staticTile`
- `tile is Multi multiTile`

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Map.GetTile`
- `Math.Abs`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int HasDoorAt(int x, int y, int z, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

                return 0;

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (Math.Abs(tile.Z - z) > 20)

                    continue;



                bool isDoor = false;

                if (tile is Static staticTile)

                    isDoor = staticTile.ItemData.IsDoor;

                else if (tile is Multi multiTile)

                    isDoor = multiTile.ItemData.IsDoor;

                else if (tile is Item itemTile)

                    isDoor = itemTile.ItemData.IsDoor;



                if (isDoor)

                    return 1;

            }

            return 0;

        });
```


<a id="helper-fd3c134a852fbffb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1772`.

`public void HelpRequest()`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void HelpRequest() => Invoke(GameActions.RequestHelp);
```


<a id="helper-f143eb7f3ad9292f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1876`.

`public int InParty()`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```


<a id="helper-f9c8d34ef23eef49"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Func<T> callback`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4665`.

`private T Invoke<T>(Func<T> callback)`

**Результат:** `T`.

**Вызовы:**

- `_manager.InvokeOnGameThread`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private T Invoke<T>(Func<T> callback) => _manager.InvokeOnGameThread(() =>
        {
            using var context = new ScriptGameActionContext(_world, _csharpState);
            return callback();
        }, _cancellationToken);
```


<a id="helper-f441b7694ce5c2a7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:618`.

`public int IsMoving()`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => Invoke(() =>
        {
            PlayerMobile player = _world.Player;
            if (player == null || player.IsDestroyed || player.Steps.Count == 0)
                return 0;

            ref Mobile.Step step = ref player.Steps.Front();
            return step.X != player.X || step.Y != player.Y ? 1 : 0;
        });
```


<a id="helper-f9c40f5c90b53d69"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Mobile mobile`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4428`.

`private bool IsSelfMobile(Mobile mobile)`

**Результат:** `bool`.

**Вызовы:**

- `ReferenceEquals`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool IsSelfMobile(Mobile mobile)

        {

            PlayerMobile player = _world.Player;

            return player != null && (ReferenceEquals(mobile, player) || mobile?.Serial == player.Serial);

        }
```


<a id="helper-f2bbd82ff5829c85"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int key`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1720`.

`public void KeyPress(int key)`

**Результат:** `void`.

**Вызовы:**

- [`RequireGameInput`](RU-Runtime-Helpers-5#helper-5a0d392521ac4227)
- `keybd_event`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => RunWindowAction(new(DetachedRendererAction.KeyPress, unchecked((byte)key)), () =>
        {
            RequireGameInput();
            keybd_event((byte)key, 0, 0, UIntPtr.Zero);
            keybd_event((byte)key, 0, 2, UIntPtr.Zero);
        });
```


<a id="helper-f64758d6b573bfc5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4268`.

`public void LoadHotkeys()`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void LoadHotkeys() => Invoke(_world.Macros.Load);
```


<a id="helper-f7bc54d369cf0f6d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindContainer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Item item, int containerId, int range, bool recursive, bool checkVertical = true`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4463`.

`private bool MatchesFindContainer(Item item, int containerId, int range, bool recursive, bool checkVertical = true)`

**Результат:** `bool`.

**Условия:**

- `containerId == -1 || containerId == 0`
- `containerId == 1`
- `containerId > 1`

**Вызовы:**

- `Math.Abs`
- `IsInsideContainer`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindContainer(Item item, int containerId, int range, bool recursive, bool checkVertical = true)

        {

            if (containerId == -1 || containerId == 0)

                return item.RootContainer == _world.Player?.Serial;

            if (containerId == 1)

                return item.OnGround && item.Distance <= range

                    && (!checkVertical || _world.Player == null || Math.Abs(item.Z - _world.Player.Z) <= State.FindVertical);

            if (containerId > 1)

                return recursive ? IsInsideContainer(item, (uint)containerId) : item.Container == (uint)containerId;

            return true;

        }
```


<a id="helper-f125a59b04870f35"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrivateGetTile`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int x, int y, int unknown, int minTile, int maxTile`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3798`.

`public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)`

**Результат:** `string`.

**Условия:**

- `_world.Map is null`
- `tile.Graphic >= minTile && tile.Graphic <= maxTile`

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Map.GetTile`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile) => Invoke(() =>

        {

            if (_world.Map is null) return "0x0000";

            GameObject tile = _world.Map.GetTile(x, y);

            while (tile != null)

            {

                if (tile.Graphic >= minTile && tile.Graphic <= maxTile)

                {

                    return $"0x{tile.Graphic:X4}";

                }

                tile = tile.TNext;

            }

            return "0x0000";

        });
```


<a id="helper-fa1dd6bd15c9fbeb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string text`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1739`.

`public void ReplyServerPrompt(string text)`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.MessageManager.SendServerPromptResponse`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```


<a id="helper-fd3614fee3c8d926"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1038`.

`public int RequestInteractiveTileInfoTarget()`

**Результат:** `int`.

**Условия:**

- `!_interactiveCommands`
- `valid`

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.SetTargeting`
- [`FormatTileInfo`](RU-Runtime-Helpers-2#helper-218ac297b5b5a7be)
- [`OpenInteractiveInfoGump`](RU-Runtime-Helpers-2#helper-263734bf178089ea)
- [`PrintInteractiveResult`](RU-Runtime-Helpers-9#helper-9f9637d04f128bad)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    if (selected == null)
                    {
                        PrintInteractiveResult("UO.InfoTile: no land or static map tile selected.");
                        return;
                    }

                    bool valid = selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("C# Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```


<a id="helper-f3521d4999bb4b41"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string message, int color`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1727`.

`public void Say(string message, int color)`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `GameActions.Say`
- [`ReportStatus`](RU-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Say(string message, int color) => Invoke(() =>

        {

            GameActions.Say(message ?? string.Empty, unchecked((ushort)color),

                allowBadNewbieCommand: SCRIPT_SAY_ALLOW_BADNEWBIE_COMMAND);

            ReportStatus($"UO.UOSayColor delivered through ClassicUO server speech (hue=0x{unchecked((ushort)color):X4})");

        });
```


<a id="helper-f02aef613d7d9541"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:166`.

`public int Self`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Self => Invoke(() => _world.Player is { IsDestroyed: false } player

            ? unchecked((int)player.Serial) : 0);
```


<a id="helper-f2ddd7d7cdb30875"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string reply`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4162`.

`public void SendShopReply(string reply)`

**Результат:** `void`.

**Условия:**

- `_world.Shops.Last is { } shop`
- `gump == null`

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `shop.Reply`
- `UIManager.Gumps.OfType<ShopGump>().LastOrDefault`
- `UIManager.Gumps.OfType<ShopGump>`
- [`Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145)
- `gump.SendBadNewbieShopReply`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(string reply) => Invoke(() =>

        {

            if (_world.Shops.Last is { } shop) { shop.Reply(reply); return; }

            ShopGump gump = UIManager.Gumps.OfType<ShopGump>().LastOrDefault(item => item.World == _world && !item.IsDisposed && item.ShopState == null);

            if (gump == null)

                Error("UO.SendShopReply: no active vendor offer");

            else

                gump.SendBadNewbieShopReply(reply);

        });
```


<a id="helper-f8d64fb3c413a3c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1871`.

`public void StopMoving()`

**Результат:** `void`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.StopFollowing`
- `.Pathfinder.StopAutoWalk`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void StopMoving() => Invoke(() =>

        {

            _manager.StopFollowing();

            _world.Player?.Pathfinder.StopAutoWalk();

        });
```


<a id="helper-fb1485e00b69450c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int windowIndex, int checkbox, int state, bool setState`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:683`.

`public int TradeCheck(int windowIndex, int checkbox, int state, bool setState)`

**Результат:** `int`.

**Условия:**

- `gump == null || checkbox < 0 || checkbox > 1`
- `setState && checkbox == 0 && gump.ImAccepting != (state != 0)`

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindTrade`](RU-Runtime-Helpers-B#helper-bb9b4edebd52ec71)
- [`GameActions.AcceptTrade`](RU-Runtime-Helpers-5#helper-5679cb0a82d26ca2)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(int windowIndex, int checkbox, int state, bool setState) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            if (gump == null || checkbox < 0 || checkbox > 1)

                return 0;

            if (setState && checkbox == 0 && gump.ImAccepting != (state != 0))

            {

                gump.ImAccepting = state != 0;

                GameActions.AcceptTrade(gump.ID1, gump.ImAccepting);

            }

            return (checkbox == 0 ? gump.ImAccepting : gump.HeIsAccepting) ? 1 : 0;

        });
```


<a id="helper-fdd0547985e4bde3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int windowIndex`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:673`.

`public int TradeOpponent(int windowIndex)`

**Результат:** `int`.

**Вызовы:**

- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindTrade`](RU-Runtime-Helpers-B#helper-bb9b4edebd52ec71)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeOpponent(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID2 ?? 0);

        });
```


<a id="helper-f94cf662ee168973"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int layer`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2401`.

`public int Unequip(int layer)`

**Результат:** `int`.

**Вызовы:**

- [`UnequipExpected`](RU-Runtime-Helpers-E#helper-e2529023bf9add7e)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Unequip(int layer) => UnequipExpected(layer, null);
```


<a id="helper-fc4696da57854248"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string nameOrId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:335`.

`public int UseVirtue(string nameOrId)`

**Результат:** `int`.

**Условия:**

- `id < 1 || id > 8`

**Вызовы:**

- `.Trim().ToLowerInvariant`
- `.Trim`
- `int.TryParse`
- [`Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_InvokeVirtueRequest`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseVirtue(string nameOrId)

        {

            int id = nameOrId?.Trim().ToLowerInvariant() switch

            {

                "honor" => 1, "sacrifice" => 2, "valor" => 3,

                "compassion" => 4, "honesty" => 5, "humility" => 6,

                "justice" => 7, "spirituality" => 8,

                _ => int.TryParse(nameOrId, out int value) ? value : 0

            };

            if (id < 1 || id > 8) return 0;

            Invoke(() => NetClient.Socket.Send_InvokeVirtueRequest((byte)id));

            return 1;

        }
```


<a id="helper-f8090edc466b00b8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id1, int id2`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:882`.

`public void WaitTargetObject(int id1, int id2)`

**Результат:** `void`.

**Вызовы:**

- `_manager.QueueTarget`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            _manager.QueueTarget((uint)id1, _cancellationToken);

            _manager.QueueTarget((uint)id2, _cancellationToken);

        }
```


<a id="helper-f9404e7d91891691"></a>
## `ClassicUO.Game.Managers.ClientFontManager.Invalidate`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClientFontManager.cs:182`.

`internal static void Invalidate()`

**Результат:** `void`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static void Invalidate()

        {

            unchecked

            {

                _revision++;

            }

        }
```


<a id="helper-f8e91e23441f8b8c"></a>
## `ClassicUO.Game.Managers.JournalManager.AddBadNewbieIgnoredText`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `text`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:80`.

`internal void AddBadNewbieIgnoredText(string text)`

**Результат:** `void`.

**Условия:**

- `!string.IsNullOrWhiteSpace(text)`

**Вызовы:**

- `string.IsNullOrWhiteSpace`
- `_badnewbieIgnoredText.Add`
- `text.Trim`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal void AddBadNewbieIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text) && _badnewbieIgnoredText.Add(text.Trim()))
                DisplayFiltersChanged?.Invoke(this, EventArgs.Empty);
        }
```


<a id="helper-fa91d65ed671e3f8"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetScriptsCount`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3190`.

`internal int GetScriptsCount()`

**Результат:** `int`.

**Вызовы:**

- `_running.Count`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptsCount() => _running.Count(entry => !entry.Value.Cancellation.IsCancellationRequested);
```


<a id="helper-f71902e6e1bf378b"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.HasServerTargetCursor`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3790`.

`private bool HasServerTargetCursor()`

**Результат:** `bool`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool HasServerTargetCursor() => _world.TargetManager.IsServerTarget;
```


<a id="helper-fd8feb842e687aea"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.SelectFileEntryPoint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `IEnumerable<BadNewbieProcedureInfo> procedures, string filePath`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3281`.

`internal static BadNewbieProcedureInfo SelectFileEntryPoint(IEnumerable<BadNewbieProcedureInfo> procedures, string filePath)`

**Результат:** `BadNewbieProcedureInfo`.

**Вызовы:**

- `(procedures ?? Enumerable.Empty<BadNewbieProcedureInfo>())

                .Where(item => item.CanRun

                    && item.Kind.Equals("C#", StringComparison.Ordinal)

                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))

                .OrderBy(item => item.LineNumber)

                .FirstOrDefault`
- `(procedures ?? Enumerable.Empty<BadNewbieProcedureInfo>())

                .Where(item => item.CanRun

                    && item.Kind.Equals("C#", StringComparison.Ordinal)

                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))

                .OrderBy`
- `(procedures ?? Enumerable.Empty<BadNewbieProcedureInfo>())

                .Where`
- `Enumerable.Empty<BadNewbieProcedureInfo>`
- `item.Kind.Equals`
- `item.Name.Equals`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static BadNewbieProcedureInfo SelectFileEntryPoint(IEnumerable<BadNewbieProcedureInfo> procedures, string filePath)

        {

            // Discovery publishes one C# file/project entry. Helper methods

            // stay inside that program and are never separate file launches.

            return (procedures ?? Enumerable.Empty<BadNewbieProcedureInfo>())

                .Where(item => item.CanRun

                    && item.Kind.Equals("C#", StringComparison.Ordinal)

                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))

                .OrderBy(item => item.LineNumber)

                .FirstOrDefault();

        }
```


<a id="helper-f9e5e3193e9db113"></a>
## `InjectionScript.Runtime.InjectionApi.GetWordCount`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string value,string delimiter`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:47`.

`private static int GetWordCount(string value,string delimiter)`

**Результат:** `int`.

**Вызовы:**

- [`SplitWords`](RU-Runtime-Helpers-6#helper-64929a41121b2aea)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```


<a id="helper-f2ebe165524baff7"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddType`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue[] arguments`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4161`.

`private void AddType(InjectionValue[] arguments)`

**Результат:** `void`.

**Условия:**

- `arguments[0].Kind != InjectionValueKind.String`
- `arguments.Length == 2`
- `arguments[1].Kind != InjectionValueKind.Integer && arguments[1].Kind != InjectionValueKind.String`
- `!(bridge is IApiTypeSelectionBridge selection)`

**Вызовы:**

- [`NamedTypes.ValidateName`](RU-Runtime-Helpers-3#helper-3bc5dc974a3b1bd4)
- `state.Types.Set`
- [`ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4) ([2](RU-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- `selection.SelectType`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void AddType(InjectionValue[] arguments)

        {

            if (arguments[0].Kind != InjectionValueKind.String)

                throw new NativeSubrutineException("UO.AddType name must be a string.");

            string name = NamedTypes.ValidateName(arguments[0].String);

            if (arguments.Length == 2)

            {

                if (arguments[1].Kind != InjectionValueKind.Integer && arguments[1].Kind != InjectionValueKind.String)

                    throw new NativeSubrutineException("UO.AddType type must be an integer graphic or a registered type name.");

                state.Types.Set(name, ResolveType(arguments[1]));

                return;

            }

            if (!(bridge is IApiTypeSelectionBridge selection))

                throw new NativeSubrutineException("UO.AddType interactive selection is unavailable in this host.");

            SystemMessage($"UO.AddType: select an item or mobile for '{name}'.");

            int? selected = selection.SelectType();

            if (selected.HasValue)

            {

                state.Types.Set(name, selected.Value);

                SystemMessage($"UO.AddType: '{name}' = 0x{selected.Value:X4}.");

            }

            else

                SystemMessage("UO.AddType: selection cancelled or not an item/mobile; previous type preserved.");

        }
```


<a id="helper-f63ff3905cab5841"></a>
## `InjectionScript.Runtime.InjectionApiUO.Arm`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5846`.

`public void Arm(string name)`

**Результат:** `void`.

**Вызовы:**

- [`Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9) ([2](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0) · [3](RU-Runtime-Helpers-F#helper-fc00d50d9cab870e))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```


<a id="helper-fc74e9e407031700"></a>
## `InjectionScript.Runtime.InjectionApiUO.Cast`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string spellName`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6085`.

`public int Cast(string spellName)`

**Результат:** `int`.

**Условия:**

- `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`

**Вызовы:**

- [`NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `(spellName ?? string.Empty).Trim`
- [`SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`CastCore`](RU-Runtime-Helpers-0#helper-03658929093ca8af)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```


<a id="helper-fd1bfe16034773e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue[] values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5040`.

`private int CompactFindNotoriety(InjectionValue[] values)`

**Результат:** `int`.

**Условия:**

- `values.Length == 2 && notoriety.Kind != InjectionValueKind.String

                && notoriety.Kind != InjectionValueKind.Array`
- `values.Length > 6`
- `container != -1 && container != 1`

**Вызовы:**

- [`ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4) ([2](RU-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`bridge.FindNotoriety`](RU-Runtime-Helpers-7#helper-70ac09ef1e1fcf41)
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ResolveCompactDistance`](RU-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`bridge.GetFindDistance`](RU-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- [`ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`ResolveCompactMaxZ`](RU-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`bridge.GetFindVertical`](RU-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- [`ConvertContainer`](RU-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](RU-Runtime-Helpers-E#helper-e8f71ea40db7e56e))
- [`FindFilteredMobileSerial`](RU-Runtime-Helpers-1#helper-10f9deb95a1e9e5b)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactFindNotoriety(InjectionValue[] values)

        {

            int type = ResolveType(values[0]);

            InjectionValue notoriety = values[1];



            // Keep the exact two-argument Stealth/native contract on the bridge.

            // Extended overloads add the v50 distance/Z/color filters below.

            if (values.Length == 2 && notoriety.Kind != InjectionValueKind.String

                && notoriety.Kind != InjectionValueKind.Array)

                return bridge.FindNotoriety(type, NumberConversions.ToInt(notoriety));

            int distance = values.Length > 2 ? ResolveCompactDistance(values[2]) : bridge.GetFindDistance();

            bool nearest = values.Length > 3 && ToBoolean(values[3]);

            int maxZ = values.Length > 4 ? ResolveCompactMaxZ(values[4]) : bridge.GetFindVertical();

            int color = values.Length > 5 ? NumberConversions.ToInt(values[5]) : -1;

            if (values.Length > 6)

            {

                int container = ConvertContainer(values[6]);

                // Mobiles only exist in the world/ground search scope. An explicit

                // item/container serial cannot contain a Mobile, so the filtered

                // result must be empty instead of silently ignoring the argument.

                if (container != -1 && container != 1)

                    return 0;

            }

            return FindFilteredMobileSerial(type, notoriety, distance, nearest, maxZ, color, false);

        }
```


<a id="helper-f5c9f31e1c9de2e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`

Преобразует аргументы маршрута во внутренние значения. Если указан `deniedSteps`, проверяет массив и передаёт его в расчёт маршрута.

**Параметры**

`values` (`startX`, `startY`, `startZ`, `finishX`, `finishY`, `finishZ`, `map`, `accuracyXY`, `accuracyZ`, `run`, `maxSteps`, `maxDistance`, `avoidMobiles`, `avoidStatics`, `allowDoors`, `allowDiagonal`, `deniedSteps`)

**Результат**

Полный маршрут как массив точек `[x, y, z]`, включая старт, или пустой массив.

**Источник**

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2349`

**Вызовы**

- `NumberConversions.ToInt`
- `ToBoolean`
- [`ReadDeniedPathSteps`](RU-Runtime-Helpers-F#helper-denied-path-steps)
- [`BuildPortablePath`](RU-Runtime-Helpers-B#helper-be0df3cfc7b5aefb)

Внутренняя реализация

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetPathArray3D(InjectionValue[] values)
{
    if (values == null || values.Length < 10 || values.Length > 17)
        throw new NativeSubrutineException("UO.GetPathArray3D expects 10..17 arguments.");
    var deniedSteps = values.Length > 16 ? ReadDeniedPathSteps(values[16]) : null;
    return BuildPortablePath(
        NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
        NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]),
        NumberConversions.ToInt(values[6]), NumberConversions.ToInt(values[7]), NumberConversions.ToInt(values[8]),
        true, ToBoolean(values[9]),
        values.Length > 10 ? Math.Max(0, NumberConversions.ToInt(values[10])) : 0,
        values.Length > 11 ? Math.Max(0, NumberConversions.ToInt(values[11])) : 0,
        values.Length > 12 && ToBoolean(values[12]),
        values.Length > 13 && ToBoolean(values[13]),
        values.Length > 14 && ToBoolean(values[14]),
        values.Length <= 15 || ToBoolean(values[15]), deniedSteps);
}
```

<a id="helper-fe13ff5d3dc984d4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactUseType`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue[] values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4197`.

`private int CompactUseType(InjectionValue[] values)`

**Результат:** `int`.

**Условия:**

- `values == null || values.Length == 0`
- `values.Length > 6`
- `nearest`
- `selected == 0`

**Вызовы:**

- [`ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4) ([2](RU-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertContainer`](RU-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](RU-Runtime-Helpers-E#helper-e8f71ea40db7e56e))
- [`ResolveCompactDistance`](RU-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`bridge.GetFindDistance`](RU-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- [`ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`ResolveCompactMaxZ`](RU-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`bridge.GetFindVertical`](RU-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- [`bridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- [`bridge.GetIgnoreList`](RU-Runtime-Helpers-F#helper-f63415c959555d7e)
- `state.IgnoreTypeLists.FilterFor`
- `EnumerateUseTypeItems(container)

                .Where(id => id > 0 && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where`
- `EnumerateUseTypeItems(container)

                .Where(id => id > 0 && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where`
- `EnumerateUseTypeItems(container)

                .Where(id => id > 0 && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where`
- `EnumerateUseTypeItems(container)

                .Where(id => id > 0 && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where`
- `EnumerateUseTypeItems(container)

                .Where`
- `EnumerateUseTypeItems`
- `ignored.Contains`
- `MatchesIgnoredType`
- `bridge.GetGraphics`
- `bridge.GetColor`
- `bridge.GetDistance`
- `ResolveUseTypeWorldHeight`
- `Math.Abs`
- `candidates.OrderBy(id => bridge.GetDistance(id)).ThenBy`
- `candidates.OrderBy`
- `candidates.FirstOrDefault`
- `SystemMessage`
- `UseObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactUseType(InjectionValue[] values)

        {

            if (values == null || values.Length == 0)

                throw new NativeSubrutineException("UO.UseType requires at least type.");

            if (values.Length > 6)

                throw new NativeSubrutineException("UO.UseType accepts at most type, color, container, distance, nearest, maxZ.");



            int type = ResolveType(values[0]);

            int color = values.Length > 1 ? NumberConversions.ToInt(values[1]) : -1;

            int container = values.Length > 2 ? ConvertContainer(values[2]) : -1;

            int distance = values.Length > 3 ? ResolveCompactDistance(values[3]) : bridge.GetFindDistance();

            bool nearest = values.Length <= 4 || ToBoolean(values[4]);

            int maxZ = values.Length > 5 ? ResolveCompactMaxZ(values[5]) : bridge.GetFindVertical();

            int selfZ = bridge.GetZ(bridge.Self);

            HashSet<int> ignored = new HashSet<int>(bridge.GetIgnoreList());

            IgnoreTypeFilter ignoredTypes = state.IgnoreTypeLists.FilterFor(state.SelectedIgnoreList);



            // A contained item's stored Z belongs to its container, not to the world.

            // Cache ancestors for this selection so stacks in the same bag do not

            // repeatedly cross the client bridge to resolve the same owner.

            var worldHeights = new Dictionary<int, int?>();

            var heightChain = new List<int>();



            IEnumerable<int> candidates = EnumerateUseTypeItems(container)

                .Where(id => id > 0 && (!ignored.Contains(id) && !MatchesIgnoredType(id, ignoredTypes)))

                .Where(id => type < 0 || type == 0xFFFF || bridge.GetGraphics(id) == type)

                .Where(id => color < 0 || color == 0xFFFF || bridge.GetColor(id) == color)

                .Where(id => distance < 0 || bridge.GetDistance(id) <= distance)

                .Where(id => maxZ < 0 || ResolveUseTypeWorldHeight(id, worldHeights, heightChain) is int z

                    && Math.Abs((long)z - selfZ) <= maxZ);



            if (nearest)

                candidates = candidates.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);



            int selected = candidates.FirstOrDefault();

            if (selected == 0)

            {

                SystemMessage("No matching item found for UO.UseType.");

                return 0;

            }



            UseObject(selected);

            return selected;

        }
```


<a id="helper-ff030e1413b18c29"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue[] values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4308`.

`private int CompactWaitTarget(InjectionValue[] values)`

**Результат:** `int`.

**Условия:**

- `values == null || values.Length == 0`
- `TryGetObject(targetValue, out int directTarget) && directTarget > 0`
- `targetSentinel != 0 && targetSentinel != -1`
- `selected <= 0`

**Вызовы:**

- [`TryGetObject`](RU-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`WaitTargetObject`](RU-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](RU-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](RU-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](RU-Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.CancelNextTarget`](RU-Runtime-Helpers-1#helper-144c9f8a441eb698)
- [`ResolveCompactDistance`](RU-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`bridge.GetFindDistance`](RU-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- [`ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`ResolveCompactMaxZ`](RU-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`bridge.GetFindVertical`](RU-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- [`FindFilteredTargetSerial`](RU-Runtime-Helpers-9#helper-99b9fb0ed2baaaca)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int CompactWaitTarget(InjectionValue[] values)

        {

            if (values == null || values.Length == 0)

                throw new NativeSubrutineException("UO.WaitTarget requires at least target.");



            InjectionValue targetValue = values[0];

            if (TryGetObject(targetValue, out int directTarget) && directTarget > 0)

            {

                WaitTargetObject(directTarget);

                return directTarget;

            }



            int targetSentinel = NumberConversions.ToInt(targetValue);

            if (targetSentinel != 0 && targetSentinel != -1)

            {

                SystemMessage("UO.WaitTarget: invalid direct target.");

                bridge.CancelNextTarget();

                return 0;

            }



            InjectionValue type = values.Length > 1 ? values[1] : InjectionValue.MinusOne;

            int color = values.Length > 2 ? NumberConversions.ToInt(values[2]) : -1;

            int distance = values.Length > 3 ? ResolveCompactDistance(values[3]) : bridge.GetFindDistance();

            InjectionValue notoriety = values.Length > 4 ? values[4] : InjectionValue.MinusOne;

            bool nearest = values.Length <= 5 || ToBoolean(values[5]);

            int maxZ = values.Length > 6 ? ResolveCompactMaxZ(values[6]) : bridge.GetFindVertical();



            int selected = FindFilteredTargetSerial(type, color, distance, notoriety, nearest, maxZ);

            if (selected <= 0)

            {

                SystemMessage("UO.WaitTarget: no object matches the requested filters; next target request canceled.");

                bridge.CancelNextTarget();

                return 0;

            }



            WaitTargetObject(selected);

            return selected;

        }
```


<a id="helper-f2f5e82fcd56a770"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertLayer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int layer`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6664`.

`private string ConvertLayer(int layer)`

**Результат:** `string`.

**Вызовы:**

- `layerNumberToName.TryGetValue`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private string ConvertLayer(int layer) => layerNumberToName.TryGetValue(layer, out string name)

            ? name

            : $"0x{layer:X2}";
```


<a id="helper-fdb6ac45845269ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dead`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3975`.

`public int Dead(InjectionValue id)`

**Результат:** `int`.

**Условия:**

- `serial == bridge.Self`

**Вызовы:**

- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))
- [`Dead`](RU-Runtime-Helpers-0#helper-073c12548d615b55) ([2](RU-Runtime-Helpers-F#helper-fdb6ac45845269ee))
- [`bridge.IsDead`](RU-Runtime-Helpers-C#helper-cb32827cbd39bb26)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead(InjectionValue id)

        {

            int serial = GetObject(id);

            if (serial == bridge.Self)

                return Dead();

            return serial > 0 ? bridge.IsDead(serial) : 0;

        }
```


<a id="helper-fe62b19e041044cb"></a>
## `InjectionScript.Runtime.InjectionApiUO.DecodeRecordingText`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2948`.

`private static string DecodeRecordingText(string value)`

**Результат:** `string`.

**Вызовы:**

- `Encoding.UTF8.GetString`
- `Convert.FromBase64String`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static string DecodeRecordingText(string value)

            => Encoding.UTF8.GetString(Convert.FromBase64String(value ?? string.Empty));
```


<a id="helper-f319dd5066d7e4f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue id, InjectionValue amount, InjectionValue timeout`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5497`.

`public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)`

**Результат:** `int`.

**Условия:**

- `serial == 0`
- `result == 0 || timeoutMs <= 0`
- `bridge.Picking() != 0`
- `DateTime.UtcNow >= deadline`

**Вызовы:**

- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `Math.Max`
- [`bridge.DragItem`](RU-Runtime-Helpers-A#helper-a70cca2f6104a730)
- `DateTime.UtcNow.AddMilliseconds`
- [`bridge.Picking`](RU-Runtime-Helpers-A#helper-a3ba5525b22895dd)
- [`bridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```


<a id="helper-fc00d50d9cab870e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string layer, string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5992`.

`public int Equip(string layer, string id)`

**Результат:** `int`.

**Вызовы:**

- [`Equip`](RU-Runtime-Helpers-2#helper-22a9a43fecdb5dc9) ([2](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0) · [3](RU-Runtime-Helpers-F#helper-fc00d50d9cab870e))
- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```


<a id="helper-f89f9eff6553a20c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `index`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1231`.

`string[] StringArrayArg(int index)`

**Результат:** `string[]`.

**Результат:** `Array.Empty<string>()`.

**Вызовы:** `Array.Empty<string>`, `arguments[index].Array.Select(value => value.ToString()).ToArray`, `arguments[index].Array.Select`, [`Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5).

**Условия:** `index >= arguments.Length`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
string[] StringArrayArg(int index)

            {

                if (index >= arguments.Length) return Array.Empty<string>();

                return arguments[index].Kind == InjectionValueKind.Array

                    ? arguments[index].Array.Select(value => value.ToString()).ToArray()

                    : new[] { Text(index) };

            }
```

<a id="helper-fe538a1750e9b41d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1823`.

**Результат:** `new InjectionValue(legacyId)`.

**Условия:** `arguments[0].Kind != InjectionValueKind.Array`; `arguments[0].Kind == InjectionValueKind.String && !NumberConversions.TryStr2Int(arguments[0].String, out graphic)`; `arguments[0].Array.Length < 4`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](RU-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](RU-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]), NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(item[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a id="helper-fc46178a6c1a60e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1364`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](RU-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "autosell":

                    bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<a id="helper-fcfa5ca733504de5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1674`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](RU-Runtime-Helpers-1#helper-1fe5ea627519f4a1): `bridge.ClearContextMenu()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<a id="helper-f163501b231ae31c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2094`.

`new []`

**Результат:** `[]`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](RU-Runtime-Helpers-A#helper-a0531e710e3c33a8): [`bridge.RuntimeProductName`](RU-Runtime-Helpers-A#helper-a0531e710e3c33a8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](RU-Runtime-Helpers-0#helper-0582d841b89f6032): [`bridge.RuntimeProductVersion`](RU-Runtime-Helpers-0#helper-0582d841b89f6032).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](RU-Runtime-Helpers-3#helper-3422af6b90270cdd): [`bridge.ClientPath`](RU-Runtime-Helpers-3#helper-3422af6b90270cdd).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<a id="helper-fb3378221a657d3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1310`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-fcdccc334718ea55"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1561`.

**Результат:** `new InjectionValue(bridge.FindFullQuantity())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](RU-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](RU-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

Внутренний код реализации, не самостоятельный скрипт.

[`CountDirectItems`](RU-Runtime-Helpers-7#helper-7c10a0538c670815)

```csharp INTERNALIMPLEMENTATION
case "countex":
                    if (bridge is IApiCountSnapshotBridge countSnapshot)
                        return new InjectionValue(countSnapshot.CountDirectItems(ResolveType(arguments[0]), Arg(1), StealthContainer(2)));
                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);
                    return new InjectionValue(bridge.FindFullQuantity());
```

<a id="helper-f230bc603d709397"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1379`.

**Результат:** `new InjectionValue(state.DisconnectedTime.ToOADate())`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](RU-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<a id="helper-f10bb012b7c803ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1575`.

**Результат:** `new InjectionValue(bridge.FireResistance)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](RU-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): [`bridge.FireResistance`](RU-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<a id="helper-fba3d54c9d334e2a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1669`.

**Результат:** `StringArray(bridge.GetMenuItems(Text(0), true))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](RU-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](RU-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<a id="helper-fd4389d20cfb353e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1448`.

**Результат:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`](RU-Runtime-Helpers-B#helper-bb0f8ec9e3c6066a): `bridge.GetStamina(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstam": return new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina);
```

<a id="helper-fcebda33d6606690"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1501`.

**Результат:** `new InjectionValue(bridge.GetTooltip(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](RU-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<a id="helper-fef7d3a8ed043652"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1594`.

**Результат:** `new InjectionValue(bridge.GetTradeOpponent(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](RU-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<a id="helper-f699f03db152709c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2002`.

**Результат:** `new InjectionValue(bridge.GlobalChatActiveChannel())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](RU-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<a id="helper-f22f86662f5910e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2005`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](RU-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<a id="helper-fd308f0d26dad287"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1997`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](RU-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-f9cab30a51909ffd"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1589`.

**Результат:** `new InjectionValue(bridge.IsContainer(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](RU-Runtime-Helpers-8#helper-88b67d2b832dbfba): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<a id="helper-f92edbe70ba8eb0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1440`.

**Результат:** `new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](RU-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<a id="helper-f6f5f16c273c671c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1918`.

**Результат:** `new InjectionValue(state.LastStepUsedDoor)`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a id="helper-f7b8d2ff632f4086"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1994`.

**Результат:** `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](RU-Runtime-Helpers-4#helper-4a1554e8782dbe71): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<a id="helper-f57d4a0c8a2f4e9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1777`.

**Результат:** `new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](RU-Runtime-Helpers-E#helper-e7392d5628e42c16): `bridge.PartyMembersList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-f40b6fb3331204e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1581`.

**Результат:** `new InjectionValue(bridge.FollowersMax)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](RU-Runtime-Helpers-1#helper-1c8085a541f4961e): [`bridge.FollowersMax`](RU-Runtime-Helpers-1#helper-1c8085a541f4961e).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<a id="helper-f388616b2852ce1d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1636`.

**Результат:** `new InjectionValue(bridge.ProfileName)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](RU-Runtime-Helpers-A#helper-afe83dff6caaf76f): [`bridge.ProfileName`](RU-Runtime-Helpers-A#helper-afe83dff6caaf76f).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<a id="helper-ff20f15b59b31eb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1757`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](RU-Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<a id="helper-f18b689d444fc74d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2052`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](RU-Runtime-Helpers-5#helper-5ddb2300bf4f8b93): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](RU-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): [`bridge.ShardName`](RU-Runtime-Helpers-5#helper-5684d2f5dc1b72c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setarextparams":

                {

                    string requestedShard = arguments.Length > 0 ? Text(0) : string.Empty;

                    string requestedCharacter = arguments.Length > 1 ? Text(1) : string.Empty;

                    state.AutoReconnectShard = string.IsNullOrWhiteSpace(requestedShard)

                        ? bridge.ShardName

                        : requestedShard;

                    state.AutoReconnectCharacter = string.IsNullOrWhiteSpace(requestedCharacter)

                        ? bridge.GetName(bridge.Self) ?? string.Empty

                        : requestedCharacter;

                    int useAtEveryConnect = arguments.Length > 2 ? Arg(2) : 0;

                    bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect);

                    return InjectionValue.Unit;

                }
```

<a id="helper-f164857b005353fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1395`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`](RU-Runtime-Helpers-9#helper-96e0e556261c7083): `bridge.SetAutoBuyDelay(state.AutoBuyDelay)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setautobuydelay":

                    state.AutoBuyDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);

                    return InjectionValue.Unit;
```

<a id="helper-fdb48d3c8e2796ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2105`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(2)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setglobal":
    // Region overloads share the same cross-profile namespace as
    // UO.SetGlobal(name, value).  A separator keeps (region,name)
    // unambiguous while preserving the two-argument public API.
    globals.SetGlobal(Text(0) + "\u001F" + Text(1), Text(2));
    return InjectionValue.Unit;
```

<a id="helper-f7bbd8d82fe16e41"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1419`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](RU-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](RU-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-f1b52d1eb691c526"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1604`.

**Результат:** `new InjectionValue(bridge.StartScript(Text(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`](RU-Runtime-Helpers-6#helper-6daa5764082c0242): `bridge.StartScript(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "startscript": return new InjectionValue(bridge.StartScript(Text(0)));
```

<a id="helper-f9b0c8595e148d08"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1411`.

**Результат:** `new InjectionValue(state.MoveThroughNpc)`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a id="helper-ffaf14642f854e72"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `index`, `fallback`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2974`.

`int Arg(int index, int fallback = 0)`

**Результат:** `int`.

**Результат:** `fallback`; `serial`; `NumberConversions.ToInt(arguments[index])`.

**Вызовы:** `TryGetObject`, [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Условия:** `index >= arguments.Length`; `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[index])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
int Arg(int index, int fallback = 0)

            {

                if (index >= arguments.Length) return fallback;

                if (arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)) return serial;

                return NumberConversions.ToInt(arguments[index]);

            }
```

<a id="helper-fe4fd1249a6c11f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3035`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](RU-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<a id="helper-f515f9c3254e6c2f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3115`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<a id="helper-f39840976ee8ced2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3127`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](RU-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a id="helper-f777f9c0ed1a103c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3123`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](RU-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](RU-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<a id="helper-f79bf12bbaa43b6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string journalText, string patternsText, bool equals, bool ignoreCase`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5785`.

`private static int FindJournalPatternId(string journalText, string patternsText, bool equals, bool ignoreCase)`

**Результат:** `int`.

**Условия:**

- `patterns.Length == 0`
- `found`

**Вызовы:**

- `(patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select(pattern => pattern.Trim())

                .Where(pattern => pattern.Length > 0)

                .ToArray`
- `(patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select(pattern => pattern.Trim())

                .Where`
- `(patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select`
- `(patternsText ?? string.Empty)

                .Split`
- `pattern.Trim`
- `candidate.Equals`
- `candidate.IndexOf`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static int FindJournalPatternId(string journalText, string patternsText, bool equals, bool ignoreCase)

        {

            string[] patterns = (patternsText ?? string.Empty)

                .Split(new[] { '|' }, StringSplitOptions.RemoveEmptyEntries)

                .Select(pattern => pattern.Trim())

                .Where(pattern => pattern.Length > 0)

                .ToArray();

            if (patterns.Length == 0)

                return -1;



            string candidate = journalText ?? string.Empty;

            StringComparison comparison = ignoreCase ? StringComparison.OrdinalIgnoreCase : StringComparison.Ordinal;

            for (int i = 0; i < patterns.Length; i++)

            {

                bool found = equals

                    ? candidate.Equals(patterns[i], comparison)

                    : candidate.IndexOf(patterns[i], comparison) >= 0;

                if (found)

                    return i;

            }

            return -1;

        }
```


<a id="helper-fdd414f5fdb81c43"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2537`.

`private InjectionValue FindPortableTiles(int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics)`

**Результат:** `InjectionValue`.

**Условия:**

- `(uint)minX > ushort.MaxValue || (uint)minY > ushort.MaxValue

                || (uint)maxX > ushort.MaxValue || (uint)maxY > ushort.MaxValue

                || (uint)map > byte.MaxValue`
- `((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L`
- `map != bridge.WorldNumber`
- `cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000`

**Вызовы:**

- `Array.Empty<int>`
- `Math.Min`
- `Math.Max`
- `Array.Empty<InjectionValue>`
- `Stopwatch.GetTimestamp`
- [`bridge.GetLandscapeTile`](RU-Runtime-Helpers-C#helper-cf7e778e683274b1)
- `wanted.Contains`
- `result.Add`
- [`bridge.GetStaticTiles`](RU-Runtime-Helpers-D#helper-dd71c8c75041b3cd)
- [`bridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `scheduler.ExecutePathQuerySlice`
- `ScanSlice`
- `result.ToArray`

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionValue FindPortableTiles(int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics)
        {
            if ((uint)minX > ushort.MaxValue || (uint)minY > ushort.MaxValue
                || (uint)maxX > ushort.MaxValue || (uint)maxY > ushort.MaxValue
                || (uint)map > byte.MaxValue)
                throw new NativeSubrutineException("Tile coordinates must be 0..65535 and map 0..255.");

            var result = new List<InjectionValue>();
// …
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("Tile search area is limited to 1,000,000 cells per call.");
            if (map != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());
// …
                if (map != bridge.WorldNumber) { mapChanged = true; return; }
// …
                    if (cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000) break;
                    if (!statics)
// …
                        if (tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0])))
// …
                            if (wanted.Count == 0 || wanted.Contains(records[i]))
// …
                    if (++y > lastY) { y = firstY; x++; }
// …
                bridge.Wait(0);
                if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(ScanSlice);
                else ScanSlice();
                if (mapChanged) return new InjectionValue(Array.Empty<InjectionValue>());
            }
            bridge.Wait(0);
            return new InjectionValue(result.ToArray());
        }
```


<a id="helper-f980607d06f5862f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDir`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3853`.

`public int GetDir()`

**Результат:** `int`.

**Вызовы:**

- [`GetDir`](RU-Runtime-Helpers-5#helper-524e6476c4489f1e) ([2](RU-Runtime-Helpers-F#helper-f980607d06f5862f) · [3](RU-Runtime-Helpers-F#helper-fd1142a34d004147))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```


<a id="helper-fd1142a34d004147"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDir`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3854`.

`public int GetDir(string id)`

**Результат:** `int`.

**Вызовы:**

- [`GetDir`](RU-Runtime-Helpers-5#helper-524e6476c4489f1e) ([2](RU-Runtime-Helpers-F#helper-f980607d06f5862f) · [3](RU-Runtime-Helpers-F#helper-fd1142a34d004147))
- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```


<a id="helper-f963441b411eda08"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3830`.

`public string GetGraphics()`

**Результат:** `string`.

**Вызовы:**

- [`GetGraphics`](RU-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f) ([2](RU-Runtime-Helpers-7#helper-721b1565cbfbcc77) · [3](RU-Runtime-Helpers-F#helper-f963441b411eda08))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```


<a id="helper-f4bc12154782bfdc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetInfo`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string arg`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3818`.

`private string GetInfo(string arg)`

**Результат:** `string`.

**Условия:**

- `arg.Equals("character", StringComparison.Ordinal)`

**Вызовы:**

- `arg.Equals`
- [`GetName`](RU-Runtime-Helpers-9#helper-9170ed8d05c0fee2) ([2](RU-Runtime-Helpers-B#helper-b0effe3373382b8d) · [3](RU-Runtime-Helpers-C#helper-c7c70e739cf45b1d))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private string GetInfo(string arg)

        {

            if (arg.Equals("character", StringComparison.Ordinal))

                return GetName("self");



            return "UNKNOWN";

        }
```


<a id="helper-fbbd6498d44d9eb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetKey`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int direction`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3721`.

`private int GetKey(int direction)`

**Результат:** `int`.

**Условия:**

- `direction == 0`
- `direction == 1`
- `direction == 2`
- `direction == 3`

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int GetKey(int direction)

        {

            if (direction == 0)

                return 33;

            else if (direction == 1)

                return 39;

            else if (direction == 2)

                return 34;

            else if (direction == 3)

                return 40;

            else if (direction == 4)

                return 35;

            else if (direction == 5)

                return 37;

            else if (direction == 6)

                return 36;

            else if (direction == 7)

                return 38;



            throw new NativeSubrutineException($"Invalid movement direction {direction}. Expected a value from 0 through 7.");

        }
```


<a id="helper-f6aaa9b12f9ebb7d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetSerial`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3958`.

`public string GetSerial(string id)`

**Результат:** `string`.

**Вызовы:**

- [`NumberConversions.ToHex`](RU-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```


<a id="helper-f77c0bca38007aa5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStatus`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4143`.

`public void GetStatus(int id)`

**Результат:** `void`.

**Вызовы:**

- [`bridge.GetStatus`](RU-Runtime-Helpers-D#helper-d1a8167088abf29b)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```


<a id="helper-fec2024fe8a09d3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3784`.

`public int GetZ(string id)`

**Результат:** `int`.

**Вызовы:**

- [`GetZ`](RU-Runtime-Helpers-7#helper-7c2c437d03dd3523) ([2](RU-Runtime-Helpers-7#helper-752272810a7d883a) · [3](RU-Runtime-Helpers-F#helper-fec2024fe8a09d3d))
- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```


<a id="helper-fb1ebcc94971dab1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3984`.

`public int Hidden(int id)`

**Результат:** `int`.

**Вызовы:**

- [`bridge.Hidden`](RU-Runtime-Helpers-4#helper-4279efbf302dcf28)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```


<a id="helper-f539198b3c3c5dc6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5473`.

`public void Ignore(string id)`

**Результат:** `void`.

**Вызовы:**

- [`Ignore`](RU-Runtime-Helpers-6#helper-648ab5d0b9c490ae) ([2](RU-Runtime-Helpers-C#helper-c16646f8f796896c) · [3](RU-Runtime-Helpers-F#helper-f539198b3c3c5dc6))
- [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```


<a id="helper-faeff96fcf78e8f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6305`.

`private static bool IsSupportedLegacyEventName(string name)`

**Результат:** `bool`.

**Вызовы:**

- `string.Equals`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static bool IsSupportedLegacyEventName(string name)

            => string.Equals(name, "SeeNewPlayer", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "Death", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "ChangeHitPoints", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "ChangeMana", StringComparison.OrdinalIgnoreCase)

                || string.Equals(name, "ChangeStamina", StringComparison.OrdinalIgnoreCase);
```


<a id="helper-fee22eee2bf104fb"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastMessage`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3990`.

`public string LastMessage()`

**Результат:** `string`.

**Вызовы:**

- [`bridge.LastMessage`](RU-Runtime-Helpers-1#helper-11649e9542d02552)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```


<a id="helper-f6bcf6b694790e60"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesMobileFilters`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3899`.

`private bool MatchesMobileFilters(int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ)`

**Результат:** `bool`.

**Условия:**

- `bridge.IsDead(id) == 0`
- `bridge.IsDead(id) != 0`
- `distance > 4`
- `distance < 5 || distance > 9`

**Вызовы:**

- [`bridge.GetDistance`](RU-Runtime-Helpers-4#helper-49a0c99032e6375c)
- [`bridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2)
- [`bridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- [`bridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417)
- [`IsHumanBody`](RU-Runtime-Helpers-6#helper-6f695e00ebdfe0ea)
- [`ExpandMobileFilters`](RU-Runtime-Helpers-E#helper-e215608e1efc0d2c)
- `(raw ?? "all").Trim().ToLowerInvariant`
- `(raw ?? "all").Trim`
- [`bridge.IsDead`](RU-Runtime-Helpers-C#helper-cb32827cbd39bb26)
- [`bridge.IsNpc`](RU-Runtime-Helpers-0#helper-00a76c3e63d68c20)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool MatchesMobileFilters(int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ)

        {

            int distance = bridge.GetDistance(id);

            int z = bridge.GetZ(id);

            int x = bridge.GetX(id);

            int y = bridge.GetY(id);

            int graphic = bridge.GetGraphics(id);

            bool human = IsHumanBody(graphic);

            foreach (string raw in ExpandMobileFilters(filters))

            {

                switch ((raw ?? "all").Trim().ToLowerInvariant())

                {

                    case "": case "all": break;

                    case "dead": if (bridge.IsDead(id) == 0) return false; break;

                    case "alive": if (bridge.IsDead(id) != 0) return false; break;

                    case "near": if (distance > 4) return false; break;

                    case "medium": if (distance < 5 || distance > 9) return false; break;

                    case "far": if (distance < 10) return false; break;

                    case "below": if (z >= selfZ) return false; break;

                    case "above": if (z <= selfZ) return false; break;

                    case "north": if (y >= selfY) return false; break;

                    case "south": if (y <= selfY) return false; break;

                    case "east": if (x <= selfX) return false; break;

                    case "west": if (x >= selfX) return false; break;

                    case "human": if (!human) return false; break;

                    case "npc": if (bridge.IsNpc(id) == 0 || !human) return false; break;

                    case "mob": if (bridge.IsNpc(id) == 0 || human) return false; break;

                    default: throw new NativeSubrutineException($"Unknown FindMobile filter '{raw}'.");

                }

            }

            return true;

        }
```


<a id="helper-f2b7989475d167a7"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::StopOwnRequest`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2229`.

`void StopOwnRequest()`

**Результат:** `void`.

**Вызовы:** [`bridge.StopMoving`](RU-Runtime-Helpers-F#helper-f8d64fb3c413a3c5), `ownership.StopMovementRequest`.

**Условия:** `ownership == null`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
void StopOwnRequest()

            {

                if (ownership == null) bridge.StopMoving();

                else ownership.StopMovementRequest(requestId);

            }
```

<a id="helper-fa5b876104294249"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5310`.

`private HashSet<int> ParseTypeMask(InjectionValue value)`

**Результат:** `HashSet<int>`.

**Условия:**

- `entry.Kind != InjectionValueKind.String`
- `state.Types.TryGet(parts[i], out int graphic)`

**Вызовы:**

- `(entry.String ?? string.Empty).Split`
- `state.Types.TryGet`
- `graphic.ToString`
- `string.Join`
- [`ParseIntMask`](RU-Runtime-Helpers-9#helper-9eabe297db8b5e65)
- `value.Array.Select(ResolveEntry).ToArray`
- `value.Array.Select`
- `ResolveEntry`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private HashSet<int> ParseTypeMask(InjectionValue value)

        {

            InjectionValue ResolveEntry(InjectionValue entry)

            {

                if (entry.Kind != InjectionValueKind.String) return entry;

                string[] parts = (entry.String ?? string.Empty).Split('|');

                for (int i = 0; i < parts.Length; i++)

                    if (state.Types.TryGet(parts[i], out int graphic))

                        parts[i] = graphic.ToString(CultureInfo.InvariantCulture);

                return new InjectionValue(string.Join("|", parts));

            }

            return ParseIntMask(value.Kind == InjectionValueKind.Array

                ? new InjectionValue(value.Array.Select(ResolveEntry).ToArray()) : ResolveEntry(value));

        }
```


<a id="helper-f745a2499208f808"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadClassName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:42`.

`private static string ReadClassName(InjectionValue value)`

**Результат:** `string`.

**Условия:**

- `name.Length == 0 || name == "-1" || name.IndexOfAny(new[] { '|', ',', ';' }) >= 0
                || name.Equals("any", StringComparison.OrdinalIgnoreCase) || name.Equals("all", StringComparison.OrdinalIgnoreCase)`

**Вызовы:**

- `(value.String ?? string.Empty).Trim`
- `name.IndexOfAny`
- `name.Equals`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static string ReadClassName(InjectionValue value)
        {
            string name = value.Kind == InjectionValueKind.String ? (value.String ?? string.Empty).Trim() : string.Empty;
            if (name.Length == 0 || name == "-1" || name.IndexOfAny(new[] { '|', ',', ';' }) >= 0
                || name.Equals("any", StringComparison.OrdinalIgnoreCase) || name.Equals("all", StringComparison.OrdinalIgnoreCase))
                throw new StatementFailedException("ClassMask: use a nonempty class name without | , ; or reserved any/all/-1.");
            return name;
        }
```


<a id="helper-f57873b3e2886c31"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5712`.

`private JournalEntrySnapshot ReadJournalSnapshot(int index)`

**Результат:** `JournalEntrySnapshot`.

**Условия:**

- `bridge is IApiJournalReader reader`
- `index < 0 || index >= bridge.JournalEntryCount()`

**Вызовы:**

- `reader.ReadJournalEntry`
- [`bridge.JournalEntryCount`](RU-Runtime-Helpers-6#helper-6a5f444900d40366)
- [`bridge.GetJournalText`](RU-Runtime-Helpers-3#helper-335a7ffc7dec04ca)
- [`bridge.JournalSerialInt`](RU-Runtime-Helpers-1#helper-1b2354c5dc859bf6)
- [`bridge.JournalName`](RU-Runtime-Helpers-B#helper-b344f7e45cbbfa56)
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.JournalColor`](RU-Runtime-Helpers-D#helper-d9a8be7a6f1f9354)
- [`bridge.JournalFont`](RU-Runtime-Helpers-E#helper-e228572b9238c4f4)
- [`bridge.JournalMessageType`](RU-Runtime-Helpers-B#helper-b39963fa619af8bb)
- [`bridge.JournalTextType`](RU-Runtime-Helpers-5#helper-52d28ee1e9bb909e)
- [`bridge.JournalTimestamp`](RU-Runtime-Helpers-5#helper-5dfb6d70b2500a05)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private JournalEntrySnapshot ReadJournalSnapshot(int index)

        {

            if (bridge is IApiJournalReader reader)

                return reader.ReadJournalEntry(index);

            if (index < 0 || index >= bridge.JournalEntryCount())

                return null;

            return new JournalEntrySnapshot(0, index, bridge.GetJournalText(index), bridge.JournalSerialInt(index),

                bridge.JournalName(index), NumberConversions.ToInt(bridge.JournalColor(index)), bridge.JournalFont(index),

                bridge.JournalMessageType(index), bridge.JournalTextType(index), bridge.JournalTimestamp(index));

        }
```


<a id="helper-fe0c53e53dc16c27"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveUseTypeWorldHeight`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id, Dictionary<int, int?> cache, List<int> chain`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4242`.

`private int? ResolveUseTypeWorldHeight(int id, Dictionary<int, int?> cache, List<int> chain)`

**Результат:** `int?`.

**Условия:**

- `cache.TryGetValue(id, out height)`
- `parent <= 0`

**Вызовы:**

- `chain.Clear`
- `cache.TryGetValue`
- `chain.Add`
- [`bridge.ContainerOf`](RU-Runtime-Helpers-6#helper-63d13feedcdef39f)
- [`bridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int? ResolveUseTypeWorldHeight(int id, Dictionary<int, int?> cache, List<int> chain)

        {

            chain.Clear();

            int? height = null;

            for (int depth = 0; depth < 128; depth++)

            {

                if (cache.TryGetValue(id, out height))

                    break;

                // A repeated unresolved ancestor is malformed cyclic container data.

                cache[id] = null;

                chain.Add(id);

                int parent = bridge.ContainerOf(id);

                if (parent <= 0)

                {

                    height = bridge.GetZ(id);

                    break;

                }

                id = parent;

            }

            foreach (int visited in chain)

                cache[visited] = height;

            return height;

        }
```


<a id="helper-f235666fb4823fd4"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `JournalEntrySnapshot entry`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5723`.

`private void SelectJournalEntry(JournalEntrySnapshot entry)`

**Результат:** `void`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void SelectJournalEntry(JournalEntrySnapshot entry)

        {

            selectedJournalEntry = entry;

            foundedTextIndex = entry?.Index ?? -1;

            foundedTextId = -1;

        }
```


<a id="helper-f1e1a34fe9b9b2fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue name, InjectionValue stateValue`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6253`.

`public void SetEvent(InjectionValue name, InjectionValue stateValue)`

**Результат:** `void`.

**Вызовы:**

- [`SetEvent`](RU-Runtime-Helpers-6#helper-6e981e93342a160d) ([2](RU-Runtime-Helpers-B#helper-bdda263848663aa6) · [3](RU-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```


<a id="helper-f593fce9237202cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetGump`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue identifier, InjectionValue key, InjectionValue stateValue`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3463`.

`public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)`

**Результат:** `void`.

**Вызовы:**

- [`bridge.SetGumpValue`](RU-Runtime-Helpers-E#helper-e73dfb2513a1160a)
- `identifier.ToString`
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `stateValue.ToString`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```


<a id="helper-ffca0e5f05af8228"></a>
## `InjectionScript.Runtime.InjectionApiUO.SkillVal`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string skillName, int variant`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6055`.

`public int SkillVal(string skillName, int variant)`

**Результат:** `int`.

**Условия:**

- `!skillId.HasValue`
- `!skillValBaselines.ContainsKey(id)`

**Вызовы:**

- [`ConvertSkillName`](RU-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- [`SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.SkillBaseVal`](RU-Runtime-Helpers-4#helper-40bf33ad295e7cf3)
- `skillValBaselines.ContainsKey`
- [`bridge.SkillVal`](RU-Runtime-Helpers-4#helper-46786296a80d20dd)
- [`bridge.SkillLockVal`](RU-Runtime-Helpers-5#helper-53ae71b856587264)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName, int variant)

        {

            int? skillId = ConvertSkillName(skillName);

            if (!skillId.HasValue)

            {

                SystemMessage("UO.SkillVal: unknown skill name.");

                return 0;

            }



            int id = skillId.Value;

            int baseValue = bridge.SkillBaseVal(id);

            if (!skillValBaselines.ContainsKey(id))

                skillValBaselines[id] = baseValue;



            switch (variant)

            {

                case 0:

                    return bridge.SkillVal(id);

                case 1:

                    return baseValue;

                case 2:

                    return baseValue - skillValBaselines[id];

                case 3:

                    return bridge.SkillLockVal(id);

                default:

                    SystemMessage("UO.SkillVal: variant must be 0, 1, 2 or 3.");

                    return 0;

            }

        }
```


<a id="helper-f5c47458d1e7c6ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryGetObject`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue name, out int id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4050`.

`public bool TryGetObject(InjectionValue name, out int id)`

**Результат:** `bool`.

**Условия:**

- `name.Kind == InjectionValueKind.Integer`
- `name.Kind == InjectionValueKind.Decimal`
- `name.Kind == InjectionValueKind.String`

**Вызовы:**

- [`TryGetObject`](RU-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public bool TryGetObject(InjectionValue name, out int id)

        {

            if (name.Kind == InjectionValueKind.Integer)

            {

                id = name.Integer;

                return true;

            }

            if (name.Kind == InjectionValueKind.Decimal)

            {

                id = unchecked((int)name.Decimal);

                return true;

            }

            if (name.Kind == InjectionValueKind.String)

                return TryGetObject(name.String, out id);



            id = -1;

            return false;

        }
```


<a id="helper-f0d77fe7952b4f1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Undress`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5860`.

`public int Undress()`

**Результат:** `int`.

**Вызовы:**

- [`Unequip`](RU-Runtime-Helpers-6#helper-656f4979bb61a402) ([2](RU-Runtime-Helpers-A#helper-a5cd17d603d3b216))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```


<a id="helper-fdd3c128357cc5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillCore`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string skillName`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6010`.

`private bool UseSkillCore(string skillName)`

**Результат:** `bool`.

**Условия:**

- `!skillId.HasValue`
- `bridge.UseSkill(skillId.Value) == 0`

**Вызовы:**

- [`ConvertSkillName`](RU-Runtime-Helpers-A#helper-ab22aefe4ec5e8b7)
- [`SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.UseSkill`](RU-Runtime-Helpers-D#helper-de012349ac43ec5f)
- [`Timer`](RU-Runtime-Helpers-D#helper-da88028ce0608a94)

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private bool UseSkillCore(string skillName)

        {

            var skillId = ConvertSkillName(skillName);

            if (!skillId.HasValue)

            {

                SystemMessage("Unknown action skill name");

                return false;

            }



            if (bridge.UseSkill(skillId.Value) == 0)

                return false;

            ticksSkill = Timer();

            return true;

        }
```


<a id="helper-f2568455b9f36ecf"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int type, string color`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4188`.

`public int UseType(int type, string color)`

**Результат:** `int`.

**Вызовы:**

- [`UseType`](RU-Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](RU-Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](RU-Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](RU-Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](RU-Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](RU-Runtime-Helpers-F#helper-f2568455b9f36ecf))
- [`NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```


<a id="helper-ffb51c852a49da33"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:901`.

`values`

**Результат:** `values`.

**Вызовы:**
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](RU-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a id="helper-f2cd726d2294c454"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Результат:** `bridge.Followers`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): [`bridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-f89966cadf85464b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1138`.

`serial`

**Результат:** `serial`.

**Результат:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Вызовы:** [`bridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6), `IsDeadState`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](RU-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](RU-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-fb415a648c9de4cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1140`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.Hidden(serial)`.

**Вызовы:** [`bridge.Hidden`](RU-Runtime-Helpers-4#helper-4279efbf302dcf28).

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](RU-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-fee04bd9e5187916"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1108`.

**Результат:** `bridge.MaxStamina`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](RU-Runtime-Helpers-A#helper-a792123dee121e06): [`bridge.MaxStamina`](RU-Runtime-Helpers-A#helper-a792123dee121e06).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-f340681abf4115e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1068`.

**Результат:** `bridge.IsMoving()`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](RU-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

<a id="helper-fa7cd2e63ae3843c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:492`.

`values`

**Результат:** `values`.

**Результат:** ``.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](RU-Runtime-Helpers-F#helper-ff030e1413b18c29): `CompactWaitTarget(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-fdd5f51c4afe19ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d)).

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-f64d4e0e7c936176"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-f87b1785b761fc95"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, [`GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](RU-Runtime-Helpers-9#helper-93966f714d89546d)).

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-f7c6a60c5d22cc91"></a>
## `InjectionScript.Runtime.NumberConversions.TryStr2Int`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string str, out int value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:59`.

`public static bool TryStr2Int(string str, out int value)`

**Результат:** `bool`.

**Условия:**

- `string.IsNullOrWhiteSpace(str)`
- `str.Length > offset + 2 && str.Substring(offset, 2).Equals("0x", StringComparison.OrdinalIgnoreCase)`
- `!uint.TryParse(str.Substring(offset + 2), NumberStyles.AllowHexSpecifier,
                        CultureInfo.InvariantCulture, out uint hex) || (negative && hex > 0x80000000u)`

**Вызовы:**

- `string.IsNullOrWhiteSpace`
- `str.Trim`
- `str.Substring(offset, 2).Equals`
- `str.Substring`
- `uint.TryParse`
- `int.TryParse`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static bool TryStr2Int(string str, out int value)
        {
            value = 0;
            if (string.IsNullOrWhiteSpace(str))
                return false;
            str = str.Trim();
            int offset = str[0] == '+' || str[0] == '-' ? 1 : 0;
            bool negative = str[0] == '-';
            if (str.Length > offset + 2 && str.Substring(offset, 2).Equals("0x", StringComparison.OrdinalIgnoreCase))
            {
                if (!uint.TryParse(str.Substring(offset + 2), NumberStyles.AllowHexSpecifier,
                        CultureInfo.InvariantCulture, out uint hex) || (negative && hex > 0x80000000u))
                    return false;
                value = negative ? unchecked(-(int)hex) : unchecked((int)hex);
                return true;
            }

            return int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out value);
        }
```


<a id="helper-f2dd10406166df99"></a>
## `InjectionScript.Runtime.PortablePathSearch.Find::Estimate`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:31`.

`int Estimate(int x, int y)`

**Результат:** `int`.

**Результат:** `diagonal ? Math.Max(dx, dy) : dx + dy`.

**Вызовы:** `Math.Max`, `Math.Abs`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
int Estimate(int x, int y)

            {

                int dx = Math.Max(0, Math.Abs(finishX - x) - accuracy);

                int dy = Math.Max(0, Math.Abs(finishY - y) - accuracy);

                return diagonal ? Math.Max(dx, dy) : dx + dy;

            }
```

<a id="helper-f8123cfa5aff988d"></a>
## `InjectionScript.Runtime.ScriptPathObstacles.Create`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionRuntimeState state, IApiBridge bridge`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/ScriptPathObstacles.cs:11`.

`public static Func<int, int, bool> Create(InjectionRuntimeState state, IApiBridge bridge)`

**Результат:** `Func<int, int, bool>`.

**Условия:**

- `state == null || state.BadLocations.Count == 0 && state.BadObjects.Count == 0`
- `parts.Length == 2 && int.TryParse(parts[0], out int x) && int.TryParse(parts[1], out int y)
                    && x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue`
- `parts.Length == 3 && int.TryParse(parts[0], out int type) && int.TryParse(parts[1], out int hue)
                    && int.TryParse(parts[2], out int radius) && type >= -1 && type <= ushort.MaxValue
                    && hue >= -1 && hue <= ushort.MaxValue && radius >= 0 && radius <= byte.MaxValue`
- `rules.Count != 0`

**Вызовы:**

- `value.Split`
- `int.TryParse`
- `locations.Add`
- `rules.Add`
- [`bridge.GetWorldItems`](RU-Runtime-Helpers-2#helper-23d42981a758d0ff)
- [`bridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417)
- [`bridge.GetColor`](RU-Runtime-Helpers-1#helper-1ed7aa08d9d714bb)
- `Math.Max`
- `regions.Add`
- [`bridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- `locations.Contains`
- `Math.Abs`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static Func<int, int, bool> Create(InjectionRuntimeState state, IApiBridge bridge)
        {
            if (state == null || state.BadLocations.Count == 0 && state.BadObjects.Count == 0) return null;
            var locations = new HashSet<(int, int)>();
            var rules = new List<(int Type, int Hue, int Radius)>();
            var regions = new List<(int X, int Y, int Radius)>();
            foreach (string value in state.BadLocations)
            {
                string[] parts = value.Split(',');
                if (parts.Length == 2 && int.TryParse(parts[0], out int x) && int.TryParse(parts[1], out int y)
                    && x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue) locations.Add((x, y));
            }
            foreach (string value in state.BadObjects)
            {
                string[] parts = value.Split(',');
                if (parts.Length == 3 && int.TryParse(parts[0], out int type) && int.TryParse(parts[1], out int hue)
                    && int.TryParse(parts[2], out int radius) && type >= -1 && type <= ushort.MaxValue
                    && hue >= -1 && hue <= ushort.MaxValue && radius >= 0 && radius <= byte.MaxValue)
                    rules.Add((type & 0xFFFF, hue & 0xFFFF, radius));
            }
            if (rules.Count != 0)
            {
                foreach (int item in bridge.GetWorldItems())
                {
                    int type = bridge.GetGraphics(item), hue = bridge.GetColor(item), radius = -1;
                    foreach (var rule in rules)
                        if ((rule.Type == 0xFFFF || rule.Type == type) && (rule.Hue == 0xFFFF || rule.Hue == hue))
                            radius = Math.Max(radius, rule.Radius);
                    if (radius >= 0) regions.Add((bridge.GetX(item), bridge.GetY(item), radius));
                }
            }
            if (locations.Count == 0 && regions.Count == 0) return null;
            return (x, y) =>
            {
                if (locations.Contains((x, y))) return true;
                foreach (var region in regions)
                    if (Math.Abs((long)x - region.X) <= region.Radius && Math.Abs((long)y - region.Y) <= region.Radius) return true;
                return false;
            };
        }
```


<a id="helper-f48425449bdcdf0f"></a>
## `InjectionScript.Runtime.State.EquipSet.GetAtLayer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int layer`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/EquipSet.cs:32`.

`public int GetAtLayer(int layer)`

**Результат:** `int`.

**Вызовы:**

- `equips.FirstOrDefault`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetAtLayer(int layer) => equips.FirstOrDefault(x => x.Layer == layer)?.Id ?? 0;
```


<a id="helper-f3810679ce130441"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Clear`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:58`.

`public void Clear()`

**Результат:** `void`.

**Вызовы:**

- `lists.Clear`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Clear() { lock (sync) lists.Clear(); }
```

<a id="helper-denied-path-steps"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadDeniedPathSteps`

Преобразует направленные шаги в множество без повторов. Для каждого шага нужно начало и соседняя клетка. Неверный формат или координаты приводят к исключению.

**Параметры**

`value` (`[[x, y, z, nextX, nextY], ...]`)

**Результат**

Множество направленных шагов или `null` для пустого массива.

**Источник**

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2352`

**Вызовы**

- `NumberConversions.ToInt`
- `PortablePathSearch.ValidPoint`
- `HashSet.Add`

Внутренняя реализация

```csharp INTERNALIMPLEMENTATION
private static HashSet<(int X, int Y, int Z, int NextX, int NextY)> ReadDeniedPathSteps(InjectionValue value)
{
    if (value.Kind != InjectionValueKind.Array)
        throw new NativeSubrutineException("Denied steps must be an array of [x,y,z,nextX,nextY] rows.");
    if (value.Array.Length == 0)
        return null;

    var steps = new HashSet<(int X, int Y, int Z, int NextX, int NextY)>();
    foreach (var row in value.Array)
    {
        if (row.Kind != InjectionValueKind.Array || row.Array.Length != 5)
            throw new NativeSubrutineException("Each denied step must contain [x,y,z,nextX,nextY].");
        var cells = row.Array;
        int x = NumberConversions.ToInt(cells[0]), y = NumberConversions.ToInt(cells[1]);
        int z = NumberConversions.ToInt(cells[2]);
        int nextX = NumberConversions.ToInt(cells[3]), nextY = NumberConversions.ToInt(cells[4]);
        if (!PortablePathSearch.ValidPoint(x, y, z) || !PortablePathSearch.ValidPoint(nextX, nextY, z)
            || Math.Max(Math.Abs(nextX - x), Math.Abs(nextY - y)) != 1)
            throw new NativeSubrutineException("A denied step must connect adjacent world cells.");
        steps.Add((x, y, z, nextX, nextY));
    }
    return steps;
}
```
