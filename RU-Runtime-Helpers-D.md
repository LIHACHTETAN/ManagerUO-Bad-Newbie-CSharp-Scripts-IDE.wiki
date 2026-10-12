[uk](Runtime-Helpers-D) · [ru](RU-Runtime-Helpers-D) · [en](EN-Runtime-Helpers-D) · [de](DE-Runtime-Helpers-D) · [fr](FR-Runtime-Helpers-D) · [it](IT-Runtime-Helpers-D) · [es](ES-Runtime-Helpers-D) · [zh-tw](ZH-TW-Runtime-Helpers-D) · [ja](JA-Runtime-Helpers-D) · [ko](KO-Runtime-Helpers-D)

# Вспомогательные функции D

Внутренний код реализации, не самостоятельный скрипт.

<a id="helper-dd3e92df29981fde"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Start`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `name`, `arguments`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:175`.

`public bool Start(string name, params string[] arguments)`

**Результат:** `bool`.

**Результат:** `false`; `true`.

**Вызовы:** `Verify`, `(name ?? "").Trim`, `routines.TryGetValue`, `nameof`, `active.Any`, `active.Add`, `arguments.Clone`, `Task.Run`.

**Условия:** `!routines.TryGetValue(name, out routine!)`; `active.Any(call => call.Name.Equals(name, StringComparison.OrdinalIgnoreCase))`.

**Вызовы:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](RU-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.
- [`ClassicUO.CSharp.CSharpCallbacks.BindWorker`](RU-Runtime-Helpers-F#helper-f8f3f61b41dd19dd): `BindWorker()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:554`.

`public static void UnLoadProfile()`

**Результат:** `void`.

**Вызовы:** `ClientFontManager.Invalidate`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClientFontManager.Invalidate`](RU-Runtime-Helpers-F#helper-f9404e7d91891691): `ClientFontManager.Invalidate()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `g`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:276`.

`public static bool IsRock(ushort g)`

**Результат:** `bool`.

**Результат:** `true`; `g >= 6001 && g <= 6012`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `text`, `font`, `unicode`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:462`.

`private static void NormalizeLocalDisplayFont(string text, ref byte font, ref bool unicode)`

**Результат:** `void`.

**Вызовы:** `ResolveLocalDisplayFont`.

**Условия:** `fonts == null`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:724`.

`public static void RequestProfile(uint serial)`

**Результат:** `void`.

**Вызовы:** `Socket.Send_ProfileRequest`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static void RequestProfile(uint serial)
        {
            Socket.Send_ProfileRequest(serial);
        }
```

<a id="helper-d40a88a7d6ca9cc8"></a>
## `ClassicUO.Game.GameActions.SendAbility`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `world`, `idx`, `primary`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:918`.

`private static void SendAbility(World world, byte idx, bool primary)`

**Результат:** `void`.

**Вызовы:** `Socket.Send_StunRequest`, `Socket.Send_DisarmRequest`, `Socket.Send_UseCombatAbility`.

**Условия:** `(world.ClientLockedFeatures.Flags & LockedFeatureFlags.AOS) == 0`; `primary`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `world`, `serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameObjects/Item.cs:178`.

`public static Item Create(World world, uint serial)`

**Результат:** `Item`.

**Результат:** `i`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1125`.

`public void CancelWaitTarget()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearPendingTargets)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearPendingTargets)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

<a id="helper-df67821e71bcc138"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1961`.

`public void ClearChatUserIgnore()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(JournalManager.ClearYokoIgnoredUsers)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(JournalManager.ClearYokoIgnoredUsers)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

<a id="helper-d8671edf399a1709"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2327`.

`public void ClearMapFigures()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(WorldMapGump.ClearYokoMapFigures)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(WorldMapGump.ClearYokoMapFigures)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

<a id="helper-d974c43074e2aa90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:910`.

`public int[] ClientTargetResponse()`

**Результат:** `int[]`.

**Результат:** `_clientTargetResponse.ToArray()`.

**Вызовы:** `_clientTargetResponse.ToArray`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

<a id="helper-d1fd026ba4599c59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2256`.

