[Українська](Runtime-Helpers-E) · [Русский](RU-Runtime-Helpers-E) · [English](EN-Runtime-Helpers-E) · [Deutsch](DE-Runtime-Helpers-E) · [Français](FR-Runtime-Helpers-E) · [Italiano](IT-Runtime-Helpers-E) · [Español](ES-Runtime-Helpers-E) · [繁體中文](ZH-TW-Runtime-Helpers-E) · [日本語](JA-Runtime-Helpers-E) · [한국어](KO-Runtime-Helpers-E)

# Helper functions E

Internal implementation code; this is not a standalone script.

<a id="helper-e5f495f2b91baaff"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadState`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:365`.

`private int ReadState(string name)`

**Result:** `int`.

**Calls:**

- `Convert.ToInt32`
- `native`
- `name.ToLowerInvariant`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ReadState(string name) => Convert.ToInt32(native(name.ToLowerInvariant() switch
    {
        "death" => "Dead", "changehitpoints" => "GetHP", "changemana" => "Mana", "changestamina" => "Stamina",
        _ => throw new ArgumentException("Unsupported state event: " + name)
    }, []));
```


<a id="helper-e55b7fda02573619"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.Verify`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:204`.

`private void Verify()`

**Result:** `void`.

**Conditions:**

- `disposed`

**Calls:**

- `nameof`
- [`CSharpExecutionScope.VerifyActive`](EN-Runtime-Helpers-6#helper-649858299f5d1016)
- `cancellation.ThrowIfCancellationRequested`
- `Callbacks.Verify`
- `checkpoint`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void Verify()
    {
        if (disposed) throw new ObjectDisposedException(nameof(CSharpScriptGlobals));
        CSharpExecutionScope.VerifyActive(); cancellation.ThrowIfCancellationRequested();
        Callbacks.Verify(); checkpoint(); Callbacks.Verify();
        cancellation.ThrowIfCancellationRequested(); CSharpExecutionScope.VerifyActive();
    }
```


<a id="helper-ec566364e3fede18"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1713`.

`public void CloseHandle()`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.Exit`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => Invoke(() =>
        {
            if (_world.SessionControl == null)
                Client.Game?.Exit();
            else if (_world.UoAssist.DetachedView is { Id: { } id } view)
                view.Close(id);
        });
```


<a id="helper-eb0d0dbf66ecd61d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`

Performs the displayed calls and state updates.

**Parameters:** `int graphic, int serial, int amount, int hue, int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2658`.

`public int CreateFakeItem(int graphic, int serial, int amount, int hue, int x, int y)`

**Result:** `int`.

**Conditions:**

- `_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue`
- `serial != 0`
- `!SerialHelper.IsItem(requestedSerial)`
- `_nextBadNewbieFakeItemSerial < 0x7F000000`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SerialHelper.IsItem`](EN-Runtime-Helpers-E#helper-e74b2c6236acd8dc)
- `_world.Get`
- `_world.GetOrCreateItem`
- [`SerialHelper.IsValid`](EN-Runtime-Helpers-2#helper-283df44d6e62c317)
- `_world.RemoveItemFromContainer`
- `item.CheckGraphicChange`
- `Math.Clamp`
- `item.FixHue`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CreateFakeItem(int graphic, int serial, int amount, int hue, int x, int y) => Invoke(() =>

        {

            if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue)

                return 0;



            uint requestedSerial = unchecked((uint)serial);

            uint fakeSerial;

            if (serial != 0)

            {

                if (!SerialHelper.IsItem(requestedSerial))

                    return 0;

                fakeSerial = requestedSerial;

            }

            else

            {

                do

                {

                    if (_nextBadNewbieFakeItemSerial < 0x7F000000)

                        _nextBadNewbieFakeItemSerial = 0x7FFEFFFF;

                    fakeSerial = _nextBadNewbieFakeItemSerial--;

                }

                while (_world.Get(fakeSerial) != null);

            }



            Item item = _world.GetOrCreateItem(fakeSerial);

            if (item == null)

                return 0;



            if (SerialHelper.IsValid(item.Container))

                _world.RemoveItemFromContainer(item);



            item.Container = 0xFFFF_FFFF;

            item.Graphic = (ushort)graphic;

            item.CheckGraphicChange();

            item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue);

            item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue));

            item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue);

            item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue);

            item.Z = _world.Player.Z;

            item.Layer = Layer.Invalid;

            item.AllowedToDraw = true;

            item.IsDamageable = false;

            item.IsMulti = false;



            return unchecked((int)fakeSerial);

        });
```


<a id="helper-e183783d59183dc5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:196`.

`public int EnergyResistance`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int EnergyResistance => Invoke(() => CurrentPlayer?.EnergyResistance ?? 0);
```


<a id="helper-ed35e022d34774c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2646`.

`public int FindFullQuantity()`

**Result:** `int`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindFullQuantity() => _findFullQuantity;
```


<a id="helper-eb9172be848e2db4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:631`.

`public int Flying(int id)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```


<a id="helper-ed45f403e8e17b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:198`.

`public int Followers`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Followers => Invoke(() => CurrentPlayer?.Followers ?? 0);
```


<a id="helper-e9ab1447f350d576"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:725`.

`public string[] GetLastMenuItems()`

**Result:** `string[]`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`
- `.GetBadNewbieItems`
- `Array.Empty<string>`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetBadNewbieItems() ?? Array.Empty<string>());
```


<a id="helper-e858867fe568fe87"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`

Performs the displayed calls and state updates.

**Parameters:** `int objectId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2846`.

`public int GetPrice(int objectId)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```


<a id="helper-ee188dc314ab1eb5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`

Performs the displayed calls and state updates.

**Parameters:** `int group, int tileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4102`.

`public long GetTileFlags(int group, int tileId)`

**Result:** `long`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandCount)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.GetLand(tileId).Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticCount)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.GetStatic(tileId).Flags);
            return 0L;
        });
```


<a id="helper-e77a925469838189"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`

Performs the displayed calls and state updates.

**Parameters:** `int firstId, int secondId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3336`.

`public int GumpExists(int firstId, int secondId)`

**Result:** `int`.

**Conditions:**

- `secondId != -1`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `gumps.Any`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(int firstId, int secondId) => Invoke(() =>

        {

            List<Gump> gumps = ServerGumpsUnsafe();

            if (secondId != -1)

            {

                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;

            }

            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)

                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;

        });
```


<a id="helper-e67ac025750db13c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InvokeStepCallback`

Performs the displayed calls and state updates.

**Parameters:** `string callbackName, int x, int y, int z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1864`.

