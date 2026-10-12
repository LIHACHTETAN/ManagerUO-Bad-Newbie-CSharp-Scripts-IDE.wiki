[uk](Runtime-Helpers-E) · [ru](RU-Runtime-Helpers-E) · [en](EN-Runtime-Helpers-E) · [de](DE-Runtime-Helpers-E) · [fr](FR-Runtime-Helpers-E) · [it](IT-Runtime-Helpers-E) · [es](ES-Runtime-Helpers-E) · [zh-tw](ZH-TW-Runtime-Helpers-E) · [ja](JA-Runtime-Helpers-E) · [ko](KO-Runtime-Helpers-E)

# Вспомогательные функции E

Внутренний код реализации, не самостоятельный скрипт.

<a id="helper-e5f495f2b91baaff"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadState`

Возвращает значение выражения ниже.

**Параметры:** `name`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:318`.

`private int ReadState(string name)`

**Результат:** `int`.

**Вызовы:** `Convert.ToInt32`, `native`, `name.ToLowerInvariant`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private int ReadState(string name) => Convert.ToInt32(native(name.ToLowerInvariant() switch
    {
        "death" => "Dead", "changehitpoints" => "GetHP", "changemana" => "Mana", "changestamina" => "Stamina",
        _ => throw new ArgumentException("Unsupported state event: " + name)
    }, []));
```

<a id="helper-e55b7fda02573619"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.Verify`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:97`.

`private void Verify()`

**Результат:** `void`.

**Вызовы:** `nameof`, `CSharpExecutionScope.VerifyActive`, `cancellation.ThrowIfCancellationRequested`, `Callbacks.Verify`, `checkpoint`.

**Условия:** `disposed`.

**Вызовы:**
- [`ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`](RU-Runtime-Helpers-6#helper-649858299f5d1016): `CSharpExecutionScope.VerifyActive()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1389`.

`public void CloseHandle()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => Client.Game?.Exit())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => Client.Game?.Exit())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

<a id="helper-eb0d0dbf66ecd61d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`

Возвращает значение выражения ниже.

**Параметры:** `graphic`, `serial`, `amount`, `hue`, `x`, `y`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2278`.

`public int CreateFakeItem(int graphic, int serial, int amount, int hue, int x, int y)`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue) return 0; uint requestedSerial = unchecked((uint)serial); uint fakeSerial; if (serial != 0) { if (!SerialHelper.IsItem(requestedSerial)) return 0; fakeSerial = requestedSerial; } else { do { if (_nextYokoFakeItemSerial < 0x7F000000) _nextYokoFakeItemSerial = 0x7FFEFFFF; fakeSerial = _nextYokoFakeItemSerial--; } while (_world.Get(fakeSerial) != null); } Item item = _world.GetOrCreateItem(fakeSerial); if (item == null) return 0; if (SerialHelper.IsValid(item.Container)) _world.RemoveItemFromContainer(item); item.Container = 0xFFFF_FFFF; item.Graphic = (ushort)graphic; item.CheckGraphicChange(); item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue); item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue); item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue); item.Z = _world.Player.Z; item.Layer = Layer.Invalid; item.AllowedToDraw = true; item.IsDamageable = false; item.IsMulti = false; return unchecked((int)fakeSerial); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue) return 0; uint requestedSerial = unchecked((uint)serial); uint fakeSerial; if (serial != 0) { if (!SerialHelper.IsItem(requestedSerial)) return 0; fakeSerial = requestedSerial; } else { do { if (_nextYokoFakeItemSerial < 0x7F000000) _nextYokoFakeItemSerial = 0x7FFEFFFF; fakeSerial = _nextYokoFakeItemSerial--; } while (_world.Get(fakeSerial) != null); } Item item = _world.GetOrCreateItem(fakeSerial); if (item == null) return 0; if (SerialHelper.IsValid(item.Container)) _world.RemoveItemFromContainer(item); item.Container = 0xFFFF_FFFF; item.Graphic = (ushort)graphic; item.CheckGraphicChange(); item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue); item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue); item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue); item.Z = _world.Player.Z; item.Layer = Layer.Invalid; item.AllowedToDraw = true; item.IsDamageable = false; item.IsMulti = false; return unchecked((int)fakeSerial); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.SerialHelper.IsItem`](RU-Runtime-Helpers-E#helper-e74b2c6236acd8dc): `SerialHelper.IsItem(requestedSerial)`.
- [`ClassicUO.Game.World.Get`](RU-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(fakeSerial)`.
- [`ClassicUO.Game.World.GetOrCreateItem`](RU-Runtime-Helpers-9#helper-907c20bf4f49e480): `_world.GetOrCreateItem(fakeSerial)`.
- [`ClassicUO.Game.SerialHelper.IsValid`](RU-Runtime-Helpers-2#helper-283df44d6e62c317): `SerialHelper.IsValid(item.Container)`.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](RU-Runtime-Helpers-E#helper-e3d42fa0d293483a): `_world.RemoveItemFromContainer(item)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](RU-Runtime-Helpers-3#helper-3eaa5219448f6758): `_world.RemoveItemFromContainer(item)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:164`.

`public int EnergyResistance`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int EnergyResistance => Invoke(() => CurrentPlayer?.EnergyResistance ?? 0);
```

<a id="helper-ed35e022d34774c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2267`.

`public int FindFullQuantity()`

**Результат:** `int`.

**Результат:** `_findFullQuantity`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindFullQuantity() => _findFullQuantity;
```

<a id="helper-eb9172be848e2db4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:599`.

`public int Flying(int id)`

**Результат:** `int`.

**Результат:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.World.Get`](RU-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

<a id="helper-ed45f403e8e17b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:166`.

`public int Followers`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.Followers ?? 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Followers ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Followers ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Followers => Invoke(() => CurrentPlayer?.Followers ?? 0);
```

<a id="helper-e9ab1447f350d576"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:692`.

`public string[] GetLastMenuItems()`

**Результат:** `string[]`.

**Результат:** `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

<a id="helper-e858867fe568fe87"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`

Возвращает значение выражения ниже.

**Параметры:** `objectId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2466`.

`public int GetPrice(int objectId)`

**Результат:** `int`.

**Результат:** `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

<a id="helper-ee188dc314ab1eb5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`

Возвращает значение выражения ниже.

**Параметры:** `group`, `tileId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3509`.

`public long GetTileFlags(int group, int tileId)`

**Результат:** `long`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags); if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags); return 0L; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags); if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags); return 0L; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `firstId`, `secondId`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2906`.

`public int GumpExists(int firstId, int secondId)`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); if (secondId != -1) { return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0; } return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId) || firstId >= 0 && firstId < gumps.Count ? 1 : 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); if (secondId != -1) { return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0; } return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId) || firstId >= 0 && firstId < gumps.Count ? 1 : 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](RU-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `callbackName`, `x`, `y`, `z`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1519`.

