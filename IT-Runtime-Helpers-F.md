[Українська](Runtime-Helpers-F) · [Русский](RU-Runtime-Helpers-F) · [English](EN-Runtime-Helpers-F) · [Deutsch](DE-Runtime-Helpers-F) · [Français](FR-Runtime-Helpers-F) · [Italiano](IT-Runtime-Helpers-F) · [Español](ES-Runtime-Helpers-F) · [繁體中文](ZH-TW-Runtime-Helpers-F) · [日本語](JA-Runtime-Helpers-F) · [한국어](KO-Runtime-Helpers-F)

# Funzioni ausiliarie F

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-f8f3f61b41dd19dd"></a>
## `ClassicUO.CSharp.CSharpCallbacks.BindWorker`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:109`.

`private IDisposable BindWorker()`

**Risultato:** `IDisposable`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string eventName, Func<object?[], Task> handler`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:227`.

`public IDisposable Subscribe(string eventName, Func<object?[], Task> handler)`

**Risultato:** `IDisposable`.

**Condizioni:**

- `events is null`

**Chiamate:**

- `ArgumentNullException.ThrowIfNull`
- `Verify`
- `events.Subscribe`
- `listeners.Add`
- `source.Dispose`
- `Remove`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public IDisposable Subscribe(string eventName, Func<object?[], Task> handler)
    {
        ArgumentNullException.ThrowIfNull(handler);
        Verify();
        if (events is null) throw new InvalidOperationException("Client events require a connected C# event source.");
        var source = events.Subscribe(eventName);
        var listener = new Listener(eventName, source, handler);
        try { lock (sync) { Verify(); listeners.Add(listener); } }
        catch { source.Dispose(); throw; }
        return new Release(() => Remove(listener));
    }
```


<a id="helper-fcf5fb380fc8cfda"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Trigger`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `StateEvent state`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:392`.

`private void Trigger(StateEvent state)`

**Risultato:** `void`.

**Condizioni:**

- `stateEvents.GetValueOrDefault(state.Name) != state`
- `!state.Repeat`
- `state.Handler.Length == 0`
- `Exists(state.Handler)`

**Chiamate:**

- `stateEvents.GetValueOrDefault`
- `RemoveState`
- `Exists`
- `Start`
- `host.HasCSharpScript`
- `host.ExecuteCSharpScript`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `ushort skillindex, byte lockstate`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:729`.

`public static void ChangeSkillLockStatus(ushort skillindex, byte lockstate)`

**Risultato:** `void`.

**Chiamate:**

- `Socket.Send_SkillStatusChangeRequest`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static void ChangeSkillLockStatus(ushort skillindex, byte lockstate)
        {
            Socket.Send_SkillStatusChangeRequest(skillindex, lockstate);
        }
```


<a id="helper-f82f7b8c0202ae8a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:629`.

`public int CircleTrans()`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```


<a id="helper-fe5fbb7fdda432f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3079`.

`public void CloseClientGump(int id)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray`
- `ServerGumpsUnsafe().Where`
- `ServerGumpsUnsafe`
- `gump.Dispose`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CloseClientGump(int id) => Invoke(() =>

        {

            foreach (Gump gump in ServerGumpsUnsafe().Where(gump => gump.ServerSerial == (uint)id).ToArray())

                gump.Dispose();

        });
```


<a id="helper-f62f9b3c10eabcd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlButtonId`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Control control`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4287`.

`private static int ControlButtonId(Control control)`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static int ControlButtonId(Control control) => control is Button b ? b.ButtonID : ((SessionGumpControl)control).ButtonId;
```


<a id="helper-fda6a446931d9cc3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2151`.

`public void DeleteJournal()`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `JournalManager.Entries.Clear`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal() => Invoke(() =>

        {

            JournalManager.Entries.Clear();

            _journalLine = 0;

            _journalMatchCount = 0;

            _lastJournalMatch = null;

        });
```


<a id="helper-f76f5f03e7989549"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:158`.

`public int Dexterity`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Dexterity => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Dexterity : 0);
```


<a id="helper-f0d69cebbaf39a63"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpId`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3054`.

`public int GetGumpId(int index)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```


<a id="helper-f63415c959555d7e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIgnoreList`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2946`.

`public int[] GetIgnoreList()`

**Risultato:** `int[]`.

**Chiamate:**

- `State.IgnoredSerials.OrderBy(serial => serial).ToArray`
- `State.IgnoredSerials.OrderBy`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```


<a id="helper-f3d033d016b3d9e6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:242`.

`public int GetMaxStamina(int id)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `_world.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetMaxStamina(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.StaminaMax ?? 0);
```


<a id="helper-fb7713c0209f6d32"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int timeoutMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:345`.

`public int GetPing(int timeoutMs)`

**Risultato:** `int`.

**Chiamate:**

- `TryProbeServerPing`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPing(int timeoutMs)

            => TryProbeServerPing(timeoutMs, out int pingMs) ? pingMs : -1;
```


<a id="helper-fb34eeee9450033d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, bool current, bool cap`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2320`.

`public double GetSkillValue(string name, bool current, bool cap)`

**Risultato:** `double`.

**Condizioni:**

- `skill == null`

**Chiamate:**

- `Invoke`
- `FindSkillUnsafe`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int stat`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2336`.

`public int GetStatLockState(int stat)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2387`.

`string ReadTooltip()`

**Risultato:** `string`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int objectId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2664`.

`public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)`

**Risultato:** `(int ClilocID, string[] Parameters)[]`.

