[uk](Runtime-Helpers-D) · [ru](RU-Runtime-Helpers-D) · [en](EN-Runtime-Helpers-D) · [de](DE-Runtime-Helpers-D) · [fr](FR-Runtime-Helpers-D) · [it](IT-Runtime-Helpers-D) · [es](ES-Runtime-Helpers-D) · [zh-tw](ZH-TW-Runtime-Helpers-D) · [ja](JA-Runtime-Helpers-D) · [ko](KO-Runtime-Helpers-D)

# Helper functions D

Internal implementation code; this is not a standalone script.

<a id="helper-dd3e92df29981fde"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Start`

Checks the conditions below and returns the displayed result.

**Parameters:** `name`, `arguments`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:175`.

`public bool Start(string name, params string[] arguments)`

**Result:** `bool`.

**Result:** `false`; `true`.

**Calls:** `Verify`, `(name ?? "").Trim`, `routines.TryGetValue`, `nameof`, `active.Any`, `active.Add`, `arguments.Clone`, `Task.Run`.

**Conditions:** `!routines.TryGetValue(name, out routine!)`; `active.Any(call => call.Name.Equals(name, StringComparison.OrdinalIgnoreCase))`.

**Calls:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](EN-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.
- [`ClassicUO.CSharp.CSharpCallbacks.BindWorker`](EN-Runtime-Helpers-F#helper-f8f3f61b41dd19dd): `BindWorker()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool Start(string name, params string[] arguments)
    {
        Verify();
        name = (name ?? "").Trim();
        Routine routine;
        Invocation invocation;
        lock (sync)
        {
            Verify();
            if (!routines.TryGetValue(name, out routine!))
                throw new ArgumentException($"Register the C# routine '{name}' in this execution before calling it.", nameof(name));
            // Cancellation requests do not complete arbitrary user awaits or
            // finally blocks. Keep the name reserved until the worker's finally
            // removes its invocation, even though IsRunning already reports 0.
            if (active.Any(call => call.Name.Equals(name, StringComparison.OrdinalIgnoreCase))) return false;
            invocation = new Invocation(name, token);
            active.Add(invocation);
        }
        var values = (string[])arguments.Clone();
        _ = Task.Run(async () =>
        {
            using var context = BindWorker();
            currentInvocation.Value = invocation;
            try
            {
                Verify(); checkpoint(); Verify();
                await routine.Handler(values).ConfigureAwait(false);
                Verify();
            }
            catch (OperationCanceledException) when (token.IsCancellationRequested || invocation.Cancellation.IsCancellationRequested || IsDisposed) { }
            catch (Exception error) { if (!IsDisposed) failures.Enqueue(new(name, error)); }
            finally
            {
                currentInvocation.Value = null;
                lock (sync) active.Remove(invocation);
                invocation.Cancellation.Cancel();
                invocation.Cancellation.Dispose();
            }
        });
        return true;
    }
```

<a id="helper-db1e8278040d6340"></a>
## `ClassicUO.Configuration.ProfileManager.UnLoadProfile`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:554`.

`public static void UnLoadProfile()`

**Result:** `void`.

**Calls:** `ClientFontManager.Invalidate`.

**Calls:**
- [`ClassicUO.Game.Managers.ClientFontManager.Invalidate`](EN-Runtime-Helpers-F#helper-f9404e7d91891691): `ClientFontManager.Invalidate()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void UnLoadProfile()

        {

            GlobalProfile = null;

            CurrentProfile = null;

            ProfilePath = null;

            CurrentCharacterSerial = 0;

            CurrentServerIdentity = null;

            ClientFontManager.Invalidate();

        }
```

<a id="helper-dd5483631a788ad7"></a>
## `ClassicUO.Game.Data.StaticFilters.IsRock`

Returns the value of the expression below.

**Parameters:** `g`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:276`.

`public static bool IsRock(ushort g)`

**Result:** `bool`.

**Result:** `true`; `g >= 6001 && g <= 6012`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsRock(ushort g)
        {
            switch (g)
            {
                case 4945:
                case 4948:
                case 4950:
                case 4953:
                case 4955:
                case 4958:
                case 4959:
                case 4960:
                case 4962: return true;

                default: return g >= 6001 && g <= 6012;
            }
        }
```

<a id="helper-de5905c7df93a0ae"></a>
## `ClassicUO.Game.GameActions.NormalizeLocalDisplayFont`

Performs the displayed calls and state updates.

**Parameters:** `text`, `font`, `unicode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:462`.

`private static void NormalizeLocalDisplayFont(string text, ref byte font, ref bool unicode)`

**Result:** `void`.

**Calls:** `ResolveLocalDisplayFont`.

**Conditions:** `fonts == null`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void NormalizeLocalDisplayFont(string text, ref byte font, ref bool unicode)
        {
            var fonts = Client.UO?.FileManager?.Fonts;

            if (fonts == null)
                return;

            byte preferredFont = ProfileManager.CurrentProfile?.ChatFont ?? 0;
            (font, unicode) = ResolveLocalDisplayFont(
                text,
                font,
                unicode,
                preferredFont,
                fonts.UnicodeFontExists,
                fonts.FontCount
            );
        }
```

<a id="helper-d38a929564a1192d"></a>
## `ClassicUO.Game.GameActions.RequestProfile`

Performs the displayed calls and state updates.

**Parameters:** `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:724`.

`public static void RequestProfile(uint serial)`

**Result:** `void`.

**Calls:** `Socket.Send_ProfileRequest`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static void RequestProfile(uint serial)
        {
            Socket.Send_ProfileRequest(serial);
        }
```

<a id="helper-d40a88a7d6ca9cc8"></a>
## `ClassicUO.Game.GameActions.SendAbility`

Performs the displayed calls and state updates.

**Parameters:** `world`, `idx`, `primary`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:918`.

`private static void SendAbility(World world, byte idx, bool primary)`

**Result:** `void`.

**Calls:** `Socket.Send_StunRequest`, `Socket.Send_DisarmRequest`, `Socket.Send_UseCombatAbility`.

**Conditions:** `(world.ClientLockedFeatures.Flags & LockedFeatureFlags.AOS) == 0`; `primary`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void SendAbility(World world, byte idx, bool primary)
        {
            if ((world.ClientLockedFeatures.Flags & LockedFeatureFlags.AOS) == 0)
            {
                if (primary)
                    Socket.Send_StunRequest();
                else
                    Socket.Send_DisarmRequest();
            }
            else
            {
                Socket.Send_UseCombatAbility(world, idx);
            }
        }
```

<a id="helper-dcef976fcc085178"></a>
## `ClassicUO.Game.GameObjects.Item.Create`

Returns the value of the expression below.

**Parameters:** `world`, `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameObjects/Item.cs:178`.

`public static Item Create(World world, uint serial)`

**Result:** `Item`.

**Result:** `i`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static Item Create(World world, uint serial)
        {
            Item i = new Item(world); // _pool.GetOne();
            i.Serial = serial;

            return i;
        }
```

<a id="helper-d2b93e82972cdefd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelWaitTarget`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1125`.

`public void CancelWaitTarget()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearPendingTargets)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearPendingTargets)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

<a id="helper-df67821e71bcc138"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1961`.

`public void ClearChatUserIgnore()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(JournalManager.ClearYokoIgnoredUsers)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(JournalManager.ClearYokoIgnoredUsers)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

<a id="helper-d8671edf399a1709"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2327`.

`public void ClearMapFigures()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(WorldMapGump.ClearYokoMapFigures)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(WorldMapGump.ClearYokoMapFigures)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

<a id="helper-d974c43074e2aa90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:910`.

`public int[] ClientTargetResponse()`

**Result:** `int[]`.

**Result:** `_clientTargetResponse.ToArray()`.

**Calls:** `_clientTargetResponse.ToArray`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

<a id="helper-d1fd026ba4599c59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2256`.

`public int FindQuantity()`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Item item = _world.Items.Get(unchecked((uint)_findItem)); if (item != null && !item.IsDestroyed) { return item.Amount; } Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem)); return mobile != null && !mobile.IsDestroyed ? 1 : 0; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Item item = _world.Items.Get(unchecked((uint)_findItem)); if (item != null && !item.IsDestroyed) { return item.Amount; } Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem)); return mobile != null && !mobile.IsDestroyed ? 1 : 0; })`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindQuantity() => Invoke(() =>

        {

            Item item = _world.Items.Get(unchecked((uint)_findItem));

            if (item != null && !item.IsDestroyed)

            {

                return item.Amount;

            }



            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));

            return mobile != null && !mobile.IsDestroyed ? 1 : 0;

        });
```