`public int InvokeStepCallback(string callbackName, int x, int y, int z)`

**Результат:** `int`.

**Результат:** `1`.

**Вызовы:** `string.IsNullOrWhiteSpace`, `(_csharpGlobals ?? throw new InvalidOperationException("Register movement callbacks in the current C# script context."))

                .InvokeStepCallback`.

**Условия:** `string.IsNullOrWhiteSpace(callbackName)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:237`.

`public int IsFemale(int id)`

**Результат:** `int`.

**Результат:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.World.Get`](RU-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

<a id="helper-eff247e972bae18d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:248`.

`public int IsTrade()`

**Результат:** `int`.

**Результат:** `Invoke(() => FindTrade(0) != null ? 1 : 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => FindTrade(0) != null ? 1 : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => FindTrade(0) != null ? 1 : 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](RU-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsTrade() => Invoke(() => FindTrade(0) != null ? 1 : 0);
```

<a id="helper-e228572b9238c4f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont`

Возвращает значение выражения ниже.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1969`.

`public int JournalFont(int index)`

**Результат:** `int`.

**Результат:** `GetJournalEntry(index)?.Font ?? 0`.

**Вызовы:** `GetJournalEntry`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](RU-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int JournalFont(int index) => GetJournalEntry(index)?.Font ?? 0;
```

<a id="helper-ee3bc2e231659a50"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1359`.

`public void LClick(int x, int y)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](RU-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](RU-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0002, 0x0004)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0002, 0x0004);

        });
```

<a id="helper-e85e223d751ec801"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int Luck`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.Luck ?? 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Luck ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Luck ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Luck => Invoke(() => CurrentPlayer?.Luck ?? 0);
```

<a id="helper-e34580175037abcd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Возвращает значение выражения ниже.

**Параметры:** `gameObject`, `type`, `color`, `ignoredTypes`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3764`.

`private bool MatchesFindIdentity(Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes)`

**Результат:** `bool`.

**Вызовы:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`.

**Вызовы:**
- [`InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`](RU-Runtime-Helpers-2#helper-2e1a32bd9977890e): `ignoredTypes.Matches(gameObject.Graphic, gameObject.Hue)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1535`.

`public void PartyInvite(int serial)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.QueueTarget((uint)serial); GameActions.RequestPartyInviteByTarget(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.QueueTarget((uint)serial); GameActions.RequestPartyInviteByTarget(); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.RequestPartyInviteByTarget`](RU-Runtime-Helpers-3#helper-35dcfb73b56513e6): `GameActions.RequestPartyInviteByTarget()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void PartyInvite(int serial) => Invoke(() =>

        {

            _manager.QueueTarget((uint)serial);

            GameActions.RequestPartyInviteByTarget();

        });
```

<a id="helper-ec77b11e3257b27d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyLeave`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1541`.

`public void PartyLeave()`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.RequestPartyQuit`](RU-Runtime-Helpers-B#helper-b1a1ec0ca009b518): `GameActions.RequestPartyQuit(_world.Player)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void PartyLeave() => Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); });
```

<a id="helper-e7392d5628e42c16"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1532`.

`public int[] PartyMembersList()`

**Результат:** `int[]`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Party.Members .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Party.Members .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray())`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] PartyMembersList() => Invoke(() => _world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray());
```