**Condizioni:**

- `serial == 0`
- `records.Length != 0`
- `Invoke(() => _world.OPL.Contains(serial))`

**Chiamate:**

- `Array.Empty<(int, string[])>`
- `Invoke`
- `_world.OPL.GetRecords`
- `ReadRecords`
- `_world.OPL.Contains`
- `_cancellationToken.ThrowIfCancellationRequested`
- `_cancellationToken.WaitHandle.WaitOne`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2449`.

`public int[] GetWeaponAbilities()`

**Risultato:** `int[]`.

**Chiamate:**

- `Invoke`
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

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] GetWeaponAbilities() => Invoke(() => _world.Player?.Abilities

            .Select(value => (int)((byte)value & 0x7F))

            .Where(value => value > 0)

            .ToArray() ?? Array.Empty<int>());
```


<a id="helper-fdb81d8563a74fac"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetY(int id)`

**Risultato:** `int`.

**Chiamate:**

- `WithEntity`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => WithEntity(id, e => e.Y);
```


<a id="helper-f754b355dd89436c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string message`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1737`.

`public void GlobalChatSend(string message)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `NetClient.Socket.Send_ChatMessageCommand`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatSend(string message) => Invoke(() => NetClient.Socket.Send_ChatMessageCommand(message ?? string.Empty));
```


<a id="helper-f1fd2cd2b705b17f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HasDoorAt`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y, int z, int map`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1590`.

`public int HasDoorAt(int x, int y, int z, int map)`

**Risultato:** `int`.

**Condizioni:**

- `_world.Map == null || map != _world.MapIndex`
- `Math.Abs(tile.Z - z) > 20`
- `tile is Static staticTile`
- `tile is Multi multiTile`

**Chiamate:**

- `Invoke`
- `_world.Map.GetTile`
- `Math.Abs`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1612`.

`public void HelpRequest()`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void HelpRequest() => Invoke(GameActions.RequestHelp);
```


<a id="helper-f143eb7f3ad9292f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1704`.

`public int InParty()`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```


<a id="helper-f9c8d34ef23eef49"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Func<T> callback`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4349`.

`private T Invoke<T>(Func<T> callback)`

**Risultato:** `T`.

**Chiamate:**

- `_manager.InvokeOnGameThread`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private T Invoke<T>(Func<T> callback) => _manager.InvokeOnGameThread(() =>
        {
            using var context = new ScriptGameActionContext(_world, _csharpState);
            return callback();
        }, _cancellationToken);
```


<a id="helper-f441b7694ce5c2a7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:590`.

`public int IsMoving()`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```


<a id="helper-f9c40f5c90b53d69"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Mobile mobile`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4142`.

`private bool IsSelfMobile(Mobile mobile)`

**Risultato:** `bool`.

**Chiamate:**

- `ReferenceEquals`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private bool IsSelfMobile(Mobile mobile)

        {

            PlayerMobile player = _world.Player;

            return player != null && (ReferenceEquals(mobile, player) || mobile?.Serial == player.Serial);

        }
```


<a id="helper-f2bbd82ff5829c85"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int key`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1561`.

`public void KeyPress(int key)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `RequireGameInput`
- `keybd_event`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => Invoke(() =>

        {

            RequireGameInput();

            keybd_event((byte)key, 0, 0, UIntPtr.Zero);

            keybd_event((byte)key, 0, 2, UIntPtr.Zero);

        });
```


<a id="helper-f64758d6b573bfc5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3987`.

`public void LoadHotkeys()`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void LoadHotkeys() => Invoke(_world.Macros.Load);
```


<a id="helper-f7bc54d369cf0f6d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Item item, int containerId, int range, bool recursive, bool checkVertical = true`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4177`.

`private bool MatchesFindContainer(Item item, int containerId, int range, bool recursive, bool checkVertical = true)`

**Risultato:** `bool`.

**Condizioni:**

- `containerId == -1 || containerId == 0`
- `containerId == 1`
- `containerId > 1`

**Chiamate:**

- `Math.Abs`
- `IsInsideContainer`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y, int unknown, int minTile, int maxTile`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3557`.

`public string PrivateGetTile(int x, int y, int unknown, int minTile, int maxTile)`

**Risultato:** `string`.

**Condizioni:**

- `_world.Map is null`
- `tile.Graphic >= minTile && tile.Graphic <= maxTile`

**Chiamate:**

- `Invoke`
- `_world.Map.GetTile`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1580`.

`public void ReplyServerPrompt(string text)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `_world.MessageManager.SendServerPromptResponse`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```


<a id="helper-fd3614fee3c8d926"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:966`.

`public int RequestInteractiveTileInfoTarget()`

**Risultato:** `int`.

**Condizioni:**

- `!_interactiveCommands`
- `valid`

**Chiamate:**

- `Invoke`
- `_world.TargetManager.SetTargeting`
- `FormatTileInfo`
- `OpenInteractiveInfoGump`
- `PrintInteractiveResult`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveTileInfoTarget()

        {

            if (!_interactiveCommands)

                return 0;



            return Invoke(() =>

            {

                _world.TargetManager.SetTargeting(selected =>

                {

                    bool valid = selected != null && selected is not Entity;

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string message, int color`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1568`.

`public void Say(string message, int color)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `GameActions.Say`
- `ReportStatus`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Say(string message, int color) => Invoke(() =>

        {

            GameActions.Say(message ?? string.Empty, unchecked((ushort)color),

                allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND);

            ReportStatus($"UO.UOSayColor delivered through ClassicUO server speech (hue=0x{unchecked((ushort)color):X4})");

        });
