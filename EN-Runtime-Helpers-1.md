[uk](Runtime-Helpers-1) · [ru](RU-Runtime-Helpers-1) · [en](EN-Runtime-Helpers-1) · [de](DE-Runtime-Helpers-1) · [fr](FR-Runtime-Helpers-1) · [it](IT-Runtime-Helpers-1) · [es](ES-Runtime-Helpers-1) · [zh-tw](ZH-TW-Runtime-Helpers-1) · [ja](JA-Runtime-Helpers-1) · [ko](KO-Runtime-Helpers-1)

# Helper functions 1

Internal implementation code; this is not a standalone script.

<a id="helper-10c404164737c275"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Verify`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:116`.

`internal void Verify()`

**Result:** `void`.

**Calls:** `token.ThrowIfCancellationRequested`, `Cancellation.ThrowIfCancellationRequested`, `CSharpExecutionScope.VerifyActive`.

**Conditions:** `IsDisposed`.

**Calls:**
- [`ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`](EN-Runtime-Helpers-6#helper-649858299f5d1016): `CSharpExecutionScope.VerifyActive()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void Verify()
    {
        token.ThrowIfCancellationRequested();
        Cancellation.ThrowIfCancellationRequested();
        if (IsDisposed) throw new OperationCanceledException("The C# callback execution has ended.", token);
        CSharpExecutionScope.VerifyActive();
    }
```

<a id="helper-1cb203460cdf50e4"></a>
## `ClassicUO.Configuration.ProfileManager.ResetCurrentProfileToDefault`

Checks the conditions below and returns the displayed result.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:372`.

`internal static bool ResetCurrentProfileToDefault()`

**Result:** `bool`.

**Result:** `false`; `true`.

**Calls:** `string.IsNullOrWhiteSpace`, `NewFromDefault`, `ValidateFields`, `SaveCurrentProfile`, `ClientFontManager.Invalidate`.

**Conditions:** `CurrentProfile == null || string.IsNullOrWhiteSpace(ProfilePath)`.

**Calls:**
- [`ClassicUO.Configuration.ProfileManager.NewFromDefault`](EN-Runtime-Helpers-9#helper-92e88ff505f4d230): `NewFromDefault()`.
- [`ClassicUO.Configuration.ProfileManager.ValidateFields`](EN-Runtime-Helpers-3#helper-349ecec66fbf14e9): `ValidateFields(reset)`.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](EN-Runtime-Helpers-9#helper-9be8ea55ee371758): `SaveCurrentProfile()`.
- [`ClassicUO.Game.Managers.ClientFontManager.Invalidate`](EN-Runtime-Helpers-F#helper-f9404e7d91891691): `ClientFontManager.Invalidate()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static bool ResetCurrentProfileToDefault()

        {

            if (CurrentProfile == null || string.IsNullOrWhiteSpace(ProfilePath))

                return false;



            string username = CurrentProfile.Username;

            string serverName = CurrentProfile.ServerName;

            string characterName = CurrentProfile.CharacterName;



            Profile reset = NewFromDefault();

            reset.Username = username;

            reset.ServerName = serverName;

            reset.CharacterName = characterName;

            ValidateFields(reset);



            CurrentProfile = reset;

            SaveCurrentProfile();

            ClientFontManager.Invalidate();

            return true;

        }
```

<a id="helper-1c1bad9e4453edef"></a>
## `ClassicUO.Game.Data.MovementSpeed.ConfigureYokoMovementTimers`

Performs the displayed calls and state updates.

**Parameters:** `runMount`, `runUnmount`, `walkMount`, `walkUnmount`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Data/MovementSpeed.cs:32`.

`internal static void ConfigureYokoMovementTimers(
            int runMount, int runUnmount, int walkMount, int walkUnmount)`

**Result:** `void`.

**Calls:** `Math.Clamp`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static void ConfigureYokoMovementTimers(
            int runMount, int runUnmount, int walkMount, int walkUnmount)
        {
            // Script settings may slow movement down, never exceed the client's
            // standard cadence. Apply the floor here as well as in the runtime
            // so old settings and direct bridge calls cannot bypass it.
            _mountRunDelay = Math.Clamp(runMount, STEP_DELAY_MOUNT_RUN, 2000);
            _runDelay = Math.Clamp(runUnmount, STEP_DELAY_RUN, 2000);
            _mountWalkDelay = Math.Clamp(walkMount, STEP_DELAY_MOUNT_WALK, 2000);
            _walkDelay = Math.Clamp(walkUnmount, STEP_DELAY_WALK, 2000);
        }
```

<a id="helper-1abf1140c6ee4ffe"></a>
## `ClassicUO.Game.Data.StaticFilters.IsTree`

Checks the conditions below and returns the displayed result.

**Parameters:** `g`, `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:240`.

`public static bool IsTree(ushort g, out int index)`

**Result:** `bool`.

**Result:** `true`; `false`.

**Conditions:** `(flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP) != 0`; `(flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP_HATCHED) != 0`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsTree(ushort g, out int index)
        {
            STATIC_TILES_FILTER_FLAGS flag = _filteredTiles[g];

            if ((flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP) != 0)
            {
                if ((flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP_HATCHED) != 0)
                {
                    index = 0;
                }
                else
                {
                    index = 1;
                }

                return true;
            }

            index = 0;

            return false;
        }
```

<a id="helper-18f04ebe48a83b58"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`

Performs the displayed calls and state updates.

**Parameters:** `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1958`.

`public void AddJournalIgnore(string text)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => JournalManager.AddYokoIgnoredText(text))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => JournalManager.AddYokoIgnoredText(text))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredText`](EN-Runtime-Helpers-F#helper-f8e91e23441f8b8c): `JournalManager.AddYokoIgnoredText(text)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

<a id="helper-144c9f8a441eb698"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1119`.

`public void CancelNextTarget()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.CancelNextServerTarget(_cancellationToken))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.CancelNextServerTarget(_cancellationToken))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.YokoInjectionManager.CancelNextServerTarget`](EN-Runtime-Helpers-D#helper-d514cf7bacd1662e): `_manager.CancelNextServerTarget(_cancellationToken)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