`public int FindQuantity()`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Item item = _world.Items.Get(unchecked((uint)_findItem)); if (item != null && !item.IsDestroyed) { return item.Amount; } Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem)); return mobile != null && !mobile.IsDestroyed ? 1 : 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Item item = _world.Items.Get(unchecked((uint)_findItem)); if (item != null && !item.IsDestroyed) { return item.Amount; } Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem)); return mobile != null && !mobile.IsDestroyed ? 1 : 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `clilocId`, `parameters`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2463`.

`public string GetClilocById(int clilocId, string[] parameters)`

**Результат:** `string`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>())) ?? string.Empty)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>())) ?? string.Empty)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>

            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))

            ?? string.Empty);
```

<a id="helper-d4242322ce171f1b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetIntelligence(int id)`

**Результат:** `int`.

**Результат:** `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetIntelligence(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0);
```

<a id="helper-de73435894a0a88c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:675`.

`public string GetLastMenuCaption()`

**Результат:** `string`.

**Результат:** `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuCaption() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty);
```

<a id="helper-d074ec26f30ffa73"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:229`.

`public int GetMaxHP(int id)`

**Результат:** `int`.

**Результат:** `WithEntity(id, e => e.HitsMax)`.

**Вызовы:** `WithEntity`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](RU-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.HitsMax)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

<a id="helper-df514fc24611d9e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2272`.

`public int[] GetMobiles()`

**Результат:** `int[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Mobiles.Values .Where(mobile => !mobile.IsDestroyed) .Select(mobile => (int)mobile.Serial).ToArray())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Mobiles.Values .Where(mobile => !mobile.IsDestroyed) .Select(mobile => (int)mobile.Serial).ToArray())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray());
```

<a id="helper-db7518b811eda830"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2350`.

`public int[][] GetMultiPartsAtPosition(int x, int y)`

**Результат:** `int[][]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.HouseManager.Houses .SelectMany(house => house.GetMultiAt(x, y) .Where(component => component != null && !component.IsDestroyed) .Select(component => new[] { (int)component.Graphic, (int)component.Hue, (int)component.X, (int)component.Y, (int)component.Z, component.MultiOffsetX, component.MultiOffsetY, component.MultiOffsetZ, unchecked((int)house.Serial) })) .ToArray())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.HouseManager.Houses .SelectMany(house => house.GetMultiAt(x, y) .Where(component => component != null && !component.IsDestroyed) .Select(component => new[] { (int)component.Graphic, (int)component.Hue, (int)component.X, (int)component.Y, (int)component.Z, component.MultiOffsetX, component.MultiOffsetY, component.MultiOffsetZ, unchecked((int)house.Serial) })) .ToArray())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:312`.

`public int GetScriptsCount()`

**Результат:** `int`.

**Результат:** `_manager.GetScriptsCount()`.

**Вызовы:** `_manager.GetScriptsCount`.

**Вызовы:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptsCount`](RU-Runtime-Helpers-F#helper-fa91d65ed671e3f8): `_manager.GetScriptsCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetScriptsCount() => _manager.GetScriptsCount();
```

<a id="helper-dd71c8c75041b3cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`, `map`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3310`.

`public int[] GetStaticTiles(int x, int y, int map)`

**Результат:** `int[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } var result = new List<int>(); for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Static or Multi or Item) { result.Add(tile.Graphic); result.Add(tile.Z); result.Add(tile.Hue); } } return result.ToArray(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } var result = new List<int>(); for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Static or Multi or Item) { result.Add(tile.Graphic); result.Add(tile.Z); result.Add(tile.Hue); } } return result.ToArray(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}")`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:812`.

`public void GetStatus(int id)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.RequestMobileStatus`](RU-Runtime-Helpers-2#helper-2c1203a400624258): `GameActions.RequestMobileStatus(_world, (uint)id, true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id)

        {

            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));

        }
```

<a id="helper-dd27d1460f41acd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`

Возвращает значение выражения ниже.

**Параметры:** `group`, `tileId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3525`.

`public int[] GetTileDataProperties(int group, int tileId)`

**Результат:** `int[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) { ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId]; return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 }; } if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) { ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId]; return new[] { (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex, (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0, data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0 }; } return Array.Empty<int>(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) { ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId]; return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 }; } if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) { ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId]; return new[] { (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex, (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0, data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0 }; } return Array.Empty<int>(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:238`.

`public string GetTitle(int id)`

**Результат:** `string`.

**Результат:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.World.Get`](RU-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```

<a id="helper-df164d5e0cb24e0a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `entity`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1658`.

`private static void HideLocally(Entity entity)`