```


<a id="helper-f02aef613d7d9541"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:140`.

`public int Self`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Self => Invoke(() => _world.Player is { IsDestroyed: false } player

            ? unchecked((int)player.Serial) : 0);
```


<a id="helper-f2ddd7d7cdb30875"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string reply`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3896`.

`public void SendShopReply(string reply)`

**Risultato:** `void`.

**Condizioni:**

- `_world.Shops.Last is { } shop`
- `gump == null`

**Chiamate:**

- `Invoke`
- `shop.Reply`
- `UIManager.Gumps.OfType<ShopGump>().LastOrDefault`
- `UIManager.Gumps.OfType<ShopGump>`
- `Error`
- `gump.SendYokoShopReply`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(string reply) => Invoke(() =>

        {

            if (_world.Shops.Last is { } shop) { shop.Reply(reply); return; }

            ShopGump gump = UIManager.Gumps.OfType<ShopGump>().LastOrDefault(item => item.World == _world && !item.IsDisposed && item.ShopState == null);

            if (gump == null)

                Error("UO.SendShopReply: no active vendor offer");

            else

                gump.SendYokoShopReply(reply);

        });
```


<a id="helper-f8d64fb3c413a3c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1699`.

`public void StopMoving()`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `_manager.StopFollowing`
- `.Pathfinder.StopAutoWalk`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void StopMoving() => Invoke(() =>

        {

            _manager.StopFollowing();

            _world.Player?.Pathfinder.StopAutoWalk();

        });
```


<a id="helper-fb1485e00b69450c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int windowIndex, int checkbox, int state, bool setState`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:657`.

`public int TradeCheck(int windowIndex, int checkbox, int state, bool setState)`

**Risultato:** `int`.

**Condizioni:**

- `gump == null || checkbox < 0 || checkbox > 1`
- `setState && checkbox == 0 && gump.ImAccepting != (state != 0)`

**Chiamate:**

- `Invoke`
- `FindTrade`
- `GameActions.AcceptTrade`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int windowIndex`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:647`.

`public int TradeOpponent(int windowIndex)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `FindTrade`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TradeOpponent(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID2 ?? 0);

        });
```


<a id="helper-f94cf662ee168973"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int layer`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2249`.

`public int Unequip(int layer)`

**Risultato:** `int`.

**Chiamate:**

- `UnequipExpected`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Unequip(int layer) => UnequipExpected(layer, null);
```


<a id="helper-fc4696da57854248"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string nameOrId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:303`.

`public int UseVirtue(string nameOrId)`

**Risultato:** `int`.

**Condizioni:**

- `id < 1 || id > 8`

**Chiamate:**

- `.Trim().ToLowerInvariant`
- `.Trim`
- `int.TryParse`
- `Invoke`
- `NetClient.Socket.Send_InvokeVirtueRequest`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id1, int id2`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:848`.

`public void WaitTargetObject(int id1, int id2)`

**Risultato:** `void`.

**Chiamate:**

- `_manager.QueueTarget`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(int id1, int id2)

        {

            _manager.QueueTarget((uint)id1, _cancellationToken);

            _manager.QueueTarget((uint)id2, _cancellationToken);

        }
```


<a id="helper-f9404e7d91891691"></a>
## `ClassicUO.Game.Managers.ClientFontManager.Invalidate`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClientFontManager.cs:182`.

`internal static void Invalidate()`

**Risultato:** `void`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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
## `ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:34`.

`internal static void AddYokoIgnoredText(string text)`

**Risultato:** `void`.

**Condizioni:**

- `!string.IsNullOrWhiteSpace(text)`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `_yokoIgnoredText.Add`
- `text.Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```


<a id="helper-fa91d65ed671e3f8"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2810`.

`internal int GetScriptsCount()`

**Risultato:** `int`.

**Chiamate:**

- `_running.Count`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal int GetScriptsCount() => _running.Count(entry => !entry.Value.Cancellation.IsCancellationRequested);
```


<a id="helper-f71902e6e1bf378b"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.HasServerTargetCursor`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3322`.

`private bool HasServerTargetCursor()`

**Risultato:** `bool`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private bool HasServerTargetCursor() => _world.TargetManager.IsServerTarget;
```


<a id="helper-fd8feb842e687aea"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SelectFileEntryPoint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `IEnumerable<YokoProcedureInfo> procedures, string filePath`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2903`.

`internal static YokoProcedureInfo SelectFileEntryPoint(IEnumerable<YokoProcedureInfo> procedures, string filePath)`

**Risultato:** `YokoProcedureInfo`.

**Chiamate:**

- `(procedures ?? Enumerable.Empty<YokoProcedureInfo>())

                .Where(item => item.CanRun

                    && item.Kind.Equals("C#", StringComparison.Ordinal)

                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))

                .OrderBy(item => item.LineNumber)

                .FirstOrDefault`
- `(procedures ?? Enumerable.Empty<YokoProcedureInfo>())

                .Where(item => item.CanRun

                    && item.Kind.Equals("C#", StringComparison.Ordinal)

                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))

                .OrderBy`
- `(procedures ?? Enumerable.Empty<YokoProcedureInfo>())

                .Where`