<a id="helper-1fe5ea627519f4a1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:702`.

`public void ClearContextMenu()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Context?.Dispose())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Context?.Dispose())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

<a id="helper-1c8085a541f4961e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:167`.

`public int FollowersMax`

**Result:** `int`.

**Result:** `Invoke(() => CurrentPlayer?.FollowersMax ?? 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.FollowersMax ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.FollowersMax ?? 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FollowersMax => Invoke(() => CurrentPlayer?.FollowersMax ?? 0);
```

<a id="helper-1ed7aa08d9d714bb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2728`.

`public int GetColor(int id)`

**Result:** `int`.

**Result:** `WithEntity(id, e => e.Hue)`.

**Calls:** `WithEntity`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](EN-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Hue)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

<a id="helper-12bac4ff36dd5626"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:232`.

`public int GetDexterity(int id)`

**Result:** `int`.

**Result:** `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetDexterity(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0);
```

<a id="helper-1ba1e391c6a41b97"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:199`.

`public int GetFindDistance()`

**Result:** `int`.

**Result:** `State.FindDistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetFindDistance() => State.FindDistance;
```

<a id="helper-194482a749b7eca4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`

Returns the value of the expression below.

**Parameters:** `gumpId`, `identifier`, `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2916`.

`public string GetGumpValue(int gumpId, string identifier, int key)`

**Result:** `string`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ResolveGumpUnsafe(gumpId); if (gump == null) { return string.Empty; } List<Control> controls = Descendants(gump).ToList(); List<Control> buttons = controls.Where(IsButtonControl).ToList(); List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList(); switch ((identifier ?? string.Empty).ToLowerInvariant()) { case "serial": return $"0x{gump.LocalSerial:X8}"; case "gumpid": return $"0x{gump.ServerSerial:X8}"; case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture); case "replyed": return "0"; case "inclient": return gump.IsDisposed ? "0" : "1"; case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture); case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0"; case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture); case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty; case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture); case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty; case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty; default: return string.Empty; } })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ResolveGumpUnsafe(gumpId); if (gump == null) { return string.Empty; } List<Control> controls = Descendants(gump).ToList(); List<Control> buttons = controls.Where(IsButtonControl).ToList(); List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList(); switch ((identifier ?? string.Empty).ToLowerInvariant()) { case "serial": return $"0x{gump.LocalSerial:X8}"; case "gumpid": return $"0x{gump.ServerSerial:X8}"; case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture); case "replyed": return "0"; case "inclient": return gump.IsDisposed ? "0" : "1"; case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture); case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0"; case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture); case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty; case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture); case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty; case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty; default: return string.Empty; } })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](EN-Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(gumpId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](EN-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlButtonId`](EN-Runtime-Helpers-F#helper-f62f9b3c10eabcd4): `ControlButtonId(buttons[key])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlTypeName`](EN-Runtime-Helpers-A#helper-a14fab4d3fe06135): `ControlTypeName(controls[key])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`](EN-Runtime-Helpers-6#helper-6ddf430c0f72b0fb): `DescribeControl(controls[key])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(gumpId);

            if (gump == null)

            {

                return string.Empty;

            }



            List<Control> controls = Descendants(gump).ToList();

            List<Control> buttons = controls.Where(IsButtonControl).ToList();

            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();

            switch ((identifier ?? string.Empty).ToLowerInvariant())

            {

                case "serial": return $"0x{gump.LocalSerial:X8}";

                case "gumpid": return $"0x{gump.ServerSerial:X8}";

                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);

                case "replyed": return "0";

                case "inclient": return gump.IsDisposed ? "0" : "1";

                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);

                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";

                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);

                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;

                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);

                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;

                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;

                default: return string.Empty;

            }

        });
