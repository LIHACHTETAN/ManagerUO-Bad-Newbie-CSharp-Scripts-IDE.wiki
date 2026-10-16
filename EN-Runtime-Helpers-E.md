[Українська](Runtime-Helpers-E) · [Русский](RU-Runtime-Helpers-E) · [English](EN-Runtime-Helpers-E) · [Deutsch](DE-Runtime-Helpers-E) · [Français](FR-Runtime-Helpers-E) · [Italiano](IT-Runtime-Helpers-E) · [Español](ES-Runtime-Helpers-E) · [繁體中文](ZH-TW-Runtime-Helpers-E) · [日本語](JA-Runtime-Helpers-E) · [한국어](KO-Runtime-Helpers-E)

# Helper functions E

Internal implementation code; this is not a standalone script.

<a id="helper-e5f495f2b91baaff"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadState`

Returns the value of the expression below.

**Parameters:** `name`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:318`.

`private int ReadState(string name)`

**Result:** `int`.

**Calls:** `Convert.ToInt32`, `native`, `name.ToLowerInvariant`.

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

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:97`.

`private void Verify()`

**Result:** `void`.

**Calls:** `nameof`, `CSharpExecutionScope.VerifyActive`, `cancellation.ThrowIfCancellationRequested`, `Callbacks.Verify`, `checkpoint`.

**Conditions:** `disposed`.

**Calls:**
- [`ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`](EN-Runtime-Helpers-6#helper-649858299f5d1016): `CSharpExecutionScope.VerifyActive()`.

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

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1556`.

`public void CloseHandle()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => Client.Game?.Exit())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => Client.Game?.Exit())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

<a id="helper-eb0d0dbf66ecd61d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`

Returns the value of the expression below.

**Parameters:** `graphic`, `serial`, `amount`, `hue`, `x`, `y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2483`.