<a id="helper-eb45b6d1694177c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:321`.

`public void PauseResumeScript(int index)`

**Результат:** `void`.

**Вызовы:** `_manager.PauseResumeScript`.

**Вызовы:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.PauseResumeScript`](RU-Runtime-Helpers-6#helper-65f88d035ec49dae): `_manager.PauseResumeScript(index)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void PauseResumeScript(int index) => _manager.PauseResumeScript(index);
```

<a id="helper-e59b2390859af562"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`

Возвращает значение выражения ниже.

**Параметры:** `direction`, `running`, `forcePacket`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3167`.

`private (int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker) QueueStep(int direction, bool running, bool forcePacket)`

**Результат:** `(int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null); _manager.StopFollowing(); WalkerManager walker = player.Walker; if (walker.StepsCount >= Constants.MAX_STEP_COUNT) return (STEP_QUEUE_OVERFLOW, 0, 0, walker); if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker); int beforeSteps = walker.StepsCount; byte requestSequence = walker.WalkSequence; int confirmGeneration = walker.GetConfirmGeneration(requestSequence); int denyGeneration = walker.GetDenyGeneration(requestSequence); if (!player.Walk((Direction)direction, running, forcePacket)) return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker); if (walker.StepsCount <= beforeSteps) return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker); return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null); _manager.StopFollowing(); WalkerManager walker = player.Walker; if (walker.StepsCount >= Constants.MAX_STEP_COUNT) return (STEP_QUEUE_OVERFLOW, 0, 0, walker); if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker); int beforeSteps = walker.StepsCount; byte requestSequence = walker.WalkSequence; int confirmGeneration = walker.GetConfirmGeneration(requestSequence); int denyGeneration = walker.GetDenyGeneration(requestSequence); if (!player.Walk((Direction)direction, running, forcePacket)) return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker); if (walker.StepsCount <= beforeSteps) return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker); return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`](RU-Runtime-Helpers-1#helper-1595c06522e71b22): `_manager.StopFollowing()`.

Внутренний код реализации, не самостоятельный скрипт.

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



            int beforeSteps = walker.StepsCount;

            byte requestSequence = walker.WalkSequence;

            int confirmGeneration = walker.GetConfirmGeneration(requestSequence);

            int denyGeneration = walker.GetDenyGeneration(requestSequence);



            if (!player.Walk((Direction)direction, running, forcePacket))

                return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker);



            if (walker.StepsCount <= beforeSteps)

                return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker);



            return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker);

        });
```

<a id="helper-e9d0cde1421da7f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1375`.

`public void RDblClick(int x, int y)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); MouseButton(0x0008, 0x0010); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); MouseButton(0x0008, 0x0010); })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](RU-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](RU-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0008, 0x0010)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `gumpId`, `identifier`, `key`, `state`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2944`.

`public void SetGumpValue(int gumpId, string identifier, int key, string state)`

**Результат:** `void`.

**Вызовы:** `TrySetGumpValue`, `Error`.

**Условия:** `TrySetGumpValue(gumpId, identifier, key, state) == 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`](RU-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8): `TrySetGumpValue(gumpId, identifier, key, state)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](RU-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGumpValue(int gumpId, string identifier, int key, string state)

        {

            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)

                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");

        }
```

<a id="helper-ed1b5b511a5836cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `name`, `state`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2102`.

`public void SetSkillLockState(string name, int state)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null || state < 0 || state > 2) return; GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state); skill.Lock = (Lock)state; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null || state < 0 || state > 2) return; GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state); skill.Lock = (Lock)state; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindSkillUnsafe`](RU-Runtime-Helpers-A#helper-ab512bc96574676c): `FindSkillUnsafe(name)`.
- [`ClassicUO.Game.GameActions.ChangeSkillLockStatus`](RU-Runtime-Helpers-F#helper-f8840b96e0fb1e99): `GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:153`.

`public int Stamina`

**Результат:** `int`.

**Результат:** `Invoke(() => CurrentPlayer?.Stamina ?? 0)`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Stamina ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Stamina ?? 0)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Stamina => Invoke(() => CurrentPlayer?.Stamina ?? 0);
```

<a id="helper-eda7eea71c434f7f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:782`.

`public int TargetLast()`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { TargetManager target = _world.TargetManager; LastTargetInfo last = target.LastTargetInfo; if (!target.IsTargeting) return 0; if (last.IsEntity) { target.Target(last.Serial); return 1; } if (last.IsStatic || last.IsLand) { target.Target(last.Graphic, last.X, last.Y, last.Z); return 1; } return 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { TargetManager target = _world.TargetManager; LastTargetInfo last = target.LastTargetInfo; if (!target.IsTargeting) return 0; if (last.IsEntity) { target.Target(last.Serial); return 1; } if (last.IsStatic || last.IsLand) { target.Target(last.Graphic, last.X, last.Y, last.Z); return 1; } return 0; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `layer`, `expectedSerial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2023`.

`private int UnequipExpected(int layer, int? expectedSerial)`

**Результат:** `int`.

**Результат:** `moved ? 1 : 0`.

**Вызовы:** `Invoke`, `Wait`.

**Условия:** `moved && State.GrabDelay > 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false; if (expectedSerial.HasValue) { Item expected = _world.Items.Get((uint)expectedSerial.Value); if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false; layer = (int)expected.Layer; } if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false; Item item = _world.Player.FindItemByLayer((Layer)layer); Item backpack = _world.Player.FindItemByLayer(Layer.Backpack); if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false; if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false; if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial; if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial; return true; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false; if (expectedSerial.HasValue) { Item expected = _world.Items.Get((uint)expectedSerial.Value); if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false; layer = (int)expected.Layer; } if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false; Item item = _world.Player.FindItemByLayer((Layer)layer); Item backpack = _world.Player.FindItemByLayer(Layer.Backpack); if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false; if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false; if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial; if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial; return true; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](RU-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](RU-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `mode`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2056`.

`public void WarMode(int mode)`

**Результат:** `void`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null && _world.Player.InWarMode != (mode != 0)) { GameActions.ToggleWarMode(_world.Player); } })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null && _world.Player.InWarMode != (mode != 0)) { GameActions.ToggleWarMode(_world.Player); } })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.GameActions.ToggleWarMode`](RU-Runtime-Helpers-8#helper-8ecb763de5c4133f): `GameActions.ToggleWarMode(_world.Player)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2869`.

`internal void StopScript(int index)`

**Результат:** `void`.

**Вызовы:** `ElementAt`, `RunningScripts`, `script.TryStop`.

**Условия:** `script != null`.

**Вызовы:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](RU-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](RU-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:22`.