```

<a id="helper-155ae2b4d7d0e9b1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:234`.

`public int GetMana(int id)`

**Result:** `int`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMana(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0);
```

<a id="helper-1d3bf3541ea9ea75"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1560`.

`public string GlobalChatActiveChannel()`

**Result:** `string`.

**Result:** `Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GlobalChatActiveChannel() => Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty);
```

<a id="helper-118ee599099eb245"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1561`.

`public string[] GlobalChatChannels()`

**Result:** `string[]`.

**Result:** `Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray())`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GlobalChatChannels() => Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray());
```

<a id="helper-111895a252780729"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimesEx`

Returns the value of the expression below.

**Parameters:** `pattern`, `startTime`, `endTime`, `limit`, `ignoreCase`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1910`.

`public int InJournalBetweenTimesEx(string pattern, int startTime, int endTime, int limit, bool ignoreCase)`

**Result:** `int`.

**Result:** `FindJournal(pattern, start, end, limit, false, ignoreCase)`.

**Calls:** `now.AddMilliseconds`, `Math.Max`, `Math.Min`, `FindJournal`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimesEx(string pattern, int startTime, int endTime, int limit, bool ignoreCase)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, false, ignoreCase);

        }
```

<a id="helper-1b2354c5dc859bf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerialInt`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1966`.

`public int JournalSerialInt(int index)`

**Result:** `int`.

**Result:** `GetJournalEntry(index) is JournalEntry entry ? unchecked((int)entry.Serial) : 0`.

**Calls:** `GetJournalEntry`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int JournalSerialInt(int index) => GetJournalEntry(index) is JournalEntry entry ? unchecked((int)entry.Serial) : 0;
```

<a id="helper-11649e9542d02552"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:597`.

`public string LastMessage()`

**Result:** `string`.

**Result:** `GetJournalText(0)`.

**Calls:** `GetJournalText`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalText`](EN-Runtime-Helpers-3#helper-335a7ffc7dec04ca): `GetJournalText(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => GetJournalText(0);
```

<a id="helper-16b67e3d709cd26b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MakeStepByKey`

Performs the displayed calls and state updates.

**Parameters:** `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3133`.

`public void MakeStepByKey(int key)`

**Result:** `void`.

**Calls:** `Invoke`.

**Conditions:** `!State.MoveEnabled`; `direction.HasValue`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.StopFollowing(); _world.Player?.Walk(direction.Value, false); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.StopFollowing(); _world.Player?.Walk(direction.Value, false); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`](EN-Runtime-Helpers-1#helper-1595c06522e71b22): `_manager.StopFollowing()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void MakeStepByKey(int key)

        {

            if (!State.MoveEnabled)

            {

                return;

            }



            Direction? direction = key switch

            {

                33 => (Direction)0,

                39 => (Direction)1,

                34 => (Direction)2,

                40 => (Direction)3,

                35 => (Direction)4,

                37 => (Direction)5,

                36 => (Direction)6,

                38 => (Direction)7,

                >= 0 and <= 7 => (Direction)key,

                _ => null

            };

            if (direction.HasValue)

            {

                Invoke(() =>

                {

                    _manager.StopFollowing();

                    _world.Player?.Walk(direction.Value, false);

                });

            }

        }
```

<a id="helper-10ed48eeedc92b9e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`

Performs the displayed calls and state updates.

**Parameters:** `delayMs`, `quantity`, `type`, `destination`, `x`, `y`, `z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1272`.

`public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z))`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)

            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

<a id="helper-1cd0af3bc01b64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`

Performs the displayed calls and state updates.

**Parameters:** `type`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2135`.

`public void Morph(int type)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null) { return; } if (_originalGraphic == 0) { _originalGraphic = _world.Player.Graphic; } _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null) { return; } if (_originalGraphic == 0) { _originalGraphic = _world.Player.Graphic; } _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type; })`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type) => Invoke(() =>

        {

            if (_world.Player == null)

            {

                return;

            }

            if (_originalGraphic == 0)

            {

                _originalGraphic = _world.Player.Graphic;

            }

            _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type;

        });
```

<a id="helper-1914c007988b35a2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`

Performs the displayed calls and state updates.

**Parameters:** `down`, `up`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4001`.

`private static void MouseButton(uint down, uint up)`

**Result:** `void`.

**Calls:** `mouse_event`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void MouseButton(uint down, uint up)

        {

            mouse_event(down, 0, 0, 0, UIntPtr.Zero);

            mouse_event(up, 0, 0, 0, UIntPtr.Zero);

        }
```

<a id="helper-1e5a8dcf2f65926e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Checks the conditions below and returns the displayed result.

**Parameters:** `id`, `amount`, `targetContainerId`, `x`, `y`, `z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1159`.

`public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)`

**Result:** `int`.

**Result:** `moved ? 1 : 0`.

**Calls:** `Invoke`, `Wait`.