`public int CreateFakeItem(int graphic, int serial, int amount, int hue, int x, int y)`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue) return 0; uint requestedSerial = unchecked((uint)serial); uint fakeSerial; if (serial != 0) { if (!SerialHelper.IsItem(requestedSerial)) return 0; fakeSerial = requestedSerial; } else { do { if (_nextYokoFakeItemSerial < 0x7F000000) _nextYokoFakeItemSerial = 0x7FFEFFFF; fakeSerial = _nextYokoFakeItemSerial--; } while (_world.Get(fakeSerial) != null); } Item item = _world.GetOrCreateItem(fakeSerial); if (item == null) return 0; if (SerialHelper.IsValid(item.Container)) _world.RemoveItemFromContainer(item); item.Container = 0xFFFF_FFFF; item.Graphic = (ushort)graphic; item.CheckGraphicChange(); item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue); item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue); item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue); item.Z = _world.Player.Z; item.Layer = Layer.Invalid; item.AllowedToDraw = true; item.IsDamageable = false; item.IsMulti = false; return unchecked((int)fakeSerial); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue) return 0; uint requestedSerial = unchecked((uint)serial); uint fakeSerial; if (serial != 0) { if (!SerialHelper.IsItem(requestedSerial)) return 0; fakeSerial = requestedSerial; } else { do { if (_nextYokoFakeItemSerial < 0x7F000000) _nextYokoFakeItemSerial = 0x7FFEFFFF; fakeSerial = _nextYokoFakeItemSerial--; } while (_world.Get(fakeSerial) != null); } Item item = _world.GetOrCreateItem(fakeSerial); if (item == null) return 0; if (SerialHelper.IsValid(item.Container)) _world.RemoveItemFromContainer(item); item.Container = 0xFFFF_FFFF; item.Graphic = (ushort)graphic; item.CheckGraphicChange(); item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue); item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue); item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue); item.Z = _world.Player.Z; item.Layer = Layer.Invalid; item.AllowedToDraw = true; item.IsDamageable = false; item.IsMulti = false; return unchecked((int)fakeSerial); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.SerialHelper.IsItem`](EN-Runtime-Helpers-E#helper-e74b2c6236acd8dc): `SerialHelper.IsItem(requestedSerial)`.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(fakeSerial)`.
- [`ClassicUO.Game.World.GetOrCreateItem`](EN-Runtime-Helpers-9#helper-907c20bf4f49e480): `_world.GetOrCreateItem(fakeSerial)`.
- [`ClassicUO.Game.SerialHelper.IsValid`](EN-Runtime-Helpers-2#helper-283df44d6e62c317): `SerialHelper.IsValid(item.Container)`.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](EN-Runtime-Helpers-E#helper-e3d42fa0d293483a): `_world.RemoveItemFromContainer(item)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](EN-Runtime-Helpers-3#helper-3eaa5219448f6758): `_world.RemoveItemFromContainer(item)`. Overload candidates: the source does not establish which candidate is selected.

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

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int EnergyResistance`

**Result:** `int`.

**Result:** `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int EnergyResistance => Invoke(() => CurrentPlayer?.EnergyResistance ?? 0);
```

<a id="helper-ed35e022d34774c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2472`.

`public int FindFullQuantity()`

**Result:** `int`.

**Result:** `_findFullQuantity`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FindFullQuantity() => _findFullQuantity;
```

<a id="helper-eb9172be848e2db4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:604`.

`public int Flying(int id)`

**Result:** `int`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

<a id="helper-ed45f403e8e17b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:171`.

`public int Followers`

**Result:** `int`.

**Result:** `Invoke(() => CurrentPlayer?.Followers ?? 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Followers ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Followers ?? 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Followers => Invoke(() => CurrentPlayer?.Followers ?? 0);
```

<a id="helper-e9ab1447f350d576"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:697`.

`public string[] GetLastMenuItems()`

**Result:** `string[]`.

**Result:** `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

<a id="helper-e858867fe568fe87"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`

Returns the value of the expression below.

**Parameters:** `objectId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2671`.

`public int GetPrice(int objectId)`

**Result:** `int`.

**Result:** `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

<a id="helper-ee188dc314ab1eb5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`

Returns the value of the expression below.

**Parameters:** `group`, `tileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3755`.

`public long GetTileFlags(int group, int tileId)`

**Result:** `long`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags); if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags); return 0L; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags); if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags); return 0L; })`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `firstId`, `secondId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3111`.

`public int GumpExists(int firstId, int secondId)`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); if (secondId != -1) { return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0; } return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId) || firstId >= 0 && firstId < gumps.Count ? 1 : 0; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); if (secondId != -1) { return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0; } return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId) || firstId >= 0 && firstId < gumps.Count ? 1 : 0; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](EN-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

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

Checks the conditions below and returns the displayed result.

**Parameters:** `callbackName`, `x`, `y`, `z`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1686`.

`public int InvokeStepCallback(string callbackName, int x, int y, int z)`

**Result:** `int`.

**Result:** `1`.

**Calls:** `string.IsNullOrWhiteSpace`, `(_csharpGlobals ?? throw new InvalidOperationException("Register movement callbacks in the current C# script context."))

                .InvokeStepCallback`.

**Conditions:** `string.IsNullOrWhiteSpace(callbackName)`.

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

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:242`.

`public int IsFemale(int id)`

**Result:** `int`.

**Result:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.Get`](EN-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

<a id="helper-eff247e972bae18d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:253`.

`public int IsTrade()`

**Result:** `int`.

**Result:** `Invoke(() => FindTrade(0) != null ? 1 : 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => FindTrade(0) != null ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => FindTrade(0) != null ? 1 : 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](EN-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsTrade() => Invoke(() => FindTrade(0) != null ? 1 : 0);
```

<a id="helper-e228572b9238c4f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont`

Returns the value of the expression below.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2174`.

`public int JournalFont(int index)`

**Result:** `int`.

**Result:** `GetJournalEntry(index)?.Font ?? 0`.

**Calls:** `GetJournalEntry`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](EN-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int JournalFont(int index) => GetJournalEntry(index)?.Font ?? 0;
```

<a id="helper-ee3bc2e231659a50"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`

Performs the displayed calls and state updates.

**Parameters:** `x`, `y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1526`.

`public void LClick(int x, int y)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](EN-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](EN-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0002, 0x0004)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => Invoke(() =>

        {

            WarpMouse(x, y);

            MouseButton(0x0002, 0x0004);

        });