- `Enumerable.Empty<YokoProcedureInfo>`
- `item.Kind.Equals`
- `item.Name.Equals`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static YokoProcedureInfo SelectFileEntryPoint(IEnumerable<YokoProcedureInfo> procedures, string filePath)

        {

            // Discovery publishes one C# file/project entry. Helper methods

            // stay inside that program and are never separate file launches.

            return (procedures ?? Enumerable.Empty<YokoProcedureInfo>())

                .Where(item => item.CanRun

                    && item.Kind.Equals("C#", StringComparison.Ordinal)

                    && item.Name.Equals("Main", StringComparison.OrdinalIgnoreCase))

                .OrderBy(item => item.LineNumber)

                .FirstOrDefault();

        }
```


<a id="helper-f9e5e3193e9db113"></a>
## `InjectionScript.Runtime.InjectionApi.GetWordCount`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string value,string delimiter`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:47`.

`private static int GetWordCount(string value,string delimiter)`

**Risultato:** `int`.

**Chiamate:**

- `SplitWords`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```


<a id="helper-f2ebe165524baff7"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddType`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] arguments`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4063`.

`private void AddType(InjectionValue[] arguments)`

**Risultato:** `void`.

**Condizioni:**

- `arguments[0].Kind != InjectionValueKind.String`
- `arguments.Length == 2`
- `arguments[1].Kind != InjectionValueKind.Integer && arguments[1].Kind != InjectionValueKind.String`
- `!(bridge is IApiTypeSelectionBridge selection)`

**Chiamate:**

- `NamedTypes.ValidateName`
- `state.Types.Set`
- `ResolveType`
- `SystemMessage`
- `selection.SelectType`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5712`.

`public void Arm(string name)`

**Risultato:** `void`.

**Chiamate:**

- `Equip`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```


<a id="helper-fc74e9e407031700"></a>
## `InjectionScript.Runtime.InjectionApiUO.Cast`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string spellName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5951`.

`public int Cast(string spellName)`

**Risultato:** `int`.

**Condizioni:**

- `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`

**Chiamate:**

- `NumberConversions.TryStr2Int`
- `(spellName ?? string.Empty).Trim`
- `SystemMessage`
- `CastCore`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4943`.

`private int CompactFindNotoriety(InjectionValue[] values)`

**Risultato:** `int`.

**Condizioni:**

- `values.Length == 2 && notoriety.Kind != InjectionValueKind.String

                && notoriety.Kind != InjectionValueKind.Array`
- `values.Length > 6`
- `container != -1 && container != 1`

**Chiamate:**

- `ResolveType`
- `bridge.FindNotoriety`
- `NumberConversions.ToInt`
- `ResolveCompactDistance`
- `bridge.GetFindDistance`
- `ToBoolean`
- `ResolveCompactMaxZ`
- `bridge.GetFindVertical`
- `ConvertContainer`
- `FindFilteredMobileSerial`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2307`.

`private InjectionValue CompactGetPathArray3D(InjectionValue[] values)`

**Risultato:** `InjectionValue`.

**Condizioni:**

- `values == null || values.Length < 10 || values.Length > 16`

**Chiamate:**

- `BuildPortablePath`
- `NumberConversions.ToInt`
- `ToBoolean`
- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetPathArray3D(InjectionValue[] values)

        {

            if (values == null || values.Length < 10 || values.Length > 16)

                throw new NativeSubrutineException("UO.GetPathArray3D expects 10..16 arguments.");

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

                values.Length <= 15 || ToBoolean(values[15]));

        }
```


<a id="helper-fe13ff5d3dc984d4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactUseType`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4099`.

`private int CompactUseType(InjectionValue[] values)`

**Risultato:** `int`.

**Condizioni:**

- `values == null || values.Length == 0`
- `values.Length > 6`
- `nearest`
- `selected == 0`

**Chiamate:**

- `ResolveType`
- `NumberConversions.ToInt`
- `ConvertContainer`
- `ResolveCompactDistance`
- `bridge.GetFindDistance`
- `ToBoolean`
- `ResolveCompactMaxZ`
- `bridge.GetFindVertical`
- `bridge.GetZ`
- `bridge.GetIgnoreList`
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

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4210`.

`private int CompactWaitTarget(InjectionValue[] values)`

**Risultato:** `int`.

**Condizioni:**

- `values == null || values.Length == 0`
- `TryGetObject(targetValue, out int directTarget) && directTarget > 0`
- `targetSentinel != 0 && targetSentinel != -1`
- `selected <= 0`

**Chiamate:**

- `TryGetObject`
- `WaitTargetObject`
- `NumberConversions.ToInt`
- `SystemMessage`
- `bridge.CancelNextTarget`
- `ResolveCompactDistance`
- `bridge.GetFindDistance`
- `ToBoolean`
- `ResolveCompactMaxZ`
- `bridge.GetFindVertical`
- `FindFilteredTargetSerial`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6530`.

`private string ConvertLayer(int layer)`

**Risultato:** `string`.

**Chiamate:**

- `layerNumberToName.TryGetValue`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private string ConvertLayer(int layer) => layerNumberToName.TryGetValue(layer, out string name)

            ? name

            : $"0x{layer:X2}";
```


<a id="helper-fdb6ac45845269ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.Dead`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3877`.

`public int Dead(InjectionValue id)`

**Risultato:** `int`.

**Condizioni:**

- `serial == bridge.Self`

**Chiamate:**

- `GetObject`
- `Dead`
- `bridge.IsDead`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2854`.

`private static string DecodeRecordingText(string value)`

**Risultato:** `string`.

**Chiamate:**

- `Encoding.UTF8.GetString`
- `Convert.FromBase64String`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string DecodeRecordingText(string value)

            => Encoding.UTF8.GetString(Convert.FromBase64String(value ?? string.Empty));
```