`public static bool IsItem(uint serial)`

**Результат:** `bool`.

**Результат:** `serial >= 0x40000000 && serial < 0x80000000`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsItem(uint serial)
        {
            return serial >= 0x40000000 && serial < 0x80000000;
        }
```

<a id="helper-e126081b55dfc6ea"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.SetYokoMapFigure`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `figureId`, `kind`, `coord`, `x1`, `y1`, `x2`, `y2`, `brushColor`, `brushStyle`, `color`, `worldNum`, `text`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:72`.

`internal static int SetYokoMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Результат:** `int`.

**Результат:** `0`; `1`.

**Условия:** `figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `serial`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/World.cs:594`.

`public void RemoveItemFromContainer(uint serial)`

**Результат:** `void`.

**Вызовы:** `Items.Get`, `RemoveItemFromContainer`.

**Условия:** `it != null`.

**Вызовы:**
- [`ClassicUO.Game.World.RemoveItemFromContainer`](RU-Runtime-Helpers-E#helper-e3d42fa0d293483a): `RemoveItemFromContainer(it)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](RU-Runtime-Helpers-3#helper-3eaa5219448f6758): `RemoveItemFromContainer(it)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3783`.

`public int CanChangeName(InjectionValue id)`

**Результат:** `int`.

**Результат:** `bridge.CanChangeName(GetObject(id))`.

**Вызовы:** `bridge.CanChangeName`, `GetObject`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](RU-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<a id="helper-e6466a2cd818449b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `color`, `msg`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5338`.

`public void CharPrint(string color, string msg)`

**Результат:** `void`.

**Вызовы:** `CharPrint`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a id="helper-e00f11bc787f52de"></a>
## `InjectionScript.Runtime.InjectionApiUO.CircleTrans`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3784`.

`public int CircleTrans()`

**Результат:** `int`.

**Результат:** `bridge.CircleTrans()`.

**Вызовы:** `bridge.CircleTrans`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](RU-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a id="helper-e8f71ea40db7e56e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertContainer`

Возвращает значение выражения ниже.

**Параметры:** `containerId`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6345`.

`private int ConvertContainer(InjectionValue containerId)`

**Результат:** `int`.

**Результат:** `ConvertContainer(containerId.String)`; `containerId.Integer == 0 ? 1 : containerId.Integer`.

**Вызовы:** `ConvertContainer`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](RU-Runtime-Helpers-B#helper-b322c83a37aeac47): `ConvertContainer(containerId.String)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `type`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5216`.

`public int CountGround(InjectionValue type)`

**Результат:** `int`.

**Результат:** `CountGround(type, new InjectionValue(-1))`.

**Вызовы:** `CountGround`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](RU-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a id="helper-e87bdd60496176ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.CountGround`

Возвращает значение выражения ниже.

**Параметры:** `type`, `color`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5218`.

`public int CountGround(InjectionValue type, InjectionValue color)`

**Результат:** `int`.

**Результат:** `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.

**Вызовы:** `bridge.Count`, `ResolveType`, `NumberConversions.ToInt`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](RU-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<a id="helper-e16b7932322fcc42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `index`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1145`.

`int[] ArrayArg(int index)`

**Результат:** `int[]`.

**Результат:** `Array.Empty<int>()`.

**Вызовы:** `Array.Empty<int>`, `arguments[index].Array.Select(NumberConversions.ToInt).ToArray`, `arguments[index].Array.Select`, `Arg`.

**Условия:** `index >= arguments.Length`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(index)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1231`.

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

<a id="helper-e93ee3951357252b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1243`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<a id="helper-e3eab5e7c1bde597"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1780`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](RU-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<a id="helper-edcc14212f74c013"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2028`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](RU-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](RU-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearsystemjournal": bridge.DeleteSystemJournal(); SelectJournalEntry(null); return InjectionValue.Unit;
```

<a id="helper-e06e1aab57c89ed6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1613`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](RU-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-ecffddb947da13f9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1299`.

**Результат:** `new InjectionValue(bridge.IsOnline())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<a id="helper-eb80d9c1ba6cced9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1500`.

**Результат:** `new InjectionValue(bridge.EnergyResistance)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](RU-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<a id="helper-ec71b0cf54547db2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1484`.

**Результат:** `new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](RU-Runtime-Helpers-4#helper-43e7c07e39ca820d): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "findatcoord": return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));
```

<a id="helper-e2e42de373948061"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1542`.

**Результат:** `new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "foundedparamid":

                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

<a id="helper-e39f6889d8a752f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1317`.

**Результат:** `new InjectionValue(bridge.GetAutoBuyDelay())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](RU-Runtime-Helpers-2#helper-2218d689dd4a99fb): `bridge.GetAutoBuyDelay()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getautobuydelay":

                    return new InjectionValue(bridge.GetAutoBuyDelay());
```

<a id="helper-efc928b1f1a7bcd8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1606`.

**Результат:** `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](RU-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](RU-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

<a id="helper-e6c24ae8d103f910"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1604`.

**Результат:** `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](RU-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](RU-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpshortlines": return GumpLinesResult(bridge.GetGumpShortLines(Arg(0)));
```

<a id="helper-e929db72c8b3576f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1603`.

**Результат:** `StringArray(bridge.GetGumpTextLines(Arg(0)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](RU-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](RU-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

<a id="helper-e7fa1105e25b6d7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1854`.

**Результат:** `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](RU-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](RU-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);
```

<a id="helper-e3a4bb53caaf97e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1573`.

**Результат:** `new InjectionValue(bridge.GetNotoriety(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](RU-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a id="helper-e2ce8e4784b7520d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1437`.

**Результат:** `new InjectionValue(bridge.GetPrice(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](RU-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<a id="helper-e84fb89f2c16a4fe"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1580`.

**Результат:** `new InjectionValue(bridge.GetSkillLockState(Text(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](RU-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<a id="helper-e29857bed1c7116f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1856`.

`new []`

**Результат:** `[]`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](RU-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<a id="helper-ea8e5b28b58951f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1491`.

**Результат:** `new InjectionValue(bridge.Intelligence)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](RU-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<a id="helper-e5c948ce33aa8324"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1362`.

**Результат:** `new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](RU-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<a id="helper-e5ca073e2ccb7f25"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1329`.

**Результат:** `new InjectionValue(state.LosOptions)`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a id="helper-e28fdf8994b49265"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1530`.

**Результат:** `new InjectionValue(bridge.GetLastObject())`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastobject": return new InjectionValue(bridge.GetLastObject());
```

<a id="helper-e2d002807cd83e19"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2038`.

**Результат:** `new InjectionValue(GetFoundedTextIndex())`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](RU-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<a id="helper-e2e61172cd859014"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1559`.

**Результат:** `new InjectionValue(bridge.GetMaxHP(bridge.Self))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](RU-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<a id="helper-ee0180e0a4ce62fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1529`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](RU-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-eca220c08b7a2a78"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1502`.

**Результат:** `new InjectionValue(bridge.Followers)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](RU-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<a id="helper-e262adfdf2cca49b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1325`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](RU-Runtime-Helpers-3#helper-37b931df20630f69): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setautoselldelay":

                    state.AutoSellDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoSellDelay(state.AutoSellDelay);

                    return InjectionValue.Unit;
```

<a id="helper-e42d8462f81b4443"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1280`.

**Результат:** `InjectionValue.Unit`.

**Условия:** `arguments.Length > 1`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](RU-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](RU-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setjournalline":

                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));

                    else bridge.SetJournalLine(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-e460f47bf939d01c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1958`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](RU-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<a id="helper-e26a29101106942c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1677`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-e4dd831d14b438d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2048`.

**Результат:** `WaitJournalLine(arguments, true)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](RU-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<a id="helper-e61e45c2b595e6b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `name`, `arguments`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2814`.

`private InjectionValue ExecuteLegacyManualAlias(string name, params InjectionValue[] arguments)`

**Результат:** `InjectionValue`.

**Результат:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())))`; `InjectionValue.False`; `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")))`; `ExecuteEmptyContainer(arguments)`; `InjectionValue.Unit`.