**Conditions:** `moved && State.GrabDelay > 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](EN-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest(id, amount, targetContainerId, x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)

        {

            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));

            if (moved && State.GrabDelay > 0)

            {

                Wait(State.GrabDelay);

            }

            return moved ? 1 : 0;

        }
```

<a id="helper-1f2ec060ab360d7d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`

Performs the displayed calls and state updates.

**Parameters:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1555`.

`public void PartyCanLoot(bool enabled)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.Party.CanLoot = enabled; GameActions.RequestPartyLootState(enabled); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.Party.CanLoot = enabled; GameActions.RequestPartyLootState(enabled); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.RequestPartyLootState`](EN-Runtime-Helpers-4#helper-4571d957b849e02a): `GameActions.RequestPartyLootState(enabled)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PartyCanLoot(bool enabled) => Invoke(() =>

        {

            _world.Party.CanLoot = enabled;

            GameActions.RequestPartyLootState(enabled);

        });
```

<a id="helper-1e8f154c5b817182"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Returns the value of the expression below.

**Parameters:** `serial`, `gumpId`, `triggerId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2767`.

`public int SendGumpSelect(int serial, int gumpId, int triggerId)`

**Result:** `int`.

**Result:** `SendGumpSelect(serial, gumpId, triggerId, 0)`.

**Calls:** `SendGumpSelect`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`](EN-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4): `SendGumpSelect(serial, gumpId, triggerId, 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int serial, int gumpId, int triggerId)

            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

<a id="helper-152c5cffc72a9404"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`

Performs the displayed calls and state updates.

**Parameters:** `light`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1670`.

`public void SetLight(int light)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { byte value = (byte)Math.Max(0, Math.Min(30, light)); _world.Light.Overall = _world.Light.RealOverall = value; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { byte value = (byte)Math.Max(0, Math.Min(30, light)); _world.Light.Overall = _world.Light.RealOverall = value; })`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetLight(int light) => Invoke(() =>

        {

            byte value = (byte)Math.Max(0, Math.Min(30, light));

            _world.Light.Overall = _world.Light.RealOverall = value;

        });
```

<a id="helper-1c5a38d2cc7b62ef"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`

Performs the displayed calls and state updates.

**Parameters:** `index`, `name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:317`.

`public void SetScriptName(int index, string name)`

**Result:** `void`.

**Calls:** `_manager.SetScriptName`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetScriptName`](EN-Runtime-Helpers-B#helper-ba5b7bfcb8eb48ba): `_manager.SetScriptName(index, name)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetScriptName(int index, string name) => _manager.SetScriptName(index, name);
```

<a id="helper-1a8ab3f50f01fd2c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`

Performs the displayed calls and state updates.

**Parameters:** `season`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1669`.

`public void SetSeason(int season)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.ChangeSeason`](EN-Runtime-Helpers-6#helper-6083e6b415a34ec0): `_world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetSeason(int season) => Invoke(() => _world.ChangeSeason((Season)Math.Max(0, Math.Min(4, season)), -1));
```

<a id="helper-1d76d6b205b0b213"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int Sex`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer is { } player ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer is { } player ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Sex => Invoke(() => CurrentPlayer is { } player

            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

<a id="helper-126cfe9679ef7bc9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`

Reads the current character value from the local client model.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:150`.

`public int Strength`

**Result:** `int`.

**Result:** `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Strength => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0);
```

<a id="helper-1a586c0558acf8ce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1743`.

`public void TextOpen()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus("UO.TextOpen: text window is visible"); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { YokoTextWindowGump.Show(_world, _textWindow); ReportStatus("UO.TextOpen: text window is visible"); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.UI.Gumps.YokoTextWindowGump.Show`](EN-Runtime-Helpers-3#helper-30ca52745a44fe4b): `YokoTextWindowGump.Show(_world, _textWindow)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](EN-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus("UO.TextOpen: text window is visible")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void TextOpen()

        {

            _textWindowOpen = true;

            Invoke(() =>

            {

                YokoTextWindowGump.Show(_world, _textWindow);

                ReportStatus("UO.TextOpen: text window is visible");

            });

        }
```

<a id="helper-1cb3a0d87fe32793"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`

Performs the displayed calls and state updates.

**Parameters:** `ms`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:184`.

`public void Wait(int ms)`

**Result:** `void`.

**Calls:** `_cancellationToken.ThrowIfCancellationRequested`, `_cancellationToken.WaitHandle.WaitOne`.

**Conditions:** `ms <= 0`; `_cancellationToken.WaitHandle.WaitOne(ms)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Wait(int ms)

        {

            if (ms <= 0)

            {

                _cancellationToken.ThrowIfCancellationRequested();

                return;

            }



            if (_cancellationToken.WaitHandle.WaitOne(ms))

            {

                _cancellationToken.ThrowIfCancellationRequested();

            }

        }
```

<a id="helper-142772e6d71400c7"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetContextMenuHook`

Performs the displayed calls and state updates.

**Parameters:** `serial`, `entry`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:975`.

`internal void SetContextMenuHook(uint serial, int entry)`

**Result:** `void`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void SetContextMenuHook(uint serial, int entry)
        {
            _contextMenuSerial = serial;
            _contextMenuEntry = entry;
        }
```

<a id="helper-17c871c6a619c00c"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetWeatherFilter`

Performs the displayed calls and state updates.

**Parameters:** `enabled`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:727`.

`internal void SetWeatherFilter(bool enabled)`

**Result:** `void`.

**Calls:** `_world.Weather.Reset`.

**Conditions:** `enabled`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void SetWeatherFilter(bool enabled)
        {
            _weatherFilterEnabled = enabled;
            if (enabled) _world.Weather.Reset();
        }
```

<a id="helper-1383297b29b6b892"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.StopAll`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3154`.

`public void StopAll()`

**Result:** `void`.

**Calls:** `TerminateProcedures`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.TerminateProcedures`](EN-Runtime-Helpers-2#helper-21fbe6e486bed445): `TerminateProcedures("all")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void StopAll()
        {
            TerminateProcedures("all");
        }
```

<a id="helper-1595c06522e71b22"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:290`.

`internal void StopFollowing()`

**Result:** `void`.

**Calls:** `.Stop`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void StopFollowing() => _follow?.Stop();
```

<a id="helper-114c01138961e82b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CancelTarget`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4309`.

`public void CancelTarget()`

**Result:** `void`.

**Calls:** `bridge.GetWaitTargetQueue`, `bridge.IsTargeting`, `bridge.CancelTarget`, `SystemMessage`.

**Conditions:** `waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](EN-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](EN-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](EN-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Targeting cancelled")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Error: no target to cancel")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()

        {

            var waitTargetQueue = bridge.GetWaitTargetQueue();

            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)

            {

                bridge.CancelTarget();

                SystemMessage("Targeting cancelled");

            }

            else

                SystemMessage("Error: no target to cancel");

        }
