[Українська](Runtime-Helpers-D) · [Русский](RU-Runtime-Helpers-D) · [English](EN-Runtime-Helpers-D) · [Deutsch](DE-Runtime-Helpers-D) · [Français](FR-Runtime-Helpers-D) · [Italiano](IT-Runtime-Helpers-D) · [Español](ES-Runtime-Helpers-D) · [繁體中文](ZH-TW-Runtime-Helpers-D) · [日本語](JA-Runtime-Helpers-D) · [한국어](KO-Runtime-Helpers-D)

# Funzioni ausiliarie D

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-dd3e92df29981fde"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Start`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, params string[] arguments`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:177`.

`public bool Start(string name, params string[] arguments)`

**Risultato:** `bool`.

**Condizioni:**

- `!routines.TryGetValue(name, out routine!)`
- `active.Any(call => call.Name.Equals(name, StringComparison.OrdinalIgnoreCase))`
- `!IsDisposed`

**Chiamate:**

- [`Verify`](IT-Runtime-Helpers-1#helper-10c404164737c275)
- `(name ?? "").Trim`
- `routines.TryGetValue`
- `nameof`
- `active.Any`
- `call.Name.Equals`
- `active.Add`
- `arguments.Clone`
- `Task.Run`
- [`BindWorker`](IT-Runtime-Helpers-F#helper-f8f3f61b41dd19dd)
- `checkpoint`
- `routine.Handler(values).ConfigureAwait`
- `routine.Handler`
- `failures.Enqueue`
- `active.Remove`
- `invocation.Cancellation.Cancel`
- `invocation.Cancellation.Dispose`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public bool Start(string name, params string[] arguments)
    {
        Verify();
        ArgumentNullException.ThrowIfNull(arguments);
        // Validate and copy before reserving a name or a file admission slot.
        // A rejected argument must not strand either resource across runs.
        var values = (string[])arguments.Clone();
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
        // Reserve in Start order, before scheduling a worker. The await remains
        // cancellable and never blocks the calling script or the game thread.
        ValueTask<IDisposable?> admission;
        try
        {
            admission = events is ICSharpProcedureScheduler scheduler
                ? scheduler.AcquireProcedureAsync(invocation.Token)
                : new ValueTask<IDisposable?>((IDisposable?)null);
            // A synchronously known policy conflict is reported to the caller,
            // not left as an apparently running child which can never start.
            // Rewrap completed values so an IValueTaskSource is consumed once.
            if (admission.IsCompleted)
                admission = new ValueTask<IDisposable?>(admission.GetAwaiter().GetResult());
        }
        catch
        {
            lock (sync) active.Remove(invocation);
            invocation.Cancellation.Dispose();
            throw;
        }
        async Task ReleaseUnscheduledAdmissionAsync()
        {
            try { (await admission.ConfigureAwait(false))?.Dispose(); }
            catch (OperationCanceledException) { }
            catch (Exception error) { if (!IsDisposed) failures.Enqueue(new(name, error)); }
            finally { invocation.Cancellation.Dispose(); }
        }
        try
        {
            _ = Task.Run(async () =>
            {
                using var context = BindWorker();
                currentInvocation.Value = invocation;
                IDisposable? admissionLease = null;
                try
                {
                    admissionLease = await admission.ConfigureAwait(false);
                    using var admissionContext = CSharpProcedureGate.BindAdmission(admissionLease);
                    Verify(); checkpoint(); Verify();
                    await routine.Handler(values).ConfigureAwait(false);
                    Verify();
                }
                catch (OperationCanceledException) when (token.IsCancellationRequested || invocation.Cancellation.IsCancellationRequested || IsDisposed) { }
                catch (Exception error) { if (!IsDisposed) failures.Enqueue(new(name, error)); }
                finally
                {
                    admissionLease?.Dispose();
                    currentInvocation.Value = null;
                    lock (sync) active.Remove(invocation);
                    invocation.Cancellation.Cancel();
                    invocation.Cancellation.Dispose();
                }
            });
        }
        catch
        {
            // A scheduler failure means no worker owns the admission awaitable.
            // Cancel pending acquisition and release a completed lease without
            // blocking the caller or hiding the original scheduling exception.
            lock (sync) active.Remove(invocation);
            try { invocation.Cancellation.Cancel(); }
            catch (Exception error) { if (!IsDisposed) failures.Enqueue(new(name, error)); }
            _ = ReleaseUnscheduledAdmissionAsync();
            throw;
        }
        return true;
    }
```


<a id="helper-db1e8278040d6340"></a>
## `ClassicUO.Configuration.ProfileManager.UnLoadProfile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:563`.

`public static void UnLoadProfile()`

**Risultato:** `void`.

**Chiamate:**

- [`ClientFontManager.Invalidate`](IT-Runtime-Helpers-F#helper-f9404e7d91891691)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `ushort g`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:276`.

`public static bool IsRock(ushort g)`

**Risultato:** `bool`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string text, ref byte font, ref bool unicode`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:475`.

`private static void NormalizeLocalDisplayFont(string text, ref byte font, ref bool unicode)`

**Risultato:** `void`.

**Condizioni:**

- `fonts == null`

**Chiamate:**

- `ResolveLocalDisplayFont`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:760`.

`public static void RequestProfile(uint serial)`

**Risultato:** `void`.

**Chiamate:**

- `Socket.Send_ProfileRequest`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static void RequestProfile(uint serial)
        {
            Socket.Send_ProfileRequest(serial);
        }
```


<a id="helper-d40a88a7d6ca9cc8"></a>
## `ClassicUO.Game.GameActions.SendAbility`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world, byte idx, bool primary`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:954`.

`private static void SendAbility(World world, byte idx, bool primary)`

**Risultato:** `void`.

**Condizioni:**

- `(world.ClientLockedFeatures.Flags & LockedFeatureFlags.AOS) == 0`
- `primary`

**Chiamate:**

- `Socket.Send_StunRequest`
- `Socket.Send_DisarmRequest`
- `Socket.Send_UseCombatAbility`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world, uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameObjects/Item.cs:178`.

`public static Item Create(World world, uint serial)`

**Risultato:** `Item`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1435`.

`public void CancelWaitTarget()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```


<a id="helper-df67821e71bcc138"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2340`.

`public void ClearChatUserIgnore()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ClearChatUserIgnore() => Invoke(_world.Journal.ClearBadNewbieIgnoredUsers);
```


<a id="helper-d8671edf399a1709"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2707`.

`public void ClearMapFigures()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ClearMapFigures() => Invoke(WorldMapGump.ClearBadNewbieMapFigures);
```


<a id="helper-d974c43074e2aa90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:958`.

`public int[] ClientTargetResponse()`

**Risultato:** `int[]`.

**Chiamate:**

- `_clientTargetResponse.ToArray`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```


<a id="helper-d1fd026ba4599c59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2635`.

`public int FindQuantity()`

**Risultato:** `int`.

**Condizioni:**

- `item != null && !item.IsDestroyed`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`
- `_world.Mobiles.Get`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int clilocId, string[] parameters`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2843`.

`public string GetClilocById(int clilocId, string[] parameters)`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.Translate`
- `string.Join`
- `Array.Empty<string>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>

            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))

            ?? string.Empty);
```


<a id="helper-d4242322ce171f1b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:269`.

`public int GetIntelligence(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetIntelligence(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0);
```


<a id="helper-de73435894a0a88c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:707`.

`public string GetLastMenuCaption()`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuCaption() => Invoke(() => _world.ServerMenus.Latest?.BadNewbieCaption ?? string.Empty);
```


<a id="helper-d074ec26f30ffa73"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:267`.

`public int GetMaxHP(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`WithEntity`](IT-Runtime-Helpers-0#helper-06e8b3836a504850)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```


<a id="helper-df514fc24611d9e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2652`.

`public int[] GetMobiles()`

**Risultato:** `int[]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray`
- `_world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select`
- `_world.Mobiles.Values

            .Where`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray());
```


<a id="helper-db7518b811eda830"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2730`.

`public int[][] GetMultiPartsAtPosition(int x, int y)`

**Risultato:** `int[][]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.HouseManager.Houses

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

                .ToArray`
- `_world.HouseManager.Houses

                .SelectMany`
- `house.GetMultiAt(x, y)

                    .Where(component => component != null && !component.IsDestroyed)

                    .Select`
- `house.GetMultiAt(x, y)

                    .Where`
- `house.GetMultiAt`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:350`.

`public int GetScriptsCount()`

**Risultato:** `int`.

**Chiamate:**

- `_manager.GetScriptsCount`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetScriptsCount() => _manager.GetScriptsCount();
```


<a id="helper-dd71c8c75041b3cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y, int map`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3878`.

`public int[] GetStaticTiles(int x, int y, int map)`

**Risultato:** `int[]`.

**Condizioni:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Static or Multi or Item`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145)
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:868`.

`public void GetStatus(int id)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestMobileStatus`](IT-Runtime-Helpers-2#helper-2c1203a400624258)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id)

        {

            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));

        }
