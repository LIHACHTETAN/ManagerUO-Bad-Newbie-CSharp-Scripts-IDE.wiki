[Українська](Runtime-Helpers-D) · [Русский](RU-Runtime-Helpers-D) · [English](EN-Runtime-Helpers-D) · [Deutsch](DE-Runtime-Helpers-D) · [Français](FR-Runtime-Helpers-D) · [Italiano](IT-Runtime-Helpers-D) · [Español](ES-Runtime-Helpers-D) · [繁體中文](ZH-TW-Runtime-Helpers-D) · [日本語](JA-Runtime-Helpers-D) · [한국어](KO-Runtime-Helpers-D)

# 보조 함수 D

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

<a id="helper-dd3e92df29981fde"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Start`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, params string[] arguments`

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:177`.

`public bool Start(string name, params string[] arguments)`

**결과:** `bool`.

**조건:**

- `!routines.TryGetValue(name, out routine!)`
- `active.Any(call => call.Name.Equals(name, StringComparison.OrdinalIgnoreCase))`
- `!IsDisposed`

**호출:**

- [`Verify`](KO-Runtime-Helpers-1#helper-10c404164737c275)
- `(name ?? "").Trim`
- `routines.TryGetValue`
- `nameof`
- `active.Any`
- `call.Name.Equals`
- `active.Add`
- `arguments.Clone`
- `Task.Run`
- [`BindWorker`](KO-Runtime-Helpers-F#helper-f8f3f61b41dd19dd)
- `checkpoint`
- `routine.Handler(values).ConfigureAwait`
- `routine.Handler`
- `failures.Enqueue`
- `active.Remove`
- `invocation.Cancellation.Cancel`
- `invocation.Cancellation.Dispose`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:563`.

`public static void UnLoadProfile()`

**결과:** `void`.

**호출:**