```

<a id="helper-17cb9f44b932707e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`

Checks the conditions below and returns the displayed result.

**Parameters:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6385`.

`private int ConvertClientSearchContainer(InjectionValue value)`

**Result:** `int`.

**Result:** `1`; `-1`; `serial`; `container == 0 || container == -1 ? 1 : container`.

**Calls:** `value.String.Trim`, `name.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`, `NumberConversions.ToInt`.

**Conditions:** `value.Kind == InjectionValueKind.String`; `name.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `name.Equals("my", StringComparison.OrdinalIgnoreCase)`; `!NumberConversions.TryStr2Int(name, out container)`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out container)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](EN-Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name, out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ConvertClientSearchContainer(InjectionValue value)

        {

            int container;

            if (value.Kind == InjectionValueKind.String)

            {

                string name = value.String.Trim();

                if (name.Equals("ground", StringComparison.OrdinalIgnoreCase)) return 1;

                if (name.Equals("my", StringComparison.OrdinalIgnoreCase)) return -1;

                if (!NumberConversions.TryStr2Int(name, out container))

                {

                    if (TryGetObject(name, out int serial)) return serial;

                    throw new NativeSubrutineException($"Unknown search container '{name}'. Use ground, backpack, an object name or a serial.");

                }

            }

            else container = NumberConversions.ToInt(value);

            // Ground() returns zero. Retain the historical Stealth -1 sentinel

            // as well, without changing compact APIs where -1 means inventory.

            return container == 0 || container == -1 ? 1 : container;

        }
```

<a id="helper-17fa6cdb215a19e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Performs the displayed calls and state updates.

**Parameters:** `fromX`, `fromY`, `toX`, `toY`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5270`.

`public void Drag(int fromX, int fromY, int toX, int toY)`

**Result:** `void`.

**Calls:** `bridge.Drag`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](EN-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<a id="helper-13b8a975b4fcde7d"></a>
## `InjectionScript.Runtime.InjectionApiUO.EquipT`

Performs the displayed calls and state updates.

**Parameters:** `layer`, `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5717`.

`public void EquipT(InjectionValue layer, InjectionValue type)`

**Result:** `void`.

**Calls:** `bridge.FindType`, `ResolveType`, `SystemMessage`, `Equip`, `bridge.Equip`, `NumberConversions.ToInt`.

**Conditions:** `obj == 0`; `layer.Kind == InjectionValueKind.String`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<a id="helper-1f0eda73e8f5ca13"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equipt`

Returns the value of the expression below.

**Parameters:** `layer`, `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5905`.

`public int Equipt(int layer, int type)`

**Result:** `int`.

**Result:** `item == 0 ? 0 : bridge.Equip(layer, item)`.

**Calls:** `bridge.FindType`, `bridge.Equip`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<a id="helper-199391bf84b8bf39"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`

Returns the value of the expression below.

**Parameters:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1225`.

`int MoveTo(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

                bool optimized = true, string stepCallback = null)`

**Result:** `int`.

**Result:** `MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback)`.

**Calls:** `MoveToCanonical`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`](EN-Runtime-Helpers-7#helper-7749288b170cd1b5): `MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
int MoveTo(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

                bool optimized = true, string stepCallback = null)

                => MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback);