`public int InvokeStepCallback(string callbackName, int x, int y, int z)`

**Result:** `int`.

**Conditions:**

- `string.IsNullOrWhiteSpace(callbackName)`

**Calls:**

- `string.IsNullOrWhiteSpace`
- `(_csharpGlobals ?? throw new InvalidOperationException("Register movement callbacks in the current C# script context."))

                .InvokeStepCallback`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InvokeStepCallback(string callbackName, int x, int y, int z)

        {

            if (string.IsNullOrWhiteSpace(callbackName))

                return 1;

            return (_csharpGlobals ?? throw new InvalidOperationException("Register movement callbacks in the current C# script context."))

                .InvokeStepCallback(callbackName, x, y, z);

        }
```


<a id="helper-e2579705171399fd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:275`.

`public int IsFemale(int id)`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```


<a id="helper-eff247e972bae18d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:286`.

`public int IsTrade()`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindTrade`](EN-Runtime-Helpers-B#helper-bb9b4edebd52ec71)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsTrade() => Invoke(() => FindTrade(0) != null ? 1 : 0);
```


<a id="helper-e228572b9238c4f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2348`.

`public int JournalFont(int index)`

**Result:** `int`.

**Calls:**

- [`GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int JournalFont(int index) => GetJournalEntry(index)?.Font ?? 0;
```


<a id="helper-ee3bc2e231659a50"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1676`.

`public void LClick(int x, int y)`

**Result:** `void`.

**Calls:**

- [`WarpMouse`](EN-Runtime-Helpers-0#helper-0e0bf4a306794619)
- [`MouseButton`](EN-Runtime-Helpers-1#helper-1914c007988b35a2)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => RunWindowAction(new(DetachedRendererAction.LeftClick, x, y), () =>
        {
            WarpMouse(x, y);
            MouseButton(0x0002, 0x0004);
        });
```


<a id="helper-e85e223d751ec801"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:197`.

`public int Luck`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Luck => Invoke(() => CurrentPlayer?.Luck ?? 0);
```


<a id="helper-e34580175037abcd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Performs the displayed calls and state updates.

**Parameters:** `Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4377`.

`private bool MatchesFindIdentity(Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes)`

**Result:** `bool`.

**Calls:**

- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private bool MatchesFindIdentity(Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes)

        {

            return gameObject != null

                && !gameObject.IsDestroyed

                && !State.IgnoredSerials.Contains(unchecked((int)gameObject.Serial))

                && !ignoredTypes.Matches(gameObject.Graphic, gameObject.Hue)

                && (type < 0 || type == 0xFFFF || gameObject.Graphic == (ushort)type)

                && (color < 0 || color == 0xFFFF || gameObject.Hue == (ushort)color);

        }
```


<a id="helper-e1e5a090ee2ceb80"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyInvite`

Performs the displayed calls and state updates.

**Parameters:** `int serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1880`.

`public void PartyInvite(int serial)`

**Result:** `void`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.QueueTarget`
- [`GameActions.RequestPartyInviteByTarget`](EN-Runtime-Helpers-3#helper-35dcfb73b56513e6)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PartyInvite(int serial) => Invoke(() =>

        {

            _manager.QueueTarget((uint)serial);

            GameActions.RequestPartyInviteByTarget();

        });
```


<a id="helper-ec77b11e3257b27d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1886`.

`public void PartyLeave()`

**Result:** `void`.

**Conditions:**

- `_world.Player != null`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestPartyQuit`](EN-Runtime-Helpers-B#helper-b1a1ec0ca009b518)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PartyLeave() => Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); });
```


<a id="helper-e7392d5628e42c16"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1877`.

`public int[] PartyMembersList()`

**Result:** `int[]`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray`
- `_world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select`
- `_world.Party.Members

            .Where`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] PartyMembersList() => Invoke(() => _world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray());
```


<a id="helper-eb45b6d1694177c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:359`.

`public void PauseResumeScript(int index)`

**Result:** `void`.

**Calls:**

- `_manager.PauseResumeScript`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PauseResumeScript(int index) => _manager.PauseResumeScript(index);
```


<a id="helper-e59b2390859af562"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`

Performs the displayed calls and state updates.

**Parameters:** `direction`, `running`, `forcePacket`, `canWait`, `origin`, `deadline`, `allowFrozenProbe`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3647`.

`private QueuedStep QueueStep(int direction, bool running, bool forcePacket, bool canWait = false,
            ScriptStepOrigin? origin = null, long deadline = 0, bool allowFrozenProbe = false)`

**Result:** `(int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker)`.

**Conditions:**

- `player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7`
- `walker.StepsCount >= Constants.MAX_STEP_COUNT`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.StopFollowing`
- `walker.GetConfirmGeneration`
- `walker.GetDenyGeneration`
- `player.Walk`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private QueuedStep QueueStep(int direction, bool running, bool forcePacket, bool canWait = false,
            ScriptStepOrigin? origin = null, long deadline = 0, bool allowFrozenProbe = false) => Invoke(() =>
        {
            PlayerMobile player = CurrentPlayer;
            if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7)
                return new QueuedStep(STEP_QUEUE_GENERAL_ERROR);

            if (origin.HasValue && (Environment.TickCount64 >= deadline || !CanWaitForScriptStep(player)
                || origin.Value != ReadScriptStepOrigin(player)
                || player.Stamina < State.MoveCheckStamina))
                return new QueuedStep(STEP_QUEUE_GENERAL_ERROR);

            _manager.StopFollowing();

            WalkerManager walker = player.Walker;
            if (allowFrozenProbe && !player.CanProbeFrozenMovement)
                return new QueuedStep(STEP_QUEUE_OVERFLOW, FrozenProbePending: true);
            if (walker.StepsCount >= Constants.MAX_STEP_COUNT)
                return new QueuedStep(STEP_QUEUE_OVERFLOW);
            if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks
                || !allowFrozenProbe && Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed)
                return new QueuedStep(STEP_QUEUE_GENERAL_ERROR);

            using var movement = player.Pathfinder.BindScriptMovement(State);
            int beforeSteps = walker.StepsCount;
            byte requestSequence = walker.WalkSequence;
            int confirmGeneration = walker.GetConfirmGeneration(requestSequence);
            int denyGeneration = walker.GetDenyGeneration(requestSequence);

            if (!SelectScriptStep(player, direction, out Direction chosen, out bool searchPending))
            {
                ScriptStepOrigin? blocked = canWait && CanWaitForScriptStep(player) ? ReadScriptStepOrigin(player) : null;
                return new QueuedStep(STEP_QUEUE_CLIENT_BLOCKED, Origin: blocked, SearchPending: searchPending);
            }

            bool walked = allowFrozenProbe ? player.WalkWithFrozenProbe(chosen, running, forcePacket)
                : player.Walk(chosen, running, forcePacket);
            if (!walked)
                return new QueuedStep(STEP_QUEUE_CLIENT_BLOCKED);

            ObserveScriptStep(player);
            if (walker.StepsCount <= beforeSteps)
                return new QueuedStep(STEP_QUEUE_TURN_ONLY);

            return new QueuedStep(walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker);
        });