```


<a id="helper-dd27d1460f41acd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int group, int tileId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4118`.

`public int[] GetTileDataProperties(int group, int tileId)`

**Risultato:** `int[]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Array.Empty<int>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandCount)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.GetLand(tileId);
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticCount)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.GetStatic(tileId);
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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:276`.

`public string GetTitle(int id)`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```


<a id="helper-df164d5e0cb24e0a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `entity`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2003`.

`private void HideLocally(Entity entity)`

**Risultato:** `void`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void HideLocally(Entity entity)
        {
            if (LocalEntityVisibility.SetHidden(entity, true))
                _world.ObserveLocalHide?.Invoke(entity.Serial);
        }
```


<a id="helper-d9a8be7a6f1f9354"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2347`.

`public string JournalColor(int index)`

**Risultato:** `string`.

**Chiamate:**

- [`GetJournalEntry`](IT-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```


<a id="helper-d1c5e4d2e9f5248f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2344`.

`public string JournalSerial(int index)`

**Risultato:** `string`.

**Chiamate:**

- [`GetJournalEntry`](IT-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```


<a id="helper-dc85d6b7f60a5bbd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int layer`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2431`.

`public int ObjAtLayer(int layer)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.FindItemByLayer`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayer(int layer) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```


<a id="helper-ddf8ee58689cc375"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1742`.

`public void OpenDoor()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```


<a id="helper-da6b3ab7c1fdb4cf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1773`.

`public void QuestRequest()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestQuestMenu`](IT-Runtime-Helpers-9#helper-96d1cfc4560eb863)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void QuestRequest() => Invoke(() => GameActions.RequestQuestMenu(_world));
```


<a id="helper-d8aa8bddee0bd98d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`

Una richiesta esplicita dello script non richiede Maiusc e ignora la preferenza dell'interfaccia HoldShiftForContext. Leggere la risposta separatamente con GetContextMenu; non viene scelta una voce. I normali clic dell'interfaccia mantengono il controllo di Maiusc.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:737`.

`public void RequestContextMenu(int id)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `GameActions.OpenPopupMenu`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RequestContextMenu(int id) => Invoke(() => GameActions.OpenPopupMenu((uint)id, shift: true));
```


<a id="helper-d3d5c7d77981178f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:982`.

`public int RequestInteractiveObjectInfoTarget()`

**Risultato:** `int`.

**Condizioni:**

- `!_interactiveCommands`
- `valid`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.SetTargeting`
- [`FormatObjectInfo`](IT-Runtime-Helpers-4#helper-497af8d342ce4659)
- [`OpenInteractiveInfoGump`](IT-Runtime-Helpers-2#helper-263734bf178089ea)
- [`PrintInteractiveResult`](IT-Runtime-Helpers-9#helper-9f9637d04f128bad)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    if (selected == null)
                    {
                        PrintInteractiveResult("UO.Info: no item or mobile selected.");
                        return;
                    }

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4366`.

`private void ResetFindResults()`

**Risultato:** `void`.

**Chiamate:**

- `_foundItems.Clear`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2054`.

`public void Resync()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_Resync`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Resync() => Invoke(() =>
        {
            if (LocalEntityVisibility.ShowAll(_world))
                _world.ObserveLocalHide?.Invoke(null);
            NetClient.Socket.Send_Resync();
        });
```


<a id="helper-d44a4e220647ecf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectObject`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:784`.

`private GameObject SelectObject()`

**Risultato:** `GameObject`.

**Condizioni:**

- `!Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`

**Chiamate:**

- `selected.TrySetResult`
- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.SetTargeting`
- `selected.Task.Wait`
- `_world.TargetManager.IsCallbackTarget`
- `_cancellationToken.ThrowIfCancellationRequested`
- `selected.Task.GetAwaiter().GetResult`
- `selected.Task.GetAwaiter`
- `_manager.ReleaseObjectSelection`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int type, int color, int quantity`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4173`.

`public void SetAutoSellRule(int type, int color, int quantity)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SetAutoShopRule`](IT-Runtime-Helpers-0#helper-02c417b4faec279a)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellRule(int type, int color, int quantity) =>
            Invoke(() => SetAutoShopRule(GameplaySettings?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty));
```


<a id="helper-dea455047ce3c896"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1444`.

`public void SetReceivingContainer(int id)`

**Risultato:** `void`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id) => State.ReceivingContainer = id;
```


<a id="helper-de012349ac43ec5f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int skillId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2444`.

`public int UseSkill(int skillId)`

**Risultato:** `int`.

**Condizioni:**

- `skillId <= 0 || IsOnline() == 0`

**Chiamate:**

- [`IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UseSkill`](IT-Runtime-Helpers-4#helper-4b7402d2aadcd519)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int triggerId, int timeoutMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3160`.

`public int WaitGumpSelect(int triggerId, int timeoutMs)`

**Risultato:** `int`.

**Condizioni:**

- `sent != 0`
- `DateTime.UtcNow >= timeout`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ToHashSet`
- [`ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- [`SendGumpButtonUnsafe`](IT-Runtime-Helpers-C#helper-ca8591b9bc40b00a)
- `ServerGumpsUnsafe().FirstOrDefault`
- `existing.Contains`
- [`Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:397`.

`public static Gump GetGump(uint serial)`

**Risultato:** `Gump`.

**Condizioni:**

- `!c.IsDisposed && c.LocalSerial == serial`

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.ApplyDisconnectPauseState`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `disconnected`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:1113`.

`private void ApplyDisconnectPauseState(bool disconnected)`

**Risultato:** `void`.

**Condizioni:**

- `changedRunningState`

**Chiamate:**

- `script.SetDisconnectPause`
- [`MarkRuntimeStateChanged`](IT-Runtime-Helpers-7#helper-7beb168b26946777)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void ApplyDisconnectPauseState(bool disconnected)
        {
            if (_scriptsDisconnected == disconnected) return;
            _scriptsDisconnected = disconnected;
            bool changedRunningState = false;
            foreach (var entry in _running)
            {
                var script = entry.Value;
                bool desired = script.ExecutionState?.PauseScriptsOnDisconnect == true && disconnected;
                bool before = script.DisconnectPaused;
                script.SetDisconnectPause(desired);
                changedRunningState |= before != script.DisconnectPaused;
            }
            if (changedRunningState) MarkRuntimeStateChanged();
        }
```


<a id="helper-d514cf7bacd1662e"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.CancelNextServerTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `CancellationToken owner`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3779`.

`internal void CancelNextServerTarget(CancellationToken owner)`

**Risultato:** `void`.

**Condizioni:**

- `HasServerTargetCursor()`

**Chiamate:**

- `owner.ThrowIfCancellationRequested`
- [`HasServerTargetCursor`](IT-Runtime-Helpers-F#helper-f71902e6e1bf378b)
- `_world.TargetManager.CancelTarget`
- `_pendingTargets.Enqueue`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void CancelNextServerTarget(CancellationToken owner)
        {
            lock (_pendingTargetLock)
            {
                owner.ThrowIfCancellationRequested();
                _pendingTargets.Clear();
                if (HasServerTargetCursor()) _world.TargetManager.CancelTarget();
                else _pendingTargets.Enqueue(new PendingTarget(0, owner, cancel: true));
            }
        }
```


<a id="helper-d3eae68c6c4c13a8"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.FindProcedure`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string key`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4378`.

`internal BadNewbieProcedureInfo FindProcedure(string key)`

**Risultato:** `BadNewbieProcedureInfo`.

**Condizioni:**

- `string.IsNullOrWhiteSpace(key)`
- `lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `lookup.EndsWith("()", StringComparison.Ordinal)`
- `subIndex >= 0`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `key.Trim`
- `lookup.StartsWith`
- `lookup.Substring(5).Trim`
- `lookup.Substring`
- `lookup.EndsWith`
- `lookup.Substring(0, lookup.Length - 2).Trim`
- `lookup.IndexOf`
- `char.IsWhiteSpace`
- `char.IsLetterOrDigit`
- `_proceduresByKey.TryGetValue`
- `_procedures.FirstOrDefault`
- `p.Key.Equals`
- `_procedures

                    .Where(p => p.Name.Equals(lookup, StringComparison.OrdinalIgnoreCase))

                    .ToArray`
- `_procedures

                    .Where`
- `p.Name.Equals`
- `TryGetSelectedAutoloadActionProcedures`
- `RequestedAutoloadPath`
- `selected.FirstOrDefault`
- `selected.Where(p => p.Name.Equals(lookup, StringComparison.OrdinalIgnoreCase)).ToArray`
- `selected.Where`

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal BadNewbieProcedureInfo FindProcedure(string key)
        {
            if (string.IsNullOrWhiteSpace(key))
            {
                return null;
            }

            string lookup = key.Trim();
            if (lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase))
            {
                lookup = lookup.Substring(5).Trim();
            }

            if (lookup.EndsWith("()", StringComparison.Ordinal))
            {
                lookup = lookup.Substring(0, lookup.Length - 2).Trim();
            }

            int subIndex = lookup.IndexOf("sub ", StringComparison.OrdinalIgnoreCase);
            if (subIndex >= 0)
            {
                int nameStart = subIndex + 4;
                while (nameStart < lookup.Length && char.IsWhiteSpace(lookup[nameStart]))
                {
                    nameStart++;
                }

                int nameEnd = nameStart;
                while (nameEnd < lookup.Length
                    && (char.IsLetterOrDigit(lookup[nameEnd]) || lookup[nameEnd] == '_'))
                {
                    nameEnd++;
                }

                if (nameEnd > nameStart)
                {
                    lookup = lookup.Substring(nameStart, nameEnd - nameStart);
                }
            }

            lock (_proceduresLock)
            {
                if (_proceduresByKey.TryGetValue(lookup, out BadNewbieProcedureInfo indexed))
                    return indexed;

                BadNewbieProcedureInfo exact = _procedures.FirstOrDefault(p => p.Key.Equals(lookup, StringComparison.OrdinalIgnoreCase));
                if (exact != null)
                {
                    return exact;
                }

                BadNewbieProcedureInfo[] byName = _procedures
                    .Where(p => p.Name.Equals(lookup, StringComparison.OrdinalIgnoreCase))
                    .ToArray();

                if (byName.Length != 0) return byName.Length == 1 ? byName[0] : null;
            }

            // Selected-file loading can finish before the directory catalogue.
            // Its immutable declarations still describe live keys and validation
            // states. Existing editor definitions above keep their precedence.
            if (TryGetSelectedAutoloadActionProcedures(RequestedAutoloadPath(), out var selected))
            {
                var exact = selected.FirstOrDefault(p => p.Key.Equals(lookup, StringComparison.OrdinalIgnoreCase));
                if (exact != null) return exact;
                var byName = selected.Where(p => p.Name.Equals(lookup, StringComparison.OrdinalIgnoreCase)).ToArray();
                return byName.Length == 1 ? byName[0] : null;
            }
            return null;
        }
```


<a id="helper-d42f2d802205411c"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.MatchesProcedureSelector`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string selector, string key, string name = null`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieExecutionControl.cs:251`.

`private static bool MatchesProcedureSelector(string selector, string key, string name = null)`

**Risultato:** `bool`.

**Condizioni:**

- `string.Equals(selector, key, StringComparison.OrdinalIgnoreCase)

                || string.Equals(selector, name, StringComparison.OrdinalIgnoreCase)`
- `string.IsNullOrEmpty(key) || selector.Contains("::", StringComparison.Ordinal)`
- `split < 0`
- `occurrence > 0`

**Chiamate:**

- `string.Equals`
- `string.IsNullOrEmpty`
- `selector.Contains`
- `key.LastIndexOf`
- `key.Substring`
- `declaredName.LastIndexOf`
- `declaredName.Substring`

Codice interno di implementazione; non è uno script autonomo.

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
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.PrepareForReconnect`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:948`.

`internal void PrepareForReconnect()`

**Risultato:** `void`.

**Chiamate:**

- [`ApplyDisconnectPauseState`](IT-Runtime-Helpers-D#helper-df6deda2a1784b29)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void PrepareForReconnect()
        {
            // Close the gate before the transport clears the live world.
            _disconnectTransitionPending = _world.InGame;
            ApplyDisconnectPauseState(disconnected: true);
        }
```


<a id="helper-de2029192bb5e4e4"></a>
## `InjectionScript.Runtime.InjectionApi.Wait`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int milliseconds`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:55`.

`public void Wait(int milliseconds)`

**Risultato:** `void`.

**Condizioni:**

- `milliseconds<0`
- `timerWait!=null`
- `bridge!=null`

**Chiamate:**

- `nameof`
- `.Invoke`
- `timerWait`
- [`bridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Thread.Sleep`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4140`.

`public void Attack(string id)`

**Risultato:** `void`.

**Chiamate:**

- [`Attack`](IT-Runtime-Helpers-9#helper-92d9eb895bcff1af) ([2](IT-Runtime-Helpers-D#helper-d4ce478e011542e0))
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```


<a id="helper-ddfeb819996655c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `LegacyEventSubscription subscription`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6322`.

`private void CaptureLegacyEventSnapshot(LegacyEventSubscription subscription)`

**Risultato:** `void`.

**Condizioni:**

- `serial != 0 && serial != bridge.Self`

**Chiamate:**

- [`bridge.GetHP`](IT-Runtime-Helpers-7#helper-7b13f416bc6d88d7)
- [`bridge.Dead`](IT-Runtime-Helpers-C#helper-c9210c4308db32c5)
- `subscription.KnownMobiles.Clear`
- [`bridge.GetMobiles`](IT-Runtime-Helpers-D#helper-df514fc24611d9e9)
- `Array.Empty<int>`
- `subscription.KnownMobiles.Add`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int enabled`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4001`.

`public void CircleTrans(int enabled)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.CircleTrans`](IT-Runtime-Helpers-5#helper-5f9c3819d88f5ee7) ([2](IT-Runtime-Helpers-F#helper-f82f7b8c0202ae8a))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```


<a id="helper-da4d05de92803668"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `typeValue`, `colorValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3649`.

`void AddEntry(InjectionValue typeValue, InjectionValue colorValue)`

**Risultato:** `void`.

**Chiamate:** `types.Add`, `ResolveType`, `colors.Add`, [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
void AddEntry(InjectionValue typeValue, InjectionValue colorValue)

            {

                types.Add(ResolveType(typeValue));

                colors.Add(NumberConversions.ToInt(colorValue));

            }
```

<a id="helper-d2dcfa8f8037ede2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindType`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `typeValue`, `colorValue`, `containerValue`, `distanceValue`, `notorietyValue`, `nearestValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4954`.

`private InjectionValue CompactFindType(InjectionValue typeValue, InjectionValue colorValue,

            InjectionValue containerValue, InjectionValue distanceValue, InjectionValue notorietyValue,

            InjectionValue nearestValue)`

**Risultato:** `InjectionValue`.

**Risultato:** `serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial))`; `fallback == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(fallback))`.

**Chiamate:** [`ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4) ([2](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1)), [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), [`ConvertContainer`](IT-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](IT-Runtime-Helpers-E#helper-e8f71ea40db7e56e)), [`ResolveCompactDistance`](IT-Runtime-Helpers-6#helper-6cd9bbd8eee52d89), [`ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac), [`ParseIntMask`](IT-Runtime-Helpers-9#helper-9eabe297db8b5e65), [`FindFilteredMobileSerial`](IT-Runtime-Helpers-1#helper-10f9deb95a1e9e5b), [`bridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276).

**Condizioni:** `container <= 1 || hasNotorietyFilter`; `serial != 0 || hasNotorietyFilter`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](IT-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(containerValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](IT-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(nearestValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](IT-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](IT-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(type, notorietyValue, distance, nearest, bridge.GetFindVertical(), color, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, container, distance, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(fallback)`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `HashSet<int> worn`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:20`.

`internal bool Matches(HashSet<int> worn)`

**Risultato:** `bool`.

**Chiamate:**

- `Forbidden.Overlaps`
- `Required.All`
- `group.Overlaps`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal bool Matches(HashSet<int> worn)
                => worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn));
```


<a id="helper-dead15661a0b61b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1740`.

**Risultato:** `CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False`; `InjectionValue.True`; `InjectionValue.False`.

**Condizioni:** `arguments[0].Kind == InjectionValueKind.String`; `castAccepted != 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](IT-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](IT-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](IT-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](IT-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1722`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](IT-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<a id="helper-df1c1690ada1d527"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1625`.

**Risultato:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetDropDelay())`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](IT-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](IT-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a id="helper-defb9d7b84fbdaf5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1715`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](IT-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<a id="helper-de65dd14de7e6575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1337`.

**Risultato:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](IT-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-d349da02eec52ab6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1653`.

**Risultato:** `new InjectionValue(bridge.GetDir(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<a id="helper-d43a5d5e58f4574b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1670`.

**Risultato:** `StringArray(bridge.GetLastMenuItems())`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](IT-Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<a id="helper-d1ff5c2d53324701"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1418`.

**Risultato:** `new InjectionValue(state.RunUnmountTimer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<a id="helper-dd8d0b18b0a64089"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1535`.

**Risultato:** `new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](IT-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<a id="helper-d9c13e4475dd62d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2125`.

**Risultato:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](IT-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<a id="helper-d046fb270cdbc90f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1451`.

**Risultato:** `new InjectionValue(bridge.Mana)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](IT-Runtime-Helpers-3#helper-3233fd8bd13bf59f): [`bridge.Mana`](IT-Runtime-Helpers-3#helper-3233fd8bd13bf59f).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<a id="helper-d6f4fb62dbe5bb03"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1666`.

**Risultato:** `new InjectionValue(bridge.MenuPresent())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](IT-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<a id="helper-d00762d3636a1d0e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1662`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](IT-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-dda0275558da7740"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1605`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](IT-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-d6e629239f63f115"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1387`.

**Risultato:** `new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<a id="helper-d6dec8cab8ecb4b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`

Restituisce il valore dell’espressione seguente.

**Parametri:** `index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2973`.

`string Text(int index)`

**Risultato:** `string`.

**Risultato:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**Chiamate:** `arguments[index].ToString`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-dd4b65ede3d144f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3098`.

**Condizioni:** `arguments.Length > 1`; `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](IT-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](IT-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](IT-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a id="helper-d3563e5a8bb96ad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3106`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](IT-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a id="helper-d3a33f11dfa9fd9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3102`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](IT-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<a id="helper-d9141fe30e2b7e6a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue stateFilter`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3873`.

`public int FindMobile(InjectionValue stateFilter)`

**Risultato:** `int`.

**Chiamate:**

- [`FindMobile`](IT-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](IT-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](IT-Runtime-Helpers-8#helper-82c664293d06153a) · [4](IT-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](IT-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](IT-Runtime-Helpers-D#helper-d9141fe30e2b7e6a))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-d377d3de4a07781d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListSize`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3508`.

`public int GListSize()`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```


<a id="helper-d7cf481b45ce31a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue timeout`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3961`.

`public int GetPing(InjectionValue timeout)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetPing`](IT-Runtime-Helpers-7#helper-7899f3921eaa1062) ([2](IT-Runtime-Helpers-F#helper-fb7713c0209f6d32))
- `Math.Max`
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-db36dc7962fed657"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3953`.

`public int GetQuantity(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetQuantity`](IT-Runtime-Helpers-0#helper-0d54b184a9e6f7a0)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```


<a id="helper-d2824ca78fc824ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3777`.

`public int GetX(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```


<a id="helper-d270ddca2ddf12db"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3453`.

`public int GumpExists(InjectionValue id)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GumpExists`](IT-Runtime-Helpers-E#helper-e77a925469838189)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```


<a id="helper-dbe2274817a55478"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string pattern, int startTime, int endTime, int limit`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5634`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Risultato:** `int`.

**Chiamate:**

- [`InJournalBetweenTimesCore`](IT-Runtime-Helpers-B#helper-baa8378f0b60387c)
- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```


<a id="helper-dc5c2005cb4a8ac5"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `double timestamp`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5767`.

`private int JournalEntryTime(double timestamp)`

**Risultato:** `int`.

**Condizioni:**

- `timestamp <= 0d`
- `milliseconds <= 0d`

**Chiamate:**

- `DateTime.FromOADate`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string kind, int id, string value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3270`.

`private void QueueGumpControl(string kind, int id, string value)`

**Risultato:** `void`.

**Condizioni:**

- `bridge is IApiGumpAutomation automation`

**Chiamate:**

- `automation.QueueGumpControl`
- [`bridge.SetGumpValue`](IT-Runtime-Helpers-E#helper-e73dfb2513a1160a)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void QueueGumpControl(string kind, int id, string value)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);

            else bridge.SetGumpValue(-1, kind, id, value);

        }
```


<a id="helper-dd3b909aab902f33"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`

Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.

**Parametri:** `serial`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1096`.

`int IsDeadState(int serial)`

**Risultato:** `int`.

**Risultato:** `0`; `serial == bridge.Self ? bridge.Dead() : bridge.IsDead(serial)`.

**Chiamate:** [`bridge.Dead`](IT-Runtime-Helpers-C#helper-c9210c4308db32c5), [`bridge.IsDead`](IT-Runtime-Helpers-C#helper-cb32827cbd39bb26).

**Condizioni:** `serial <= 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](IT-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](IT-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6222`.

`public void SaveConfig()`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.SaveConfig`](IT-Runtime-Helpers-5#helper-5a556197256f5342)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```


<a id="helper-dc807891033dd955"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6172`.

`public int Snap()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.Snap`](IT-Runtime-Helpers-2#helper-2a14269a99e31840)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```


<a id="helper-df92ca5d6a13eed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6173`.

`public int Snap(string name)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.Snap`](IT-Runtime-Helpers-2#helper-2a14269a99e31840)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```


<a id="helper-da043bae27ec249f"></a>
## `InjectionScript.Runtime.InjectionApiUO.StringArray`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `IEnumerable<string> values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2664`.

`private static InjectionValue StringArray(IEnumerable<string> values)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- `(values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray`
- `(values ?? Array.Empty<string>()).Select`
- `Array.Empty<string>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue StringArray(IEnumerable<string> values)

            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-da88028ce0608a94"></a>
## `InjectionScript.Runtime.InjectionApiUO.Timer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6178`.

`public int Timer()`

**Risultato:** `int`.

**Chiamate:**

- `Math.Max`
- `Math.Min`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```


<a id="helper-d641fd02d4c58eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToBoolean`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5357`.

`private static bool ToBoolean(InjectionValue value)`

**Risultato:** `bool`.

**Condizioni:**

- `value.Kind == InjectionValueKind.String`
- `bool.TryParse(text, out bool flag)`

**Chiamate:**

- `(value.String ?? string.Empty).Trim`
- `bool.TryParse`
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, out int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4069`.

`public bool TryGetObject(string name, out int id)`

**Risultato:** `bool`.

**Condizioni:**

- `name.Equals("finditem", StringComparison.OrdinalIgnoreCase) && bridge.FindItem != 0`
- `name.Equals("self", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("lastcorpse", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("lasttarget", StringComparison.OrdinalIgnoreCase)`

**Chiamate:**

- `name.Equals`
- [`bridge.GetLastObject`](IT-Runtime-Helpers-9#helper-90260f15826fa88b)
- [`bridge.GetLastContainer`](IT-Runtime-Helpers-8#helper-812b8fce4650610a)
- `objects.TryGet`
- [`NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue mask, out EquipmentClassRule[] rules`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:98`.

`private bool TryResolveClassRules(InjectionValue mask, out EquipmentClassRule[] rules)`

**Risultato:** `bool`.

**Condizioni:**

- `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any
                || mask.Kind == InjectionValueKind.Integer && mask.Integer == -1`
- `mask.Kind == InjectionValueKind.String`
- `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)
                    || raw.Equals("all", StringComparison.OrdinalIgnoreCase)`
- `mask.Kind != InjectionValueKind.Array || mask.Array.Length == 0`

**Chiamate:**

- `(mask.String ?? string.Empty).Trim`
- `raw.Equals`
- `raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select(s => new InjectionValue(s.Trim())).ToArray`
- `raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select`
- `raw.Split`
- `s.Trim`
- `classRules.TryGetValue`
- `(value.String ?? string.Empty).Trim`
- `resolved.Contains`
- `resolved.Add`
- `resolved.ToArray`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4190`.

`public int UseType(int type)`

**Risultato:** `int`.

**Chiamate:**

- [`UseType`](IT-Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](IT-Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](IT-Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](IT-Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](IT-Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](IT-Runtime-Helpers-F#helper-f2568455b9f36ecf))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```


<a id="helper-df4f6aff12c81042"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string triggerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3252`.

`public void WaitGump(string triggerId)`

**Risultato:** `void`.

**Condizioni:**

- `text.Contains('|') || text.Contains(',')`

**Chiamate:**

- `(triggerId ?? string.Empty).Trim`
- `text.Contains`
- `text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray`
- `text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select`
- `text.Split`
- `value.Trim`
- `CompactWaitGump`
- `WaitGump`
- `NumberConversions.ToInt`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4397`.

`public void WaitTargetSelf()`

**Risultato:** `void`.

**Chiamate:**

- [`WaitTargetObject`](IT-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](IT-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](IT-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](IT-Runtime-Helpers-B#helper-bc82b8d5576134d1))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```


<a id="helper-de42215e00170610"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Risultato:** `bridge.Followers`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): [`bridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-d5cdfc18df78e077"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1141`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.Poisoned(serial)`.

**Chiamate:** [`bridge.Poisoned`](IT-Runtime-Helpers-0#helper-09f03662cd669bce).

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](IT-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-d35b2334249500dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d11307f8bb1ac9c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d7ecc654c635a9e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d27c0376e06b53de"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-ded22418210aa33d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d63df6285de649f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-d7ddb55b1954e5a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d102ef4abc7e6e44"></a>
## `InjectionScript.Runtime.InjectionRuntime.Checkpoint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:46`.

`private void Checkpoint()`

**Risultato:** `void`.

**Chiamate:**

- `.Invoke`
- `.ThrowIfCancellationRequested`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void Checkpoint(){cancellation?.Invoke()?.ThrowIfCancellationRequested();checkpoint?.Invoke();cancellation?.Invoke()?.ThrowIfCancellationRequested();}
```


<a id="helper-d49ac42dff61a3a7"></a>
## `InjectionScript.Runtime.InjectionValue.ConvertTo`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValueKind targetKind`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:93`.

`internal object ConvertTo(InjectionValueKind targetKind)`

**Risultato:** `object`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name,int argumentCount`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:21`.

`public bool NativeSubrutineExists(string name,int argumentCount)`

**Risultato:** `bool`.

**Chiamate:**

- `nativeSubrutines.Exists`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public bool NativeSubrutineExists(string name,int argumentCount) => nativeSubrutines.Exists(name,argumentCount);
```


<a id="helper-d414b24f94857f42"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Exists`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, int argumentCount`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:69`.

`internal bool Exists(string name, int argumentCount)`

**Risultato:** `bool`.

**Chiamate:**

- `byName.TryGetValue`
- `arities.ContainsKey`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal bool Exists(string name, int argumentCount)
            => byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount);
```


<a id="helper-dab7f422de5f5bc2"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:26`.

`public IgnoreTypeFilter FilterFor(string name)`

**Risultato:** `IgnoreTypeFilter`.

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `lists.TryGetValue`
- `name.Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public IgnoreTypeFilter FilterFor(string name)
        {
            lock (sync)
                return !string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty;
        }
```