**Результат:** `void`.

**Вызовы:** `ReferenceEquals`, `UIManager.GetGump<PaperDollGump>`, `.RequestUpdateContents`.

**Условия:** `ReferenceEquals(SelectedObject.Object, entity)`; `entity is Item item`.

**Вызовы:**
- [`ClassicUO.Game.Managers.UIManager.GetGump`](RU-Runtime-Helpers-7#helper-71c69994389db7f5): `UIManager.GetGump<PaperDollGump>(item.Container)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.UIManager.GetGump`](RU-Runtime-Helpers-D#helper-d385a7d6cddfdb1b): `UIManager.GetGump<PaperDollGump>(item.Container)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1968`.

`public string JournalColor(int index)`

**Результат:** `string`.

**Результат:** `GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000"`.

**Вызовы:** `GetJournalEntry`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](RU-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

<a id="helper-d1c5e4d2e9f5248f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`

Возвращает значение выражения ниже.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1965`.

`public string JournalSerial(int index)`

**Результат:** `string`.

**Результат:** `GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000"`.

**Вызовы:** `GetJournalEntry`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](RU-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

<a id="helper-dc85d6b7f60a5bbd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`

Возвращает значение выражения ниже.

**Параметры:** `layer`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2052`.

`public int ObjAtLayer(int layer)`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => layer > (int)Layer.Invalid && layer <= (int)Layer.Bank ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0) : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayer(int layer) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```

<a id="helper-ddf8ee58689cc375"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1412`.

`public void OpenDoor()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(GameActions.OpenDoor)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(GameActions.OpenDoor)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

<a id="helper-da6b3ab7c1fdb4cf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1442`.

`public void QuestRequest()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestQuestMenu(_world))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestQuestMenu(_world))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.RequestQuestMenu`](RU-Runtime-Helpers-9#helper-96d1cfc4560eb863): `GameActions.RequestQuestMenu(_world)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void QuestRequest() => Invoke(() => GameActions.RequestQuestMenu(_world));
```

<a id="helper-d8aa8bddee0bd98d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:700`.

`public void RequestContextMenu(int id)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.OpenPopupMenu((uint)id))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.OpenPopupMenu((uint)id))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void RequestContextMenu(int id) => Invoke(() => GameActions.OpenPopupMenu((uint)id));
```

<a id="helper-d3d5c7d77981178f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:922`.

`public int RequestInteractiveObjectInfoTarget()`

**Результат:** `int`.

**Результат:** `0`.

**Вызовы:** `Invoke`.

**Условия:** `!_interactiveCommands`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { bool valid = selected is Entity; string result = valid ? FormatObjectInfo((Entity)selected) : "UO.Info: select an item or mobile; the selected target is not an object."; if (valid) OpenInteractiveInfoGump("C# Object Information", result); PrintInteractiveResult(result); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Info: target an item or mobile."); return 1; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _world.TargetManager.SetTargeting(selected => { bool valid = selected is Entity; string result = valid ? FormatObjectInfo((Entity)selected) : "UO.Info: select an item or mobile; the selected target is not an object."; if (valid) OpenInteractiveInfoGump("C# Object Information", result); PrintInteractiveResult(result); }, 0, TargetType.Neutral); PrintInteractiveResult("UO.Info: target an item or mobile."); return 1; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatObjectInfo`](RU-Runtime-Helpers-4#helper-497af8d342ce4659): `FormatObjectInfo((Entity)selected)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`](RU-Runtime-Helpers-2#helper-263734bf178089ea): `OpenInteractiveInfoGump("C# Object Information", result)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](RU-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult(result)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintInteractiveResult`](RU-Runtime-Helpers-9#helper-9f9637d04f128bad): `PrintInteractiveResult("UO.Info: target an item or mobile.")`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3753`.

`private void ResetFindResults()`

**Результат:** `void`.

**Вызовы:** `_foundItems.Clear`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1667`.

`public void Resync()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_Resync())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_Resync())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Resync() => Invoke(() => NetClient.Socket.Send_Resync());
```

<a id="helper-d44a4e220647ecf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectObject`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:747`.

`private GameObject SelectObject()`

**Результат:** `GameObject`.

**Результат:** `selected.Task.GetAwaiter().GetResult()`.

**Вызовы:** `Invoke`, `selected.Task.Wait`, `selected.TrySetResult`, `_cancellationToken.ThrowIfCancellationRequested`, `selected.Task.GetAwaiter().GetResult`, `selected.Task.GetAwaiter`, `_manager.ReleaseObjectSelection`.

**Условия:** `!Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`](RU-Runtime-Helpers-9#helper-91def482a5f4b471): `_manager.ReleaseObjectSelection(callback)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `type`, `color`, `quantity`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3580`.

`public void SetAutoSellRule(int type, int color, int quantity)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoShopRule`](RU-Runtime-Helpers-0#helper-02c417b4faec279a): `SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellRule(int type, int color, int quantity) =>

            Invoke(() => SetAutoShopRule(ProfileManager.CurrentProfile?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty));