<a id="helper-d453afc01b0c4f48"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`

Returns the value of the expression below.

**Parameters:** `clilocId`, `parameters`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2463`.

`public string GetClilocById(int clilocId, string[] parameters)`

**Result:** `string`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>())) ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>())) ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>

            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))

            ?? string.Empty);
```

<a id="helper-d4242322ce171f1b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetIntelligence(int id)`

**Result:** `int`.

**Result:** `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetIntelligence(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0);
```

<a id="helper-de73435894a0a88c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:675`.

`public string GetLastMenuCaption()`

**Result:** `string`.

**Result:** `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuCaption() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty);
```

<a id="helper-d074ec26f30ffa73"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:229`.

`public int GetMaxHP(int id)`

**Result:** `int`.

**Result:** `WithEntity(id, e => e.HitsMax)`.

**Calls:** `WithEntity`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](EN-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.HitsMax)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

<a id="helper-df514fc24611d9e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2272`.

`public int[] GetMobiles()`

**Result:** `int[]`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Mobiles.Values .Where(mobile => !mobile.IsDestroyed) .Select(mobile => (int)mobile.Serial).ToArray())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Mobiles.Values .Where(mobile => !mobile.IsDestroyed) .Select(mobile => (int)mobile.Serial).ToArray())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray());
```

<a id="helper-db7518b811eda830"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`

Returns the value of the expression below.

**Parameters:** `x`, `y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2350`.

`public int[][] GetMultiPartsAtPosition(int x, int y)`

**Result:** `int[][]`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.HouseManager.Houses .SelectMany(house => house.GetMultiAt(x, y) .Where(component => component != null && !component.IsDestroyed) .Select(component => new[] { (int)component.Graphic, (int)component.Hue, (int)component.X, (int)component.Y, (int)component.Z, component.MultiOffsetX, component.MultiOffsetY, component.MultiOffsetZ, unchecked((int)house.Serial) })) .ToArray())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.HouseManager.Houses .SelectMany(house => house.GetMultiAt(x, y) .Where(component => component != null && !component.IsDestroyed) .Select(component => new[] { (int)component.Graphic, (int)component.Hue, (int)component.X, (int)component.Y, (int)component.Z, component.MultiOffsetX, component.MultiOffsetY, component.MultiOffsetZ, unchecked((int)house.Serial) })) .ToArray())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[][] GetMultiPartsAtPosition(int x, int y) => Invoke(() =>

            _world.HouseManager.Houses

                .SelectMany(house => house.GetMultiAt(x, y)

                    .Where(component => component != null && !component.IsDestroyed)

                    .Select(component => new[]

                    {

                        (int)component.Graphic,

                        (int)component.Hue,

                        (int)component.X,

                        (int)component.Y,

                        (int)component.Z,

                        component.MultiOffsetX,

                        component.MultiOffsetY,

                        component.MultiOffsetZ,

                        unchecked((int)house.Serial)

                    }))

                .ToArray());
```

<a id="helper-d51576b6e7175e89"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsCount`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:312`.

`public int GetScriptsCount()`

**Result:** `int`.

**Result:** `_manager.GetScriptsCount()`.

**Calls:** `_manager.GetScriptsCount`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`](EN-Runtime-Helpers-F#helper-fa91d65ed671e3f8): `_manager.GetScriptsCount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetScriptsCount() => _manager.GetScriptsCount();
```

<a id="helper-dd71c8c75041b3cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`

Returns the value of the expression below.

**Parameters:** `x`, `y`, `map`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3310`.

`public int[] GetStaticTiles(int x, int y, int map)`

**Result:** `int[]`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } var result = new List<int>(); for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Static or Multi or Item) { result.Add(tile.Graphic); result.Add(tile.Z); result.Add(tile.Hue); } } return result.ToArray(); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } var result = new List<int>(); for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Static or Multi or Item) { result.Add(tile.Graphic); result.Add(tile.Z); result.Add(tile.Hue); } } return result.ToArray(); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");

                return Array.Empty<int>();

            }

            var result = new List<int>();

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Static or Multi or Item)

                {

                    result.Add(tile.Graphic);

                    result.Add(tile.Z);

                    result.Add(tile.Hue);

                }

            }

            return result.ToArray();

        });
```

<a id="helper-d1a8167088abf29b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:812`.

`public void GetStatus(int id)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.RequestMobileStatus`](EN-Runtime-Helpers-2#helper-2c1203a400624258): `GameActions.RequestMobileStatus(_world, (uint)id, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id)

        {

            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));

        }
```

<a id="helper-dd27d1460f41acd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`

Returns the value of the expression below.

**Parameters:** `group`, `tileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3525`.

`public int[] GetTileDataProperties(int group, int tileId)`