```

<a id="helper-e85e223d751ec801"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:170`.

`public int Luck`

**Result:** `int`.

**Result:** `Invoke(() => CurrentPlayer?.Luck ?? 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Luck ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Luck ?? 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Luck => Invoke(() => CurrentPlayer?.Luck ?? 0);
```

<a id="helper-e34580175037abcd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Returns the value of the expression below.

**Parameters:** `gameObject`, `type`, `color`, `ignoredTypes`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4010`.

`private bool MatchesFindIdentity(Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes)`

**Result:** `bool`.

**Calls:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`.

**Calls:**
- [`InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`](EN-Runtime-Helpers-2#helper-2e1a32bd9977890e): `ignoredTypes.Matches(gameObject.Graphic, gameObject.Hue)`.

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

**Parameters:** `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1702`.

`public void PartyInvite(int serial)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.QueueTarget((uint)serial); GameActions.RequestPartyInviteByTarget(); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.QueueTarget((uint)serial); GameActions.RequestPartyInviteByTarget(); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.RequestPartyInviteByTarget`](EN-Runtime-Helpers-3#helper-35dcfb73b56513e6): `GameActions.RequestPartyInviteByTarget()`.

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

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1708`.

`public void PartyLeave()`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.RequestPartyQuit`](EN-Runtime-Helpers-B#helper-b1a1ec0ca009b518): `GameActions.RequestPartyQuit(_world.Player)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PartyLeave() => Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); });
```

<a id="helper-e7392d5628e42c16"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1699`.

`public int[] PartyMembersList()`

**Result:** `int[]`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Party.Members .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray())`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Party.Members .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray())`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int[] PartyMembersList() => Invoke(() => _world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray());
```

<a id="helper-eb45b6d1694177c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`

Performs the displayed calls and state updates.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:326`.

`public void PauseResumeScript(int index)`

**Result:** `void`.

**Calls:** `_manager.PauseResumeScript`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.PauseResumeScript`](EN-Runtime-Helpers-6#helper-65f88d035ec49dae): `_manager.PauseResumeScript(index)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void PauseResumeScript(int index) => _manager.PauseResumeScript(index);
```

<a id="helper-e59b2390859af562"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`

Returns the value of the expression below.

**Parameters:** `direction`, `running`, `forcePacket`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3413`.

`private (int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker) QueueStep(int direction, bool running, bool forcePacket)`

**Result:** `(int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null); _manager.StopFollowing(); WalkerManager walker = player.Walker; if (walker.StepsCount >= Constants.MAX_STEP_COUNT) return (STEP_QUEUE_OVERFLOW, 0, 0, walker); if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker); int beforeSteps = walker.StepsCount; byte requestSequence = walker.WalkSequence; int confirmGeneration = walker.GetConfirmGeneration(requestSequence); int denyGeneration = walker.GetDenyGeneration(requestSequence); if (!player.Walk((Direction)direction, running, forcePacket)) return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker); if (walker.StepsCount <= beforeSteps) return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker); return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null); _manager.StopFollowing(); WalkerManager walker = player.Walker; if (walker.StepsCount >= Constants.MAX_STEP_COUNT) return (STEP_QUEUE_OVERFLOW, 0, 0, walker); if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker); int beforeSteps = walker.StepsCount; byte requestSequence = walker.WalkSequence; int confirmGeneration = walker.GetConfirmGeneration(requestSequence); int denyGeneration = walker.GetDenyGeneration(requestSequence); if (!player.Walk((Direction)direction, running, forcePacket)) return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker); if (walker.StepsCount <= beforeSteps) return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker); return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`](EN-Runtime-Helpers-1#helper-1595c06522e71b22): `_manager.StopFollowing()`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `x`, `y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1542`.

`public void RDblClick(int x, int y)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); MouseButton(0x0008, 0x0010); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); MouseButton(0x0008, 0x0010); })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](EN-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](EN-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0008, 0x0010)`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `gumpId`, `identifier`, `key`, `state`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3149`.

`public void SetGumpValue(int gumpId, string identifier, int key, string state)`

