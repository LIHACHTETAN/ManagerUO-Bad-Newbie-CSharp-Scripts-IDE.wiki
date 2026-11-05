[Українська](Runtime-Helpers-E) · [Русский](RU-Runtime-Helpers-E) · [English](EN-Runtime-Helpers-E) · [Deutsch](DE-Runtime-Helpers-E) · [Français](FR-Runtime-Helpers-E) · [Italiano](IT-Runtime-Helpers-E) · [Español](ES-Runtime-Helpers-E) · [繁體中文](ZH-TW-Runtime-Helpers-E) · [日本語](JA-Runtime-Helpers-E) · [한국어](KO-Runtime-Helpers-E)

# Funzioni ausiliarie E

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-e5f495f2b91baaff"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadState`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:318`.

`private int ReadState(string name)`

**Risultato:** `int`.

**Chiamate:**

- `Convert.ToInt32`
- `native`
- `name.ToLowerInvariant`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ReadState(string name) => Convert.ToInt32(native(name.ToLowerInvariant() switch
    {
        "death" => "Dead", "changehitpoints" => "GetHP", "changemana" => "Mana", "changestamina" => "Stamina",
        _ => throw new ArgumentException("Unsupported state event: " + name)
    }, []));
```


<a id="helper-e55b7fda02573619"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.Verify`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:97`.

`private void Verify()`

**Risultato:** `void`.

**Condizioni:**

- `disposed`

**Chiamate:**

- `nameof`
- `CSharpExecutionScope.VerifyActive`
- `cancellation.ThrowIfCancellationRequested`
- `Callbacks.Verify`
- `checkpoint`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1560`.

`public void CloseHandle()`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `.Exit`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```


<a id="helper-eb0d0dbf66ecd61d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int graphic, int serial, int amount, int hue, int x, int y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2505`.

`public int CreateFakeItem(int graphic, int serial, int amount, int hue, int x, int y)`

**Risultato:** `int`.

**Condizioni:**

- `_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue`
- `serial != 0`
- `!SerialHelper.IsItem(requestedSerial)`
- `_nextYokoFakeItemSerial < 0x7F000000`

**Chiamate:**

- `Invoke`
- `SerialHelper.IsItem`
- `_world.Get`
- `_world.GetOrCreateItem`
- `SerialHelper.IsValid`
- `_world.RemoveItemFromContainer`
- `item.CheckGraphicChange`
- `Math.Clamp`
- `item.FixHue`

Codice interno di implementazione; non è uno script autonomo.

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

                    if (_nextYokoFakeItemSerial < 0x7F000000)

                        _nextYokoFakeItemSerial = 0x7FFEFFFF;

                    fakeSerial = _nextYokoFakeItemSerial--;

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:170`.

`public int EnergyResistance`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int EnergyResistance => Invoke(() => CurrentPlayer?.EnergyResistance ?? 0);
```


<a id="helper-ed35e022d34774c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2494`.

`public int FindFullQuantity()`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindFullQuantity() => _findFullQuantity;
```


<a id="helper-eb9172be848e2db4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:605`.

`public int Flying(int id)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `_world.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```


<a id="helper-ed45f403e8e17b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:172`.

`public int Followers`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Followers => Invoke(() => CurrentPlayer?.Followers ?? 0);
```


<a id="helper-e9ab1447f350d576"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:698`.

`public string[] GetLastMenuItems()`

**Risultato:** `string[]`.

**Chiamate:**

- `Invoke`
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`
- `.GetYokoItems`
- `Array.Empty<string>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```


<a id="helper-e858867fe568fe87"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int objectId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2693`.

`public int GetPrice(int objectId)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `_world.Items.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```


<a id="helper-ee188dc314ab1eb5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int group, int tileId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3836`.

`public long GetTileFlags(int group, int tileId)`

**Risultato:** `long`.

**Condizioni:**

- `group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length`
- `group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length`

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public long GetTileFlags(int group, int tileId) => Invoke(() =>

        {

            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)

                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);

            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)

                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);

            return 0L;

        });
```


<a id="helper-e77a925469838189"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int firstId, int secondId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3145`.

`public int GumpExists(int firstId, int secondId)`

**Risultato:** `int`.

**Condizioni:**

- `secondId != -1`

**Chiamate:**