**Result:** `int[]`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) { ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId]; return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 }; } if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) { ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId]; return new[] { (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex, (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0, data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0 }; } return Array.Empty<int>(); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) { ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId]; return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 }; } if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) { ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId]; return new[] { (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex, (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0, data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0 }; } return Array.Empty<int>(); })`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>

        {

            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)

            {

                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];

                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };

            }

            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)

            {

                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];

                return new[]

                {

                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,

                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,

                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0

                };

            }

            return Array.Empty<int>();

        });
```

<a id="helper-d7cc9f79cfb25bbc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:238`.

`public string GetTitle(int id)`

**Result:** `string`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

<a id="helper-df164d5e0cb24e0a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`

Performs the displayed calls and state updates.

**Parameters:** `entity`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1658`.

`private static void HideLocally(Entity entity)`

**Result:** `void`.

**Calls:** `ReferenceEquals`, `UIManager.GetGump<PaperDollGump>`, `.RequestUpdateContents`.

**Conditions:** `ReferenceEquals(SelectedObject.Object, entity)`; `entity is Item item`.

**Calls:**
- [`ClassicUO.Game.Managers.UIManager.GetGump`](EN-Runtime-Helpers-7#helper-71c69994389db7f5): `UIManager.GetGump<PaperDollGump>(item.Container)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.UIManager.GetGump`](EN-Runtime-Helpers-D#helper-d385a7d6cddfdb1b): `UIManager.GetGump<PaperDollGump>(item.Container)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static void HideLocally(Entity entity)

        {

            entity.IsLocallyHiddenByScript = true;

            entity.AllowedToDraw = false;

            if (ReferenceEquals(SelectedObject.Object, entity)) SelectedObject.Object = null;

            // Rebuild coverage as well: a hidden robe must expose the shirt below.

            if (entity is Item item)

                UIManager.GetGump<PaperDollGump>(item.Container)?.RequestUpdateContents();

        }
```

<a id="helper-d9a8be7a6f1f9354"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1968`.

`public string JournalColor(int index)`

**Result:** `string`.

**Result:** `GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000"`.

**Calls:** `GetJournalEntry`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

<a id="helper-d1c5e4d2e9f5248f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1965`.

`public string JournalSerial(int index)`

**Result:** `string`.

**Result:** `GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000"`.

**Calls:** `GetJournalEntry`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

<a id="helper-dc85d6b7f60a5bbd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`

Returns the value of the expression below.

**Parameters:** `layer`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2052`.

`public int ObjAtLayer(int layer)`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayer(int layer) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```

<a id="helper-ddf8ee58689cc375"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1412`.

`public void OpenDoor()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(GameActions.OpenDoor)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(GameActions.OpenDoor)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

<a id="helper-da6b3ab7c1fdb4cf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1442`.

`public void QuestRequest()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestQuestMenu(_world))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestQuestMenu(_world))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.RequestQuestMenu`](EN-Runtime-Helpers-9#helper-96d1cfc4560eb863): `GameActions.RequestQuestMenu(_world)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void QuestRequest() => Invoke(() => GameActions.RequestQuestMenu(_world));
```

<a id="helper-d8aa8bddee0bd98d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:700`.

`public void RequestContextMenu(int id)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.OpenPopupMenu((uint)id))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.OpenPopupMenu((uint)id))`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RequestContextMenu(int id) => Invoke(() => GameActions.OpenPopupMenu((uint)id));
```

<a id="helper-d3d5c7d77981178f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`

Checks the conditions below and returns the displayed result.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:922`.

`public int RequestInteractiveObjectInfoTarget()`

**Result:** `int`.

**Result:** `0`.

**Calls:** `Invoke`.

**Conditions:** `!_interactiveCommands`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { bool valid = selected is Entity; string result = valid ? FormatObjectInfo((Entity)selected) : "UO.Info: select an item or mobile; the selected target is not an object."; if (valid) OpenInteractiveInfoGump("C# Object Information", result); PrintInteractiveResult(result); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Info: target an item or mobile."); return 1; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { bool valid = selected is Entity; string result = valid ? FormatObjectInfo((Entity)selected) : "UO.Info: select an item or mobile; the selected target is not an object."; if (valid) OpenInteractiveInfoGump("C# Object Information", result); PrintInteractiveResult(result); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Info: target an item or mobile."); return 1; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatObjectInfo`](EN-Runtime-Helpers-4#helper-497af8d342ce4659): `FormatObjectInfo((Entity)selected)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`](EN-Runtime-Helpers-2#helper-263734bf178089ea): `OpenInteractiveInfoGump("C# Object Information", result)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](EN-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult(result)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](EN-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Info: target an item or mobile.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveObjectInfoTarget()

        {

            if (!_interactiveCommands)

                return 0;



            return Invoke(() =>

            {

                _world.TargetManager.SetTargeting(selected =>

                {

                    bool valid = selected is Entity;

                    string result = valid

                        ? FormatObjectInfo((Entity)selected)

                        : "UO.Info: select an item or mobile; the selected target is not an object.";

                    if (valid)

                        OpenInteractiveInfoGump("C# Object Information", result);

                    PrintInteractiveResult(result);

                }, 0, TargetType.Neutral);

                PrintInteractiveResult("UO.Info: target an item or mobile.");

                return 1;

            });

        }
```

<a id="helper-de55ff118ec40d75"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3753`.

`private void ResetFindResults()`

**Result:** `void`.

**Calls:** `_foundItems.Clear`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void ResetFindResults()

        {

            _findItem = 0;

            _findCount = 0;

            _findFullQuantity = 0;

            _foundItems.Clear();

        }
```

<a id="helper-d2e129ec6a079fc8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1667`.

`public void Resync()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_Resync())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_Resync())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Resync() => Invoke(() => NetClient.Socket.Send_Resync());
```

<a id="helper-d44a4e220647ecf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectObject`

Checks the conditions below and returns the displayed result.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:747`.

`private GameObject SelectObject()`

**Result:** `GameObject`.

**Result:** `selected.Task.GetAwaiter().GetResult()`.

**Calls:** `Invoke`, `selected.Task.Wait`, `selected.TrySetResult`, `_cancellationToken.ThrowIfCancellationRequested`, `selected.Task.GetAwaiter().GetResult`, `selected.Task.GetAwaiter`, `_manager.ReleaseObjectSelection`.

**Conditions:** `!Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`](EN-Runtime-Helpers-9#helper-91def482a5f4b471): `_manager.ReleaseObjectSelection(callback)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private GameObject SelectObject()

        {

            var selected = new TaskCompletionSource<GameObject>(TaskCreationOptions.RunContinuationsAsynchronously);

            Action<GameObject> callback = obj => selected.TrySetResult(obj);

            try

            {

                Invoke(() => _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral));

                while (!selected.Task.Wait(50, _cancellationToken))

                {

                    // Another script or a server target may replace this cursor.

                    if (!Invoke(() => _world.TargetManager.IsCallbackTarget(callback)))

                        selected.TrySetResult(null);

                }

                _cancellationToken.ThrowIfCancellationRequested();

                return selected.Task.GetAwaiter().GetResult();

            }

            finally

            {

                // Do not wait for the game thread during emergency cancellation.

                // Ownership prevents this cleanup from clearing a newer cursor.

                _manager.ReleaseObjectSelection(callback);

            }



        }