```

<a id="helper-122de3509b6c7202"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1376`.

**Result:** `new InjectionValue(bridge.Armor)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](EN-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<a id="helper-1e19e43953f9ca87"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1798`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](EN-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<a id="helper-14ef9787c740ea3e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1819`.

**Result:** `InjectionValue.Unit`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<a id="helper-10fd624dfcfa2ea5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2030`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](EN-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<a id="helper-1a961101dc47b0c6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1544`.

**Result:** `InjectionValue.Unit`; `new InjectionValue(state.DressSpeed)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](EN-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a id="helper-1e01ecd282c95acb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1522`.

**Result:** `new InjectionValue(bridge.GetScriptName(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](EN-Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<a id="helper-1cc8aa1bae70065b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1578`.

**Result:** `new InjectionValue(bridge.GetSkillValue(Text(0), true, false))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](EN-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<a id="helper-122342286e4d804c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1247`.

**Result:** `new InjectionValue(CompactGrab(arguments))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](EN-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a id="helper-1da3669ea6f4da62"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1488`.

**Result:** `new InjectionValue(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<a id="helper-17577a5a2b5bfda3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1956`.

**Result:** `new InjectionValue(httpHeader)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<a id="helper-1b6cddb396f31ce2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1504`.

**Result:** `new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](EN-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<a id="helper-1cbb65a27becb975"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1599`.

**Result:** `new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](EN-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<a id="helper-14f65942d7eb6682"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1296`.

**Result:** `new InjectionValue(bridge.LastAttack)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](EN-Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-1d551c3e6f81d380"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1683`.

**Result:** `new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`](EN-Runtime-Helpers-1#helper-199391bf84b8bf39): `MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "movexy":

                    return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

<a id="helper-1e4971317e7327c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1703`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](EN-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<a id="helper-1da96ec3e607319a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1860`.

**Result:** `new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](EN-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-1f983c64867d67ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1821`.

**Result:** `InjectionValue.Unit`.

**Conditions:** `x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<a id="helper-14d3025f2415c2b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1989`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](EN-Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a id="helper-1432cb2754bd1f7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1990`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](EN-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a id="helper-178059224763d02d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1334`.

**Result:** `new InjectionValue(state.MoveThroughCorner)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a id="helper-1114d0aca126fde8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](EN-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-17111d5c209122e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](EN-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-1387a61308ce822c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3019`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](EN-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<a id="helper-1d212f3bf5c64e7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3029`.

**Conditions:** `arguments.Length > 1`.

**Calls:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<a id="helper-1eba0520ab4ebf71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3053`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](EN-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<a id="helper-1a75130fcbd459ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3081`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<a id="helper-1cab56e6adce20d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3054`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a id="helper-19d7a64d56d60a30"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3074`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](EN-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<a id="helper-13f003c9fc271734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3062`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a id="helper-10f9deb95a1e9e5b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`

Checks the conditions below and returns the displayed result.

**Parameters:** `type`, `notoriety`, `distance`, `nearest`, `maxZ`, `color`, `includeSelf`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4974`.

`private int FindFilteredMobileSerial(int type, InjectionValue notoriety, int distance, bool nearest,

            int maxZ, int color, bool includeSelf)`

**Result:** `int`.

**Result:** `mobiles.FirstOrDefault()`.

**Calls:** `FilterMobiles`, `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`, `mobiles.OrderBy`, `mobiles.FirstOrDefault`.

**Conditions:** `nearest`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](EN-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](EN-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int FindFilteredMobileSerial(int type, InjectionValue notoriety, int distance, bool nearest,

            int maxZ, int color, bool includeSelf)

        {

            IEnumerable<int> mobiles = FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf);

            if (nearest)

                mobiles = mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);

            return mobiles.FirstOrDefault();

        }
```

<a id="helper-149313f30e67ae7e"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListPosName`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3284`.

`public string GListPosName(int index)`

**Result:** `string`.

**Result:** `index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<a id="helper-1ec5610288d63166"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5492`.

`public int GetFoundedTextTimer()`

**Result:** `int`.

**Result:** `selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0`.

**Calls:** `JournalEntryTime`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](EN-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(selectedJournalEntry.Timestamp)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

<a id="helper-152c28cc9470f65f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Returns the value of the expression below.

**Parameters:** `x`, `y`, `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6202`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)`

**Result:** `InjectionValue`.

**Result:** `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.

**Calls:** `GetStaticTileAt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](EN-Runtime-Helpers-4#helper-46d993294172dfa2): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](EN-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a id="helper-1f5633265a73bcf9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4369`.

`public int Grab()`

**Result:** `int`.