- `Invoke`
- `ServerGumpsUnsafe`
- `gumps.Any`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string callbackName, int x, int y, int z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1692`.

`public int InvokeStepCallback(string callbackName, int x, int y, int z)`

**Risultato:** `int`.

**Condizioni:**

- `string.IsNullOrWhiteSpace(callbackName)`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `(_csharpGlobals ?? throw new InvalidOperationException("Register movement callbacks in the current C# script context."))

                .InvokeStepCallback`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:243`.

`public int IsFemale(int id)`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `_world.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```


<a id="helper-eff247e972bae18d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:254`.

`public int IsTrade()`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`
- `FindTrade`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTrade() => Invoke(() => FindTrade(0) != null ? 1 : 0);
```


<a id="helper-e228572b9238c4f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2196`.

`public int JournalFont(int index)`

**Risultato:** `int`.

**Chiamate:**

- `GetJournalEntry`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int JournalFont(int index) => GetJournalEntry(index)?.Font ?? 0;
```


<a id="helper-ee3bc2e231659a50"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1530`.

`public void LClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `WarpMouse`
- `MouseButton`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0002, 0x0004);

        });
```


<a id="helper-e85e223d751ec801"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:171`.

`public int Luck`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Luck => Invoke(() => CurrentPlayer?.Luck ?? 0);
```


<a id="helper-e34580175037abcd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4091`.

`private bool MatchesFindIdentity(Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes)`

**Risultato:** `bool`.

**Chiamate:**

- `State.IgnoredSerials.Contains`
- `ignoredTypes.Matches`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1708`.

`public void PartyInvite(int serial)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `_manager.QueueTarget`
- `GameActions.RequestPartyInviteByTarget`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PartyInvite(int serial) => Invoke(() =>

        {

            _manager.QueueTarget((uint)serial);

            GameActions.RequestPartyInviteByTarget();

        });
```


<a id="helper-ec77b11e3257b27d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1714`.

`public void PartyLeave()`

**Risultato:** `void`.

**Condizioni:**

- `_world.Player != null`

**Chiamate:**

- `Invoke`
- `GameActions.RequestPartyQuit`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PartyLeave() => Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); });
```


<a id="helper-e7392d5628e42c16"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1705`.

`public int[] PartyMembersList()`

**Risultato:** `int[]`.

**Chiamate:**

- `Invoke`
- `_world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray`
- `_world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select`
- `_world.Party.Members

            .Where`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] PartyMembersList() => Invoke(() => _world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray());
```


<a id="helper-eb45b6d1694177c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:327`.

`public void PauseResumeScript(int index)`

**Risultato:** `void`.

**Chiamate:**

- `_manager.PauseResumeScript`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PauseResumeScript(int index) => _manager.PauseResumeScript(index);
```


<a id="helper-e59b2390859af562"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int direction, bool running, bool forcePacket`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3442`.

`private (int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker) QueueStep(int direction, bool running, bool forcePacket)`

**Risultato:** `(int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker)`.

**Condizioni:**

- `player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7`
- `walker.StepsCount >= Constants.MAX_STEP_COUNT`
- `walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks

                || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed`
- `!player.Walk((Direction)direction, running, forcePacket)`

**Chiamate:**

- `Invoke`
- `_manager.StopFollowing`
- `walker.GetConfirmGeneration`
- `walker.GetDenyGeneration`
- `player.Walk`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private (int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker) QueueStep(int direction, bool running, bool forcePacket) => Invoke(() =>
        {
            PlayerMobile player = _world.Player;
            if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7)
                return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null);

            _manager.StopFollowing();

            WalkerManager walker = player.Walker;
            if (walker.StepsCount >= Constants.MAX_STEP_COUNT)
                return (STEP_QUEUE_OVERFLOW, 0, 0, walker);
            if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks
                || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed)
                return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker);

            using var movement = player.Pathfinder.BindScriptMovement(State);
            int beforeSteps = walker.StepsCount;
            byte requestSequence = walker.WalkSequence;
            int confirmGeneration = walker.GetConfirmGeneration(requestSequence);
            int denyGeneration = walker.GetDenyGeneration(requestSequence);

            if (!SelectScriptStep(player, direction, out Direction chosen) || !player.Walk(chosen, running, forcePacket))
                return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker);

            ObserveScriptStep(player);
            if (walker.StepsCount <= beforeSteps)
                return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker);

            return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker);
        });
```


<a id="helper-e9d0cde1421da7f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1546`.