```

<a id="helper-d55f5268ccb2cbd3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`

Performs the displayed calls and state updates.

**Parameters:** `type`, `color`, `quantity`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3580`.

`public void SetAutoSellRule(int type, int color, int quantity)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`](EN-Runtime-Helpers-0#helper-02c417b4faec279a): `SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellRule(int type, int color, int quantity) =>

            Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty));
```

<a id="helper-dea455047ce3c896"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1133`.

`public void SetReceivingContainer(int id)`

**Result:** `void`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id) => State.ReceivingContainer = id;
```

<a id="helper-de012349ac43ec5f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`

Checks the conditions below and returns the displayed result.

**Parameters:** `skillId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2065`.

`public int UseSkill(int skillId)`

**Result:** `int`.

**Result:** `0`; `1`.

**Calls:** `IsOnline`, `Invoke`.

**Conditions:** `skillId <= 0 || IsOnline() == 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.UseSkill(skillId - 1))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.UseSkill(skillId - 1))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.UseSkill`](EN-Runtime-Helpers-4#helper-4b7402d2aadcd519): `GameActions.UseSkill(skillId - 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(int skillId)

        {

            if (skillId <= 0 || IsOnline() == 0)

                return 0;

            Invoke(() => GameActions.UseSkill(skillId - 1));

            return 1;

        }
```

<a id="helper-d350bc2bf683581e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`

Checks the conditions below and returns the displayed result.

**Parameters:** `triggerId`, `timeoutMs`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2737`.

`public int WaitGumpSelect(int triggerId, int timeoutMs)`

**Result:** `int`.

**Result:** `1`; `0`.

**Calls:** `Invoke`, `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `Wait`, `Error`.

**Conditions:** `sent != 0`; `DateTime.UtcNow >= timeout`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ServerGumpsUnsafe().ToHashSet())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ServerGumpsUnsafe().ToHashSet())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](EN-Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(50)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.WaitGump: timeout waiting to select button {triggerId}")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int WaitGumpSelect(int triggerId, int timeoutMs)

        {

            HashSet<Gump> existing = Invoke(() => ServerGumpsUnsafe().ToHashSet());

            DateTime timeout = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));

            do

            {

                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty));

                if (sent != 0)

                    return 1;

                if (DateTime.UtcNow >= timeout)

                    break;

                Wait(50);

            }

            while (true);

            Error($"UO.WaitGump: timeout waiting to select button {triggerId}");

            return 0;

        }
```

<a id="helper-d385a7d6cddfdb1b"></a>
## `ClassicUO.Game.Managers.UIManager.GetGump`

Checks the conditions below and returns the displayed result.

**Parameters:** `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:307`.

`public static Gump GetGump(uint serial)`

**Result:** `Gump`.

**Result:** `c as Gump`; `null`.

**Conditions:** `!c.IsDisposed && c.LocalSerial == serial`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public static Gump GetGump(uint serial)
        {
            for (LinkedListNode<Gump> last = Gumps.Last; last != null; last = last.Previous)
            {
                Control c = last.Value;

                if (!c.IsDisposed && c.LocalSerial == serial)
                {
                    return c as Gump;
                }
            }

            return null;
        }
```

<a id="helper-df6deda2a1784b29"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ApplyDisconnectPauseState`

Performs the displayed calls and state updates.

**Parameters:** `paused`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:891`.

`private void ApplyDisconnectPauseState(bool paused)`

**Result:** `void`.

**Calls:** `Interlocked.Exchange`, `script.SetDisconnectPause`, `MarkRuntimeStateChanged`.

**Conditions:** `Interlocked.Exchange(ref _appliedDisconnectPause, desired) == desired`; `changedRunningState`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void ApplyDisconnectPauseState(bool paused)
        {
            int desired = paused ? 1 : 0;
            if (Interlocked.Exchange(ref _appliedDisconnectPause, desired) == desired)
                return;

            bool changedRunningState = false;
            foreach (YokoRunningScript script in _running.Values)
            {
                script.SetDisconnectPause(paused);
                changedRunningState = true;
            }

            if (changedRunningState)
                MarkRuntimeStateChanged();
        }
```

<a id="helper-d514cf7bacd1662e"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.CancelNextServerTarget`

Performs the displayed calls and state updates.

**Parameters:** `owner`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3311`.

`internal void CancelNextServerTarget(CancellationToken owner)`

**Result:** `void`.

**Calls:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.TryDequeue`, `HasServerTargetCursor`, `_world.TargetManager.CancelTarget`, `_pendingTargets.Enqueue`.

**Conditions:** `HasServerTargetCursor()`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.HasServerTargetCursor`](EN-Runtime-Helpers-F#helper-f71902e6e1bf378b): `HasServerTargetCursor()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void CancelNextServerTarget(CancellationToken owner)
        {
            lock (_pendingTargetLock)
            {
                owner.ThrowIfCancellationRequested();
                while (_pendingTargets.TryDequeue(out _)) { }
                if (HasServerTargetCursor()) _world.TargetManager.CancelTarget();
                else _pendingTargets.Enqueue(new PendingTarget(0, owner, cancel: true));
            }
        }
```

<a id="helper-d3eae68c6c4c13a8"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.FindProcedure`

Checks the conditions below and returns the displayed result.

**Parameters:** `key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3871`.

`internal YokoProcedureInfo FindProcedure(string key)`

**Result:** `YokoProcedureInfo`.

**Result:** `null`; `indexed`; `exact`; `byName.Length == 1 ? byName[0] : null`.

**Calls:** `string.IsNullOrWhiteSpace`, `key.Trim`, `lookup.StartsWith`, `lookup.Substring(5).Trim`, `lookup.Substring`, `lookup.EndsWith`, `lookup.Substring(0, lookup.Length - 2).Trim`, `lookup.IndexOf`.