**Вызовы:** `(name ?? string.Empty).Trim`, `normalizedName.Equals`, `SerializeRecordedLegacyAction`, `name.ToLowerInvariant`, `LegacyList(name).Add`, `LegacyList`, `string.Join`, `arguments.Select`.

**Условия:** `recordNextLegacyAction && !replayingLegacyAction

                && !normalizedName.Equals("SetRec", StringComparison.OrdinalIgnoreCase)

                && !normalizedName.Equals("UseRec", StringComparison.OrdinalIgnoreCase)`; `arguments.Length == 0`; `arguments.Length >= 2`; `arguments.Length > 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SerializeRecordedLegacyAction`](RU-Runtime-Helpers-9#helper-966a1e1442ff8159): `SerializeRecordedLegacyAction(normalizedName, arguments)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[index])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](RU-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](RU-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](RU-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](RU-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](RU-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](RU-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[1].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](RU-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](RU-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](RU-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](RU-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](RU-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](RU-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](RU-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](RU-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](RU-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](RU-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](RU-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](RU-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](RU-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](RU-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](RU-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](RU-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](RU-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](RU-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](RU-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](RU-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](RU-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`](RU-Runtime-Helpers-D#helper-d3d5c7d77981178f): `bridge.RequestInteractiveObjectInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetObjectInfoText(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`](RU-Runtime-Helpers-5#helper-5cb77a1da579a5be): `bridge.GetObjectInfoText(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](RU-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", LegacyList("AddFindList")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpInspector`](RU-Runtime-Helpers-B#helper-b1c7dda230ac9f72): `bridge.ShowGumpInspector(arguments.Length > 0 ? Arg(0) : -1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpInspector`](RU-Runtime-Helpers-B#helper-b1c7dda230ac9f72): `bridge.ShowGumpInspector(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpListInspector`](RU-Runtime-Helpers-5#helper-563d21afbbedb0dc): `bridge.ShowGumpListInspector()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](RU-Runtime-Helpers-F#helper-fd3614fee3c8d926): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](RU-Runtime-Helpers-A#helper-ab39ba7d19f5ec47): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](RU-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](RU-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](RU-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](RU-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](RU-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](RU-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](RU-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](RU-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](RU-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](RU-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](RU-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`](RU-Runtime-Helpers-C#helper-c158e4d8b9491df4): `bridge.Mount(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](RU-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](RU-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](RU-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](RU-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](RU-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2, 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(4, bridge.GetX(bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(5, bridge.GetY(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](RU-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](RU-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(NumberConversions.ToInt(arguments[0]), arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0, arguments.Length > 2 ? ResolveType(arguments[2]) : 0, arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1, arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](RU-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](RU-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]), NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]), NumberConversions.ToInt(arguments[3]), arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1, arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[7])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](RU-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](RU-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](RU-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](RU-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](RU-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](RU-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](RU-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](RU-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](RU-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](RU-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](RU-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](RU-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](RU-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](RU-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](RU-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](RU-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](RU-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](RU-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.Say`](RU-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](RU-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](RU-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](RU-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](RU-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](RU-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](RU-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ExecuteLegacyManualAlias(string name, params InjectionValue[] arguments)
        {
            string normalizedName = (name ?? string.Empty).Trim();
            if (recordNextLegacyAction && !replayingLegacyAction
                && !normalizedName.Equals("SetRec", StringComparison.OrdinalIgnoreCase)
                && !normalizedName.Equals("UseRec", StringComparison.OrdinalIgnoreCase))
            {
                state.RecordedAction = SerializeRecordedLegacyAction(normalizedName, arguments);
                recordNextLegacyAction = false;
            }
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
                    if (arguments.Length == 0)
// …
                    return InjectionValue.Unit;
// …
                    if (arguments.Length > 0) UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0]);