`public void RDblClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:**

- `Invoke`
- `WarpMouse`
- `MouseButton`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0008, 0x0010);

            MouseButton(0x0008, 0x0010);

        });
```


<a id="helper-e73dfb2513a1160a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int gumpId, string identifier, int key, string state`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3183`.

`public void SetGumpValue(int gumpId, string identifier, int key, string state)`

**Risultato:** `void`.

**Condizioni:**

- `TrySetGumpValue(gumpId, identifier, key, state) == 0`

**Chiamate:**

- `TrySetGumpValue`
- `Error`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetGumpValue(int gumpId, string identifier, int key, string state)

        {

            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)

                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");

        }
```


<a id="helper-ed1b5b511a5836cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, int state`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2329`.

`public void SetSkillLockState(string name, int state)`

**Risultato:** `void`.

**Condizioni:**

- `skill == null || state < 0 || state > 2`

**Chiamate:**

- `Invoke`
- `FindSkillUnsafe`
- `GameActions.ChangeSkillLockStatus`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:159`.

`public int Stamina`

**Risultato:** `int`.

**Chiamate:**

- `Invoke`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Stamina => Invoke(() => CurrentPlayer?.Stamina ?? 0);
```


<a id="helper-eda7eea71c434f7f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`

Una risposta esplicita dello script a un bersaglio del server non apre conferme dell'interfaccia per azioni criminali dannose o benefiche. Restano le regole del server e la verifica del cursore attivo; la selezione manuale mantiene le conferme.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:804`.

`public int TargetLast()`

**Risultato:** `int`.

**Condizioni:**

- `!target.IsTargeting`
- `last.IsEntity`
- `last.IsStatic || last.IsLand`

**Chiamate:**

- `Invoke`
- `target.Target`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int layer, int? expectedSerial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2250`.

`private int UnequipExpected(int layer, int? expectedSerial)`

**Risultato:** `int`.

**Condizioni:**

- `!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)`
- `expectedSerial.HasValue`
- `expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial`
- `layer <= (int)Layer.Invalid || layer > (int)Layer.Bank`

**Chiamate:**

- `Invoke`
- `ReferenceEquals`
- `_world.Items.Get`
- `_world.Player.FindItemByLayer`
- `TryMoveItemRequest`
- `Wait`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int mode`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2283`.

`public void WarMode(int mode)`

**Risultato:** `void`.

**Condizioni:**

- `_world.Player != null && _world.Player.InWarMode != (mode != 0)`

**Chiamate:**

- `Invoke`
- `GameActions.ToggleWarMode`

Codice interno di implementazione; non è uno script autonomo.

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
## `ClassicUO.Game.Managers.YokoInjectionManager.StopScript`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2869`.

`internal void StopScript(int index)`

**Risultato:** `void`.

**Condizioni:**

- `script != null`

**Chiamate:**

- `ElementAt`
- `RunningScripts`
- `script.TryStop`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void StopScript(int index)

        {

            YokoRunningScript script = ElementAt(RunningScripts(), index);

            if (script != null)

            {

                script.TryStop();

            }

        }
```


<a id="helper-e74b2c6236acd8dc"></a>
## `ClassicUO.Game.SerialHelper.IsItem`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:22`.

`public static bool IsItem(uint serial)`

**Risultato:** `bool`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsItem(uint serial)
        {
            return serial >= 0x40000000 && serial < 0x80000000;
        }
```


<a id="helper-e126081b55dfc6ea"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.SetYokoMapFigure`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:72`.

`internal static int SetYokoMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Risultato:** `int`.

**Condizioni:**