- [`ClientFontManager.Invalidate`](KO-Runtime-Helpers-F#helper-f9404e7d91891691)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `ushort g`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:276`.

`public static bool IsRock(ushort g)`

**결과:** `bool`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string text, ref byte font, ref bool unicode`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:475`.

`private static void NormalizeLocalDisplayFont(string text, ref byte font, ref bool unicode)`

**결과:** `void`.

**조건:**

- `fonts == null`

**호출:**

- `ResolveLocalDisplayFont`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `uint serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:760`.

`public static void RequestProfile(uint serial)`

**결과:** `void`.

**호출:**

- `Socket.Send_ProfileRequest`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public static void RequestProfile(uint serial)
        {
            Socket.Send_ProfileRequest(serial);
        }
```


<a id="helper-d40a88a7d6ca9cc8"></a>
## `ClassicUO.Game.GameActions.SendAbility`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `World world, byte idx, bool primary`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:954`.

`private static void SendAbility(World world, byte idx, bool primary)`

**결과:** `void`.

**조건:**

- `(world.ClientLockedFeatures.Flags & LockedFeatureFlags.AOS) == 0`
- `primary`

**호출:**

- `Socket.Send_StunRequest`
- `Socket.Send_DisarmRequest`
- `Socket.Send_UseCombatAbility`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `World world, uint serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameObjects/Item.cs:178`.

`public static Item Create(World world, uint serial)`

**결과:** `Item`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1435`.

`public void CancelWaitTarget()`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```


<a id="helper-df67821e71bcc138"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2340`.

`public void ClearChatUserIgnore()`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ClearChatUserIgnore() => Invoke(_world.Journal.ClearBadNewbieIgnoredUsers);
```


<a id="helper-d8671edf399a1709"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2707`.

`public void ClearMapFigures()`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ClearMapFigures() => Invoke(WorldMapGump.ClearBadNewbieMapFigures);
```


<a id="helper-d974c43074e2aa90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:958`.

`public int[] ClientTargetResponse()`

**결과:** `int[]`.

**호출:**

- `_clientTargetResponse.ToArray`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```


<a id="helper-d1fd026ba4599c59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2635`.

`public int FindQuantity()`

**결과:** `int`.

**조건:**

- `item != null && !item.IsDestroyed`

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`
- `_world.Mobiles.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int clilocId, string[] parameters`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2843`.

`public string GetClilocById(int clilocId, string[] parameters)`

**결과:** `string`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.Translate`
- `string.Join`
- `Array.Empty<string>`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>

            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))

            ?? string.Empty);
```


<a id="helper-d4242322ce171f1b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:269`.

`public int GetIntelligence(int id)`

**결과:** `int`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetIntelligence(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0);
```


<a id="helper-de73435894a0a88c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:707`.

`public string GetLastMenuCaption()`

**결과:** `string`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuCaption() => Invoke(() => _world.ServerMenus.Latest?.BadNewbieCaption ?? string.Empty);
```


<a id="helper-d074ec26f30ffa73"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:267`.

`public int GetMaxHP(int id)`

**결과:** `int`.

**호출:**

- [`WithEntity`](KO-Runtime-Helpers-0#helper-06e8b3836a504850)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```


<a id="helper-df514fc24611d9e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2652`.

`public int[] GetMobiles()`

**결과:** `int[]`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray`
- `_world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select`
- `_world.Mobiles.Values

            .Where`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray());
```


<a id="helper-db7518b811eda830"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int x, int y`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2730`.

`public int[][] GetMultiPartsAtPosition(int x, int y)`

**결과:** `int[][]`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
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

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:350`.

`public int GetScriptsCount()`

**결과:** `int`.

**호출:**

- `_manager.GetScriptsCount`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetScriptsCount() => _manager.GetScriptsCount();
```


<a id="helper-dd71c8c75041b3cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int x, int y, int map`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3878`.

`public int[] GetStaticTiles(int x, int y, int map)`

**결과:** `int[]`.

**조건:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Static or Multi or Item`

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](KO-Runtime-Helpers-7#helper-7643275ba2824145)
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:868`.

`public void GetStatus(int id)`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestMobileStatus`](KO-Runtime-Helpers-2#helper-2c1203a400624258)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id)

        {

            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));

        }
```


<a id="helper-dd27d1460f41acd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int group, int tileId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4118`.

`public int[] GetTileDataProperties(int group, int tileId)`

**결과:** `int[]`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Array.Empty<int>`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:276`.

`public string GetTitle(int id)`

**결과:** `string`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```


<a id="helper-df164d5e0cb24e0a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `entity`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2003`.

`private void HideLocally(Entity entity)`

**결과:** `void`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void HideLocally(Entity entity)
        {
            if (LocalEntityVisibility.SetHidden(entity, true))
                _world.ObserveLocalHide?.Invoke(entity.Serial);
        }
```


<a id="helper-d9a8be7a6f1f9354"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2347`.

`public string JournalColor(int index)`

**결과:** `string`.

**호출:**

- [`GetJournalEntry`](KO-Runtime-Helpers-0#helper-069b2f817f2b56ea)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```


<a id="helper-d1c5e4d2e9f5248f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2344`.

`public string JournalSerial(int index)`

**결과:** `string`.

**호출:**

- [`GetJournalEntry`](KO-Runtime-Helpers-0#helper-069b2f817f2b56ea)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```


<a id="helper-dc85d6b7f60a5bbd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int layer`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2431`.

`public int ObjAtLayer(int layer)`

**결과:** `int`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `.FindItemByLayer`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayer(int layer) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```


<a id="helper-ddf8ee58689cc375"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1742`.

`public void OpenDoor()`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```


<a id="helper-da6b3ab7c1fdb4cf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1773`.

`public void QuestRequest()`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestQuestMenu`](KO-Runtime-Helpers-9#helper-96d1cfc4560eb863)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void QuestRequest() => Invoke(() => GameActions.RequestQuestMenu(_world));
```


<a id="helper-d8aa8bddee0bd98d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`

스크립트의 명시적 요청에는 Shift가 필요 없고 GUI HoldShiftForContext 설정의 영향을 받지 않습니다. 응답은 GetContextMenu로 따로 읽으며 항목을 선택하지 않습니다. 일반 GUI 클릭은 Shift 검사를 유지합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:737`.

`public void RequestContextMenu(int id)`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `GameActions.OpenPopupMenu`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void RequestContextMenu(int id) => Invoke(() => GameActions.OpenPopupMenu((uint)id, shift: true));
```


<a id="helper-d3d5c7d77981178f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:982`.

`public int RequestInteractiveObjectInfoTarget()`

**결과:** `int`.

**조건:**

- `!_interactiveCommands`
- `valid`

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.SetTargeting`
- [`FormatObjectInfo`](KO-Runtime-Helpers-4#helper-497af8d342ce4659)
- [`OpenInteractiveInfoGump`](KO-Runtime-Helpers-2#helper-263734bf178089ea)
- [`PrintInteractiveResult`](KO-Runtime-Helpers-9#helper-9f9637d04f128bad)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4366`.

`private void ResetFindResults()`

**결과:** `void`.

**호출:**

- `_foundItems.Clear`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2054`.

`public void Resync()`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_Resync`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:784`.

`private GameObject SelectObject()`

**결과:** `GameObject`.

**조건:**

- `!Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`

**호출:**

- `selected.TrySetResult`
- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.SetTargeting`
- `selected.Task.Wait`
- `_world.TargetManager.IsCallbackTarget`
- `_cancellationToken.ThrowIfCancellationRequested`
- `selected.Task.GetAwaiter().GetResult`
- `selected.Task.GetAwaiter`
- `_manager.ReleaseObjectSelection`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int type, int color, int quantity`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4173`.

`public void SetAutoSellRule(int type, int color, int quantity)`

**결과:** `void`.

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`SetAutoShopRule`](KO-Runtime-Helpers-0#helper-02c417b4faec279a)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellRule(int type, int color, int quantity) =>
            Invoke(() => SetAutoShopRule(GameplaySettings?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty));
```


<a id="helper-dea455047ce3c896"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1444`.

`public void SetReceivingContainer(int id)`

**결과:** `void`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id) => State.ReceivingContainer = id;
```


<a id="helper-de012349ac43ec5f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int skillId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2444`.

`public int UseSkill(int skillId)`

**결과:** `int`.

**조건:**

- `skillId <= 0 || IsOnline() == 0`

**호출:**

- [`IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UseSkill`](KO-Runtime-Helpers-4#helper-4b7402d2aadcd519)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int triggerId, int timeoutMs`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3160`.

`public int WaitGumpSelect(int triggerId, int timeoutMs)`

**결과:** `int`.

**조건:**

- `sent != 0`
- `DateTime.UtcNow >= timeout`

**호출:**

- [`Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ToHashSet`
- [`ServerGumpsUnsafe`](KO-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- [`SendGumpButtonUnsafe`](KO-Runtime-Helpers-C#helper-ca8591b9bc40b00a)
- `ServerGumpsUnsafe().FirstOrDefault`
- `existing.Contains`
- [`Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`Error`](KO-Runtime-Helpers-7#helper-7643275ba2824145)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `uint serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:397`.

`public static Gump GetGump(uint serial)`

**결과:** `Gump`.

**조건:**

- `!c.IsDisposed && c.LocalSerial == serial`

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `disconnected`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:1113`.

`private void ApplyDisconnectPauseState(bool disconnected)`

**결과:** `void`.

**조건:**

- `changedRunningState`

**호출:**

- `script.SetDisconnectPause`
- [`MarkRuntimeStateChanged`](KO-Runtime-Helpers-7#helper-7beb168b26946777)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `CancellationToken owner`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3779`.

`internal void CancelNextServerTarget(CancellationToken owner)`

**결과:** `void`.

**조건:**

- `HasServerTargetCursor()`

**호출:**

- `owner.ThrowIfCancellationRequested`
- [`HasServerTargetCursor`](KO-Runtime-Helpers-F#helper-f71902e6e1bf378b)
- `_world.TargetManager.CancelTarget`
- `_pendingTargets.Enqueue`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string key`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4378`.

`internal BadNewbieProcedureInfo FindProcedure(string key)`

**결과:** `BadNewbieProcedureInfo`.

**조건:**

- `string.IsNullOrWhiteSpace(key)`
- `lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `lookup.EndsWith("()", StringComparison.Ordinal)`
- `subIndex >= 0`

**호출:**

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

전체 코드는 소스 파일에 있으며 아래는 정확한 발췌입니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string selector, string key, string name = null`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieExecutionControl.cs:251`.

`private static bool MatchesProcedureSelector(string selector, string key, string name = null)`

**결과:** `bool`.

**조건:**

- `string.Equals(selector, key, StringComparison.OrdinalIgnoreCase)

                || string.Equals(selector, name, StringComparison.OrdinalIgnoreCase)`
- `string.IsNullOrEmpty(key) || selector.Contains("::", StringComparison.Ordinal)`
- `split < 0`
- `occurrence > 0`

**호출:**

- `string.Equals`
- `string.IsNullOrEmpty`
- `selector.Contains`
- `key.LastIndexOf`
- `key.Substring`
- `declaredName.LastIndexOf`
- `declaredName.Substring`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:948`.

`internal void PrepareForReconnect()`

**결과:** `void`.

**호출:**

- [`ApplyDisconnectPauseState`](KO-Runtime-Helpers-D#helper-df6deda2a1784b29)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int milliseconds`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:55`.

`public void Wait(int milliseconds)`

**결과:** `void`.

**조건:**

- `milliseconds<0`
- `timerWait!=null`
- `bridge!=null`

**호출:**

- `nameof`
- `.Invoke`
- `timerWait`
- [`bridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Thread.Sleep`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4140`.

`public void Attack(string id)`

**결과:** `void`.

**호출:**

- [`Attack`](KO-Runtime-Helpers-9#helper-92d9eb895bcff1af) ([2](KO-Runtime-Helpers-D#helper-d4ce478e011542e0))
- [`GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](KO-Runtime-Helpers-9#helper-93966f714d89546d))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```


<a id="helper-ddfeb819996655c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `LegacyEventSubscription subscription`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6322`.

`private void CaptureLegacyEventSnapshot(LegacyEventSubscription subscription)`

**결과:** `void`.

**조건:**

- `serial != 0 && serial != bridge.Self`

**호출:**

- [`bridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7)
- [`bridge.Dead`](KO-Runtime-Helpers-C#helper-c9210c4308db32c5)
- `subscription.KnownMobiles.Clear`
- [`bridge.GetMobiles`](KO-Runtime-Helpers-D#helper-df514fc24611d9e9)
- `Array.Empty<int>`
- `subscription.KnownMobiles.Add`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int enabled`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4001`.

`public void CircleTrans(int enabled)`

**결과:** `void`.

**호출:**

- [`bridge.CircleTrans`](KO-Runtime-Helpers-5#helper-5f9c3819d88f5ee7) ([2](KO-Runtime-Helpers-F#helper-f82f7b8c0202ae8a))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```


<a id="helper-da4d05de92803668"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `typeValue`, `colorValue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3649`.

`void AddEntry(InjectionValue typeValue, InjectionValue colorValue)`

**결과:** `void`.

**호출:** `types.Add`, `ResolveType`, `colors.Add`, [`NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
void AddEntry(InjectionValue typeValue, InjectionValue colorValue)

            {

                types.Add(ResolveType(typeValue));

                colors.Add(NumberConversions.ToInt(colorValue));

            }
```

<a id="helper-d2dcfa8f8037ede2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindType`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `typeValue`, `colorValue`, `containerValue`, `distanceValue`, `notorietyValue`, `nearestValue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4954`.

`private InjectionValue CompactFindType(InjectionValue typeValue, InjectionValue colorValue,

            InjectionValue containerValue, InjectionValue distanceValue, InjectionValue notorietyValue,

            InjectionValue nearestValue)`

**결과:** `InjectionValue`.

**결과:** `serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial))`; `fallback == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(fallback))`.

**호출:** [`ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4) ([2](KO-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1)), [`NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), [`ConvertContainer`](KO-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](KO-Runtime-Helpers-E#helper-e8f71ea40db7e56e)), [`ResolveCompactDistance`](KO-Runtime-Helpers-6#helper-6cd9bbd8eee52d89), [`ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac), [`ParseIntMask`](KO-Runtime-Helpers-9#helper-9eabe297db8b5e65), [`FindFilteredMobileSerial`](KO-Runtime-Helpers-1#helper-10f9deb95a1e9e5b), [`bridge.GetFindVertical`](KO-Runtime-Helpers-4#helper-47e84a41a8f0c276).

**조건:** `container <= 1 || hasNotorietyFilter`; `serial != 0 || hasNotorietyFilter`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](KO-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(containerValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](KO-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(nearestValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](KO-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](KO-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(type, notorietyValue, distance, nearest, bridge.GetFindVertical(), color, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](KO-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](KO-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, container, distance, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](KO-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(fallback)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `HashSet<int> worn`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:20`.

`internal bool Matches(HashSet<int> worn)`

**결과:** `bool`.

**호출:**

- `Forbidden.Overlaps`
- `Required.All`
- `group.Overlaps`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal bool Matches(HashSet<int> worn)
                => worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn));
```


<a id="helper-dead15661a0b61b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1740`.

**결과:** `CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False`; `InjectionValue.True`; `InjectionValue.False`.

**조건:** `arguments[0].Kind == InjectionValueKind.String`; `castAccepted != 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](KO-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](KO-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](KO-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1722`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](KO-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<a id="helper-df1c1690ada1d527"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1625`.

**결과:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetDropDelay())`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](KO-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](KO-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a id="helper-defb9d7b84fbdaf5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1715`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](KO-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<a id="helper-de65dd14de7e6575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1337`.

**결과:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-d349da02eec52ab6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1653`.

**결과:** `new InjectionValue(bridge.GetDir(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](KO-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<a id="helper-d43a5d5e58f4574b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1670`.

**결과:** `StringArray(bridge.GetLastMenuItems())`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](KO-Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<a id="helper-d1ff5c2d53324701"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1418`.

**결과:** `new InjectionValue(state.RunUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<a id="helper-dd8d0b18b0a64089"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1535`.

**결과:** `new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](KO-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<a id="helper-d9c13e4475dd62d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2125`.

**결과:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](KO-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<a id="helper-d046fb270cdbc90f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1451`.

**결과:** `new InjectionValue(bridge.Mana)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](KO-Runtime-Helpers-3#helper-3233fd8bd13bf59f): [`bridge.Mana`](KO-Runtime-Helpers-3#helper-3233fd8bd13bf59f).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<a id="helper-d6f4fb62dbe5bb03"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1666`.

**결과:** `new InjectionValue(bridge.MenuPresent())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](KO-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<a id="helper-d00762d3636a1d0e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1662`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](KO-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-dda0275558da7740"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1605`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](KO-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-d6e629239f63f115"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1387`.

**결과:** `new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<a id="helper-d6dec8cab8ecb4b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`

아래 식의 값을 반환합니다.

**매개변수:** `index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2973`.

`string Text(int index)`

**결과:** `string`.

**결과:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**호출:** `arguments[index].ToString`.

**호출:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-dd4b65ede3d144f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3098`.

**조건:** `arguments.Length > 1`; `arguments.Length > 0`.

**호출:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a id="helper-d3563e5a8bb96ad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3106`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](KO-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a id="helper-d3a33f11dfa9fd9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3102`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](KO-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<a id="helper-d9141fe30e2b7e6a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue stateFilter`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3873`.

`public int FindMobile(InjectionValue stateFilter)`

**결과:** `int`.

**호출:**

- [`FindMobile`](KO-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](KO-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](KO-Runtime-Helpers-8#helper-82c664293d06153a) · [4](KO-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](KO-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](KO-Runtime-Helpers-D#helper-d9141fe30e2b7e6a))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-d377d3de4a07781d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListSize`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3508`.

`public int GListSize()`

**결과:** `int`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```


<a id="helper-d7cf481b45ce31a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue timeout`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3961`.

`public int GetPing(InjectionValue timeout)`

**결과:** `int`.

**호출:**

- [`bridge.GetPing`](KO-Runtime-Helpers-7#helper-7899f3921eaa1062) ([2](KO-Runtime-Helpers-F#helper-fb7713c0209f6d32))
- `Math.Max`
- [`NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-db36dc7962fed657"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3953`.

`public int GetQuantity(int id)`

**결과:** `int`.

**호출:**

- [`bridge.GetQuantity`](KO-Runtime-Helpers-0#helper-0d54b184a9e6f7a0)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```


<a id="helper-d2824ca78fc824ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3777`.

`public int GetX(int id)`

**결과:** `int`.

**호출:**

- [`bridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```


<a id="helper-d270ddca2ddf12db"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3453`.

`public int GumpExists(InjectionValue id)`

**결과:** `int`.

**호출:**

- [`bridge.GumpExists`](KO-Runtime-Helpers-E#helper-e77a925469838189)
- [`NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```


<a id="helper-dbe2274817a55478"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string pattern, int startTime, int endTime, int limit`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5634`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**결과:** `int`.

**호출:**

- [`InJournalBetweenTimesCore`](KO-Runtime-Helpers-B#helper-baa8378f0b60387c)
- `Math.Max`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```


<a id="helper-dc5c2005cb4a8ac5"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `double timestamp`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5767`.

`private int JournalEntryTime(double timestamp)`

**결과:** `int`.

**조건:**

- `timestamp <= 0d`
- `milliseconds <= 0d`

**호출:**

- `DateTime.FromOADate`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string kind, int id, string value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3270`.

`private void QueueGumpControl(string kind, int id, string value)`

**결과:** `void`.

**조건:**

- `bridge is IApiGumpAutomation automation`

**호출:**

- `automation.QueueGumpControl`
- [`bridge.SetGumpValue`](KO-Runtime-Helpers-E#helper-e73dfb2513a1160a)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void QueueGumpControl(string kind, int id, string value)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);

            else bridge.SetGumpValue(-1, kind, id, value);

        }
```


<a id="helper-dd3b909aab902f33"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`

이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.

**매개변수:** `serial`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1096`.

`int IsDeadState(int serial)`

**결과:** `int`.

**결과:** `0`; `serial == bridge.Self ? bridge.Dead() : bridge.IsDead(serial)`.

**호출:** [`bridge.Dead`](KO-Runtime-Helpers-C#helper-c9210c4308db32c5), [`bridge.IsDead`](KO-Runtime-Helpers-C#helper-cb32827cbd39bb26).

**조건:** `serial <= 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](KO-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](KO-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6222`.

`public void SaveConfig()`

**결과:** `void`.

**호출:**

- [`bridge.SaveConfig`](KO-Runtime-Helpers-5#helper-5a556197256f5342)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```


<a id="helper-dc807891033dd955"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6172`.

`public int Snap()`

**결과:** `int`.

**호출:**

- [`bridge.Snap`](KO-Runtime-Helpers-2#helper-2a14269a99e31840)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```


<a id="helper-df92ca5d6a13eed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6173`.

`public int Snap(string name)`

**결과:** `int`.

**호출:**

- [`bridge.Snap`](KO-Runtime-Helpers-2#helper-2a14269a99e31840)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```


<a id="helper-da043bae27ec249f"></a>
## `InjectionScript.Runtime.InjectionApiUO.StringArray`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `IEnumerable<string> values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2664`.

`private static InjectionValue StringArray(IEnumerable<string> values)`

**결과:** `InjectionValue`.

**호출:**

- `(values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray`
- `(values ?? Array.Empty<string>()).Select`
- `Array.Empty<string>`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue StringArray(IEnumerable<string> values)

            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-da88028ce0608a94"></a>
## `InjectionScript.Runtime.InjectionApiUO.Timer`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6178`.

`public int Timer()`

**결과:** `int`.

**호출:**

- `Math.Max`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```


<a id="helper-d641fd02d4c58eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToBoolean`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5357`.

`private static bool ToBoolean(InjectionValue value)`

**결과:** `bool`.

**조건:**

- `value.Kind == InjectionValueKind.String`
- `bool.TryParse(text, out bool flag)`

**호출:**

- `(value.String ?? string.Empty).Trim`
- `bool.TryParse`
- [`NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](KO-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, out int id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4069`.

`public bool TryGetObject(string name, out int id)`

**결과:** `bool`.

**조건:**

- `name.Equals("finditem", StringComparison.OrdinalIgnoreCase) && bridge.FindItem != 0`
- `name.Equals("self", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("lastcorpse", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("lasttarget", StringComparison.OrdinalIgnoreCase)`

**호출:**

- `name.Equals`
- [`bridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b)
- [`bridge.GetLastContainer`](KO-Runtime-Helpers-8#helper-812b8fce4650610a)
- `objects.TryGet`
- [`NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue mask, out EquipmentClassRule[] rules`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:98`.

`private bool TryResolveClassRules(InjectionValue mask, out EquipmentClassRule[] rules)`

**결과:** `bool`.

**조건:**

- `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any
                || mask.Kind == InjectionValueKind.Integer && mask.Integer == -1`
- `mask.Kind == InjectionValueKind.String`
- `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)
                    || raw.Equals("all", StringComparison.OrdinalIgnoreCase)`
- `mask.Kind != InjectionValueKind.Array || mask.Array.Length == 0`

**호출:**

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

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int type`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4190`.

`public int UseType(int type)`

**결과:** `int`.

**호출:**

- [`UseType`](KO-Runtime-Helpers-4#helper-4664712bde2ea54b) ([2](KO-Runtime-Helpers-6#helper-6a4068436c7d1372) · [3](KO-Runtime-Helpers-8#helper-8a0726e6499cc3df) · [4](KO-Runtime-Helpers-C#helper-cad298ba9bb0c0ae) · [5](KO-Runtime-Helpers-D#helper-d554c24c718b2f64) · [6](KO-Runtime-Helpers-F#helper-f2568455b9f36ecf))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```


<a id="helper-df4f6aff12c81042"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitGump`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string triggerId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3252`.

`public void WaitGump(string triggerId)`

**결과:** `void`.

**조건:**

- `text.Contains('|') || text.Contains(',')`

**호출:**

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

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4397`.

`public void WaitTargetSelf()`

**결과:** `void`.

**호출:**

- [`WaitTargetObject`](KO-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](KO-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](KO-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](KO-Runtime-Helpers-B#helper-bc82b8d5576134d1))

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```


<a id="helper-de42215e00170610"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**결과:** `bridge.Followers`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](KO-Runtime-Helpers-E#helper-ed45f403e8e17b24): [`bridge.Followers`](KO-Runtime-Helpers-E#helper-ed45f403e8e17b24).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-d5cdfc18df78e077"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1141`.

`serial`

**결과:** `serial`.

**결과:** `bridge.Poisoned(serial)`.

**호출:** [`bridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce).

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-d35b2334249500dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d11307f8bb1ac9c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d7ecc654c635a9e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d27c0376e06b53de"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-ded22418210aa33d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d63df6285de649f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**결과:** `value`.

**결과:** `getter(GetObject(value))`.

**호출:** `getter`, [`GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](KO-Runtime-Helpers-9#helper-93966f714d89546d)).

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-d7ddb55b1954e5a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d102ef4abc7e6e44"></a>
## `InjectionScript.Runtime.InjectionRuntime.Checkpoint`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:46`.

`private void Checkpoint()`

**결과:** `void`.

**호출:**

- `.Invoke`
- `.ThrowIfCancellationRequested`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void Checkpoint(){cancellation?.Invoke()?.ThrowIfCancellationRequested();checkpoint?.Invoke();cancellation?.Invoke()?.ThrowIfCancellationRequested();}
```


<a id="helper-d49ac42dff61a3a7"></a>
## `InjectionScript.Runtime.InjectionValue.ConvertTo`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValueKind targetKind`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:93`.

`internal object ConvertTo(InjectionValueKind targetKind)`

**결과:** `object`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name,int argumentCount`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:21`.

`public bool NativeSubrutineExists(string name,int argumentCount)`

**결과:** `bool`.

**호출:**

- `nativeSubrutines.Exists`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public bool NativeSubrutineExists(string name,int argumentCount) => nativeSubrutines.Exists(name,argumentCount);
```


<a id="helper-d414b24f94857f42"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Exists`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, int argumentCount`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:69`.

`internal bool Exists(string name, int argumentCount)`

**결과:** `bool`.

**호출:**

- `byName.TryGetValue`
- `arities.ContainsKey`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal bool Exists(string name, int argumentCount)
            => byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount);
```


<a id="helper-dab7f422de5f5bc2"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:26`.

`public IgnoreTypeFilter FilterFor(string name)`

**결과:** `IgnoreTypeFilter`.

**호출:**

- `string.IsNullOrWhiteSpace`
- `lists.TryGetValue`
- `name.Trim`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public IgnoreTypeFilter FilterFor(string name)
        {
            lock (sync)
                return !string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty;
        }
```