// …
                    if (createdSerial == 0)
// …
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
// …
```

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

<a id="helper-e2f033803e88ec43"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2889`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](RU-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "dismount": bridge.Dismount(); break;
```

<a id="helper-e1e7ce7533942a32"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2952`.

**Результат:** `ExecuteEmptyContainer(arguments)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](RU-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a id="helper-e816ec42616b9761"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2953`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](RU-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a id="helper-e215608e1efc0d2c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExpandMobileFilters`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `filters`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3716`.

`private static IEnumerable<string> ExpandMobileFilters(IEnumerable<string> filters)`

**Результат:** `IEnumerable<string>`.

**Вызовы:** `Array.Empty<string>`, `(filter ?? string.Empty).Split`.

**Условия:** `values.Length == 0`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3778`.

`public int Flying(InjectionValue id)`

**Результат:** `int`.

**Результат:** `bridge.Flying(GetObject(id))`.

**Вызовы:** `bridge.Flying`, `GetObject`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](RU-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<a id="helper-e59ef452343e10c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.FunRunning`

Возвращает значение выражения ниже.

**Параметры:** `subrutineName`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5914`.

`public int FunRunning(string subrutineName)`

**Результат:** `int`.

**Результат:** `bridge.FunRunning(subrutineName) ? 1 : 0`.

**Вызовы:** `bridge.FunRunning`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`](RU-Runtime-Helpers-5#helper-5e623a5fe213fe14): `bridge.FunRunning(subrutineName)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```

<a id="helper-ebc128cac63c03e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3595`.

`public int GetMaxHP()`

**Результат:** `int`.

**Результат:** `GetMaxHP("self")`.

**Вызовы:** `GetMaxHP`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](RU-Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a id="helper-e8ae529f01cd0d22"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileLayer`

Возвращает значение выражения ниже.

**Параметры:** `group`, `tileId`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6260`.

`public int GetTileLayer(InjectionValue group, InjectionValue tileId)`

**Результат:** `int`.

**Результат:** `tileGroup == 0 || properties.Length < 2 ? 0 : properties[1]`.

**Вызовы:** `NumberConversions.ToInt`, `bridge.GetTileDataProperties`, `Array.Empty<int>`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](RU-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `x`, `y`, `map`, `tileStart`, `tileEnd`, `uoPath`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6179`.

`public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)`

**Результат:** `InjectionValue`.

**Результат:** `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.