**Result:** `void`.

**Calls:** `TrySetGumpValue`, `Error`.

**Conditions:** `TrySetGumpValue(gumpId, identifier, key, state) == 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`](EN-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8): `TrySetGumpValue(gumpId, identifier, key, state)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](EN-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}")`.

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

**Parameters:** `name`, `state`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2307`.

`public void SetSkillLockState(string name, int state)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null || state < 0 || state > 2) return; GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state); skill.Lock = (Lock)state; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null || state < 0 || state > 2) return; GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state); skill.Lock = (Lock)state; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindSkillUnsafe`](EN-Runtime-Helpers-A#helper-ab512bc96574676c): `FindSkillUnsafe(name)`.
- [`ClassicUO.Game.GameActions.ChangeSkillLockStatus`](EN-Runtime-Helpers-F#helper-f8840b96e0fb1e99): `GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state)`.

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

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:158`.

`public int Stamina`

**Result:** `int`.

**Result:** `Invoke(() => CurrentPlayer?.Stamina ?? 0)`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Stamina ?? 0)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Stamina ?? 0)`. Overload candidates: the source does not establish which candidate is selected.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Stamina => Invoke(() => CurrentPlayer?.Stamina ?? 0);
```

<a id="helper-eda7eea71c434f7f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:803`.

`public int TargetLast()`