```

<a id="helper-dea455047ce3c896"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1133`.

`public void SetReceivingContainer(int id)`

**Результат:** `void`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id) => State.ReceivingContainer = id;
```

<a id="helper-de012349ac43ec5f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `skillId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2065`.

`public int UseSkill(int skillId)`

**Результат:** `int`.

**Результат:** `0`; `1`.

**Вызовы:** `IsOnline`, `Invoke`.

**Условия:** `skillId <= 0 || IsOnline() == 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#helper-c5014b34d35385e7): `IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.UseSkill(skillId - 1))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.UseSkill(skillId - 1))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.UseSkill`](RU-Runtime-Helpers-4#helper-4b7402d2aadcd519): `GameActions.UseSkill(skillId - 1)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `triggerId`, `timeoutMs`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2737`.

`public int WaitGumpSelect(int triggerId, int timeoutMs)`

**Результат:** `int`.

**Результат:** `1`; `0`.

**Вызовы:** `Invoke`, `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `Wait`, `Error`.

**Условия:** `sent != 0`; `DateTime.UtcNow >= timeout`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ServerGumpsUnsafe().ToHashSet())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ServerGumpsUnsafe().ToHashSet())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](RU-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`](RU-Runtime-Helpers-C#helper-ca8591b9bc40b00a): `SendGumpButtonUnsafe(ServerGumpsUnsafe().FirstOrDefault(g => !existing.Contains(g)), triggerId, string.Empty)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(50)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.WaitGump: timeout waiting to select button {triggerId}")`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:307`.

`public static Gump GetGump(uint serial)`

**Результат:** `Gump`.

**Результат:** `c as Gump`; `null`.

**Условия:** `!c.IsDisposed && c.LocalSerial == serial`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `paused`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:891`.

`private void ApplyDisconnectPauseState(bool paused)`

**Результат:** `void`.

**Вызовы:** `Interlocked.Exchange`, `script.SetDisconnectPause`, `MarkRuntimeStateChanged`.

**Условия:** `Interlocked.Exchange(ref _appliedDisconnectPause, desired) == desired`; `changedRunningState`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `owner`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3311`.

`internal void CancelNextServerTarget(CancellationToken owner)`

**Результат:** `void`.

**Вызовы:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.TryDequeue`, `HasServerTargetCursor`, `_world.TargetManager.CancelTarget`, `_pendingTargets.Enqueue`.

**Условия:** `HasServerTargetCursor()`.

**Вызовы:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.HasServerTargetCursor`](RU-Runtime-Helpers-F#helper-f71902e6e1bf378b): `HasServerTargetCursor()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `key`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3871`.

`internal YokoProcedureInfo FindProcedure(string key)`

**Результат:** `YokoProcedureInfo`.

**Результат:** `null`; `indexed`; `exact`; `byName.Length == 1 ? byName[0] : null`.

**Вызовы:** `string.IsNullOrWhiteSpace`, `key.Trim`, `lookup.StartsWith`, `lookup.Substring(5).Trim`, `lookup.Substring`, `lookup.EndsWith`, `lookup.Substring(0, lookup.Length - 2).Trim`, `lookup.IndexOf`.

**Условия:** `string.IsNullOrWhiteSpace(key)`; `lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`; `lookup.EndsWith("()", StringComparison.Ordinal)`; `subIndex >= 0`.

Внутренний код реализации, не самостоятельный скрипт.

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

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

<a id="helper-d42f2d802205411c"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.MatchesProcedureSelector`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `selector`, `key`, `name`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:93`.

`private static bool MatchesProcedureSelector(string selector, string key, string name = null)`

**Результат:** `bool`.

**Результат:** `true`; `false`; `string.Equals(selector, declaredName, StringComparison.OrdinalIgnoreCase)`.

**Вызовы:** `string.Equals`, `string.IsNullOrEmpty`, `selector.Contains`, `key.LastIndexOf`, `key.Substring`, `declaredName.LastIndexOf`, `declaredName.Substring`.

**Условия:** `string.Equals(selector, key, StringComparison.OrdinalIgnoreCase)
                || string.Equals(selector, name, StringComparison.OrdinalIgnoreCase)`; `string.IsNullOrEmpty(key) || selector.Contains("::", StringComparison.Ordinal)`; `split < 0`; `occurrence > 0`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:767`.

`internal void PrepareForReconnect()`

**Результат:** `void`.

**Вызовы:** `ApplyDisconnectPauseState`.

**Вызовы:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ApplyDisconnectPauseState`](RU-Runtime-Helpers-D#helper-df6deda2a1784b29): `ApplyDisconnectPauseState(pause)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `milliseconds`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:55`.

`public void Wait(int milliseconds)`

**Результат:** `void`.

**Вызовы:** `nameof`, `.Invoke`, `timerWait`, `bridge.Wait`, `Thread.Sleep`.

**Условия:** `milliseconds<0`; `timerWait!=null`; `bridge!=null`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(milliseconds)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3924`.

`public void Attack(string id)`

**Результат:** `void`.

**Вызовы:** `Attack`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](RU-Runtime-Helpers-9#helper-92d9eb895bcff1af): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<a id="helper-ddfeb819996655c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `subscription`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6070`.

`private void CaptureLegacyEventSnapshot(LegacyEventSubscription subscription)`

**Результат:** `void`.

**Вызовы:** `bridge.GetHP`, `bridge.Dead`, `subscription.KnownMobiles.Clear`, `bridge.GetMobiles`, `Array.Empty<int>`, `subscription.KnownMobiles.Add`.

**Условия:** `serial != 0 && serial != bridge.Self`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](RU-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](RU-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](RU-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](RU-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `enabled`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3785`.

`public void CircleTrans(int enabled)`

**Результат:** `void`.

**Вызовы:** `bridge.CircleTrans`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](RU-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<a id="helper-da4d05de92803668"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `typeValue`, `colorValue`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3411`.

`void AddEntry(InjectionValue typeValue, InjectionValue colorValue)`

**Результат:** `void`.

**Вызовы:** `types.Add`, `ResolveType`, `colors.Add`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
void AddEntry(InjectionValue typeValue, InjectionValue colorValue)

            {

                types.Add(ResolveType(typeValue));

                colors.Add(NumberConversions.ToInt(colorValue));

            }
```

<a id="helper-d2dcfa8f8037ede2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindType`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `typeValue`, `colorValue`, `containerValue`, `distanceValue`, `notorietyValue`, `nearestValue`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4739`.

`private InjectionValue CompactFindType(InjectionValue typeValue, InjectionValue colorValue,

            InjectionValue containerValue, InjectionValue distanceValue, InjectionValue notorietyValue,

            InjectionValue nearestValue)`

**Результат:** `InjectionValue`.

**Результат:** `serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial))`; `fallback == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(fallback))`.

**Вызовы:** `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`, `ResolveCompactDistance`, `ToBoolean`, `ParseIntMask`, `FindFilteredMobileSerial`, `bridge.GetFindVertical`.

**Условия:** `container <= 1 || hasNotorietyFilter`; `serial != 0 || hasNotorietyFilter`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](RU-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(containerValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](RU-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(nearestValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](RU-Runtime-Helpers-9#helper-9eabe297db8b5e65): `ParseIntMask(notorietyValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](RU-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(type, notorietyValue, distance, nearest, bridge.GetFindVertical(), color, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](RU-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, color, container, distance, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(fallback)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `worn`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:20`.

`internal bool Matches(HashSet<int> worn)`

**Результат:** `bool`.

**Результат:** `worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn))`.

**Вызовы:** `Forbidden.Overlaps`, `Required.All`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal bool Matches(HashSet<int> worn)
                => worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn));
```