**Вызовы:** `ToArray`, `bridge.GetTileXYM`, `NumberConversions.ToInt`, `uoPath.ToString`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](RU-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](RU-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileStart)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileEnd)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<a id="helper-ec5432aa9ed31e8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3565`.

`public int GetY(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetY(id)`.

**Вызовы:** `bridge.GetY`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](RU-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a id="helper-e8282a0c2d91c7a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `gump`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3213`.

`public void InfoGumps(InjectionValue gump)`

**Результат:** `void`.

**Вызовы:** `InfoGump`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.InfoGump`](RU-Runtime-Helpers-A#helper-ad9dcd551330f98d): `InfoGump(gump)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void InfoGumps(InjectionValue gump)

        {

            InfoGump(gump);

        }
```

<a id="helper-e487a1d4bacc6e0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsOnline`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3743`.

`public int IsOnline()`

**Результат:** `int`.

**Результат:** `bridge.IsOnline()`.

**Вызовы:** `bridge.IsOnline`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<a id="helper-ef32ac7f2a10870a"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `timestamp`, `now`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5503`.

`private static int JournalTimestampToAge(int timestamp, int now)`

**Результат:** `int`.

**Результат:** `now`; `0`; `now - timestamp`.

**Условия:** `timestamp <= 0`; `timestamp >= now`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `key`, `count`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5277`.

`public void KeyPress(int key, int count)`

**Результат:** `void`.

**Вызовы:** `KeyPress`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](RU-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a id="helper-ef038c5ed03de882"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4321`.

`public string LastTile()`

**Результат:** `string`.

**Результат:** `$"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}"`.

**Вызовы:** `NormalizeLastTile`, `bridge.LastTile`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](RU-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](RU-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a id="helper-ea8c1cf03da978bf"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOff`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3528`.

`public void MoveOff()`

**Результат:** `void`.

**Вызовы:** `bridge.EnableMove`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](RU-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<a id="helper-e3833f35f4752c8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `layer`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5741`.

`public InjectionValue ObjAtLayer(string layer)`

**Результат:** `InjectionValue`.

**Результат:** `InjectionValue.Zero`; `new InjectionValue("0x" + id.ToString("X8"))`.

**Вызовы:** `bridge.ObjAtLayer`, `ConvertLayer`, `id.ToString`.

**Условия:** `id == 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](RU-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](RU-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `name`, `actionOnObject`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3820`.

`private void ObjectChecked(InjectionValue name, Action<int> actionOnObject)`

**Результат:** `void`.

**Вызовы:** `TryGetObject`, `actionOnObject`, `SystemMessage`.

**Условия:** `TryGetObject(name, out int id)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"invalid object: {name}")`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `x`, `y`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5240`.

`public void RClick(int x, int y)`

**Результат:** `void`.

**Вызовы:** `bridge.RClick`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](RU-Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<a id="helper-e006074de6c0411e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `value`, `allowEmpty`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:62`.

`private static HashSet<int> ReadEquipmentGroup(InjectionValue value, bool allowEmpty)`

**Результат:** `HashSet<int>`.

**Результат:** `result`.

**Вызовы:** `values.Select`.

**Условия:** `!allowEmpty && result.Count == 0`.

Внутренний код реализации, не самостоятельный скрипт.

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

Эти функции создают регистрацию API; они не выполняются заново при каждом вызове команды.

**Параметры:** `getter`, `names`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1005`.

`void AddState(Func<int, int> getter, params string[] names)`

**Результат:** `void`.

**Вызовы:** `AddInteger`, `metadata.NativeSubrutineExists`, `metadata.Add`.

**Условия:** `!metadata.NativeSubrutineExists(name, 1)`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](RU-Runtime-Helpers-1#helper-1127a889e367028d): `AddInteger(() => getter(bridge.Self), names)`.
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](RU-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 1)`.
- [`InjectionScript.Runtime.Metadata.Add`](RU-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, (Func<InjectionValue, int>)(value => getter(GetObject(value)))))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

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

Разбирает или находит значение аргумента по правилам, показанным в коде.

**Параметры:** `value`, `allowGround`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4462`.

`private int ResolveTransferObject(InjectionValue value, bool allowGround = false)`

**Результат:** `int`.

**Результат:** `0`; `bridge.Backpack`; `serial`.

**Вызовы:** `value.String.Equals`, `TryGetObject`.

**Условия:** `allowGround && value.Kind == InjectionValueKind.String

                && value.String.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `value.Kind == InjectionValueKind.String

                && value.String.Equals("my", StringComparison.OrdinalIgnoreCase)`; `TryGetObject(value, out int serial) && serial >= 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](RU-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(value, out int serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](RU-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Внутренний код реализации, не самостоятельный скрипт.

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

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `mobiles`, `rules`, `nearest`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:139`.