**Result:** `int`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { TargetManager target = _world.TargetManager; LastTargetInfo last = target.LastTargetInfo; if (!target.IsTargeting) return 0; if (last.IsEntity) { target.Target(last.Serial); return 1; } if (last.IsStatic || last.IsLand) { target.Target(last.Graphic, last.X, last.Y, last.Z); return 1; } return 0; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { TargetManager target = _world.TargetManager; LastTargetInfo last = target.LastTargetInfo; if (!target.IsTargeting) return 0; if (last.IsEntity) { target.Target(last.Serial); return 1; } if (last.IsStatic || last.IsLand) { target.Target(last.Graphic, last.X, last.Y, last.Z); return 1; } return 0; })`. Overload candidates: the source does not establish which candidate is selected.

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

Checks the conditions below and returns the displayed result.

**Parameters:** `layer`, `expectedSerial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2228`.

`private int UnequipExpected(int layer, int? expectedSerial)`

**Result:** `int`.

**Result:** `moved ? 1 : 0`.

**Calls:** `Invoke`, `Wait`.

**Conditions:** `moved && State.GrabDelay > 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false; if (expectedSerial.HasValue) { Item expected = _world.Items.Get((uint)expectedSerial.Value); if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false; layer = (int)expected.Layer; } if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false; Item item = _world.Player.FindItemByLayer((Layer)layer); Item backpack = _world.Player.FindItemByLayer(Layer.Backpack); if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false; if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false; if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial; if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial; return true; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false; if (expectedSerial.HasValue) { Item expected = _world.Items.Get((uint)expectedSerial.Value); if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false; layer = (int)expected.Layer; } if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false; Item item = _world.Player.FindItemByLayer((Layer)layer); Item backpack = _world.Player.FindItemByLayer(Layer.Backpack); if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false; if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false; if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial; if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial; return true; })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](EN-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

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

**Parameters:** `mode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2261`.

`public void WarMode(int mode)`

**Result:** `void`.

**Calls:** `Invoke`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null && _world.Player.InWarMode != (mode != 0)) { GameActions.ToggleWarMode(_world.Player); } })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](EN-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null && _world.Player.InWarMode != (mode != 0)) { GameActions.ToggleWarMode(_world.Player); } })`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.GameActions.ToggleWarMode`](EN-Runtime-Helpers-8#helper-8ecb763de5c4133f): `GameActions.ToggleWarMode(_world.Player)`.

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
## `ClassicUO.Game.Managers.YokoInjectionManager.StopScript`

Performs the displayed calls and state updates.

**Parameters:** `index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2869`.

`internal void StopScript(int index)`

**Result:** `void`.

**Calls:** `ElementAt`, `RunningScripts`, `script.TryStop`.

**Conditions:** `script != null`.

**Calls:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](EN-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](EN-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

Internal implementation code; this is not a standalone script.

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

Returns the value of the expression below.

**Parameters:** `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:22`.

`public static bool IsItem(uint serial)`

**Result:** `bool`.

**Result:** `serial >= 0x40000000 && serial < 0x80000000`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsItem(uint serial)
        {
            return serial >= 0x40000000 && serial < 0x80000000;
        }
```

<a id="helper-e126081b55dfc6ea"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.SetYokoMapFigure`

Checks the conditions below and returns the displayed result.

**Parameters:** `figureId`, `kind`, `coord`, `x1`, `y1`, `x2`, `y2`, `brushColor`, `brushStyle`, `color`, `worldNum`, `text`

**Source:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:72`.

`internal static int SetYokoMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Result:** `int`.

**Result:** `0`; `1`.

**Conditions:** `figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1`.

Internal implementation code; this is not a standalone script.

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

Performs the displayed calls and state updates.

**Parameters:** `serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/World.cs:594`.

`public void RemoveItemFromContainer(uint serial)`

**Result:** `void`.

**Calls:** `Items.Get`, `RemoveItemFromContainer`.

**Conditions:** `it != null`.

**Calls:**
- [`ClassicUO.Game.World.RemoveItemFromContainer`](EN-Runtime-Helpers-E#helper-e3d42fa0d293483a): `RemoveItemFromContainer(it)`. Overload candidates: the source does not establish which candidate is selected.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](EN-Runtime-Helpers-3#helper-3eaa5219448f6758): `RemoveItemFromContainer(it)`. Overload candidates: the source does not establish which candidate is selected.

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

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3883`.

`public int CanChangeName(InjectionValue id)`

**Result:** `int`.

**Result:** `bridge.CanChangeName(GetObject(id))`.

**Calls:** `bridge.CanChangeName`, `GetObject`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](EN-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<a id="helper-e6466a2cd818449b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Performs the displayed calls and state updates.

**Parameters:** `color`, `msg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5438`.

`public void CharPrint(string color, string msg)`

**Result:** `void`.

**Calls:** `CharPrint`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](EN-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a id="helper-e00f11bc787f52de"></a>
## `InjectionScript.Runtime.InjectionApiUO.CircleTrans`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3884`.

`public int CircleTrans()`

**Result:** `int`.

**Result:** `bridge.CircleTrans()`.

**Calls:** `bridge.CircleTrans`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](EN-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a id="helper-e8f71ea40db7e56e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertContainer`

Returns the value of the expression below.

**Parameters:** `containerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6445`.

`private int ConvertContainer(InjectionValue containerId)`

**Result:** `int`.

**Result:** `ConvertContainer(containerId.String)`; `containerId.Integer == 0 ? 1 : containerId.Integer`.

**Calls:** `ConvertContainer`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](EN-Runtime-Helpers-B#helper-b322c83a37aeac47): `ConvertContainer(containerId.String)`.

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

Returns the value of the expression below.

**Parameters:** `type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5316`.

`public int CountGround(InjectionValue type)`

**Result:** `int`.

**Result:** `CountGround(type, new InjectionValue(-1))`.

**Calls:** `CountGround`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](EN-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a id="helper-e87bdd60496176ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.CountGround`

Returns the value of the expression below.

**Parameters:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5318`.

`public int CountGround(InjectionValue type, InjectionValue color)`

**Result:** `int`.

**Result:** `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.

**Calls:** `bridge.Count`, `ResolveType`, `NumberConversions.ToInt`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](EN-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<a id="helper-e16b7932322fcc42"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`

Checks the conditions below and returns the displayed result.

**Parameters:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1145`.

`int[] ArrayArg(int index)`

**Result:** `int[]`.

**Result:** `Array.Empty<int>()`.

**Calls:** `Array.Empty<int>`, `arguments[index].Array.Select(NumberConversions.ToInt).ToArray`, `arguments[index].Array.Select`, `Arg`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1231`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1243`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1780`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2028`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1613`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1299`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1500`.

**Result:** `new InjectionValue(bridge.EnergyResistance)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](EN-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<a id="helper-ec71b0cf54547db2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1484`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1542`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1317`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1606`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1604`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1603`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1854`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1573`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1437`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1580`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1856`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1491`.

**Result:** `new InjectionValue(bridge.Intelligence)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](EN-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "int": return new InjectionValue(bridge.Intelligence);
```

<a id="helper-e5c948ce33aa8324"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1362`.

**Result:** `new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](EN-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "ishidden": return new InjectionValue(bridge.Hidden(Arg(0, bridge.Self)));
```

<a id="helper-e5ca073e2ccb7f25"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1329`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1530`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2038`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1559`.

**Result:** `new InjectionValue(bridge.GetMaxHP(bridge.Self))`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](EN-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<a id="helper-ee0180e0a4ce62fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1529`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1502`.

**Result:** `new InjectionValue(bridge.Followers)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](EN-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "petscurrent": return new InjectionValue(bridge.Followers);
```

<a id="helper-e262adfdf2cca49b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

This branch handles only the specified command name.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1325`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1280`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1958`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1677`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2048`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2840`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2889`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2952`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2953`.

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

**Parameters:** `filters`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3816`.

`private static IEnumerable<string> ExpandMobileFilters(IEnumerable<string> filters)`

**Result:** `IEnumerable<string>`.

**Calls:** `Array.Empty<string>`, `(filter ?? string.Empty).Split`.

**Conditions:** `values.Length == 0`.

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

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3878`.

`public int Flying(InjectionValue id)`

**Result:** `int`.

**Result:** `bridge.Flying(GetObject(id))`.

**Calls:** `bridge.Flying`, `GetObject`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](EN-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<a id="helper-e59ef452343e10c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.FunRunning`

Returns the value of the expression below.

**Parameters:** `subrutineName`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6014`.

`public int FunRunning(string subrutineName)`

**Result:** `int`.

**Result:** `bridge.FunRunning(subrutineName) ? 1 : 0`.

**Calls:** `bridge.FunRunning`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`](EN-Runtime-Helpers-5#helper-5e623a5fe213fe14): `bridge.FunRunning(subrutineName)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```

<a id="helper-ebc128cac63c03e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3695`.

`public int GetMaxHP()`

**Result:** `int`.

**Result:** `GetMaxHP("self")`.

**Calls:** `GetMaxHP`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](EN-Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a id="helper-e8ae529f01cd0d22"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileLayer`

Returns the value of the expression below.

**Parameters:** `group`, `tileId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6360`.

`public int GetTileLayer(InjectionValue group, InjectionValue tileId)`

**Result:** `int`.

**Result:** `tileGroup == 0 || properties.Length < 2 ? 0 : properties[1]`.

**Calls:** `NumberConversions.ToInt`, `bridge.GetTileDataProperties`, `Array.Empty<int>`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](EN-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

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

Returns the value of the expression below.

**Parameters:** `x`, `y`, `map`, `tileStart`, `tileEnd`, `uoPath`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6279`.

`public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)`

**Result:** `InjectionValue`.

**Result:** `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.

**Calls:** `ToArray`, `bridge.GetTileXYM`, `NumberConversions.ToInt`, `uoPath.ToString`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](EN-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](EN-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileStart)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileEnd)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<a id="helper-ec5432aa9ed31e8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3665`.

`public int GetY(int id)`

**Result:** `int`.

**Result:** `bridge.GetY(id)`.

**Calls:** `bridge.GetY`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a id="helper-e8282a0c2d91c7a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Performs the displayed calls and state updates.

**Parameters:** `InjectionValue gump`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3313`.

`public string InfoGumps(InjectionValue gump)`

**Result:** `string`.

**Calls:**

- `InfoGump`

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string InfoGumps(InjectionValue gump)

        {

            return InfoGump(gump);

        }
```


<a id="helper-e487a1d4bacc6e0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsOnline`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3843`.

`public int IsOnline()`

**Result:** `int`.

**Result:** `bridge.IsOnline()`.

**Calls:** `bridge.IsOnline`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<a id="helper-ef32ac7f2a10870a"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`

Checks the conditions below and returns the displayed result.

**Parameters:** `timestamp`, `now`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5603`.

`private static int JournalTimestampToAge(int timestamp, int now)`

**Result:** `int`.

**Result:** `now`; `0`; `now - timestamp`.

**Conditions:** `timestamp <= 0`; `timestamp >= now`.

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

**Parameters:** `key`, `count`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5377`.

`public void KeyPress(int key, int count)`

**Result:** `void`.

**Calls:** `KeyPress`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a id="helper-ef038c5ed03de882"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4421`.

`public string LastTile()`

**Result:** `string`.

**Result:** `$"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}"`.

**Calls:** `NormalizeLastTile`, `bridge.LastTile`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](EN-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](EN-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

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

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3628`.

`public void MoveOff()`

**Result:** `void`.

**Calls:** `bridge.EnableMove`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](EN-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<a id="helper-e3833f35f4752c8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`

Checks the conditions below and returns the displayed result.

**Parameters:** `layer`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5841`.

`public InjectionValue ObjAtLayer(string layer)`

**Result:** `InjectionValue`.

**Result:** `InjectionValue.Zero`; `new InjectionValue("0x" + id.ToString("X8"))`.

**Calls:** `bridge.ObjAtLayer`, `ConvertLayer`, `id.ToString`.

**Conditions:** `id == 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](EN-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](EN-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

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

**Parameters:** `name`, `actionOnObject`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3920`.

`private void ObjectChecked(InjectionValue name, Action<int> actionOnObject)`

**Result:** `void`.

**Calls:** `TryGetObject`, `actionOnObject`, `SystemMessage`.

**Conditions:** `TryGetObject(name, out int id)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](EN-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"invalid object: {name}")`.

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

**Parameters:** `x`, `y`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5340`.

`public void RClick(int x, int y)`

**Result:** `void`.

**Calls:** `bridge.RClick`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](EN-Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<a id="helper-e006074de6c0411e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`

Checks the conditions below and returns the displayed result.

**Parameters:** `value`, `allowEmpty`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:62`.

`private static HashSet<int> ReadEquipmentGroup(InjectionValue value, bool allowEmpty)`

**Result:** `HashSet<int>`.

**Result:** `result`.

**Calls:** `values.Select`.

**Conditions:** `!allowEmpty && result.Count == 0`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1005`.

`void AddState(Func<int, int> getter, params string[] names)`

**Result:** `void`.

**Calls:** `AddInteger`, `metadata.NativeSubrutineExists`, `metadata.Add`.

**Conditions:** `!metadata.NativeSubrutineExists(name, 1)`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d): `AddInteger(() => getter(bridge.Self), names)`.
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](EN-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 1)`.
- [`InjectionScript.Runtime.Metadata.Add`](EN-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, (Func<InjectionValue, int>)(value => getter(GetObject(value)))))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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

Parses or resolves the argument using the rules shown in the code.

**Parameters:** `value`, `allowGround`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4562`.