- `figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1`

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static int SetYokoMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)

        {

            if (figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1)

                return 0;



            _yokoMapFigures[figureId] = new YokoMapFigure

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/World.cs:594`.

`public void RemoveItemFromContainer(uint serial)`

**Risultato:** `void`.

**Condizioni:**

- `it != null`

**Chiamate:**

- `Items.Get`
- `RemoveItemFromContainer`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3901`.

`public int CanChangeName(InjectionValue id)`

**Risultato:** `int`.

**Chiamate:**

- `bridge.CanChangeName`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```


<a id="helper-e6466a2cd818449b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string color, string msg`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5456`.

`public void CharPrint(string color, string msg)`

**Risultato:** `void`.

**Chiamate:**

- `CharPrint`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```


<a id="helper-e00f11bc787f52de"></a>
## `InjectionScript.Runtime.InjectionApiUO.CircleTrans`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3902`.

`public int CircleTrans()`

**Risultato:** `int`.

**Chiamate:**

- `bridge.CircleTrans`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```


<a id="helper-e8f71ea40db7e56e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue containerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6463`.

`private int ConvertContainer(InjectionValue containerId)`

**Risultato:** `int`.

**Chiamate:**

- `ConvertContainer`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5334`.

`public int CountGround(InjectionValue type)`

**Risultato:** `int`.

**Chiamate:**

- `CountGround`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```


<a id="helper-e87bdd60496176ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.CountGround`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type, InjectionValue color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5336`.

`public int CountGround(InjectionValue type, InjectionValue color)`

**Risultato:** `int`.

**Chiamate:**

- `bridge.Count`
- `ResolveType`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```


<a id="helper-e16b7932322fcc42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1145`.

`int[] ArrayArg(int index)`

**Risultato:** `int[]`.

**Risultato:** `Array.Empty<int>()`.

**Chiamate:** `Array.Empty<int>`, `arguments[index].Array.Select(NumberConversions.ToInt).ToArray`, `arguments[index].Array.Select`, `Arg`.

**Condizioni:** `index >= arguments.Length`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(index)`.

Codice interno di implementazione; non è uno script autonomo.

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

<a id="helper-e93ee3951357252b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1243`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<a id="helper-e3eab5e7c1bde597"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1780`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](IT-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgebookcleartext): `bridge.BookClearText()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<a id="helper-edcc14212f74c013"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2028`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](IT-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgedeletesystemjournal): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoselectjournalentry): `SelectJournalEntry(null)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<a id="helper-e06e1aab57c89ed6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1613`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](IT-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclick): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-ecffddb947da13f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1299`.

**Risultato:** `new InjectionValue(bridge.IsOnline())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<a id="helper-eb80d9c1ba6cced9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1500`.

**Risultato:** `new InjectionValue(bridge.EnergyResistance)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeenergyresistance): `bridge.EnergyResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<a id="helper-ec71b0cf54547db2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1484`.

**Risultato:** `new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](IT-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgefindatcoord): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findatcoord": return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));
```

<a id="helper-e2e42de373948061"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1542`.

**Risultato:** `new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "foundedparamid":

                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

<a id="helper-e39f6889d8a752f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1317`.

**Risultato:** `new InjectionValue(bridge.GetAutoBuyDelay())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetautobuydelay): `bridge.GetAutoBuyDelay()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getautobuydelay":

                    return new InjectionValue(bridge.GetAutoBuyDelay());
```

<a id="helper-efc928b1f1a7bcd8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1606`.

**Risultato:** `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](IT-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogumplinesresult): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetgumpbuttonsdescription): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<a id="helper-e6c24ae8d103f910"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1604`.

**Risultato:** `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](IT-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogumplinesresult): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](IT-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetgumpshortlines): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<a id="helper-e929db72c8b3576f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1603`.

**Risultato:** `StringArray(bridge.GetGumpTextLines(Arg(0)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](IT-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetgumptextlines): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<a id="helper-e7fa1105e25b6d7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1854`.

**Risultato:** `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(5)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);
```

<a id="helper-e3a4bb53caaf97e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1573`.

**Risultato:** `new InjectionValue(bridge.GetNotoriety(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a id="helper-e2ce8e4784b7520d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1437`.

**Risultato:** `new InjectionValue(bridge.GetPrice(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetprice): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<a id="helper-e84fb89f2c16a4fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1580`.

**Risultato:** `new InjectionValue(bridge.GetSkillLockState(Text(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](IT-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetskilllockstate): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<a id="helper-e29857bed1c7116f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1856`.

`new []`

**Risultato:** `[]`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<a id="helper-ea8e5b28b58951f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1491`.

**Risultato:** `new InjectionValue(bridge.Intelligence)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](IT-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeintelligence): `bridge.Intelligence`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<a id="helper-e5c948ce33aa8324"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1362`.

**Risultato:** `new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](IT-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgehidden): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<a id="helper-e5ca073e2ccb7f25"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1329`.

**Risultato:** `new InjectionValue(state.LosOptions)`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a id="helper-e28fdf8994b49265"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1530`.

**Risultato:** `new InjectionValue(bridge.GetLastObject())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](IT-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetlastobject): `bridge.GetLastObject()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "lastobject": return new InjectionValue(bridge.GetLastObject());
```