<a id="helper-f319dd5066d7e4f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id, InjectionValue amount, InjectionValue timeout`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5363`.

`public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)`

**Risultato:** `int`.

**Condizioni:**

- `serial == 0`
- `result == 0 || timeoutMs <= 0`
- `bridge.Picking() != 0`
- `DateTime.UtcNow >= deadline`

**Chiamate:**

- `GetObject`
- `NumberConversions.ToInt`
- `Math.Max`
- `bridge.DragItem`
- `DateTime.UtcNow.AddMilliseconds`
- `bridge.Picking`
- `bridge.Wait`
- `SystemMessage`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string layer, string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5858`.

`public int Equip(string layer, string id)`

**Risultato:** `int`.

**Chiamate:**

- `Equip`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```


<a id="helper-f89f9eff6553a20c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1152`.

`string[] StringArrayArg(int index)`

**Risultato:** `string[]`.

**Risultato:** `Array.Empty<string>()`.

**Chiamate:** `Array.Empty<string>`, `arguments[index].Array.Select(value => value.ToString()).ToArray`, `arguments[index].Array.Select`, `Text`.

**Condizioni:** `index >= arguments.Length`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(index)`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1742`.

**Risultato:** `new InjectionValue(legacyId)`.

**Condizioni:** `arguments[0].Kind != InjectionValueKind.Array`; `arguments[0].Kind == InjectionValueKind.String && !NumberConversions.TryStr2Int(arguments[0].String, out graphic)`; `arguments[0].Array.Length < 4`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoadduserstatic): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoadduserstatic): `AddUserStatic( NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]), NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(item[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(item[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(item[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(item[3])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(item[4])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1288`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](IT-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgesetautosellrule): `bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "autosell":

                    bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<a id="helper-fcfa5ca733504de5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1596`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`](IT-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeclearcontextmenu): `bridge.ClearContextMenu()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

<a id="helper-f163501b231ae31c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2007`.

`new []`

**Risultato:** `[]`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](IT-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeruntimeproductname): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeruntimeproductversion): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientpath): `bridge.ClientPath`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1231`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-fcdccc334718ea55"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1485`.

**Risultato:** `new InjectionValue(bridge.FindFullQuantity())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgefindtype): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](IT-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitystealthcontainer): `StealthContainer(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgefindfullquantity): `bridge.FindFullQuantity()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "countex":

                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);

                    return new InjectionValue(bridge.FindFullQuantity());
```

<a id="helper-f230bc603d709397"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1303`.

**Risultato:** `new InjectionValue(state.DisconnectedTime.ToOADate())`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](IT-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoupdateconnectionstate): `UpdateConnectionState()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<a id="helper-f10bb012b7c803ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1497`.

**Risultato:** `new InjectionValue(bridge.FireResistance)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefireresistance): `bridge.FireResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<a id="helper-fba3d54c9d334e2a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1591`.