```


<a id="helper-e9d0cde1421da7f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1692`.

`public void RDblClick(int x, int y)`

**Result:** `void`.

**Calls:**

- [`WarpMouse`](EN-Runtime-Helpers-0#helper-0e0bf4a306794619)
- [`MouseButton`](EN-Runtime-Helpers-1#helper-1914c007988b35a2)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => RunWindowAction(new(DetachedRendererAction.RightDoubleClick, x, y), () =>
        {
            WarpMouse(x, y);
            MouseButton(0x0008, 0x0010);
            MouseButton(0x0008, 0x0010);
        });
```


<a id="helper-e73dfb2513a1160a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`

Performs the displayed calls and state updates.

**Parameters:** `int gumpId, string identifier, int key, string state`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3374`.

`public void SetGumpValue(int gumpId, string identifier, int key, string state)`

**Result:** `void`.

**Conditions:**

- `TrySetGumpValue(gumpId, identifier, key, state) == 0`

**Calls:**

- [`TrySetGumpValue`](EN-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8)
- [`Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetGumpValue(int gumpId, string identifier, int key, string state)

        {

            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)

                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");

        }
```


<a id="helper-ed1b5b511a5836cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`

Performs the displayed calls and state updates.

**Parameters:** `string name, int state`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2481`.

`public void SetSkillLockState(string name, int state)`

**Result:** `void`.

**Conditions:**

- `skill == null || state < 0 || state > 2`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindSkillUnsafe`](EN-Runtime-Helpers-A#helper-ab512bc96574676c)
- [`GameActions.ChangeSkillLockStatus`](EN-Runtime-Helpers-F#helper-f8840b96e0fb1e99)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetSkillLockState(string name, int state) => Invoke(() =>

        {

            Skill skill = FindSkillUnsafe(name);

            if (skill == null || state < 0 || state > 2) return;

            GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state);

            skill.Lock = (Lock)state;

        });
```


<a id="helper-eb1c328eaa78d880"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:185`.

`public int Stamina`

**Result:** `int`.

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Stamina => Invoke(() => CurrentPlayer?.Stamina ?? 0);
```


<a id="helper-eda7eea71c434f7f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`

An explicit script response to a server target does not open GUI harmful/beneficial criminal-action confirmation. Server rules and active-cursor validation still apply; manual GUI targeting retains its confirmations.

**Parameters:** `No parameters.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:838`.

`public int TargetLast()`

**Result:** `int`.

**Conditions:**

- `!target.IsTargeting`
- `last.IsEntity`
- `last.IsStatic || last.IsLand`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `target.Target`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int TargetLast() => Invoke(() =>

        {

            TargetManager target = _world.TargetManager;

            LastTargetInfo last = target.LastTargetInfo;

            if (!target.IsTargeting)

                return 0;



            if (last.IsEntity)

            {

                target.Target(last.Serial);

                return 1;

            }



            if (last.IsStatic || last.IsLand)

            {

                target.Target(last.Graphic, last.X, last.Y, last.Z);

                return 1;

            }



            return 0;

        });
```


<a id="helper-e2529023bf9add7e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnequipExpected`

Performs the displayed calls and state updates.

**Parameters:** `int layer, int? expectedSerial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2402`.

`private int UnequipExpected(int layer, int? expectedSerial)`

**Result:** `int`.

**Conditions:**

- `!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)`
- `expectedSerial.HasValue`
- `expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial`
- `layer <= (int)Layer.Invalid || layer > (int)Layer.Bank`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ReferenceEquals`
- `_world.Items.Get`
- `_world.Player.FindItemByLayer`
- [`TryMoveItemRequest`](EN-Runtime-Helpers-6#helper-6b38f21c5f61455d)
- [`Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int UnequipExpected(int layer, int? expectedSerial)

        {

            bool moved = Invoke(() =>

            {

                if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false;

                if (expectedSerial.HasValue)

                {

                    Item expected = _world.Items.Get((uint)expectedSerial.Value);

                    if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false;

                    layer = (int)expected.Layer;

                }

                if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false;

                Item item = _world.Player.FindItemByLayer((Layer)layer);

                Item backpack = _world.Player.FindItemByLayer(Layer.Backpack);

                if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed

                    || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false;

                if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false;

                if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial;

                if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial;

                return true;

            });

            if (moved && State.GrabDelay > 0) Wait(State.GrabDelay);

            return moved ? 1 : 0;

        }
```


<a id="helper-e56382f78bba2379"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`

Performs the displayed calls and state updates.

**Parameters:** `int mode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2435`.

`public void WarMode(int mode)`

**Result:** `void`.

**Conditions:**

- `_world.Player != null && _world.Player.InWarMode != (mode != 0)`

**Calls:**

- [`Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.ToggleWarMode`](EN-Runtime-Helpers-8#helper-8ecb763de5c4133f)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WarMode(int mode) => Invoke(() =>

        {

            if (_world.Player != null && _world.Player.InWarMode != (mode != 0))

            {

                GameActions.ToggleWarMode(_world.Player);

            }

        });
```


<a id="helper-ef1cca823c0c7569"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.StopScript`

Performs the displayed calls and state updates.

**Parameters:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3249`.

`internal void StopScript(int index)`

**Result:** `void`.

**Conditions:**

- `script != null`

**Calls:**

- [`ElementAt`](EN-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](EN-Runtime-Helpers-5#helper-5a80738326fc1656)
- `script.TryStop`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void StopScript(int index)

        {

            BadNewbieRunningScript script = ElementAt(RunningScripts(), index);

            if (script != null)

            {

                script.TryStop();

            }

        }
```


<a id="helper-e74b2c6236acd8dc"></a>
## `ClassicUO.Game.SerialHelper.IsItem`

Performs the displayed calls and state updates.

**Parameters:** `uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:22`.

`public static bool IsItem(uint serial)`

**Result:** `bool`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsItem(uint serial)
        {
            return serial >= 0x40000000 && serial < 0x80000000;
        }
```


<a id="helper-e126081b55dfc6ea"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.SetBadNewbieMapFigure`

Performs the displayed calls and state updates.