**Conditions:** `string.IsNullOrWhiteSpace(key)`; `lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`; `lookup.EndsWith("()", StringComparison.Ordinal)`; `subIndex >= 0`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal YokoProcedureInfo FindProcedure(string key)
        {
            if (string.IsNullOrWhiteSpace(key))
            {
                return null;
            }

            string lookup = key.Trim();
            if (lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase))
            {
// …
            if (lookup.EndsWith("()", StringComparison.Ordinal))
// …
            if (subIndex >= 0)
// …
                if (nameEnd > nameStart)
// …
                if (_proceduresByKey.TryGetValue(lookup, out YokoProcedureInfo indexed))
                    return indexed;
// …
                if (exact != null)
// …
                    return exact;
// …
                if (byName.Length != 0) return byName.Length == 1 ? byName[0] : null;
// …
            if (TryGetSelectedAutoloadActionProcedures(RequestedAutoloadPath(), out var selected))
// …
                if (exact != null) return exact;
// …
                return byName.Length == 1 ? byName[0] : null;
// …
            return null;
// …
```

The source file contains the complete code; exact excerpts follow.

<a id="helper-d42f2d802205411c"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.MatchesProcedureSelector`

Checks the conditions below and returns the displayed result.

**Parameters:** `selector`, `key`, `name`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:93`.

`private static bool MatchesProcedureSelector(string selector, string key, string name = null)`

**Result:** `bool`.

**Result:** `true`; `false`; `string.Equals(selector, declaredName, StringComparison.OrdinalIgnoreCase)`.

**Calls:** `string.Equals`, `string.IsNullOrEmpty`, `selector.Contains`, `key.LastIndexOf`, `key.Substring`, `declaredName.LastIndexOf`, `declaredName.Substring`.

**Conditions:** `string.Equals(selector, key, StringComparison.OrdinalIgnoreCase)
                || string.Equals(selector, name, StringComparison.OrdinalIgnoreCase)`; `string.IsNullOrEmpty(key) || selector.Contains("::", StringComparison.Ordinal)`; `split < 0`; `occurrence > 0`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static bool MatchesProcedureSelector(string selector, string key, string name = null)
        {
            if (string.Equals(selector, key, StringComparison.OrdinalIgnoreCase)
                || string.Equals(selector, name, StringComparison.OrdinalIgnoreCase))
                return true;
            if (string.IsNullOrEmpty(key) || selector.Contains("::", StringComparison.Ordinal))
                return false;
            int split = key.LastIndexOf("::", StringComparison.Ordinal);
            if (split < 0)
                return false;
            string declaredName = key.Substring(split + 2);
            int occurrence = declaredName.LastIndexOf('#');
            if (occurrence > 0)
                declaredName = declaredName.Substring(0, occurrence);
            return string.Equals(selector, declaredName, StringComparison.OrdinalIgnoreCase);
        }
```

<a id="helper-d9d955156b40a8e3"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.PrepareForReconnect`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:767`.

`internal void PrepareForReconnect()`

**Result:** `void`.

**Calls:** `ApplyDisconnectPauseState`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ApplyDisconnectPauseState`](EN-Runtime-Helpers-D#helper-df6deda2a1784b29): `ApplyDisconnectPauseState(pause)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal void PrepareForReconnect()
        {
            bool pause = PauseScriptsOnDisconnect;
            _pauseScriptsOnDisconnect = pause;
            // Disconnect is deferred until World.Update returns. Keep the gate
            // closed during that frame, while World.InGame is still true.
            _disconnectTransitionPending = true;
            ApplyDisconnectPauseState(pause);
        }
```

<a id="helper-de2029192bb5e4e4"></a>
## `InjectionScript.Runtime.InjectionApi.Wait`

Performs the displayed calls and state updates.

**Parameters:** `milliseconds`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:55`.

`public void Wait(int milliseconds)`

**Result:** `void`.

**Calls:** `nameof`, `.Invoke`, `timerWait`, `bridge.Wait`, `Thread.Sleep`.

**Conditions:** `milliseconds<0`; `timerWait!=null`; `bridge!=null`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(milliseconds)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Wait(int milliseconds)
        {
            if(milliseconds<0)throw new ArgumentOutOfRangeException(nameof(milliseconds));
            checkpoint?.Invoke();
            if(timerWait!=null)timerWait(milliseconds);else if(bridge!=null)bridge.Wait(milliseconds);else Thread.Sleep(milliseconds);
            checkpoint?.Invoke();
        }
```

<a id="helper-d4ce478e011542e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Attack`

Performs the displayed calls and state updates.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3924`.

`public void Attack(string id)`

**Result:** `void`.

**Calls:** `Attack`, `GetObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](EN-Runtime-Helpers-9#helper-92d9eb895bcff1af): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<a id="helper-ddfeb819996655c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`

Performs the displayed calls and state updates.

**Parameters:** `subscription`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6070`.

`private void CaptureLegacyEventSnapshot(LegacyEventSubscription subscription)`

**Result:** `void`.

**Calls:** `bridge.GetHP`, `bridge.Dead`, `subscription.KnownMobiles.Clear`, `bridge.GetMobiles`, `Array.Empty<int>`, `subscription.KnownMobiles.Add`.

**Conditions:** `serial != 0 && serial != bridge.Self`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](EN-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](EN-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](EN-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](EN-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](EN-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void CaptureLegacyEventSnapshot(LegacyEventSubscription subscription)

        {

            subscription.LastHp = bridge.GetHP(bridge.Self);

            subscription.LastMana = bridge.Mana;

            subscription.LastStamina = bridge.Stamina;

            subscription.LastDead = bridge.Dead();

            subscription.KnownMobiles.Clear();

            foreach (int serial in bridge.GetMobiles() ?? Array.Empty<int>())

                if (serial != 0 && serial != bridge.Self)

                    subscription.KnownMobiles.Add(serial);

        }
```

<a id="helper-d60653e1e790917d"></a>
## `InjectionScript.Runtime.InjectionApiUO.CircleTrans`

Performs the displayed calls and state updates.

**Parameters:** `enabled`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3785`.

`public void CircleTrans(int enabled)`

**Result:** `void`.

**Calls:** `bridge.CircleTrans`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](EN-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<a id="helper-da4d05de92803668"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`

Performs the displayed calls and state updates.

**Parameters:** `typeValue`, `colorValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3411`.

`void AddEntry(InjectionValue typeValue, InjectionValue colorValue)`

**Result:** `void`.

**Calls:** `types.Add`, `ResolveType`, `colors.Add`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
void AddEntry(InjectionValue typeValue, InjectionValue colorValue)

            {

                types.Add(ResolveType(typeValue));

                colors.Add(NumberConversions.ToInt(colorValue));

            }
```

<a id="helper-d2dcfa8f8037ede2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindType`

Checks the conditions below and returns the displayed result.

**Parameters:** `typeValue`, `colorValue`, `containerValue`, `distanceValue`, `notorietyValue`, `nearestValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4739`.

`private InjectionValue CompactFindType(InjectionValue typeValue, InjectionValue colorValue,

            InjectionValue containerValue, InjectionValue distanceValue, InjectionValue notorietyValue,

            InjectionValue nearestValue)`

**Result:** `InjectionValue`.

**Result:** `serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial))`; `fallback == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(fallback))`.

**Calls:** `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`, `ResolveCompactDistance`, `ToBoolean`, `ParseIntMask`, `FindFilteredMobileSerial`, `bridge.GetFindVertical`.

**Conditions:** `container <= 1 || hasNotorietyFilter`; `serial != 0 || hasNotorietyFilter`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](EN-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(containerValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](EN-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](EN-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(nearestValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](EN-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](EN-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(type, notorietyValue, distance, nearest, bridge.GetFindVertical(), color, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](EN-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, container, distance, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(fallback)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactFindType(InjectionValue typeValue, InjectionValue colorValue,

            InjectionValue containerValue, InjectionValue distanceValue, InjectionValue notorietyValue,

            InjectionValue nearestValue)

        {

            int type = ResolveType(typeValue);

            int color = NumberConversions.ToInt(colorValue);

            int container = ConvertContainer(containerValue);

            int distance = ResolveCompactDistance(distanceValue);

            bool nearest = ToBoolean(nearestValue);



            // Notoriety only exists on Mobile.  Extended FindType therefore scans

            // World.Mobiles when a notoriety filter is supplied (or when the type

            // itself resolves to a mobile body on the ground/default world scope).

            HashSet<int> notorieties = ParseIntMask(notorietyValue);

            bool hasNotorietyFilter = notorieties.Count > 0;

            if (container <= 1 || hasNotorietyFilter)

            {

                int serial = FindFilteredMobileSerial(type, notorietyValue, distance, nearest,

                    bridge.GetFindVertical(), color, false);

                if (serial != 0 || hasNotorietyFilter)

                    return serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial));

            }



            // Preserve legacy item/container behavior when no mobile matched.

            int fallback = bridge.FindType(type, color, container, distance, false);

            return fallback == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(fallback));

        }
```

<a id="helper-dd2a40ad4508835a"></a>
## `InjectionScript.Runtime.InjectionApiUO.EquipmentClassRule.Matches`

Returns the value of the expression below.

**Parameters:** `worn`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:20`.

`internal bool Matches(HashSet<int> worn)`

**Result:** `bool`.

**Result:** `worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn))`.

**Calls:** `Forbidden.Overlaps`, `Required.All`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal bool Matches(HashSet<int> worn)
                => worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn));