`private int ResolveTransferObject(InjectionValue value, bool allowGround = false)`

**Result:** `int`.

**Result:** `0`; `bridge.Backpack`; `serial`.

**Calls:** `value.String.Equals`, `TryGetObject`.

**Conditions:** `allowGround && value.Kind == InjectionValueKind.String

                && value.String.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `value.Kind == InjectionValueKind.String

                && value.String.Equals("my", StringComparison.OrdinalIgnoreCase)`; `TryGetObject(value, out int serial) && serial >= 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](EN-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(value, out int serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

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

Checks the conditions below and returns the displayed result.

**Parameters:** `mobiles`, `rules`, `nearest`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:139`.

`private int SelectClassCandidate(IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest)`

**Result:** `int`.

**Result:** `selected`.

**Calls:** `ReadWornTypes`, `rules[priority].Matches`, `bridge.GetDistance`.

**Conditions:** `rules != null`; `priority == rules.Length`; `priority < bestPriority || priority == bestPriority && nearest
                    && (distance < bestDistance || distance == bestDistance && mobile < selected)`; `!nearest && bestPriority == 0`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadWornTypes`](EN-Runtime-Helpers-9#helper-91c860f6d3ad7590): `ReadWornTypes(mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.EquipmentClassRule.Matches`](EN-Runtime-Helpers-D#helper-dd2a40ad4508835a): `rules[priority].Matches(worn)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](EN-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(mobile)`.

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

Returns the value of the expression below.

**Parameters:** `triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3209`.

`public int SendGumpSelect(string triggerId)`

**Result:** `int`.

**Result:** `SendGumpSelect(NumberConversions.ToInt(triggerId))`.

**Calls:** `SendGumpSelect`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](EN-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a id="helper-e68190c3f3ad0b29"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Performs the displayed calls and state updates.

**Parameters:** `index`, `text`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5515`.

`public void SetJournalLine(int index, string text)`

**Result:** `void`.

**Calls:** `bridge.SetJournalLine`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](EN-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<a id="helper-e3e25cb332a4d5d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeOpponent`

Returns the value of the expression below.

**Parameters:** `windowIndex`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3390`.

`public string TradeOpponent(InjectionValue windowIndex)`

**Result:** `string`.

**Result:** `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.

**Calls:** `NumberConversions.ToHex`, `bridge.TradeOpponent`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](EN-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<a id="helper-e9e9969b9c5d6118"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetArm`

Performs the displayed calls and state updates.

**Parameters:** `name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5689`.

`public void UnsetArm(string name)`

**Result:** `void`.

**Calls:** `armSets.Remove`, `SystemMessage`.

**Calls:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](EN-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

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

Checks the conditions below and returns the displayed result.

**Parameters:** `type`, `color`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4182`.

`public int UseFromGround(InjectionValue type, InjectionValue color)`

**Result:** `int`.

**Result:** `id`.

**Calls:** `bridge.FindType`, `ResolveType`, `NumberConversions.ToInt`, `UseObject`, `SystemMessage`.

**Conditions:** `id != 0`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](EN-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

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

Returns the value of the expression below.

**Parameters:** `id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6382`.

`public int UserStaticExists(InjectionValue id)`

**Result:** `int`.

**Result:** `state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0`.

**Calls:** `state.UserStatics.ContainsKey`, `NumberConversions.ToInt`.

**Calls:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<a id="helper-e1bada92fcb5c152"></a>
## `InjectionScript.Runtime.InjectionApiUO.Waiting`

Returns the value of the expression below.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3888`.

`public int Waiting()`

**Result:** `int`.

**Result:** `bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0`.

**Calls:** `bridge.GetWaitTargetQueue`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](EN-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

<a id="helper-e61359b64229721f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4676`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactAttackNearest(values))`.

**Calls:** `CompactAttackNearest`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:878`.

`values`

**Result:** `values`.

**Result:** ``.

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

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a id="helper-e83f04da6df95964"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDirection]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Result:** `bridge.GetDir(bridge.Self)`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](EN-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-ee45721d127728a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistFire]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1043`.

**Result:** `bridge.FireResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](EN-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.FireResistance
```

<a id="helper-ea5977adf2a186ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPoison]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1045`.

**Result:** `bridge.PoisonResistance`.

**Calls:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](EN-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

<a id="helper-eae99420bc1ba841"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsFlying]`

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

**Parameters:** No parameters.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1067`.

`serial`

**Result:** `serial`.

**Result:** `bridge.Flying(serial)`.

**Calls:** `bridge.Flying`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:599`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactLaunch(values))`.

**Calls:** `CompactLaunch`.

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

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:466`.

`values`

**Result:** `values`.

**Result:** `new InjectionValue(CompactUseType(values))`.

**Calls:** `CompactUseType`.

**Calls:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](EN-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a id="helper-e67c5ad95c8134c0"></a>
## `InjectionScript.Runtime.InjectionRuntime.CreateMessenger`

Returns the value of the expression below.

**Parameters:** `provider`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:47`.

`private InjectionObject CreateMessenger(string provider)`

**Result:** `InjectionObject`.

**Result:** `resource`.

**Calls:** `owner.Checkpoint`, `MessengerFactory`, `owner.Track`.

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

Returns the value of the expression below.

**Parameters:** `arg`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeArrays.cs:6`.

`public static InjectionValue GetArrayLength(InjectionValue arg)`

**Result:** `InjectionValue`.

**Result:** `arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero`.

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