**Parameters:** `int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:73`.

`internal static int SetBadNewbieMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Result:** `int`.

**Conditions:**

- `figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1`

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal static int SetBadNewbieMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

        {

            if (figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1)

                return 0;



            _badnewbieMapFigures[figureId] = new BadNewbieMapFigure

            {

                Id = figureId,

                Kind = kind,

                Coord = coord,

                X1 = x1,

                Y1 = y1,

                X2 = x2,

                Y2 = y2,

                BrushColor = brushColor,

                BrushStyle = brushStyle,

                Color = color,

                WorldNum = worldNum,

                Text = text ?? string.Empty

            };

            return 1;

        }
```


<a id="helper-e3d42fa0d293483a"></a>
## `ClassicUO.Game.World.RemoveItemFromContainer`

Performs the displayed calls and state updates.

**Parameters:** `uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/World.cs:713`.

`public void RemoveItemFromContainer(uint serial)`

**Result:** `void`.

**Conditions:**

- `it != null`

**Calls:**

- `Items.Get`
- [`RemoveItemFromContainer`](EN-Runtime-Helpers-3#helper-3eaa5219448f6758) ([2](EN-Runtime-Helpers-E#helper-e3d42fa0d293483a))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RemoveItemFromContainer(uint serial)

        {

            Item it = Items.Get(serial);



            if (it != null)

            {

                RemoveItemFromContainer(it);

            }

        }
```


<a id="helper-ef0b888b7853bffc"></a>
## `InjectionScript.Runtime.InjectionApiUO.CanChangeName`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3999`.

`public int CanChangeName(InjectionValue id)`

**Result:** `int`.

**Calls:**

- [`bridge.CanChangeName`](EN-Runtime-Helpers-4#helper-44335a6fff696da5)
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```


<a id="helper-e6466a2cd818449b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Performs the displayed calls and state updates.

**Parameters:** `string color, string msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5590`.

`public void CharPrint(string color, string msg)`

**Result:** `void`.

**Calls:**

- [`CharPrint`](EN-Runtime-Helpers-2#helper-23b284b581d4eff4) ([2](EN-Runtime-Helpers-4#helper-4166d51365284e2d) · [3](EN-Runtime-Helpers-C#helper-c6b2d2eeab816add) · [4](EN-Runtime-Helpers-E#helper-e6466a2cd818449b))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```


<a id="helper-e00f11bc787f52de"></a>
## `InjectionScript.Runtime.InjectionApiUO.CircleTrans`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4000`.

`public int CircleTrans()`

**Result:** `int`.

**Calls:**

- [`bridge.CircleTrans`](EN-Runtime-Helpers-5#helper-5f9c3819d88f5ee7) ([2](EN-Runtime-Helpers-F#helper-f82f7b8c0202ae8a))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```


<a id="helper-e8f71ea40db7e56e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertContainer`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue containerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6597`.

`private int ConvertContainer(InjectionValue containerId)`

**Result:** `int`.

**Calls:**

- [`ConvertContainer`](EN-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](EN-Runtime-Helpers-E#helper-e8f71ea40db7e56e))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ConvertContainer(InjectionValue containerId)

        {

            switch (containerId.Kind)

            {

                case InjectionValueKind.String:

                    return ConvertContainer(containerId.String);

                case InjectionValueKind.Integer:

                    // The public Ground() token is zero; bridge searches use 1.

                    // Keep the compact API's -1 inventory/default selector.

                    return containerId.Integer == 0 ? 1 : containerId.Integer;

                default:

                    throw new NativeSubrutineException(

                        $"A container must be an object name or serial ID, not {containerId.Kind}.");

            }

        }
```


<a id="helper-e0d32a58ab49360d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CountGround`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5468`.

`public int CountGround(InjectionValue type)`

**Result:** `int`.

**Calls:**

- [`CountGround`](EN-Runtime-Helpers-E#helper-e0d32a58ab49360d) ([2](EN-Runtime-Helpers-E#helper-e87bdd60496176ca))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```


<a id="helper-e87bdd60496176ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.CountGround`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type, InjectionValue color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5470`.

`public int CountGround(InjectionValue type, InjectionValue color)`

**Result:** `int`.

**Calls:**

- [`bridge.Count`](EN-Runtime-Helpers-B#helper-b5c773b691289aa8)
- [`ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4) ([2](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```


<a id="helper-e16b7932322fcc42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`

Checks the conditions below and returns the displayed result.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1224`.

`int[] ArrayArg(int index)`

**Result:** `int[]`.

**Result:** `Array.Empty<int>()`.

**Calls:** `Array.Empty<int>`, `arguments[index].Array.Select(NumberConversions.ToInt).ToArray`, `arguments[index].Array.Select`, [`Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4).

**Conditions:** `index >= arguments.Length`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
int[] ArrayArg(int index)

            {

                if (index >= arguments.Length) return Array.Empty<int>();

                return arguments[index].Kind == InjectionValueKind.Array

                    ? arguments[index].Array.Select(NumberConversions.ToInt).ToArray()

                    : new[] { Arg(index) };

            }
```

<a id="helper-ebbffb998462ea08"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1310`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-e93ee3951357252b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1319`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<a id="helper-e3eab5e7c1bde597"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1861`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](EN-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<a id="helper-edcc14212f74c013"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2117`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](EN-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](EN-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<a id="helper-e06e1aab57c89ed6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1691`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](EN-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-ecffddb947da13f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1375`.

**Result:** `new InjectionValue(bridge.IsOnline())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<a id="helper-eb80d9c1ba6cced9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1578`.

**Result:** `new InjectionValue(bridge.EnergyResistance)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](EN-Runtime-Helpers-E#helper-e183783d59183dc5): [`bridge.EnergyResistance`](EN-Runtime-Helpers-E#helper-e183783d59183dc5).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<a id="helper-ec71b0cf54547db2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1560`.

**Result:** `new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](EN-Runtime-Helpers-4#helper-43e7c07e39ca820d): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "findatcoord": return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));
```

<a id="helper-e2e42de373948061"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1620`.

**Result:** `new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "foundedparamid":

                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

<a id="helper-e39f6889d8a752f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1393`.

**Result:** `new InjectionValue(bridge.GetAutoBuyDelay())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](EN-Runtime-Helpers-2#helper-2218d689dd4a99fb): `bridge.GetAutoBuyDelay()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getautobuydelay":

                    return new InjectionValue(bridge.GetAutoBuyDelay());
```

<a id="helper-efc928b1f1a7bcd8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1684`.

**Result:** `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](EN-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](EN-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<a id="helper-e6c24ae8d103f910"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1682`.

**Result:** `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](EN-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](EN-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<a id="helper-e929db72c8b3576f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1681`.

**Result:** `StringArray(bridge.GetGumpTextLines(Arg(0)))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](EN-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<a id="helper-e7fa1105e25b6d7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1939`.

**Result:** `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](EN-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](EN-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);
```

<a id="helper-e3a4bb53caaf97e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1651`.

**Result:** `new InjectionValue(bridge.GetNotoriety(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](EN-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a id="helper-e2ce8e4784b7520d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1513`.

**Result:** `new InjectionValue(bridge.GetPrice(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](EN-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<a id="helper-e84fb89f2c16a4fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1658`.

**Result:** `new InjectionValue(bridge.GetSkillLockState(Text(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](EN-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<a id="helper-e29857bed1c7116f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1941`.

`new []`

**Result:** `[]`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](EN-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<a id="helper-ea8e5b28b58951f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1569`.

**Result:** `new InjectionValue(bridge.Intelligence)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](EN-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](EN-Runtime-Helpers-0#helper-0a24187e0c144474).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<a id="helper-e5c948ce33aa8324"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1438`.

**Result:** `new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](EN-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<a id="helper-e5ca073e2ccb7f25"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1405`.

**Result:** `new InjectionValue(state.LosOptions)`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a id="helper-e28fdf8994b49265"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1608`.

**Result:** `new InjectionValue(bridge.GetLastObject())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lastobject": return new InjectionValue(bridge.GetLastObject());
```

<a id="helper-e2d002807cd83e19"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2127`.

**Result:** `new InjectionValue(GetFoundedTextIndex())`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](EN-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<a id="helper-e2e61172cd859014"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1637`.

**Result:** `new InjectionValue(bridge.GetMaxHP(bridge.Self))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](EN-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<a id="helper-ee0180e0a4ce62fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1607`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](EN-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-eca220c08b7a2a78"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1580`.

**Result:** `new InjectionValue(bridge.Followers)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](EN-Runtime-Helpers-E#helper-ed45f403e8e17b24): [`bridge.Followers`](EN-Runtime-Helpers-E#helper-ed45f403e8e17b24).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<a id="helper-e262adfdf2cca49b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1401`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](EN-Runtime-Helpers-3#helper-37b931df20630f69): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setautoselldelay":

                    state.AutoSellDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoSellDelay(state.AutoSellDelay);

                    return InjectionValue.Unit;
```

<a id="helper-e42d8462f81b4443"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1356`.

**Result:** `InjectionValue.Unit`.

**Conditions:** `arguments.Length > 1`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](EN-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](EN-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-e460f47bf939d01c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2045`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](EN-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<a id="helper-e26a29101106942c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1755`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-e4dd831d14b438d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2137`.

**Result:** `WaitJournalLine(arguments, true)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](EN-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<a id="helper-e61e45c2b595e6b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Performs the displayed calls and state updates.

**Parameters:** `string name, params InjectionValue[] arguments`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2962`.

`private InjectionValue ExecuteLegacyManualAlias(string name, params InjectionValue[] arguments)`

**Result:** `InjectionValue`.

**Conditions:**

- `recordNextLegacyAction && !replayingLegacyAction

                && !normalizedName.Equals("SetRec", StringComparison.OrdinalIgnoreCase)

                && !normalizedName.Equals("UseRec", StringComparison.OrdinalIgnoreCase)`
- `index >= arguments.Length`
- `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`
- `!state.LegacyLists.TryGetValue(key, out List<string> list)`

**Calls:**

- `(name ?? string.Empty).Trim`
- `normalizedName.Equals`
- [`SerializeRecordedLegacyAction`](EN-Runtime-Helpers-9#helper-966a1e1442ff8159)
- `arguments[index].ToString`
- [`TryGetObject`](EN-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](EN-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `state.LegacyLists.TryGetValue`
- `name.ToLowerInvariant`
- `LegacyList(name).Add`
- `LegacyList`
- `string.Join`
- `arguments.Select`
- `value.ToString`
- [`AddType`](EN-Runtime-Helpers-F#helper-f2ebe165524baff7)
- `state.IgnoreTypeLists.Add`
- `Text`
- [`ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4) ([2](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- `LegacyList("AddFindList").Clear`
- `LegacyList("AddFindList").RemoveAll`
- `value.Split('|')[0]

                        .Equals`
- `value.Split`
- `LegacyListEntryMatches`
- `state.IgnoreTypeLists.Remove`
- `Text(0).Trim`
- `MoveOff`
- `bridge.AddMenuHook`
- `arguments[0].ToString`
- `arguments[1].ToString`
- `bridge.ClearMenuHooks`
- `bridge.CloseSimpleGump`
- `Arg`
- `IgnoreReset`
- `state.IgnoreTypeLists.Clear`
- `Math.Max`
- `bridge.SetJournalLength`
- `bridge.CloseHandle`
- `bridge.Dismount`
- `MoveItem`
- `GetX`
- `GetY`
- `GetZ`
- `bridge.SetAutoBuyRule`
- `bridge.SetAutoSellRule`
- `SystemMessage`
- `bridge.GetShopList`
- `bridge.UseObject`
- `bridge.GetName`
- `bridge.GetGraphics`
- `bridge.GetColor`
- `bridge.GetX`
- `bridge.GetY`
- `bridge.GetZ`
- `bridge.RequestInteractiveObjectInfoTarget`
- `bridge.GetObjectInfoText`
- `bridge.ShowGumpInspector`
- `bridge.ShowGumpListInspector`
- `bridge.RequestInteractiveTileInfoTarget`
- `bridge.GetTileInfoText`
- `bridge.WaitTargetObject`
- `bridge.GetLastObject`
- `state.Objects.Set`
- `state.Objects.Remove`
- `bridge.EmoteAction`
- `ExecuteEmptyContainer`
- `bridge.SetSpeechFilter`
- `bridge.SetWeatherFilter`
- `bridge.GetMobiles().FirstOrDefault`
- `bridge.GetMobiles`
- `bridge.SelectGump`
- `bridge.RequestInteractiveHideTarget`
- `bridge.ClientHide`
- `bridge.Mount`
- `UseSkillAtTarget`
- `UseSkill`
- `bridge.SetLight`
- `bridge.LoadHotkeys`
- `bridge.SaveHotkeys`
- `bridge.CreateFakeItem`
- `bridge.MassMove`
- `ResolveTransferDestination`
- `bridge.MassPriceMove`
- `bridge.AllPrice`
- `bridge.GetFoundItems().Select`
- `bridge.GetFoundItems`
- `bridge.OpenDoor`
- `bridge.RenameMobile`
- `bridge.Resync`
- `bridge.ResetProfile`
- `Unequip`
- `GetProfile`
- `TryDeserializeRecordedLegacyAction`
- `ExecuteLegacyManualAlias`
- `bridge.SetSeason`
- `bridge.ShowJournal`
- `bridge.PlaySound`
- `bridge.Step`
- `bridge.Print`
- `bridge.SetGumpValue`
- `Say`
- `SetReceivingContainer`
- `WaitTargetObject`
- `CancelTarget`
- `UnsetReceivingContainer`

The source file contains the complete code; exact excerpts follow.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ExecuteLegacyManualAlias(string name, params InjectionValue[] arguments)
        {
            string normalizedName = (name ?? string.Empty).Trim();
            if (recordNextLegacyAction && !replayingLegacyAction
                && !normalizedName.Equals("SetRec", StringComparison.OrdinalIgnoreCase)
                && !normalizedName.Equals("UseRec", StringComparison.OrdinalIgnoreCase))
            {
                state.RecordedAction = SerializeRecordedLegacyAction(normalizedName, arguments);
// …
                if (index >= arguments.Length) return fallback;
                if (arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)) return serial;
                return NumberConversions.ToInt(arguments[index]);
// …
                if (!state.LegacyLists.TryGetValue(key, out List<string> list))
// …
                return list;
// …
                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();
// …
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
// …
                    if (arguments.Length == 0)
// …
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
// …
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));
                    return InjectionValue.False;
// …
                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);
// …
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
// …
                    if (arguments.Length > 0)
// …
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
// …
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
// …
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
// …
                case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
// …
                case "emptycontainer": return ExecuteEmptyContainer(arguments);
// …
                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);
// …
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }
```


<a id="helper-e2f033803e88ec43"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3037`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](EN-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dismount": bridge.Dismount(); break;
```

<a id="helper-e1e7ce7533942a32"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3104`.

**Result:** `ExecuteEmptyContainer(arguments)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](EN-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a id="helper-e816ec42616b9761"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3105`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](EN-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a id="helper-e215608e1efc0d2c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExpandMobileFilters`

Performs the displayed calls and state updates.

**Parameters:** `IEnumerable<string> filters`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3932`.

`private static IEnumerable<string> ExpandMobileFilters(IEnumerable<string> filters)`

**Result:** `IEnumerable<string>`.

**Conditions:**

- `values.Length == 0`

**Calls:**

- `Array.Empty<string>`
- `(filter ?? string.Empty).Split`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static IEnumerable<string> ExpandMobileFilters(IEnumerable<string> filters)

        {

            foreach (string filter in filters ?? Array.Empty<string>())

            {

                string[] values = (filter ?? string.Empty).Split(

                    new[] { ' ', '\t', ',', ';', '|', '+' },

                    StringSplitOptions.RemoveEmptyEntries);

                if (values.Length == 0)

                    yield return "all";

                else

                    foreach (string value in values)

                        yield return value;

            }

        }
```


<a id="helper-e6eaa8d95ceee015"></a>
## `InjectionScript.Runtime.InjectionApiUO.Flying`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3994`.

`public int Flying(InjectionValue id)`

**Result:** `int`.

**Calls:**

- [`bridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4)
- [`GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](EN-Runtime-Helpers-9#helper-93966f714d89546d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```


<a id="helper-e59ef452343e10c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.FunRunning`

Performs the displayed calls and state updates.

**Parameters:** `string subrutineName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6166`.

`public int FunRunning(string subrutineName)`

**Result:** `int`.

**Calls:**

- [`bridge.FunRunning`](EN-Runtime-Helpers-5#helper-5e623a5fe213fe14)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```


<a id="helper-ebc128cac63c03e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3811`.

`public int GetMaxHP()`

**Result:** `int`.

**Calls:**

- [`GetMaxHP`](EN-Runtime-Helpers-9#helper-9e920aba57bdf223) ([2](EN-Runtime-Helpers-B#helper-bcc512da59f1e98f) · [3](EN-Runtime-Helpers-E#helper-ebc128cac63c03e4))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```


<a id="helper-e8ae529f01cd0d22"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileLayer`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue group, InjectionValue tileId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6512`.

`public int GetTileLayer(InjectionValue group, InjectionValue tileId)`

**Result:** `int`.

**Calls:**

- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetTileDataProperties`](EN-Runtime-Helpers-D#helper-dd27d1460f41acd4)
- `Array.Empty<int>`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetTileLayer(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];

        }
```


<a id="helper-e5ba7598b36efea2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileXYM`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6431`.

`public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)`

**Result:** `InjectionValue`.

**Calls:**

- [`ToArray`](EN-Runtime-Helpers-C#helper-c195d1df47f93812)
- [`bridge.GetTileXYM`](EN-Runtime-Helpers-3#helper-3381bc5a5da7d9bf)
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `uoPath.ToString`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```


<a id="helper-ec5432aa9ed31e8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Performs the displayed calls and state updates.

**Parameters:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3781`.

`public int GetY(int id)`

**Result:** `int`.

**Calls:**

- [`bridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```


<a id="helper-e8282a0c2d91c7a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue gump`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3438`.

`public string InfoGumps(InjectionValue gump)`

**Result:** `string`.

**Calls:**

- [`InfoGump`](EN-Runtime-Helpers-A#helper-ad9dcd551330f98d) ([2](EN-Runtime-Helpers-B#helper-b0c886a7947b6eac))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string InfoGumps(InjectionValue gump)

        {

            return InfoGump(gump);

        }
```


<a id="helper-e487a1d4bacc6e0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsOnline`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3959`.

`public int IsOnline()`

**Result:** `int`.

**Calls:**

- [`bridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```


<a id="helper-ef32ac7f2a10870a"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`

Performs the displayed calls and state updates.

**Parameters:** `int timestamp, int now`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5755`.

`private static int JournalTimestampToAge(int timestamp, int now)`

**Result:** `int`.

**Conditions:**

- `timestamp <= 0`
- `timestamp >= now`

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static int JournalTimestampToAge(int timestamp, int now)

        {

            if (timestamp <= 0)

                return now;

            if (timestamp >= now)

                return 0;

            return now - timestamp;

        }
```


<a id="helper-e08ad21e0d20a63d"></a>
## `InjectionScript.Runtime.InjectionApiUO.KeyPress`

Performs the displayed calls and state updates.

**Parameters:** `int key, int count`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5529`.

`public void KeyPress(int key, int count)`

**Result:** `void`.

**Calls:**

- [`KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](EN-Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```


<a id="helper-ef038c5ed03de882"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4536`.

`public string LastTile()`

**Result:** `string`.

**Calls:**

- [`NormalizeLastTile`](EN-Runtime-Helpers-9#helper-9d362ea67928a55f)
- [`bridge.LastTile`](EN-Runtime-Helpers-6#helper-6b1024548571bd2e)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```


<a id="helper-ea8c1cf03da978bf"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOff`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3744`.

`public void MoveOff()`

**Result:** `void`.

**Calls:**

- [`bridge.EnableMove`](EN-Runtime-Helpers-4#helper-4522f6fec946a11c)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```


<a id="helper-e3833f35f4752c8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`

Performs the displayed calls and state updates.

**Parameters:** `string layer`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5993`.

`public InjectionValue ObjAtLayer(string layer)`

**Result:** `InjectionValue`.

**Conditions:**

- `id == 0`

**Calls:**

- [`bridge.ObjAtLayer`](EN-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd)
- [`ConvertLayer`](EN-Runtime-Helpers-6#helper-690790caec713dac) ([2](EN-Runtime-Helpers-F#helper-f2f5e82fcd56a770))
- `id.ToString`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue ObjAtLayer(string layer)

        {

            var id = bridge.ObjAtLayer(ConvertLayer(layer));

            if (id == 0)

                return InjectionValue.Zero;



            return new InjectionValue("0x" + id.ToString("X8"));

        }
```


<a id="helper-e3fd377b33eb7902"></a>
## `InjectionScript.Runtime.InjectionApiUO.ObjectChecked`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue name, Action<int> actionOnObject`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4036`.

`private void ObjectChecked(InjectionValue name, Action<int> actionOnObject)`

**Result:** `void`.

**Conditions:**

- `TryGetObject(name, out int id)`

**Calls:**

- [`TryGetObject`](EN-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](EN-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- `actionOnObject`
- [`SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void ObjectChecked(InjectionValue name, Action<int> actionOnObject)

        {

            if (TryGetObject(name, out int id))

                actionOnObject(id);

            else

                SystemMessage($"invalid object: {name}");

        }
```


<a id="helper-edca463230848e48"></a>
## `InjectionScript.Runtime.InjectionApiUO.RClick`

Performs the displayed calls and state updates.

**Parameters:** `int x, int y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5492`.

`public void RClick(int x, int y)`

**Result:** `void`.

**Calls:**

- [`bridge.RClick`](EN-Runtime-Helpers-3#helper-37aafedad230a938)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```


<a id="helper-e006074de6c0411e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue value, bool allowEmpty`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:62`.

`private static HashSet<int> ReadEquipmentGroup(InjectionValue value, bool allowEmpty)`

**Result:** `HashSet<int>`.

**Conditions:**

- `!allowEmpty && result.Count == 0`

**Calls:**

- `values.Select`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static HashSet<int> ReadEquipmentGroup(InjectionValue value, bool allowEmpty)
        {
            InjectionValue[] values = value.Kind == InjectionValueKind.Array ? value.Array : new[] { value };
            var result = new HashSet<int>(values.Select(ReadEquipmentType));
            if (!allowEmpty && result.Count == 0)
                throw new StatementFailedException("ClassMask: a required equipment group cannot be empty.");
            return result;
        }
```


<a id="helper-e86f1fa6133e71f5"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`

These functions register the API. They do not run again for every command call.

**Parameters:** `getter`, `names`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1084`.

`void AddState(Func<int, int> getter, params string[] names)`

**Result:** `void`.

**Calls:** [`AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d), `metadata.NativeSubrutineExists`, `metadata.Add`.

**Conditions:** `!metadata.NativeSubrutineExists(name, 1)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d): `AddInteger(() => getter(bridge.Self), names)`.
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](EN-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 1)`.
- [`InjectionScript.Runtime.Metadata.Add`](EN-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, (Func<InjectionValue, int>)(value => getter(GetObject(value)))))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
void AddState(Func<int, int> getter, params string[] names)

            {

                AddInteger(() => getter(bridge.Self), names);

                foreach (string shortName in names)

                {

                    string name = "UO." + shortName;

                    if (!metadata.NativeSubrutineExists(name, 1))

                        metadata.Add(new NativeSubrutineDefinition(name,

                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));

                }

            }
```

<a id="helper-eda4ddf232b295f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue value, bool allowGround = false`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4677`.

`private int ResolveTransferObject(InjectionValue value, bool allowGround = false)`

**Result:** `int`.

**Conditions:**

- `allowGround && value.Kind == InjectionValueKind.String

                && value.String.Equals("ground", StringComparison.OrdinalIgnoreCase)`
- `value.Kind == InjectionValueKind.String

                && value.String.Equals("my", StringComparison.OrdinalIgnoreCase)`
- `TryGetObject(value, out int serial) && serial >= 0`

**Calls:**

- `value.String.Equals`
- [`TryGetObject`](EN-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](EN-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int ResolveTransferObject(InjectionValue value, bool allowGround = false)

        {

            if (allowGround && value.Kind == InjectionValueKind.String

                && value.String.Equals("ground", StringComparison.OrdinalIgnoreCase)) return 0;

            if (value.Kind == InjectionValueKind.String

                && value.String.Equals("my", StringComparison.OrdinalIgnoreCase)) return bridge.Backpack;

            if (TryGetObject(value, out int serial) && serial >= 0) return serial;

            throw new NativeSubrutineException("Unknown transfer object: " + value);

        }
```


<a id="helper-e9ff9bad10c36020"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectClassCandidate`

Performs the displayed calls and state updates.

**Parameters:** `IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:139`.

`private int SelectClassCandidate(IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest)`

**Result:** `int`.

**Conditions:**

- `rules != null`
- `priority == rules.Length`
- `priority < bestPriority || priority == bestPriority && nearest
                    && (distance < bestDistance || distance == bestDistance && mobile < selected)`
- `!nearest && bestPriority == 0`

**Calls:**

- [`ReadWornTypes`](EN-Runtime-Helpers-9#helper-91c860f6d3ad7590)
- `rules[priority].Matches`
- [`bridge.GetDistance`](EN-Runtime-Helpers-4#helper-49a0c99032e6375c)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int SelectClassCandidate(IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest)
        {
            int selected = 0, bestPriority = int.MaxValue, bestDistance = int.MaxValue;
            foreach (int mobile in mobiles)
            {
                int priority = 0;
                if (rules != null)
                {
                    HashSet<int> worn = ReadWornTypes(mobile);
                    while (priority < rules.Length && !rules[priority].Matches(worn)) priority++;
                    if (priority == rules.Length) continue;
                }
                int distance = nearest ? bridge.GetDistance(mobile) : 0;
                if (priority < bestPriority || priority == bestPriority && nearest
                    && (distance < bestDistance || distance == bestDistance && mobile < selected))
                { selected = mobile; bestPriority = priority; bestDistance = distance; }
                // With stable enumeration order, the first highest-priority match wins.
                if (!nearest && bestPriority == 0) break;
            }
            return selected;
        }
```


<a id="helper-ec27a642e69c34a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Performs the displayed calls and state updates.

**Parameters:** `string triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3330`.

`public int SendGumpSelect(string triggerId)`

**Result:** `int`.

**Calls:**

- [`SendGumpSelect`](EN-Runtime-Helpers-0#helper-0a794b39fdce483e) ([2](EN-Runtime-Helpers-3#helper-31e45ff9f13dd58b) · [3](EN-Runtime-Helpers-8#helper-8f96978554de3410) · [4](EN-Runtime-Helpers-9#helper-9c12b0ec9806a1ed) · [5](EN-Runtime-Helpers-E#helper-ec27a642e69c34a0))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```


<a id="helper-e68190c3f3ad0b29"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Performs the displayed calls and state updates.

**Parameters:** `int index, string text`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5667`.

`public void SetJournalLine(int index, string text)`

**Result:** `void`.

**Calls:**

- [`bridge.SetJournalLine`](EN-Runtime-Helpers-5#helper-58d3c68d5de2b9af) ([2](EN-Runtime-Helpers-8#helper-8b45c5b28accf6aa))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```


<a id="helper-e3e25cb332a4d5d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeOpponent`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue windowIndex`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3515`.

`public string TradeOpponent(InjectionValue windowIndex)`

**Result:** `string`.

**Calls:**

- [`NumberConversions.ToHex`](EN-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`bridge.TradeOpponent`](EN-Runtime-Helpers-F#helper-fdd0547985e4bde3)
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```


<a id="helper-e9e9969b9c5d6118"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetArm`

Performs the displayed calls and state updates.

**Parameters:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5841`.

`public void UnsetArm(string name)`

**Result:** `void`.

**Calls:**

- `armSets.Remove`
- [`SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```


<a id="helper-e10d286d9d9c23d5"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseFromGround`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue type, InjectionValue color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4298`.

`public int UseFromGround(InjectionValue type, InjectionValue color)`

**Result:** `int`.

**Conditions:**

- `id != 0`

**Calls:**

- [`bridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4) ([2](EN-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`UseObject`](EN-Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](EN-Runtime-Helpers-9#helper-90cb4c05306cf655))
- [`SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```


<a id="helper-ea378349ef2393b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.UserStaticExists`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6534`.

`public int UserStaticExists(InjectionValue id)`

**Result:** `int`.

**Calls:**

- `state.UserStatics.ContainsKey`
- [`NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```


<a id="helper-e1bada92fcb5c152"></a>
## `InjectionScript.Runtime.InjectionApiUO.Waiting`

Performs the displayed calls and state updates.

**Parameters:** `No parameters.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4004`.

`public int Waiting()`

**Result:** `int`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Waiting() => bridge.HasPendingWaitTarget() ? 1 : 0;
```


<a id="helper-e61359b64229721f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4891`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactAttackNearest(values))`.

**Calls:** [`CompactAttackNearest`](EN-Runtime-Helpers-6#helper-6a29afe700d3139b).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](EN-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a id="helper-eca321d6e19568f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:913`.

`values`

**Calls:**
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](EN-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values =>
                    {
                        bool anyHeight = values[2].Kind == InjectionValueKind.String
                            && string.Equals(values[2].String?.Trim(), "all", StringComparison.OrdinalIgnoreCase);
                        FollowStopCondition[] conditions = count == 6
                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();
                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow
                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),
                                anyHeight ? (int?)null : NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);
                    }
```

<a id="helper-e83f04da6df95964"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDirection]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1135`.

**Result:** `bridge.GetDir(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](EN-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-ee45721d127728a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1122`.

**Result:** `bridge.FireResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](EN-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): [`bridge.FireResistance`](EN-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-ea5977adf2a186ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1124`.

**Result:** `bridge.PoisonResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](EN-Runtime-Helpers-C#helper-c53f0f7e6b12691c): [`bridge.PoisonResistance`](EN-Runtime-Helpers-C#helper-c53f0f7e6b12691c).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-eae99420bc1ba841"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`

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

<a id="helper-e1a8f663e10dc80e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Launch]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:604`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactLaunch(values))`.

**Calls:** [`CompactLaunch`](EN-Runtime-Helpers-5#helper-53221c21b967e319).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](EN-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a id="helper-ebea2d5b757b78bc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [UseType]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:471`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactUseType(values))`.

**Calls:** [`CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4).

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a id="helper-e67c5ad95c8134c0"></a>
## `InjectionScript.Runtime.InjectionRuntime.CreateMessenger`

Performs the displayed calls and state updates.

**Parameters:** `string provider`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:48`.

`private InjectionObject CreateMessenger(string provider)`

**Result:** `InjectionObject`.

**Calls:**

- `owner.Checkpoint`
- `MessengerFactory`
- `Path.GetFullPath`
- `Path.Combine`
- `owner.Track`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private InjectionObject CreateMessenger(string provider)

        {

            var owner=NativeScriptResourceScope.Current??throw new StatementFailedException("Create messenger objects inside an active C# script execution.");owner.Checkpoint();

            var client=MessengerFactory!=null?MessengerFactory(provider,()=>owner.Cancellation,owner.Checkpoint):new Messaging.MessengerClient(provider,()=>owner.Cancellation,owner.Checkpoint);

            var resource=new MessengerObject(client,owner.Forget,file=>Path.GetFullPath(Path.Combine(paths.ScriptPath??string.Empty,file)));owner.Track(resource);return resource;

        }
```


<a id="helper-ee0f76bf3ef1645f"></a>
## `InjectionScript.Runtime.InternalSubrutines.GetArrayLength`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue arg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeArrays.cs:6`.

`public static InjectionValue GetArrayLength(InjectionValue arg)`

**Result:** `InjectionValue`.

**Calls:**

—

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```


<a id="helper-e96b85587a5d39f9"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Performs the displayed calls and state updates.

**Parameters:** `string name, string value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:38`.

`public void SetGlobal(string name, string value)`

**Result:** `void`.

**Calls:**

- `SetGlobalShared`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)

        {

            SetGlobalShared(name, value);

            lock (globalsLock) globals[name] = value ?? string.Empty;

        }
```