```

<a id="helper-dead15661a0b61b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1662`.

**Result:** `CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False`; `InjectionValue.True`; `InjectionValue.False`.

**Conditions:** `arguments[0].Kind == InjectionValueKind.String`; `castAccepted != 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](EN-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](EN-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](EN-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](EN-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<a id="helper-d4ab0f2e13bebcc3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1644`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](EN-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<a id="helper-df1c1690ada1d527"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1547`.

**Result:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetDropDelay())`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](EN-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](EN-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a id="helper-defb9d7b84fbdaf5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1637`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](EN-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<a id="helper-de65dd14de7e6575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1261`.

**Result:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)))`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-d349da02eec52ab6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1575`.

**Result:** `new InjectionValue(bridge.GetDir(Arg(0)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](EN-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<a id="helper-d43a5d5e58f4574b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1592`.

**Result:** `StringArray(bridge.GetLastMenuItems())`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](EN-Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<a id="helper-d1ff5c2d53324701"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1342`.

**Result:** `new InjectionValue(state.RunUnmountTimer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<a id="helper-dd8d0b18b0a64089"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1459`.

**Result:** `new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](EN-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<a id="helper-d9c13e4475dd62d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2036`.

**Result:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](EN-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<a id="helper-d046fb270cdbc90f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1375`.

**Result:** `new InjectionValue(bridge.Mana)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](EN-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<a id="helper-d6f4fb62dbe5bb03"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1588`.

**Result:** `new InjectionValue(bridge.MenuPresent())`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](EN-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<a id="helper-d00762d3636a1d0e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1584`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](EN-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-dda0275558da7740"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1527`.

**Result:** `InjectionValue.Unit`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](EN-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-d6e629239f63f115"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1311`.

**Result:** `new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<a id="helper-d6dec8cab8ecb4b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2825`.

`string Text(int index)`

**Result:** `string`.

**Result:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**Calls:** `arguments[index].ToString`.

**Calls:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-dd4b65ede3d144f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2946`.

**Conditions:** `arguments.Length > 1`; `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a id="helper-d3563e5a8bb96ad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2954`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](EN-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a id="helper-d3a33f11dfa9fd9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2950`.

**Conditions:** `arguments.Length > 0`.

**Calls:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](EN-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<a id="helper-d9141fe30e2b7e6a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Returns the value of the expression below.

**Parameters:** `stateFilter`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3657`.

`public int FindMobile(InjectionValue stateFilter)`

**Result:** `int`.

**Calls:** `FindMobile`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](EN-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a id="helper-d377d3de4a07781d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListSize`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3283`.

`public int GListSize()`

**Result:** `int`.

**Result:** `globalList.Count`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<a id="helper-d7cf481b45ce31a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Returns the value of the expression below.

**Parameters:** `timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3745`.

`public int GetPing(InjectionValue timeout)`

**Result:** `int`.

**Result:** `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.

**Calls:** `bridge.GetPing`, `Math.Max`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](EN-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<a id="helper-db36dc7962fed657"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3737`.

`public int GetQuantity(int id)`

**Result:** `int`.

**Result:** `bridge.GetQuantity(id)`.

**Calls:** `bridge.GetQuantity`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](EN-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a id="helper-d2824ca78fc824ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3561`.

`public int GetX(int id)`

**Result:** `int`.

**Result:** `bridge.GetX(id)`.

**Calls:** `bridge.GetX`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](EN-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```

<a id="helper-d270ddca2ddf12db"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3228`.

`public int GumpExists(InjectionValue id)`

**Result:** `int`.

**Result:** `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.

**Calls:** `bridge.GumpExists`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](EN-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a id="helper-dbe2274817a55478"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Returns the value of the expression below.

**Parameters:** `pattern`, `startTime`, `endTime`, `limit`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5382`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Result:** `int`.

**Calls:** `InJournalBetweenTimesCore`, `Math.Max`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](EN-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

<a id="helper-dc5c2005cb4a8ac5"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

Checks the conditions below and returns the displayed result.

**Parameters:** `timestamp`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5515`.

`private int JournalEntryTime(double timestamp)`

**Result:** `int`.

**Result:** `-1`; `0`; `milliseconds >= int.MaxValue ? int.MaxValue : (int)milliseconds`.

**Calls:** `DateTime.FromOADate`.

**Conditions:** `timestamp <= 0d`; `milliseconds <= 0d`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private int JournalEntryTime(double timestamp)

        {

            if (timestamp <= 0d)

                return -1;



            try

            {

                double milliseconds = (DateTime.FromOADate(timestamp) - runtimeStartTime).TotalMilliseconds;

                if (milliseconds <= 0d)

                    return 0;

                return milliseconds >= int.MaxValue ? int.MaxValue : (int)milliseconds;

            }

            catch (ArgumentException)

            {

                return -1;

            }

        }
```

<a id="helper-dd5498a9e1de6347"></a>
## `InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`

Performs the displayed calls and state updates.

**Parameters:** `kind`, `id`, `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3123`.

`private void QueueGumpControl(string kind, int id, string value)`

**Result:** `void`.

**Calls:** `automation.QueueGumpControl`, `bridge.SetGumpValue`.

**Conditions:** `bridge is IApiGumpAutomation automation`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](EN-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, kind, id, value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void QueueGumpControl(string kind, int id, string value)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);

            else bridge.SetGumpValue(-1, kind, id, value);

        }
```

<a id="helper-dd3b909aab902f33"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`

These functions register the API. They do not run again for every command call.

**Parameters:** `serial`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1017`.

`int IsDeadState(int serial)`

**Result:** `int`.

**Result:** `0`; `serial == bridge.Self ? bridge.Dead() : bridge.IsDead(serial)`.

**Calls:** `bridge.Dead`, `bridge.IsDead`.

**Conditions:** `serial <= 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](EN-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](EN-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
int IsDeadState(int serial)

            {

                if (serial <= 0)

                    return 0;

                return serial == bridge.Self ? bridge.Dead() : bridge.IsDead(serial);

            }
```

<a id="helper-d550dc34614cab80"></a>
## `InjectionScript.Runtime.InjectionApiUO.SaveConfig`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5970`.

`public void SaveConfig()`

**Result:** `void`.

**Calls:** `bridge.SaveConfig`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](EN-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<a id="helper-dc807891033dd955"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5920`.

`public int Snap()`

**Result:** `int`.

**Result:** `bridge.Snap(null, 100, true)`.

**Calls:** `bridge.Snap`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a id="helper-df92ca5d6a13eed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Returns the value of the expression below.

**Parameters:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5921`.

`public int Snap(string name)`

**Result:** `int`.

**Result:** `bridge.Snap(name, 100, true)`.

**Calls:** `bridge.Snap`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](EN-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a id="helper-da043bae27ec249f"></a>
## `InjectionScript.Runtime.InjectionApiUO.StringArray`

Returns the value of the expression below.

**Parameters:** `values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2514`.

`private static InjectionValue StringArray(IEnumerable<string> values)`

**Result:** `InjectionValue`.

**Result:** `new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray())`.

**Calls:** `(values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray`, `(values ?? Array.Empty<string>()).Select`, `Array.Empty<string>`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue StringArray(IEnumerable<string> values)

            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-da88028ce0608a94"></a>
## `InjectionScript.Runtime.InjectionApiUO.Timer`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5926`.

`public int Timer()`

**Result:** `int`.

**Result:** `(int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d))`.

**Calls:** `Math.Max`, `Math.Min`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

<a id="helper-d641fd02d4c58eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToBoolean`

Checks the conditions below and returns the displayed result.

**Parameters:** `value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5105`.

`private static bool ToBoolean(InjectionValue value)`

**Result:** `bool`.

**Result:** `flag`; `NumberConversions.ToInt(value) != 0`.

**Calls:** `(value.String ?? string.Empty).Trim`, `bool.TryParse`, `NumberConversions.ToInt`.

**Conditions:** `value.Kind == InjectionValueKind.String`; `bool.TryParse(text, out bool flag)`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private static bool ToBoolean(InjectionValue value)

        {

            if (value.Kind == InjectionValueKind.String)

            {

                string text = (value.String ?? string.Empty).Trim();

                if (bool.TryParse(text, out bool flag))

                    return flag;

            }

            return NumberConversions.ToInt(value) != 0;

        }
```

<a id="helper-d0dfc6c856a680b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryGetObject`

Checks the conditions below and returns the displayed result.

**Parameters:** `name`, `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3853`.

`public bool TryGetObject(string name, out int id)`

**Result:** `bool`.

**Result:** `true`; `false`.

**Calls:** `name.Equals`, `bridge.GetLastObject`, `bridge.GetLastContainer`, `objects.TryGet`, `NumberConversions.TryStr2Int`.

**Conditions:** `name.Equals("finditem", StringComparison.OrdinalIgnoreCase) && bridge.FindItem != 0`; `name.Equals("self", StringComparison.OrdinalIgnoreCase)`; `name.Equals("lastcorpse", StringComparison.OrdinalIgnoreCase)`; `name.Equals("lasttarget", StringComparison.OrdinalIgnoreCase)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](EN-Runtime-Helpers-8#helper-812b8fce4650610a): `bridge.GetLastContainer()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](EN-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out var value)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](EN-Runtime-Helpers-7#helper-7a3c45512ac91231): `bridge.FindItem`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`](EN-Runtime-Helpers-7#helper-7ed422daabc82f70): `bridge.LastCorpse`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](EN-Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](EN-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool TryGetObject(string name, out int id)

        {

            id = -1;

            if (name.Equals("finditem", StringComparison.OrdinalIgnoreCase) && bridge.FindItem != 0)

                id = bridge.FindItem;

            if (name.Equals("self", StringComparison.OrdinalIgnoreCase))

                id = bridge.Self;

            if (name.Equals("lastcorpse", StringComparison.OrdinalIgnoreCase))

                id = bridge.LastCorpse;

            if (name.Equals("lasttarget", StringComparison.OrdinalIgnoreCase))

                id = bridge.LastTarget;

            if (name.Equals("lastattack", StringComparison.OrdinalIgnoreCase))

                id = bridge.LastAttack;

            if (name.Equals("lastobject", StringComparison.OrdinalIgnoreCase))

                id = bridge.GetLastObject();

            if (name.Equals("lastcontainer", StringComparison.OrdinalIgnoreCase))

                id = bridge.GetLastContainer();

            if (name.Equals("laststatus", StringComparison.OrdinalIgnoreCase))

                id = bridge.LastStatus;

            if (name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

                id = bridge.Backpack;



            if (objects.TryGet(name, out var value))

                id = value;



            if (NumberConversions.TryStr2Int(name, out value))

                id = value;



            if (id > -1)

                return true;



            id = 0;

            return false;

        }
```

<a id="helper-da19ac93a6652c26"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryResolveClassRules`

Checks the conditions below and returns the displayed result.

**Parameters:** `mask`, `rules`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:98`.

`private bool TryResolveClassRules(InjectionValue mask, out EquipmentClassRule[] rules)`

**Result:** `bool`.

**Result:** `true`; `false`.

**Calls:** `(mask.String ?? string.Empty).Trim`, `raw.Equals`, `raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select(s => new InjectionValue(s.Trim())).ToArray`, `raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select`, `raw.Split`, `classRules.TryGetValue`, `(value.String ?? string.Empty).Trim`, `resolved.Contains`.

**Conditions:** `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any
                || mask.Kind == InjectionValueKind.Integer && mask.Integer == -1`; `mask.Kind == InjectionValueKind.String`; `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)
                    || raw.Equals("all", StringComparison.OrdinalIgnoreCase)`; `mask.Kind != InjectionValueKind.Array || mask.Array.Length == 0`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private bool TryResolveClassRules(InjectionValue mask, out EquipmentClassRule[] rules)
        {
            rules = null;
            if (mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any
                || mask.Kind == InjectionValueKind.Integer && mask.Integer == -1) return true;
            if (mask.Kind == InjectionValueKind.String)
            {
                string raw = (mask.String ?? string.Empty).Trim();
                if (raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)
                    || raw.Equals("all", StringComparison.OrdinalIgnoreCase)) return true;
                mask = new InjectionValue(raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select(s => new InjectionValue(s.Trim())).ToArray());
            }
            if (mask.Kind != InjectionValueKind.Array || mask.Array.Length == 0) return false;
            var resolved = new List<EquipmentClassRule>();
            lock (classRulesSync)
            {
                foreach (InjectionValue value in mask.Array)
                {
                    if (value.Kind != InjectionValueKind.String
                        || !classRules.TryGetValue((value.String ?? string.Empty).Trim(), out EquipmentClassRule rule)) return false;
                    if (!resolved.Contains(rule)) resolved.Add(rule);
                }
            }
            rules = resolved.ToArray();
            return true;
        }
```

<a id="helper-d554c24c718b2f64"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Returns the value of the expression below.

**Parameters:** `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3974`.

`public int UseType(int type)`

**Result:** `int`.

**Result:** `UseType(type, -1)`.

**Calls:** `UseType`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](EN-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a id="helper-df4f6aff12c81042"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitGump`

Performs the displayed calls and state updates.

**Parameters:** `triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3105`.

`public void WaitGump(string triggerId)`

**Result:** `void`.

**Calls:** `(triggerId ?? string.Empty).Trim`, `text.Contains`, `text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray`, `text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select`, `text.Split`, `CompactWaitGump`, `WaitGump`, `NumberConversions.ToInt`.

**Conditions:** `text.Contains('|') || text.Contains(',')`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](EN-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](EN-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(string triggerId)

        {

            string text = (triggerId ?? string.Empty).Trim();

            if (text.Contains('|') || text.Contains(','))

            {

                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray();

                CompactWaitGump(chain);

                return;

            }

            WaitGump(NumberConversions.ToInt(triggerId));

        }
```

<a id="helper-d4c5fc651b84da08"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4181`.

`public void WaitTargetSelf()`

**Result:** `void`.

**Calls:** `WaitTargetObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](EN-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<a id="helper-de42215e00170610"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Result:** `bridge.Followers`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](EN-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-d5cdfc18df78e077"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`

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

<a id="helper-dccedb2ab265720d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:841`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactNewMoveXY(values))`.

**Calls:** `CompactNewMoveXY`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](EN-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a id="helper-d35b2334249500dc"></a>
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

<a id="helper-d11307f8bb1ac9c9"></a>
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

<a id="helper-d7ecc654c635a9e4"></a>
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

<a id="helper-d27c0376e06b53de"></a>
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

<a id="helper-ded22418210aa33d"></a>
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

<a id="helper-d63df6285de649f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Result:** `value`.

**Result:** `getter(GetObject(value))`.

**Calls:** `getter`, `GetObject`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-d7ddb55b1954e5a9"></a>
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

<a id="helper-d102ef4abc7e6e44"></a>
## `InjectionScript.Runtime.InjectionRuntime.Checkpoint`

Performs the displayed calls and state updates.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:34`.

`private void Checkpoint()`

**Result:** `void`.

**Calls:** `.Invoke`, `.ThrowIfCancellationRequested`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
private void Checkpoint(){cancellation?.Invoke()?.ThrowIfCancellationRequested();checkpoint?.Invoke();cancellation?.Invoke()?.ThrowIfCancellationRequested();}
```

<a id="helper-d49ac42dff61a3a7"></a>
## `InjectionScript.Runtime.InjectionValue.ConvertTo`

Returns the value of the expression below.

**Parameters:** `targetKind`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:93`.

`internal object ConvertTo(InjectionValueKind targetKind)`

**Result:** `object`.

**Result:** `this`; `(int)this`; `(double)this`; `(string)this`; `(InjectionValue[])this`; `(InjectionObject)this`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal object ConvertTo(InjectionValueKind targetKind)

        {

            switch (targetKind)

            {

                case InjectionValueKind.Any:

                    return this;

                case InjectionValueKind.Integer:

                    return (int)this;

                case InjectionValueKind.Decimal:

                    return (double)this;

                case InjectionValueKind.String:

                    return (string)this;

                case InjectionValueKind.Array:

                    return (InjectionValue[])this;

                case InjectionValueKind.Object:

                    return (InjectionObject)this;

                case InjectionValueKind.Unit:

                    return null;

                default:

                    throw new InvalidCastException($"Cannot convert {this.Kind} to {targetKind}.");

            }

        }
```

<a id="helper-d277bd32545f6cd4"></a>
## `InjectionScript.Runtime.Metadata.NativeSubrutineExists`

Returns the value of the expression below.

**Parameters:** `name`, `argumentCount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:21`.

`public bool NativeSubrutineExists(string name,int argumentCount)`

**Result:** `bool`.

**Result:** `nativeSubrutines.Exists(name,argumentCount)`.

**Calls:** `nativeSubrutines.Exists`.

**Calls:**
- [`InjectionScript.Runtime.NativeSubrutineMetadata.Exists`](EN-Runtime-Helpers-D#helper-d414b24f94857f42): `nativeSubrutines.Exists(name,argumentCount)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public bool NativeSubrutineExists(string name,int argumentCount) => nativeSubrutines.Exists(name,argumentCount);
```

<a id="helper-d414b24f94857f42"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Exists`

Returns the value of the expression below.

**Parameters:** `name`, `argumentCount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:69`.

`internal bool Exists(string name, int argumentCount)`

**Result:** `bool`.

**Result:** `byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount)`.

**Calls:** `byName.TryGetValue`, `arities.ContainsKey`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
internal bool Exists(string name, int argumentCount)
            => byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount);
```

<a id="helper-dab7f422de5f5bc2"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`

Returns the value of the expression below.

**Parameters:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:26`.

`public IgnoreTypeFilter FilterFor(string name)`

**Result:** `IgnoreTypeFilter`.

**Result:** `!string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty`.

**Calls:** `string.IsNullOrWhiteSpace`, `lists.TryGetValue`, `name.Trim`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public IgnoreTypeFilter FilterFor(string name)
        {
            lock (sync)
                return !string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty;
        }
```