<a id="helper-e2d002807cd83e19"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2038`.

**Risultato:** `new InjectionValue(GetFoundedTextIndex())`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](IT-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuogetfoundedtextindex): `GetFoundedTextIndex()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<a id="helper-e2e61172cd859014"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1559`.

**Risultato:** `new InjectionValue(bridge.GetMaxHP(bridge.Self))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](IT-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmaxhp): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<a id="helper-ee0180e0a4ce62fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1529`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgepauseresumescript): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-eca220c08b7a2a78"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1502`.

**Risultato:** `new InjectionValue(bridge.Followers)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgefollowers): `bridge.Followers`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<a id="helper-e262adfdf2cca49b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1325`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgesetautoselldelay): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setautoselldelay":

                    state.AutoSellDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoSellDelay(state.AutoSellDelay);

                    return InjectionValue.Unit;
```

<a id="helper-e42d8462f81b4443"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1280`.

**Risultato:** `InjectionValue.Unit`.

**Condizioni:** `arguments.Length > 1`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](IT-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesetjournalline): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetjournalline): `bridge.SetJournalLine(Arg(0))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-e460f47bf939d01c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1958`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgestopboat): `bridge.StopBoat()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<a id="helper-e26a29101106942c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1677`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-e4dd831d14b438d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2048`.

**Risultato:** `WaitJournalLine(arguments, true)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuowaitjournalline): `WaitJournalLine(arguments, true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<a id="helper-e61e45c2b595e6b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, params InjectionValue[] arguments`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2868`.

`private InjectionValue ExecuteLegacyManualAlias(string name, params InjectionValue[] arguments)`

**Risultato:** `InjectionValue`.

**Condizioni:**

- `recordNextLegacyAction && !replayingLegacyAction

                && !normalizedName.Equals("SetRec", StringComparison.OrdinalIgnoreCase)

                && !normalizedName.Equals("UseRec", StringComparison.OrdinalIgnoreCase)`
- `index >= arguments.Length`
- `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`
- `!state.LegacyLists.TryGetValue(key, out List<string> list)`

**Chiamate:**

- `(name ?? string.Empty).Trim`
- `normalizedName.Equals`
- `SerializeRecordedLegacyAction`
- `arguments[index].ToString`
- `TryGetObject`
- `NumberConversions.ToInt`
- `state.LegacyLists.TryGetValue`
- `name.ToLowerInvariant`
- `LegacyList(name).Add`
- `LegacyList`
- `string.Join`
- `arguments.Select`
- `value.ToString`
- `AddType`
- `state.IgnoreTypeLists.Add`
- `Text`
- `ResolveType`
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

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2889`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](IT-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgedismount): `bridge.Dismount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dismount": bridge.Dismount(); break;
```

<a id="helper-e1e7ce7533942a32"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2952`.

**Risultato:** `ExecuteEmptyContainer(arguments)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecuteemptycontainer): `ExecuteEmptyContainer(arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a id="helper-e816ec42616b9761"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2953`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](IT-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesetspeechfilter): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a id="helper-e215608e1efc0d2c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExpandMobileFilters`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `IEnumerable<string> filters`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3834`.

`private static IEnumerable<string> ExpandMobileFilters(IEnumerable<string> filters)`

**Risultato:** `IEnumerable<string>`.

**Condizioni:**

- `values.Length == 0`

**Chiamate:**

- `Array.Empty<string>`
- `(filter ?? string.Empty).Split`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3896`.

`public int Flying(InjectionValue id)`

**Risultato:** `int`.

**Chiamate:**

- `bridge.Flying`
- `GetObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```


<a id="helper-e59ef452343e10c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.FunRunning`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string subrutineName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6032`.

`public int FunRunning(string subrutineName)`

**Risultato:** `int`.

**Chiamate:**

- `bridge.FunRunning`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```


<a id="helper-ebc128cac63c03e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3713`.

`public int GetMaxHP()`

**Risultato:** `int`.

**Chiamate:**

- `GetMaxHP`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```


<a id="helper-e8ae529f01cd0d22"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileLayer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue group, InjectionValue tileId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6378`.

`public int GetTileLayer(InjectionValue group, InjectionValue tileId)`

**Risultato:** `int`.

**Chiamate:**