`private int SelectClassCandidate(IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest)`

**Результат:** `int`.

**Результат:** `selected`.

**Вызовы:** `ReadWornTypes`, `rules[priority].Matches`, `bridge.GetDistance`.

**Условия:** `rules != null`; `priority == rules.Length`; `priority < bestPriority || priority == bestPriority && nearest
                    && (distance < bestDistance || distance == bestDistance && mobile < selected)`; `!nearest && bestPriority == 0`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadWornTypes`](RU-Runtime-Helpers-9#helper-91c860f6d3ad7590): `ReadWornTypes(mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.EquipmentClassRule.Matches`](RU-Runtime-Helpers-D#helper-dd2a40ad4508835a): `rules[priority].Matches(worn)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](RU-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(mobile)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `triggerId`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3183`.

`public int SendGumpSelect(string triggerId)`

**Результат:** `int`.

**Результат:** `SendGumpSelect(NumberConversions.ToInt(triggerId))`.

**Вызовы:** `SendGumpSelect`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](RU-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a id="helper-e68190c3f3ad0b29"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `index`, `text`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5415`.

`public void SetJournalLine(int index, string text)`

**Результат:** `void`.

**Вызовы:** `bridge.SetJournalLine`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](RU-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<a id="helper-e3e25cb332a4d5d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeOpponent`

Возвращает значение выражения ниже.

**Параметры:** `windowIndex`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3290`.

`public string TradeOpponent(InjectionValue windowIndex)`

**Результат:** `string`.

**Результат:** `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.

**Вызовы:** `NumberConversions.ToHex`, `bridge.TradeOpponent`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](RU-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](RU-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<a id="helper-e9e9969b9c5d6118"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetArm`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5589`.

`public void UnsetArm(string name)`

**Результат:** `void`.

**Вызовы:** `armSets.Remove`, `SystemMessage`.

**Вызовы:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](RU-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```

<a id="helper-e10d286d9d9c23d5"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseFromGround`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `type`, `color`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4082`.

`public int UseFromGround(InjectionValue type, InjectionValue color)`

**Результат:** `int`.

**Результат:** `id`.

**Вызовы:** `bridge.FindType`, `ResolveType`, `NumberConversions.ToInt`, `UseObject`, `SystemMessage`.

**Условия:** `id != 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](RU-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](RU-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6282`.

`public int UserStaticExists(InjectionValue id)`

**Результат:** `int`.

**Результат:** `state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0`.

**Вызовы:** `state.UserStatics.ContainsKey`, `NumberConversions.ToInt`.

**Вызовы:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<a id="helper-e1bada92fcb5c152"></a>
## `InjectionScript.Runtime.InjectionApiUO.Waiting`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3788`.

`public int Waiting()`

**Результат:** `int`.

**Результат:** `bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0`.

**Вызовы:** `bridge.GetWaitTargetQueue`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](RU-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

<a id="helper-e61359b64229721f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4676`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactAttackNearest(values))`.

**Вызовы:** `CompactAttackNearest`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](RU-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a id="helper-eca321d6e19568f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Follow]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:878`.

`values`

**Результат:** `values`.

**Результат:** ``.

**Вызовы:**
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](RU-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

Внутренний код реализации, не самостоятельный скрипт.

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

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Результат:** `bridge.GetDir(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](RU-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-ee45721d127728a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Результат:** `bridge.FireResistance`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](RU-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-ea5977adf2a186ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Результат:** `bridge.PoisonResistance`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](RU-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-eae99420bc1ba841"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1067`.

`serial`

**Результат:** `serial`.

**Результат:** `bridge.Flying(serial)`.

**Вызовы:** `bridge.Flying`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](RU-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Flying(serial)
```

<a id="helper-e1a8f663e10dc80e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Launch]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:599`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactLaunch(values))`.

**Вызовы:** `CompactLaunch`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](RU-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a id="helper-ebea2d5b757b78bc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [UseType]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:466`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactUseType(values))`.

**Вызовы:** `CompactUseType`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](RU-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a id="helper-e67c5ad95c8134c0"></a>
## `InjectionScript.Runtime.InjectionRuntime.CreateMessenger`

Возвращает значение выражения ниже.

**Параметры:** `provider`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:36`.

`private InjectionObject CreateMessenger(string provider)`

**Результат:** `InjectionObject`.

**Результат:** `resource`.

**Вызовы:** `owner.Checkpoint`, `MessengerFactory`, `owner.Track`.

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `arg`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeArrays.cs:6`.

`public static InjectionValue GetArrayLength(InjectionValue arg)`

**Результат:** `InjectionValue`.

**Результат:** `arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```

<a id="helper-e96b85587a5d39f9"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `name`, `value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:14`.

`public void SetGlobal(string name, string value)`

**Результат:** `void`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)
        {
            lock (globalsLock)
                globals[name] = value;
        }
```