**Risultato:** `StringArray(bridge.GetMenuItems(Text(0), true))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetMenuItems(Text(0), true))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetmenuitems): `bridge.GetMenuItems(Text(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
```

<a id="helper-fd4389d20cfb353e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1372`.

**Risultato:** `new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStamina`](IT-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetstamina): `bridge.GetStamina(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstam": return new InjectionValue(arguments.Length > 0 ? bridge.GetStamina(Arg(0)) : bridge.Stamina);
```

<a id="helper-fcebda33d6606690"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1425`.

**Risultato:** `new InjectionValue(bridge.GetTooltip(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](IT-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgegettooltip): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<a id="helper-fef7d3a8ed043652"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1516`.

**Risultato:** `new InjectionValue(bridge.GetTradeOpponent(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegettradeopponent): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<a id="helper-f699f03db152709c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1915`.

**Risultato:** `new InjectionValue(bridge.GlobalChatActiveChannel())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](IT-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeglobalchatactivechannel): `bridge.GlobalChatActiveChannel()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<a id="helper-f22f86662f5910e3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1918`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](IT-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeglobalchatleave): `bridge.GlobalChatLeave()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<a id="helper-fd308f0d26dad287"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1910`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](IT-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoqueuegumpcontrol): `QueueGumpControl("radio", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gumpautoradiobutton": QueueGumpControl("radio", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-f9cab30a51909ffd"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1511`.

**Risultato:** `new InjectionValue(bridge.IsContainer(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsContainer`](IT-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeiscontainer): `bridge.IsContainer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

<a id="helper-f92edbe70ba8eb0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1364`.

**Risultato:** `new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](IT-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegetlocked): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<a id="helper-f6f5f16c273c671c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1837`.

**Risultato:** `new InjectionValue(state.LastStepUsedDoor)`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a id="helper-f7b8d2ff632f4086"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1907`.

**Risultato:** `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SetIndexedGumpValue`](IT-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuosetindexedgumpvalue): `SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

<a id="helper-f57d4a0c8a2f4e9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1701`.

**Risultato:** `new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgepartymemberslist): `bridge.PartyMembersList()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "partymemberslist":

                    return new InjectionValue(bridge.PartyMembersList().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-f40b6fb3331204e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1503`.

**Risultato:** `new InjectionValue(bridge.FollowersMax)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgefollowersmax): `bridge.FollowersMax`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "petsmax": return new InjectionValue(bridge.FollowersMax);
```

<a id="helper-f388616b2852ce1d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1558`.

**Risultato:** `new InjectionValue(bridge.ProfileName)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](IT-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeprofilename): `bridge.ProfileName`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<a id="helper-ff20f15b59b31eb1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1679`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](IT-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgequestrequest): `bridge.QuestRequest()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<a id="helper-f18b689d444fc74d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1965`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReconnectSelection`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetreconnectselection): `bridge.SetReconnectSelection(state.AutoReconnectShard, state.AutoReconnectCharacter, useAtEveryConnect)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1319`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`](IT-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetautobuydelay): `bridge.SetAutoBuyDelay(state.AutoBuyDelay)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setautobuydelay":

                    state.AutoBuyDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);

                    return InjectionValue.Unit;
```

<a id="helper-fdb48d3c8e2796ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2018`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(2)`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1343`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](IT-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-f1b52d1eb691c526"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1526`.

**Risultato:** `new InjectionValue(bridge.StartScript(Text(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`](IT-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgestartscript): `bridge.StartScript(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "startscript": return new InjectionValue(bridge.StartScript(Text(0)));
```

<a id="helper-f9b0c8595e148d08"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1335`.

**Risultato:** `new InjectionValue(state.MoveThroughNpc)`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a id="helper-ffaf14642f854e72"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `index`, `fallback`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2826`.

`int Arg(int index, int fallback = 0)`

**Risultato:** `int`.

**Risultato:** `fallback`; `serial`; `NumberConversions.ToInt(arguments[index])`.

**Chiamate:** `TryGetObject`, `NumberConversions.ToInt`.

**Condizioni:** `index >= arguments.Length`; `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[index])`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2887`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgesetjournallength): `bridge.SetJournalLength(state.JournalLength)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

<a id="helper-f515f9c3254e6c2f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2963`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "help": SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual."); break;
```

<a id="helper-f39840976ee8ced2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2975`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](IT-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgesetlight): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a id="helper-f777f9c0ed1a103c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2971`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](IT-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuouseskillattarget): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuouseskill): `UseSkill("Poisoning")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "poison":

                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);

                    else UseSkill("Poisoning");

                    break;
```

<a id="helper-f79bf12bbaa43b6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string journalText, string patternsText, bool equals, bool ignoreCase`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5651`.

`private static int FindJournalPatternId(string journalText, string patternsText, bool equals, bool ignoreCase)`

**Risultato:** `int`.

**Condizioni:**

- `patterns.Length == 0`
- `found`

**Chiamate:**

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

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2447`.

`private InjectionValue FindPortableTiles(int minX, int minY, int maxX, int maxY, int map, int[] tileTypes, bool statics)`

**Risultato:** `InjectionValue`.

**Condizioni:**

- `(uint)minX > ushort.MaxValue || (uint)minY > ushort.MaxValue

                || (uint)maxX > ushort.MaxValue || (uint)maxY > ushort.MaxValue

                || (uint)map > byte.MaxValue`
- `((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L`
- `map != bridge.WorldNumber`
- `cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000`

**Chiamate:**

- `Array.Empty<int>`
- `Math.Min`
- `Math.Max`
- `Array.Empty<InjectionValue>`
- `Stopwatch.GetTimestamp`
- `bridge.GetLandscapeTile`
- `wanted.Contains`
- `result.Add`
- `bridge.GetStaticTiles`
- `bridge.Wait`
- `scheduler.ExecutePathQuerySlice`
- `ScanSlice`
- `result.ToArray`

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3755`.

`public int GetDir()`

**Risultato:** `int`.

**Chiamate:**

- `GetDir`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir() => GetDir("self");
```


<a id="helper-fd1142a34d004147"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDir`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3756`.

`public int GetDir(string id)`

**Risultato:** `int`.

**Chiamate:**

- `GetDir`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDir(string id) => GetDir(GetObject(id));
```


<a id="helper-f963441b411eda08"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3732`.

`public string GetGraphics()`

**Risultato:** `string`.

**Chiamate:**

- `GetGraphics`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```


<a id="helper-f4bc12154782bfdc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetInfo`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string arg`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3720`.

`private string GetInfo(string arg)`

**Risultato:** `string`.

**Condizioni:**

- `arg.Equals("character", StringComparison.Ordinal)`

**Chiamate:**

- `arg.Equals`
- `GetName`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int direction`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3613`.

`private int GetKey(int direction)`

**Risultato:** `int`.

**Condizioni:**

- `direction == 0`
- `direction == 1`
- `direction == 2`
- `direction == 3`

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3860`.

`public string GetSerial(string id)`

**Risultato:** `string`.

**Chiamate:**

- `NumberConversions.ToHex`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```


<a id="helper-f77c0bca38007aa5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStatus`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4045`.

`public void GetStatus(int id)`

**Risultato:** `void`.

**Chiamate:**

- `bridge.GetStatus`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```


<a id="helper-fec2024fe8a09d3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetZ`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3686`.

`public int GetZ(string id)`

**Risultato:** `int`.

**Chiamate:**

- `GetZ`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetZ(string id) => GetZ(GetObject(id));
```


<a id="helper-fb1ebcc94971dab1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3886`.

`public int Hidden(int id)`

**Risultato:** `int`.

**Chiamate:**

- `bridge.Hidden`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Hidden(int id) => bridge.Hidden(id);
```


<a id="helper-f539198b3c3c5dc6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5339`.

`public void Ignore(string id)`

**Risultato:** `void`.

**Chiamate:**

- `Ignore`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Ignore(string id) => Ignore(GetObject(id));
```


<a id="helper-faeff96fcf78e8f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsSupportedLegacyEventName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6171`.

`private static bool IsSupportedLegacyEventName(string name)`

**Risultato:** `bool`.

**Chiamate:**

- `string.Equals`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3892`.

`public string LastMessage()`

**Risultato:** `string`.

**Chiamate:**

- `bridge.LastMessage`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```


<a id="helper-f6bcf6b694790e60"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesMobileFilters`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3801`.

`private bool MatchesMobileFilters(int id, IEnumerable<string> filters, int selfX, int selfY, int selfZ)`

**Risultato:** `bool`.

**Condizioni:**

- `bridge.IsDead(id) == 0`
- `bridge.IsDead(id) != 0`
- `distance > 4`
- `distance < 5 || distance > 9`

**Chiamate:**

- `bridge.GetDistance`
- `bridge.GetZ`
- `bridge.GetX`
- `bridge.GetY`
- `bridge.GetGraphics`
- `IsHumanBody`
- `ExpandMobileFilters`
- `(raw ?? "all").Trim().ToLowerInvariant`
- `(raw ?? "all").Trim`
- `bridge.IsDead`
- `bridge.IsNpc`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2136`.

`void StopOwnRequest()`

**Risultato:** `void`.

**Chiamate:** `bridge.StopMoving`, `ownership.StopMovementRequest`.

**Condizioni:** `ownership == null`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
void StopOwnRequest()

            {

                if (ownership == null) bridge.StopMoving();

                else ownership.StopMovementRequest(requestId);

            }
```

<a id="helper-fa5b876104294249"></a>
## `InjectionScript.Runtime.InjectionApiUO.ParseTypeMask`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5176`.

`private HashSet<int> ParseTypeMask(InjectionValue value)`

**Risultato:** `HashSet<int>`.

**Condizioni:**

- `entry.Kind != InjectionValueKind.String`
- `state.Types.TryGet(parts[i], out int graphic)`

**Chiamate:**

- `(entry.String ?? string.Empty).Split`
- `state.Types.TryGet`
- `graphic.ToString`
- `string.Join`
- `ParseIntMask`
- `value.Array.Select(ResolveEntry).ToArray`
- `value.Array.Select`
- `ResolveEntry`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:42`.

`private static string ReadClassName(InjectionValue value)`

**Risultato:** `string`.

**Condizioni:**

- `name.Length == 0 || name == "-1" || name.IndexOfAny(new[] { '|', ',', ';' }) >= 0
                || name.Equals("any", StringComparison.OrdinalIgnoreCase) || name.Equals("all", StringComparison.OrdinalIgnoreCase)`

**Chiamate:**

- `(value.String ?? string.Empty).Trim`
- `name.IndexOfAny`
- `name.Equals`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5578`.

`private JournalEntrySnapshot ReadJournalSnapshot(int index)`

**Risultato:** `JournalEntrySnapshot`.

**Condizioni:**

- `bridge is IApiJournalReader reader`
- `index < 0 || index >= bridge.JournalEntryCount()`

**Chiamate:**

- `reader.ReadJournalEntry`
- `bridge.JournalEntryCount`
- `bridge.GetJournalText`
- `bridge.JournalSerialInt`
- `bridge.JournalName`
- `NumberConversions.ToInt`
- `bridge.JournalColor`
- `bridge.JournalFont`
- `bridge.JournalMessageType`
- `bridge.JournalTextType`
- `bridge.JournalTimestamp`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id, Dictionary<int, int?> cache, List<int> chain`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4144`.

`private int? ResolveUseTypeWorldHeight(int id, Dictionary<int, int?> cache, List<int> chain)`

**Risultato:** `int?`.

**Condizioni:**

- `cache.TryGetValue(id, out height)`
- `parent <= 0`

**Chiamate:**

- `chain.Clear`
- `cache.TryGetValue`
- `chain.Add`
- `bridge.ContainerOf`
- `bridge.GetZ`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `JournalEntrySnapshot entry`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5589`.

`private void SelectJournalEntry(JournalEntrySnapshot entry)`

**Risultato:** `void`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue name, InjectionValue stateValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6119`.

`public void SetEvent(InjectionValue name, InjectionValue stateValue)`

**Risultato:** `void`.

**Chiamate:**

- `SetEvent`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue)

            => SetEvent(name, stateValue, InjectionValue.True, new InjectionValue(string.Empty));