<a id="helper-dead15661a0b61b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1662`.

**Результат:** `CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False`; `InjectionValue.True`; `InjectionValue.False`.

**Условия:** `arguments[0].Kind == InjectionValueKind.String`; `castAccepted != 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](RU-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](RU-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](RU-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](RU-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1644`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](RU-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<a id="helper-df1c1690ada1d527"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1547`.

**Результат:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetDropDelay())`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](RU-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](RU-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a id="helper-defb9d7b84fbdaf5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1637`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](RU-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<a id="helper-de65dd14de7e6575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1261`.

**Результат:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](RU-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](RU-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-d349da02eec52ab6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1575`.

**Результат:** `new InjectionValue(bridge.GetDir(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](RU-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<a id="helper-d43a5d5e58f4574b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1592`.

**Результат:** `StringArray(bridge.GetLastMenuItems())`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](RU-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](RU-Runtime-Helpers-E#helper-e9ab1447f350d576): `bridge.GetLastMenuItems()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<a id="helper-d1ff5c2d53324701"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1342`.

**Результат:** `new InjectionValue(state.RunUnmountTimer)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<a id="helper-dd8d0b18b0a64089"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1459`.

**Результат:** `new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](RU-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<a id="helper-d9c13e4475dd62d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2036`.

**Результат:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](RU-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<a id="helper-d046fb270cdbc90f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1375`.

**Результат:** `new InjectionValue(bridge.Mana)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](RU-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<a id="helper-d6f4fb62dbe5bb03"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1588`.

**Результат:** `new InjectionValue(bridge.MenuPresent())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](RU-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<a id="helper-d00762d3636a1d0e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1584`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](RU-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-dda0275558da7740"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1527`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](RU-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-d6e629239f63f115"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1311`.

**Результат:** `new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<a id="helper-d6dec8cab8ecb4b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`

Возвращает значение выражения ниже.

**Параметры:** `index`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2825`.

`string Text(int index)`

**Результат:** `string`.

**Результат:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**Вызовы:** `arguments[index].ToString`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-dd4b65ede3d144f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2946`.

**Условия:** `arguments.Length > 1`; `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a id="helper-d3563e5a8bb96ad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2954`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](RU-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a id="helper-d3a33f11dfa9fd9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2950`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](RU-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<a id="helper-d9141fe30e2b7e6a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Возвращает значение выражения ниже.

**Параметры:** `stateFilter`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3657`.

`public int FindMobile(InjectionValue stateFilter)`

**Результат:** `int`.

**Вызовы:** `FindMobile`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](RU-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a id="helper-d377d3de4a07781d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListSize`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3283`.

`public int GListSize()`

**Результат:** `int`.

**Результат:** `globalList.Count`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<a id="helper-d7cf481b45ce31a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Возвращает значение выражения ниже.

**Параметры:** `timeout`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3745`.

`public int GetPing(InjectionValue timeout)`

**Результат:** `int`.

**Результат:** `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.

**Вызовы:** `bridge.GetPing`, `Math.Max`, `NumberConversions.ToInt`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](RU-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<a id="helper-db36dc7962fed657"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3737`.

`public int GetQuantity(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetQuantity(id)`.

**Вызовы:** `bridge.GetQuantity`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](RU-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a id="helper-d2824ca78fc824ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3561`.

`public int GetX(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetX(id)`.

**Вызовы:** `bridge.GetX`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```

<a id="helper-d270ddca2ddf12db"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3228`.

`public int GumpExists(InjectionValue id)`

**Результат:** `int`.

**Результат:** `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.

**Вызовы:** `bridge.GumpExists`, `NumberConversions.ToInt`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GumpExists`](RU-Runtime-Helpers-E#helper-e77a925469838189): `bridge.GumpExists(NumberConversions.ToInt(id), -1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

<a id="helper-dbe2274817a55478"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Возвращает значение выражения ниже.

**Параметры:** `pattern`, `startTime`, `endTime`, `limit`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5382`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Результат:** `int`.

**Вызовы:** `InJournalBetweenTimesCore`, `Math.Max`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimesCore`](RU-Runtime-Helpers-B#helper-baa8378f0b60387c): `InJournalBetweenTimesCore(pattern, startTime, endTime, limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

<a id="helper-dc5c2005cb4a8ac5"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `timestamp`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5515`.

`private int JournalEntryTime(double timestamp)`

**Результат:** `int`.

**Результат:** `-1`; `0`; `milliseconds >= int.MaxValue ? int.MaxValue : (int)milliseconds`.

**Вызовы:** `DateTime.FromOADate`.

**Условия:** `timestamp <= 0d`; `milliseconds <= 0d`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `kind`, `id`, `value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3123`.

`private void QueueGumpControl(string kind, int id, string value)`

**Результат:** `void`.

**Вызовы:** `automation.QueueGumpControl`, `bridge.SetGumpValue`.

**Условия:** `bridge is IApiGumpAutomation automation`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](RU-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, kind, id, value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void QueueGumpControl(string kind, int id, string value)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);

            else bridge.SetGumpValue(-1, kind, id, value);

        }
```

<a id="helper-dd3b909aab902f33"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`

Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.

**Параметры:** `serial`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1017`.

`int IsDeadState(int serial)`

**Результат:** `int`.

**Результат:** `0`; `serial == bridge.Self ? bridge.Dead() : bridge.IsDead(serial)`.

**Вызовы:** `bridge.Dead`, `bridge.IsDead`.

**Условия:** `serial <= 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](RU-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](RU-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5970`.

`public void SaveConfig()`

**Результат:** `void`.

**Вызовы:** `bridge.SaveConfig`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](RU-Runtime-Helpers-5#helper-5a556197256f5342): `bridge.SaveConfig()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<a id="helper-dc807891033dd955"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5920`.

`public int Snap()`

**Результат:** `int`.

**Результат:** `bridge.Snap(null, 100, true)`.

**Вызовы:** `bridge.Snap`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](RU-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a id="helper-df92ca5d6a13eed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Возвращает значение выражения ниже.

**Параметры:** `name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5921`.

`public int Snap(string name)`

**Результат:** `int`.

**Результат:** `bridge.Snap(name, 100, true)`.

**Вызовы:** `bridge.Snap`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](RU-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a id="helper-da043bae27ec249f"></a>
## `InjectionScript.Runtime.InjectionApiUO.StringArray`

Возвращает значение выражения ниже.

**Параметры:** `values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2514`.

`private static InjectionValue StringArray(IEnumerable<string> values)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray())`.

**Вызовы:** `(values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray`, `(values ?? Array.Empty<string>()).Select`, `Array.Empty<string>`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue StringArray(IEnumerable<string> values)

            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-da88028ce0608a94"></a>
## `InjectionScript.Runtime.InjectionApiUO.Timer`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5926`.

`public int Timer()`

**Результат:** `int`.

**Результат:** `(int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d))`.

**Вызовы:** `Math.Max`, `Math.Min`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

<a id="helper-d641fd02d4c58eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToBoolean`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5105`.

`private static bool ToBoolean(InjectionValue value)`

**Результат:** `bool`.

**Результат:** `flag`; `NumberConversions.ToInt(value) != 0`.

**Вызовы:** `(value.String ?? string.Empty).Trim`, `bool.TryParse`, `NumberConversions.ToInt`.

**Условия:** `value.Kind == InjectionValueKind.String`; `bool.TryParse(text, out bool flag)`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `name`, `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3853`.

`public bool TryGetObject(string name, out int id)`

**Результат:** `bool`.

**Результат:** `true`; `false`.

**Вызовы:** `name.Equals`, `bridge.GetLastObject`, `bridge.GetLastContainer`, `objects.TryGet`, `NumberConversions.TryStr2Int`.

**Условия:** `name.Equals("finditem", StringComparison.OrdinalIgnoreCase) && bridge.FindItem != 0`; `name.Equals("self", StringComparison.OrdinalIgnoreCase)`; `name.Equals("lastcorpse", StringComparison.OrdinalIgnoreCase)`; `name.Equals("lasttarget", StringComparison.OrdinalIgnoreCase)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastContainer`](RU-Runtime-Helpers-8#helper-812b8fce4650610a): `bridge.GetLastContainer()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](RU-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out var value)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](RU-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](RU-Runtime-Helpers-7#helper-7a3c45512ac91231): `bridge.FindItem`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastCorpse`](RU-Runtime-Helpers-7#helper-7ed422daabc82f70): `bridge.LastCorpse`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](RU-Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](RU-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `mask`, `rules`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:98`.

`private bool TryResolveClassRules(InjectionValue mask, out EquipmentClassRule[] rules)`

**Результат:** `bool`.

**Результат:** `true`; `false`.

**Вызовы:** `(mask.String ?? string.Empty).Trim`, `raw.Equals`, `raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select(s => new InjectionValue(s.Trim())).ToArray`, `raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.None)
                    .Select`, `raw.Split`, `classRules.TryGetValue`, `(value.String ?? string.Empty).Trim`, `resolved.Contains`.

**Условия:** `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any
                || mask.Kind == InjectionValueKind.Integer && mask.Integer == -1`; `mask.Kind == InjectionValueKind.String`; `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)
                    || raw.Equals("all", StringComparison.OrdinalIgnoreCase)`; `mask.Kind != InjectionValueKind.Array || mask.Array.Length == 0`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `type`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3974`.

`public int UseType(int type)`

**Результат:** `int`.

**Результат:** `UseType(type, -1)`.

**Вызовы:** `UseType`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](RU-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a id="helper-df4f6aff12c81042"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitGump`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `triggerId`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3105`.

`public void WaitGump(string triggerId)`

**Результат:** `void`.

**Вызовы:** `(triggerId ?? string.Empty).Trim`, `text.Contains`, `text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray`, `text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select`, `text.Split`, `CompactWaitGump`, `WaitGump`, `NumberConversions.ToInt`.

**Условия:** `text.Contains('|') || text.Contains(',')`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](RU-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](RU-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4181`.

`public void WaitTargetSelf()`

**Результат:** `void`.

**Вызовы:** `WaitTargetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```

<a id="helper-de42215e00170610"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Результат:** `bridge.Followers`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-d5cdfc18df78e077"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1062`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.Poisoned(serial)`.

**Вызовы:** `bridge.Poisoned`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](RU-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-dccedb2ab265720d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:841`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactNewMoveXY(values))`.

**Вызовы:** `CompactNewMoveXY`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](RU-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a id="helper-d35b2334249500dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d11307f8bb1ac9c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d7ecc654c635a9e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d27c0376e06b53de"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-ded22418210aa33d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d63df6285de649f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-d7ddb55b1954e5a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d102ef4abc7e6e44"></a>
## `InjectionScript.Runtime.InjectionRuntime.Checkpoint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:34`.

`private void Checkpoint()`

**Результат:** `void`.

**Вызовы:** `.Invoke`, `.ThrowIfCancellationRequested`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void Checkpoint(){cancellation?.Invoke()?.ThrowIfCancellationRequested();checkpoint?.Invoke();cancellation?.Invoke()?.ThrowIfCancellationRequested();}
```

<a id="helper-d49ac42dff61a3a7"></a>
## `InjectionScript.Runtime.InjectionValue.ConvertTo`

Возвращает значение выражения ниже.

**Параметры:** `targetKind`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:93`.

`internal object ConvertTo(InjectionValueKind targetKind)`

**Результат:** `object`.

**Результат:** `this`; `(int)this`; `(double)this`; `(string)this`; `(InjectionValue[])this`; `(InjectionObject)this`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `name`, `argumentCount`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:21`.

`public bool NativeSubrutineExists(string name,int argumentCount)`

**Результат:** `bool`.

**Результат:** `nativeSubrutines.Exists(name,argumentCount)`.

**Вызовы:** `nativeSubrutines.Exists`.

**Вызовы:**
- [`InjectionScript.Runtime.NativeSubrutineMetadata.Exists`](RU-Runtime-Helpers-D#helper-d414b24f94857f42): `nativeSubrutines.Exists(name,argumentCount)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public bool NativeSubrutineExists(string name,int argumentCount) => nativeSubrutines.Exists(name,argumentCount);
```

<a id="helper-d414b24f94857f42"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Exists`

Возвращает значение выражения ниже.

**Параметры:** `name`, `argumentCount`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:69`.

`internal bool Exists(string name, int argumentCount)`

**Результат:** `bool`.

**Результат:** `byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount)`.

**Вызовы:** `byName.TryGetValue`, `arities.ContainsKey`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal bool Exists(string name, int argumentCount)
            => byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount);
```

<a id="helper-dab7f422de5f5bc2"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`

Возвращает значение выражения ниже.

**Параметры:** `name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:26`.

`public IgnoreTypeFilter FilterFor(string name)`

**Результат:** `IgnoreTypeFilter`.

**Результат:** `!string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty`.

**Вызовы:** `string.IsNullOrWhiteSpace`, `lists.TryGetValue`, `name.Trim`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public IgnoreTypeFilter FilterFor(string name)
        {
            lock (sync)
                return !string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty;
        }
```