**Result:** `bridge.RequestInteractiveGrabTarget()`.

**Calls:** `bridge.RequestInteractiveGrabTarget`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](EN-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a id="helper-11ddd0f7e4a8abc0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Returns the value of the expression below.

**Parameters:** `idText`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3767`.

`public int Hidden(string idText)`

**Result:** `int`.

**Result:** `Hidden(GetObject(idText))`.

**Calls:** `Hidden`, `GetObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](EN-Runtime-Helpers-F#helper-fb1ebcc94971dab1): `Hidden(GetObject(idText))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(idText)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```

<a id="helper-1f4b2be49b03433e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hide`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3184`.

`public void Hide()`

**Result:** `void`.

**Calls:** `bridge.RequestInteractiveHideTarget`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](EN-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```

<a id="helper-1e0b78a06ab57ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hide`

Performs the displayed calls and state updates.

**Parameters:** `serial`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3191`.

`public void Hide(InjectionValue serial)`

**Result:** `void`.

**Calls:** `bridge.ClientHide`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](EN-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(NumberConversions.ToInt(serial))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(NumberConversions.ToInt(serial));

        }
```

<a id="helper-19f8a4eace7437b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Int2Hex`

Returns the value of the expression below.

**Parameters:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3787`.

`public string Int2Hex(InjectionValue value)`

**Result:** `string`.

**Result:** `NumberConversions.ToHex(NumberConversions.ToInt(value))`.

**Calls:** `NumberConversions.ToHex`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(NumberConversions.ToInt(value))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```

<a id="helper-1c54dea33128cbd9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsNpc`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3643`.

`public int IsNpc(int id)`

**Result:** `int`.

**Result:** `bridge.IsNpc(id)`.

**Calls:** `bridge.IsNpc`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](EN-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a id="helper-174e3f1711c255a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsWaterTile`

Returns the value of the expression below.

**Parameters:** `x`, `y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3307`.

`public int IsWaterTile(InjectionValue x, InjectionValue y)`

**Result:** `int`.

**Result:** `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.

**Calls:** `bridge.IsWaterTile`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](EN-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<a id="helper-14f838d465e5408e"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalSerial`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5411`.

`public string JournalSerial(int index)`

**Result:** `string`.

**Result:** `bridge.JournalSerial(index)`.

**Calls:** `bridge.JournalSerial`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](EN-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<a id="helper-15518b60f8a79430"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTargetY`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3796`.

`public int LastTargetY()`

**Result:** `int`.

**Result:** `bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget)`.

**Calls:** `bridge.GetY`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<a id="helper-154b50b709d95991"></a>
## `InjectionScript.Runtime.InjectionApiUO.Move`

Checks the conditions below and returns the displayed result.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3529`.

`public int Move()`

**Result:** `int`.

**Result:** `result`.

**Calls:** `bridge.Move`, `Timer`.

**Conditions:** `result != 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](EN-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](EN-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<a id="helper-16d312481b015d81"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3930`.

`public void OpenContainer(InjectionValue id)`

**Result:** `void`.

**Calls:** `bridge.OpenContainer`, `GetObject`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenContainer`](EN-Runtime-Helpers-8#helper-84a5017954c13902): `bridge.OpenContainer(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```

<a id="helper-1c25310a89145870"></a>
## `InjectionScript.Runtime.InjectionApiUO.PMove`

Performs the displayed calls and state updates.

**Parameters:** `x`, `y`, `z`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3505`.

`public void PMove(int x, int y, int z)`

**Result:** `void`.

**Calls:** `PMove`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](EN-Runtime-Helpers-B#helper-b8fb8f0fb20060e6): `PMove(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PMove(int x, int y, int z) => PMove(x, y);
```

<a id="helper-13660913ea1708f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`

Performs the displayed calls and state updates.

**Parameters:** `id`, `timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3929`.

`public void ReceiveObjectName(InjectionValue id, InjectionValue timeout)`

**Result:** `void`.

**Calls:** `bridge.ReceiveObjectName`, `GetObject`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](EN-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```

<a id="helper-1127a889e367028d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`

These functions register the API. They do not run again for every command call.

**Parameters:** `getter`, `names`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:981`.

`void AddInteger(Func<int> getter, params string[] names)`

**Result:** `void`.

**Calls:** `metadata.NativeSubrutineExists`, `metadata.Add`, `metadata.IntrinsicVariableExists`, `metadata.AddIntrinsicVariable`.

**Conditions:** `!metadata.NativeSubrutineExists(name, 0)`; `!metadata.IntrinsicVariableExists(name)`.

**Calls:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](EN-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 0)`.
- [`InjectionScript.Runtime.Metadata.Add`](EN-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, getter))`.
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](EN-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(name)`.
- [`InjectionScript.Runtime.Metadata.AddIntrinsicVariable`](EN-Runtime-Helpers-9#helper-92036741a6b85707): `metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
void AddInteger(Func<int> getter, params string[] names)

            {

                foreach (string shortName in names)

                {

                    string name = "UO." + shortName;

                    if (!metadata.NativeSubrutineExists(name, 0))

                        metadata.Add(new NativeSubrutineDefinition(name, getter));

                    if (!metadata.IntrinsicVariableExists(name))

                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));

                }

            }