```


<a id="helper-f593fce9237202cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue identifier, InjectionValue key, InjectionValue stateValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3368`.

`public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)`

**Risultato:** `void`.

**Chiamate:**

- `bridge.SetGumpValue`
- `identifier.ToString`
- `NumberConversions.ToInt`
- `stateValue.ToString`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(-1, identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```


<a id="helper-ffca0e5f05af8228"></a>
## `InjectionScript.Runtime.InjectionApiUO.SkillVal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string skillName, int variant`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5921`.

`public int SkillVal(string skillName, int variant)`

**Risultato:** `int`.

**Condizioni:**

- `!skillId.HasValue`
- `!skillValBaselines.ContainsKey(id)`

**Chiamate:**

- `ConvertSkillName`
- `SystemMessage`
- `bridge.SkillBaseVal`
- `skillValBaselines.ContainsKey`
- `bridge.SkillVal`
- `bridge.SkillLockVal`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue name, out int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3952`.

`public bool TryGetObject(InjectionValue name, out int id)`

**Risultato:** `bool`.

**Condizioni:**

- `name.Kind == InjectionValueKind.Integer`
- `name.Kind == InjectionValueKind.Decimal`
- `name.Kind == InjectionValueKind.String`

**Chiamate:**

- `TryGetObject`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5726`.

`public int Undress()`

**Risultato:** `int`.

**Chiamate:**

- `Unequip`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```


<a id="helper-fdd3c128357cc5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkillCore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string skillName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5876`.

`private bool UseSkillCore(string skillName)`

**Risultato:** `bool`.

**Condizioni:**

- `!skillId.HasValue`
- `bridge.UseSkill(skillId.Value) == 0`

**Chiamate:**

- `ConvertSkillName`
- `SystemMessage`
- `bridge.UseSkill`
- `Timer`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int type, string color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4090`.

`public int UseType(int type, string color)`

**Risultato:** `int`.

**Chiamate:**

- `UseType`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```


<a id="helper-ffb51c852a49da33"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:866`.

`values`

**Risultato:** `values`.

**Risultato:** ``.

**Chiamate:**
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](Runtime-Helpers-8.md#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9.md#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3.md#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](Runtime-Helpers-D.md#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Codice interno di implementazione; non è uno script autonomo.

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

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Risultato:** `bridge.Followers`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](Runtime-Helpers-E.md#helper-ed45f403e8e17b24): `bridge.Followers`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-f89966cadf85464b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetAlive]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1059`.

`serial`

**Risultato:** `serial`.

**Risultato:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Chiamate:** `bridge.Exists`, `IsDeadState`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](Runtime-Helpers-5.md#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](Runtime-Helpers-D.md#helper-dd3b909aab902f33): `IsDeadState(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-fb415a648c9de4cd"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetHidden]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1061`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.Hidden(serial)`.

**Chiamate:** `bridge.Hidden`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](Runtime-Helpers-4.md#helper-4279efbf302dcf28): `bridge.Hidden(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Hidden(serial)
```

<a id="helper-fee04bd9e5187916"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxStamina]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1029`.

**Risultato:** `bridge.MaxStamina`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A.md#helper-a792123dee121e06): `bridge.MaxStamina`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

<a id="helper-f340681abf4115e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1068`.

**Risultato:** `bridge.IsMoving()`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](Runtime-Helpers-F.md#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

<a id="helper-fa7cd2e63ae3843c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [WaitTarget]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:487`.

`values`

**Risultato:** `values`.

**Risultato:** ``.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitTarget`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactwaittarget): `CompactWaitTarget(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitTarget(values);

                        return InjectionValue.Unit;

                    }
```

<a id="helper-fdd5f51c4afe19ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, `GetObject`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-f64d4e0e7c936176"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-f87b1785b761fc95"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, `GetObject`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-f7c6a60c5d22cc91"></a>
## `InjectionScript.Runtime.NumberConversions.TryStr2Int`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string str, out int value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:59`.

`public static bool TryStr2Int(string str, out int value)`

**Risultato:** `bool`.

**Condizioni:**

- `string.IsNullOrWhiteSpace(str)`
- `str.Length > offset + 2 && str.Substring(offset, 2).Equals("0x", StringComparison.OrdinalIgnoreCase)`
- `!uint.TryParse(str.Substring(offset + 2), NumberStyles.AllowHexSpecifier,
                        CultureInfo.InvariantCulture, out uint hex) || (negative && hex > 0x80000000u)`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `str.Trim`
- `str.Substring(offset, 2).Equals`
- `str.Substring`
- `uint.TryParse`
- `int.TryParse`

Codice interno di implementazione; non è uno script autonomo.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `x`, `y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/PortablePathSearch.cs:35`.

`int Estimate(int x, int y)`

**Risultato:** `int`.

**Risultato:** `diagonal ? Math.Max(dx, dy) : dx + dy`.

**Chiamate:** `Math.Max`, `Math.Abs`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionRuntimeState state, IApiBridge bridge`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/ScriptPathObstacles.cs:11`.

`public static Func<int, int, bool> Create(InjectionRuntimeState state, IApiBridge bridge)`

**Risultato:** `Func<int, int, bool>`.

**Condizioni:**

- `state == null || state.BadLocations.Count == 0 && state.BadObjects.Count == 0`
- `parts.Length == 2 && int.TryParse(parts[0], out int x) && int.TryParse(parts[1], out int y)
                    && x >= 0 && x <= ushort.MaxValue && y >= 0 && y <= ushort.MaxValue`
- `parts.Length == 3 && int.TryParse(parts[0], out int type) && int.TryParse(parts[1], out int hue)
                    && int.TryParse(parts[2], out int radius) && type >= -1 && type <= ushort.MaxValue
                    && hue >= -1 && hue <= ushort.MaxValue && radius >= 0 && radius <= byte.MaxValue`
- `rules.Count != 0`

**Chiamate:**

- `value.Split`
- `int.TryParse`
- `locations.Add`
- `rules.Add`
- `bridge.GetWorldItems`
- `bridge.GetGraphics`
- `bridge.GetColor`
- `Math.Max`
- `regions.Add`
- `bridge.GetX`
- `bridge.GetY`
- `locations.Contains`
- `Math.Abs`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/EquipSet.cs:32`.

`public int GetAtLayer(int layer)`

**Risultato:** `int`.

**Chiamate:**

- `equips.FirstOrDefault`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetAtLayer(int layer) => equips.FirstOrDefault(x => x.Layer == layer)?.Id ?? 0;
```


<a id="helper-f3810679ce130441"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.Clear`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:58`.

`public void Clear()`

**Risultato:** `void`.

**Chiamate:**

- `lists.Clear`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Clear() { lock (sync) lists.Clear(); }
```