- `NumberConversions.ToInt`
- `bridge.GetTileDataProperties`
- `Array.Empty<int>`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6297`.

`public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- `ToArray`
- `bridge.GetTileXYM`
- `NumberConversions.ToInt`
- `uoPath.ToString`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```


<a id="helper-ec5432aa9ed31e8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3683`.

`public int GetY(int id)`

**Risultato:** `int`.

**Chiamate:**

- `bridge.GetY`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```


<a id="helper-e8282a0c2d91c7a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue gump`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3343`.

`public string InfoGumps(InjectionValue gump)`

**Risultato:** `string`.

**Chiamate:**

- `InfoGump`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string InfoGumps(InjectionValue gump)

        {

            return InfoGump(gump);

        }
```


<a id="helper-e487a1d4bacc6e0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsOnline`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3861`.

`public int IsOnline()`

**Risultato:** `int`.

**Chiamate:**

- `bridge.IsOnline`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```


<a id="helper-ef32ac7f2a10870a"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int timestamp, int now`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5621`.

`private static int JournalTimestampToAge(int timestamp, int now)`

**Risultato:** `int`.

**Condizioni:**

- `timestamp <= 0`
- `timestamp >= now`

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int key, int count`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5395`.

`public void KeyPress(int key, int count)`

**Risultato:** `void`.

**Chiamate:**

- `KeyPress`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```


<a id="helper-ef038c5ed03de882"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4439`.

`public string LastTile()`

**Risultato:** `string`.

**Chiamate:**

- `NormalizeLastTile`
- `bridge.LastTile`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```


<a id="helper-ea8c1cf03da978bf"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOff`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3646`.

`public void MoveOff()`

**Risultato:** `void`.

**Chiamate:**

- `bridge.EnableMove`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```


<a id="helper-e3833f35f4752c8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5859`.

`public InjectionValue ObjAtLayer(string layer)`

**Risultato:** `InjectionValue`.

**Condizioni:**

- `id == 0`

**Chiamate:**

- `bridge.ObjAtLayer`
- `ConvertLayer`
- `id.ToString`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue name, Action<int> actionOnObject`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3938`.

`private void ObjectChecked(InjectionValue name, Action<int> actionOnObject)`

**Risultato:** `void`.

**Condizioni:**

- `TryGetObject(name, out int id)`

**Chiamate:**

- `TryGetObject`
- `actionOnObject`
- `SystemMessage`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5358`.

`public void RClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:**

- `bridge.RClick`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```


<a id="helper-e006074de6c0411e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value, bool allowEmpty`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:62`.

`private static HashSet<int> ReadEquipmentGroup(InjectionValue value, bool allowEmpty)`

**Risultato:** `HashSet<int>`.

**Condizioni:**

- `!allowEmpty && result.Count == 0`

**Chiamate:**

- `values.Select`

Codice interno di implementazione; non è uno script autonomo.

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

Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.

**Parametri:** `getter`, `names`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1005`.

`void AddState(Func<int, int> getter, params string[] names)`

**Risultato:** `void`.

**Chiamate:** `AddInteger`, `metadata.NativeSubrutineExists`, `metadata.Add`.

**Condizioni:** `!metadata.NativeSubrutineExists(name, 1)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger): `AddInteger(() => getter(bridge.Self), names)`.
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](IT-Runtime-Helpers-D#injectionscriptruntimemetadatanativesubrutineexists): `metadata.NativeSubrutineExists(name, 1)`.
- [`InjectionScript.Runtime.Metadata.Add`](IT-Runtime-Helpers-9#injectionscriptruntimemetadataadd): `metadata.Add(new NativeSubrutineDefinition(name, (Func<InjectionValue, int>)(value => getter(GetObject(value)))))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value, bool allowGround = false`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4580`.

`private int ResolveTransferObject(InjectionValue value, bool allowGround = false)`

**Risultato:** `int`.

**Condizioni:**

- `allowGround && value.Kind == InjectionValueKind.String

                && value.String.Equals("ground", StringComparison.OrdinalIgnoreCase)`
- `value.Kind == InjectionValueKind.String

                && value.String.Equals("my", StringComparison.OrdinalIgnoreCase)`
- `TryGetObject(value, out int serial) && serial >= 0`

**Chiamate:**