```

<a id="helper-1b7ec99ebaac6a6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksTarget`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3366`.

`public int TicksTarget()`

**Result:** `int`.

**Result:** `ticksTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<a id="helper-1fe1ff4b641f859e"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Returns the value of the expression below.

**Parameters:** `abilityName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5886`.

`public int UseAbility(string abilityName)`

**Result:** `int`.

**Result:** `abilityId > 0 ? bridge.UseAbility(abilityId) : 0`.

**Calls:** `bridge.ResolveAbility`, `bridge.UseAbility`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](EN-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](EN-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<a id="helper-1dd638591e5553ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Performs the displayed calls and state updates.

**Parameters:** `prompt`, `choice`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3259`.

`public void WaitMenu(string prompt, string choice)`

**Result:** `void`.

**Calls:** `bridge.WaitMenu`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```

<a id="helper-1d8ff5e268bceb82"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Returns the value of the expression below.

**Parameters:** `delay`, `menuCount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3310`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount)`

**Result:** `int`.

**Result:** `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

**Calls:** `WaitingForMenu`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a id="helper-16bd62baa91c74d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Returns the value of the expression below.

**Parameters:** `delay`, `menuCount`, `blockMenu`, `menuName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3312`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName)`

**Result:** `int`.

**Result:** `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

**Calls:** `WaitingForMenu`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](EN-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```

<a id="helper-15de8bcbcf0cc470"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Result:** `bridge.Dexterity`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](EN-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-121f7cf3eb269d76"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1058`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

<a id="helper-12c2c25ce65e439f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1024`.

**Result:** `bridge.GetHP(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](EN-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

<a id="helper-1e33f9c4cfea6f7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStam]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Result:** `bridge.Stamina`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](EN-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-17490af25722c9a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Result:** `serial`.

**Result:** `bridge.GetLocked(serial)`.

**Calls:** `bridge.GetLocked`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](EN-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-18776c6d5ec0923c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1062`.

`serial`

**Result:** `serial`.

**Result:** `bridge.Poisoned(serial)`.

**Calls:** `bridge.Poisoned`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](EN-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-1fb103c9689c01b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Result:** `getter(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-13abd4598139e0b2"></a>
## `InjectionScript.Runtime.Metadata.TryGetNativeSubrutine`

Returns the value of the expression below.

**Parameters:** `name`, `arguments`, `definition`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:20`.

`public bool TryGetNativeSubrutine(string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition)`

**Result:** `bool`.

**Result:** `nativeSubrutines.TryGet(name,arguments,out definition)`.

**Calls:** `nativeSubrutines.TryGet`.

**Calls:**
- [`InjectionScript.Runtime.NativeSubrutineMetadata.TryGet`](EN-Runtime-Helpers-7#helper-7bf19327e53cb5e6): `nativeSubrutines.TryGet(name,arguments,out definition)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool TryGetNativeSubrutine(string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition) => nativeSubrutines.TryGet(name,arguments,out definition);
```

<a id="helper-174f8bcec7d1d0b2"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Add`

Performs the displayed calls and state updates.

**Parameters:** `subrutineDef`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:24`.

`public void Add(NativeSubrutineDefinition subrutineDef)`

**Result:** `void`.

**Calls:** `subrutines.Add`, `subrutineDef.GetSignature`, `byName.TryGetValue`, `byName.Add`, `arities.TryGetValue`, `arities.Add`, `overloads.Add`.

**Conditions:** `!byName.TryGetValue(subrutineDef.Name, out var arities)`; `!arities.TryGetValue(subrutineDef.ArgumentCount, out var overloads)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Add(NativeSubrutineDefinition subrutineDef)
        {
            subrutines.Add(subrutineDef.GetSignature(), subrutineDef);
            if (!byName.TryGetValue(subrutineDef.Name, out var arities))
                byName.Add(subrutineDef.Name, arities = new Dictionary<int, List<NativeSubrutineDefinition>>());
            if (!arities.TryGetValue(subrutineDef.ArgumentCount, out var overloads))
                arities.Add(subrutineDef.ArgumentCount, overloads = new List<NativeSubrutineDefinition>());
            overloads.Add(subrutineDef);
        }
```

<a id="helper-13a639ed21dbbdd3"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.TryGet`

Returns the value of the expression below.

**Parameters:** `name`, `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:80`.

`public bool TryGet(string name, out T value)`

**Result:** `bool`.

**Result:** `items.TryGetValue(name, out value)`.

**Calls:** `items.TryGetValue`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out T value)

        {

            lock (itemsLock)

            {

                return items.TryGetValue(name, out value);

            }

        }
```