- `value.String.Equals`
- `TryGetObject`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:139`.

`private int SelectClassCandidate(IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest)`

**Risultato:** `int`.

**Condizioni:**

- `rules != null`
- `priority == rules.Length`
- `priority < bestPriority || priority == bestPriority && nearest
                    && (distance < bestDistance || distance == bestDistance && mobile < selected)`
- `!nearest && bestPriority == 0`

**Chiamate:**

- `ReadWornTypes`
- `rules[priority].Matches`
- `bridge.GetDistance`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string triggerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3237`.

`public int SendGumpSelect(string triggerId)`

**Risultato:** `int`.

**Chiamate:**

- `SendGumpSelect`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```


<a id="helper-e68190c3f3ad0b29"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index, string text`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5533`.

`public void SetJournalLine(int index, string text)`

**Risultato:** `void`.

**Chiamate:**

- `bridge.SetJournalLine`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```


<a id="helper-e3e25cb332a4d5d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeOpponent`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue windowIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3420`.

`public string TradeOpponent(InjectionValue windowIndex)`

**Risultato:** `string`.

**Chiamate:**

- `NumberConversions.ToHex`
- `bridge.TradeOpponent`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```


<a id="helper-e9e9969b9c5d6118"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetArm`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5707`.

`public void UnsetArm(string name)`

**Risultato:** `void`.

**Chiamate:**

- `armSets.Remove`
- `SystemMessage`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```


<a id="helper-e10d286d9d9c23d5"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseFromGround`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type, InjectionValue color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4200`.

`public int UseFromGround(InjectionValue type, InjectionValue color)`

**Risultato:** `int`.

**Condizioni:**

- `id != 0`

**Chiamate:**

- `bridge.FindType`
- `ResolveType`
- `NumberConversions.ToInt`
- `UseObject`
- `SystemMessage`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6400`.

`public int UserStaticExists(InjectionValue id)`

**Risultato:** `int`.

**Chiamate:**

- `state.UserStatics.ContainsKey`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```


<a id="helper-e1bada92fcb5c152"></a>
## `InjectionScript.Runtime.InjectionApiUO.Waiting`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3906`.

`public int Waiting()`

**Risultato:** `int`.

**Chiamate:**

- `bridge.GetWaitTargetQueue`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```


<a id="helper-e61359b64229721f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4676`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactAttackNearest(values))`.

**Chiamate:** `CompactAttackNearest`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuocompactattacknearest): `CompactAttackNearest(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a id="helper-eca321d6e19568f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:878`.

`values`

**Risultato:** `values`.

**Risultato:** ``.

**Chiamate:**
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#injectionscriptruntimefollowstopconditionparse): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotoboolean): `ToBoolean(values[4])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a id="helper-e83f04da6df95964"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDirection]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Risultato:** `bridge.GetDir(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetdir): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-ee45721d127728a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Risultato:** `bridge.FireResistance`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefireresistance): `bridge.FireResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-ea5977adf2a186ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Risultato:** `bridge.PoisonResistance`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](IT-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgepoisonresistance): `bridge.PoisonResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-eae99420bc1ba841"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1067`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.Flying(serial)`.

**Chiamate:** `bridge.Flying`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeflying): `bridge.Flying(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-e1a8f663e10dc80e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Launch]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:599`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactLaunch(values))`.

**Chiamate:** `CompactLaunch`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](IT-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocompactlaunch): `CompactLaunch(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a id="helper-ebea2d5b757b78bc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [UseType]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:466`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactUseType(values))`.

**Chiamate:** `CompactUseType`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuocompactusetype): `CompactUseType(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a id="helper-e67c5ad95c8134c0"></a>
## `InjectionScript.Runtime.InjectionRuntime.CreateMessenger`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string provider`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:47`.

`private InjectionObject CreateMessenger(string provider)`

**Risultato:** `InjectionObject`.

**Chiamate:**

- `owner.Checkpoint`
- `MessengerFactory`
- `Path.GetFullPath`
- `Path.Combine`
- `owner.Track`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue arg`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeArrays.cs:6`.

`public static InjectionValue GetArrayLength(InjectionValue arg)`

**Risultato:** `InjectionValue`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```


<a id="helper-e96b85587a5d39f9"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, string value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:38`.

`public void SetGlobal(string name, string value)`

**Risultato:** `void`.

**Chiamate:**

- `SetGlobalShared`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)

        {

            SetGlobalShared(name, value);

            lock (globalsLock) globals[name] = value ?? string.Empty;

        }
```
