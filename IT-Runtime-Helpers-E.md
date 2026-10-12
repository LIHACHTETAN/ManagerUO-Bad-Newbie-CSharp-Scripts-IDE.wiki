[uk](Runtime-Helpers-E) · [ru](RU-Runtime-Helpers-E) · [en](EN-Runtime-Helpers-E) · [de](DE-Runtime-Helpers-E) · [fr](FR-Runtime-Helpers-E) · [it](IT-Runtime-Helpers-E) · [es](ES-Runtime-Helpers-E) · [zh-tw](ZH-TW-Runtime-Helpers-E) · [ja](JA-Runtime-Helpers-E) · [ko](KO-Runtime-Helpers-E)

# Funzioni ausiliarie E

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-e5f495f2b91baaff"></a>
## `ClassicUO.CSharp.CSharpCallbacks.ReadState`

Restituisce il valore dell’espressione seguente.

**Parametri:** `name`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:318`.

`private int ReadState(string name)`

**Risultato:** `int`.

**Chiamate:** `Convert.ToInt32`, `native`, `name.ToLowerInvariant`.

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

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:97`.

`private void Verify()`

**Risultato:** `void`.

**Chiamate:** `nameof`, `CSharpExecutionScope.VerifyActive`, `cancellation.ThrowIfCancellationRequested`, `Callbacks.Verify`, `checkpoint`.

**Condizioni:** `disposed`.

**Chiamate:**
- [`ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`](IT-Runtime-Helpers-6#helper-649858299f5d1016): `CSharpExecutionScope.VerifyActive()`.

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

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1389`.

`public void CloseHandle()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => Client.Game?.Exit())`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => Client.Game?.Exit())`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

<a id="helper-eb0d0dbf66ecd61d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`

Restituisce il valore dell’espressione seguente.

**Parametri:** `graphic`, `serial`, `amount`, `hue`, `x`, `y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2278`.

`public int CreateFakeItem(int graphic, int serial, int amount, int hue, int x, int y)`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue) return 0; uint requestedSerial = unchecked((uint)serial); uint fakeSerial; if (serial != 0) { if (!SerialHelper.IsItem(requestedSerial)) return 0; fakeSerial = requestedSerial; } else { do { if (_nextYokoFakeItemSerial < 0x7F000000) _nextYokoFakeItemSerial = 0x7FFEFFFF; fakeSerial = _nextYokoFakeItemSerial--; } while (_world.Get(fakeSerial) != null); } Item item = _world.GetOrCreateItem(fakeSerial); if (item == null) return 0; if (SerialHelper.IsValid(item.Container)) _world.RemoveItemFromContainer(item); item.Container = 0xFFFF_FFFF; item.Graphic = (ushort)graphic; item.CheckGraphicChange(); item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue); item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue); item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue); item.Z = _world.Player.Z; item.Layer = Layer.Invalid; item.AllowedToDraw = true; item.IsDamageable = false; item.IsMulti = false; return unchecked((int)fakeSerial); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null || graphic <= 0 || graphic > ushort.MaxValue) return 0; uint requestedSerial = unchecked((uint)serial); uint fakeSerial; if (serial != 0) { if (!SerialHelper.IsItem(requestedSerial)) return 0; fakeSerial = requestedSerial; } else { do { if (_nextYokoFakeItemSerial < 0x7F000000) _nextYokoFakeItemSerial = 0x7FFEFFFF; fakeSerial = _nextYokoFakeItemSerial--; } while (_world.Get(fakeSerial) != null); } Item item = _world.GetOrCreateItem(fakeSerial); if (item == null) return 0; if (SerialHelper.IsValid(item.Container)) _world.RemoveItemFromContainer(item); item.Container = 0xFFFF_FFFF; item.Graphic = (ushort)graphic; item.CheckGraphicChange(); item.Amount = (ushort)Math.Clamp(amount <= 0 ? 1 : amount, 1, ushort.MaxValue); item.FixHue((ushort)Math.Clamp(hue, 0, ushort.MaxValue)); item.X = (ushort)Math.Clamp(x < 0 ? _world.Player.X : x, 0, ushort.MaxValue); item.Y = (ushort)Math.Clamp(y < 0 ? _world.Player.Y : y, 0, ushort.MaxValue); item.Z = _world.Player.Z; item.Layer = Layer.Invalid; item.AllowedToDraw = true; item.IsDamageable = false; item.IsMulti = false; return unchecked((int)fakeSerial); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.SerialHelper.IsItem`](IT-Runtime-Helpers-E#helper-e74b2c6236acd8dc): `SerialHelper.IsItem(requestedSerial)`.
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(fakeSerial)`.
- [`ClassicUO.Game.World.GetOrCreateItem`](IT-Runtime-Helpers-9#helper-907c20bf4f49e480): `_world.GetOrCreateItem(fakeSerial)`.
- [`ClassicUO.Game.SerialHelper.IsValid`](IT-Runtime-Helpers-2#helper-283df44d6e62c317): `SerialHelper.IsValid(item.Container)`.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](IT-Runtime-Helpers-E#helper-e3d42fa0d293483a): `_world.RemoveItemFromContainer(item)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](IT-Runtime-Helpers-3#helper-3eaa5219448f6758): `_world.RemoveItemFromContainer(item)`. Candidati di overload: l’origine non conferma il candidato selezionato.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:164`.

`public int EnergyResistance`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.EnergyResistance ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int EnergyResistance => Invoke(() => CurrentPlayer?.EnergyResistance ?? 0);
```

<a id="helper-ed35e022d34774c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2267`.

`public int FindFullQuantity()`

**Risultato:** `int`.

**Risultato:** `_findFullQuantity`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindFullQuantity() => _findFullQuantity;
```

<a id="helper-eb9172be848e2db4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:599`.

`public int Flying(int id)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

<a id="helper-ed45f403e8e17b24"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:166`.

`public int Followers`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.Followers ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Followers ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Followers ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Followers => Invoke(() => CurrentPlayer?.Followers ?? 0);
```

<a id="helper-e9ab1447f350d576"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:692`.

`public string[] GetLastMenuItems()`

**Risultato:** `string[]`.

**Risultato:** `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>())`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

<a id="helper-e858867fe568fe87"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`

Restituisce il valore dell’espressione seguente.

**Parametri:** `objectId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2466`.

`public int GetPrice(int objectId)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)))`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

<a id="helper-ee188dc314ab1eb5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`

Restituisce il valore dell’espressione seguente.

**Parametri:** `group`, `tileId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3509`.

`public long GetTileFlags(int group, int tileId)`

**Risultato:** `long`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags); if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags); return 0L; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags); if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length) return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags); return 0L; })`. Candidati di overload: l’origine non conferma il candidato selezionato.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `firstId`, `secondId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2906`.

`public int GumpExists(int firstId, int secondId)`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); if (secondId != -1) { return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0; } return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId) || firstId >= 0 && firstId < gumps.Count ? 1 : 0; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { List<Gump> gumps = ServerGumpsUnsafe(); if (secondId != -1) { return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0; } return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId) || firstId >= 0 && firstId < gumps.Count ? 1 : 0; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `callbackName`, `x`, `y`, `z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1519`.

`public int InvokeStepCallback(string callbackName, int x, int y, int z)`

**Risultato:** `int`.

**Risultato:** `1`.

**Chiamate:** `string.IsNullOrWhiteSpace`, `(_csharpGlobals ?? throw new InvalidOperationException("Register movement callbacks in the current C# script context."))

                .InvokeStepCallback`.

**Condizioni:** `string.IsNullOrWhiteSpace(callbackName)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:237`.

`public int IsFemale(int id)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

<a id="helper-eff247e972bae18d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:248`.

`public int IsTrade()`

**Risultato:** `int`.

**Risultato:** `Invoke(() => FindTrade(0) != null ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => FindTrade(0) != null ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => FindTrade(0) != null ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](IT-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTrade() => Invoke(() => FindTrade(0) != null ? 1 : 0);
```

<a id="helper-e228572b9238c4f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalFont`

Restituisce il valore dell’espressione seguente.

**Parametri:** `index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1969`.

`public int JournalFont(int index)`

**Risultato:** `int`.

**Risultato:** `GetJournalEntry(index)?.Font ?? 0`.

**Chiamate:** `GetJournalEntry`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalEntry`](IT-Runtime-Helpers-0#helper-069b2f817f2b56ea): `GetJournalEntry(index)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int JournalFont(int index) => GetJournalEntry(index)?.Font ?? 0;
```

<a id="helper-ee3bc2e231659a50"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `x`, `y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1359`.

`public void LClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0002, 0x0004); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](IT-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](IT-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0002, 0x0004)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int Luck`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.Luck ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Luck ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Luck ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Luck => Invoke(() => CurrentPlayer?.Luck ?? 0);
```

<a id="helper-e34580175037abcd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindIdentity`

Restituisce il valore dell’espressione seguente.

**Parametri:** `gameObject`, `type`, `color`, `ignoredTypes`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3764`.

`private bool MatchesFindIdentity(Entity gameObject, int type, int color, IgnoreTypeFilter ignoredTypes)`

**Risultato:** `bool`.

**Chiamate:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`.

**Chiamate:**
- [`InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`](IT-Runtime-Helpers-2#helper-2e1a32bd9977890e): `ignoredTypes.Matches(gameObject.Graphic, gameObject.Hue)`.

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

**Parametri:** `serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1535`.

`public void PartyInvite(int serial)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _manager.QueueTarget((uint)serial); GameActions.RequestPartyInviteByTarget(); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _manager.QueueTarget((uint)serial); GameActions.RequestPartyInviteByTarget(); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.GameActions.RequestPartyInviteByTarget`](IT-Runtime-Helpers-3#helper-35dcfb73b56513e6): `GameActions.RequestPartyInviteByTarget()`.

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

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1541`.

`public void PartyLeave()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.GameActions.RequestPartyQuit`](IT-Runtime-Helpers-B#helper-b1a1ec0ca009b518): `GameActions.RequestPartyQuit(_world.Player)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PartyLeave() => Invoke(() => { if (_world.Player != null) GameActions.RequestPartyQuit(_world.Player); });
```

<a id="helper-e7392d5628e42c16"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyMembersList`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1532`.

`public int[] PartyMembersList()`

**Risultato:** `int[]`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Party.Members .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray())`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Party.Members .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray())`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] PartyMembersList() => Invoke(() => _world.Party.Members

            .Where(member => member != null && member.Serial != 0).Select(member => (int)member.Serial).ToArray());
```

<a id="helper-eb45b6d1694177c2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:321`.

`public void PauseResumeScript(int index)`

**Risultato:** `void`.

**Chiamate:** `_manager.PauseResumeScript`.

**Chiamate:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.PauseResumeScript`](IT-Runtime-Helpers-6#helper-65f88d035ec49dae): `_manager.PauseResumeScript(index)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PauseResumeScript(int index) => _manager.PauseResumeScript(index);
```

<a id="helper-e59b2390859af562"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`

Restituisce il valore dell’espressione seguente.

**Parametri:** `direction`, `running`, `forcePacket`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3167`.

`private (int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker) QueueStep(int direction, bool running, bool forcePacket)`

**Risultato:** `(int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null); _manager.StopFollowing(); WalkerManager walker = player.Walker; if (walker.StepsCount >= Constants.MAX_STEP_COUNT) return (STEP_QUEUE_OVERFLOW, 0, 0, walker); if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker); int beforeSteps = walker.StepsCount; byte requestSequence = walker.WalkSequence; int confirmGeneration = walker.GetConfirmGeneration(requestSequence); int denyGeneration = walker.GetDenyGeneration(requestSequence); if (!player.Walk((Direction)direction, running, forcePacket)) return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker); if (walker.StepsCount <= beforeSteps) return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker); return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { PlayerMobile player = _world.Player; if (player == null || !_world.InGame || !NetClient.Socket.IsConnected || direction < 0 || direction > 7) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, (WalkerManager)null); _manager.StopFollowing(); WalkerManager walker = player.Walker; if (walker.StepsCount >= Constants.MAX_STEP_COUNT) return (STEP_QUEUE_OVERFLOW, 0, 0, walker); if (walker.WalkingFailed || walker.LastStepRequestTime > Time.Ticks || Client.UO.Version >= ClientVersion.CV_60142 && player.IsParalyzed) return (STEP_QUEUE_GENERAL_ERROR, 0, 0, walker); int beforeSteps = walker.StepsCount; byte requestSequence = walker.WalkSequence; int confirmGeneration = walker.GetConfirmGeneration(requestSequence); int denyGeneration = walker.GetDenyGeneration(requestSequence); if (!player.Walk((Direction)direction, running, forcePacket)) return (STEP_QUEUE_CLIENT_BLOCKED, confirmGeneration, denyGeneration, walker); if (walker.StepsCount <= beforeSteps) return (STEP_QUEUE_TURN_ONLY, confirmGeneration, denyGeneration, walker); return ((int)walker.StepInfos[beforeSteps].Sequence, confirmGeneration, denyGeneration, walker); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopFollowing`](IT-Runtime-Helpers-1#helper-1595c06522e71b22): `_manager.StopFollowing()`.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `x`, `y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1375`.

`public void RDblClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); MouseButton(0x0008, 0x0010); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(x, y); MouseButton(0x0008, 0x0010); MouseButton(0x0008, 0x0010); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](IT-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`](IT-Runtime-Helpers-1#helper-1914c007988b35a2): `MouseButton(0x0008, 0x0010)`.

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

**Parametri:** `gumpId`, `identifier`, `key`, `state`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2944`.

`public void SetGumpValue(int gumpId, string identifier, int key, string state)`

**Risultato:** `void`.

**Chiamate:** `TrySetGumpValue`, `Error`.

**Condizioni:** `TrySetGumpValue(gumpId, identifier, key, state) == 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`](IT-Runtime-Helpers-A#helper-aafcb33b7ea9e8f8): `TrySetGumpValue(gumpId, identifier, key, state)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}")`.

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

**Parametri:** `name`, `state`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2102`.

`public void SetSkillLockState(string name, int state)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null || state < 0 || state > 2) return; GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state); skill.Lock = (Lock)state; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Skill skill = FindSkillUnsafe(name); if (skill == null || state < 0 || state > 2) return; GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state); skill.Lock = (Lock)state; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindSkillUnsafe`](IT-Runtime-Helpers-A#helper-ab512bc96574676c): `FindSkillUnsafe(name)`.
- [`ClassicUO.Game.GameActions.ChangeSkillLockStatus`](IT-Runtime-Helpers-F#helper-f8840b96e0fb1e99): `GameActions.ChangeSkillLockStatus((ushort)skill.Index, (byte)state)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:153`.

`public int Stamina`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.Stamina ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Stamina ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Stamina ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Stamina => Invoke(() => CurrentPlayer?.Stamina ?? 0);
```

<a id="helper-eda7eea71c434f7f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetLast`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:782`.

`public int TargetLast()`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { TargetManager target = _world.TargetManager; LastTargetInfo last = target.LastTargetInfo; if (!target.IsTargeting) return 0; if (last.IsEntity) { target.Target(last.Serial); return 1; } if (last.IsStatic || last.IsLand) { target.Target(last.Graphic, last.X, last.Y, last.Z); return 1; } return 0; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { TargetManager target = _world.TargetManager; LastTargetInfo last = target.LastTargetInfo; if (!target.IsTargeting) return 0; if (last.IsEntity) { target.Target(last.Serial); return 1; } if (last.IsStatic || last.IsLand) { target.Target(last.Graphic, last.X, last.Y, last.Z); return 1; } return 0; })`. Candidati di overload: l’origine non conferma il candidato selezionato.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `layer`, `expectedSerial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2023`.

`private int UnequipExpected(int layer, int? expectedSerial)`

**Risultato:** `int`.

**Risultato:** `moved ? 1 : 0`.

**Chiamate:** `Invoke`, `Wait`.

**Condizioni:** `moved && State.GrabDelay > 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false; if (expectedSerial.HasValue) { Item expected = _world.Items.Get((uint)expectedSerial.Value); if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false; layer = (int)expected.Layer; } if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false; Item item = _world.Player.FindItemByLayer((Layer)layer); Item backpack = _world.Player.FindItemByLayer(Layer.Backpack); if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false; if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false; if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial; if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial; return true; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.InGame || !NetClient.Socket.IsConnected || !ReferenceEquals(Client.UO?.World, _world)) return false; if (expectedSerial.HasValue) { Item expected = _world.Items.Get((uint)expectedSerial.Value); if (expected == null || expected.IsDestroyed || expected.Container != _world.Player.Serial) return false; layer = (int)expected.Layer; } if (layer <= (int)Layer.Invalid || layer > (int)Layer.Bank) return false; Item item = _world.Player.FindItemByLayer((Layer)layer); Item backpack = _world.Player.FindItemByLayer(Layer.Backpack); if (item == null || item.IsDestroyed || backpack == null || backpack.IsDestroyed || expectedSerial.HasValue && item.Serial != (uint)expectedSerial.Value) return false; if (!TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)) return false; if (layer == (int)Layer.OneHanded) _lastRightHand = (int)item.Serial; if (layer == (int)Layer.TwoHanded) _lastLeftHand = (int)item.Serial; return true; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`](IT-Runtime-Helpers-6#helper-6b38f21c5f61455d): `TryMoveItemRequest((int)item.Serial, 0, (int)backpack.Serial, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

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

**Parametri:** `mode`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2056`.

`public void WarMode(int mode)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null && _world.Player.InWarMode != (mode != 0)) { GameActions.ToggleWarMode(_world.Player); } })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null && _world.Player.InWarMode != (mode != 0)) { GameActions.ToggleWarMode(_world.Player); } })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.GameActions.ToggleWarMode`](IT-Runtime-Helpers-8#helper-8ecb763de5c4133f): `GameActions.ToggleWarMode(_world.Player)`.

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

**Parametri:** `index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2869`.

`internal void StopScript(int index)`

**Risultato:** `void`.

**Chiamate:** `ElementAt`, `RunningScripts`, `script.TryStop`.

**Condizioni:** `script != null`.

**Chiamate:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](IT-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](IT-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:22`.

`public static bool IsItem(uint serial)`

**Risultato:** `bool`.

**Risultato:** `serial >= 0x40000000 && serial < 0x80000000`.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `figureId`, `kind`, `coord`, `x1`, `y1`, `x2`, `y2`, `brushColor`, `brushStyle`, `color`, `worldNum`, `text`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:72`.

`internal static int SetYokoMapFigure(int figureId, int kind, int coord, int x1, int y1, int x2, int y2, int brushColor, int brushStyle, int color, int worldNum, string text)`

**Risultato:** `int`.

**Risultato:** `0`; `1`.

**Condizioni:** `figureId <= 0 || kind < 0 || kind > 4 || coord < 0 || coord > 1`.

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

**Parametri:** `serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/World.cs:594`.

`public void RemoveItemFromContainer(uint serial)`

**Risultato:** `void`.

**Chiamate:** `Items.Get`, `RemoveItemFromContainer`.

**Condizioni:** `it != null`.

**Chiamate:**
- [`ClassicUO.Game.World.RemoveItemFromContainer`](IT-Runtime-Helpers-E#helper-e3d42fa0d293483a): `RemoveItemFromContainer(it)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.RemoveItemFromContainer`](IT-Runtime-Helpers-3#helper-3eaa5219448f6758): `RemoveItemFromContainer(it)`. Candidati di overload: l’origine non conferma il candidato selezionato.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3783`.

`public int CanChangeName(InjectionValue id)`

**Risultato:** `int`.

**Risultato:** `bridge.CanChangeName(GetObject(id))`.

**Chiamate:** `bridge.CanChangeName`, `GetObject`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](IT-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CanChangeName(InjectionValue id) => bridge.CanChangeName(GetObject(id));
```

<a id="helper-e6466a2cd818449b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `color`, `msg`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5338`.

`public void CharPrint(string color, string msg)`

**Risultato:** `void`.

**Chiamate:** `CharPrint`, `NumberConversions.ToInt`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](IT-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a id="helper-e00f11bc787f52de"></a>
## `InjectionScript.Runtime.InjectionApiUO.CircleTrans`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3784`.

`public int CircleTrans()`

**Risultato:** `int`.

**Risultato:** `bridge.CircleTrans()`.

**Chiamate:** `bridge.CircleTrans`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](IT-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a id="helper-e8f71ea40db7e56e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertContainer`

Restituisce il valore dell’espressione seguente.

**Parametri:** `containerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6345`.

`private int ConvertContainer(InjectionValue containerId)`

**Risultato:** `int`.

**Risultato:** `ConvertContainer(containerId.String)`; `containerId.Integer == 0 ? 1 : containerId.Integer`.

**Chiamate:** `ConvertContainer`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](IT-Runtime-Helpers-B#helper-b322c83a37aeac47): `ConvertContainer(containerId.String)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5216`.

`public int CountGround(InjectionValue type)`

**Risultato:** `int`.

**Risultato:** `CountGround(type, new InjectionValue(-1))`.

**Chiamate:** `CountGround`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](IT-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a id="helper-e87bdd60496176ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.CountGround`

Restituisce il valore dell’espressione seguente.

**Parametri:** `type`, `color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5218`.

`public int CountGround(InjectionValue type, InjectionValue color)`

**Risultato:** `int`.

**Risultato:** `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.

**Chiamate:** `bridge.Count`, `ResolveType`, `NumberConversions.ToInt`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](IT-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(index)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](IT-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`](IT-Runtime-Helpers-A#helper-a39e54070f27000e): `bridge.DeleteSystemJournal()`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.Click`](IT-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](IT-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](IT-Runtime-Helpers-4#helper-43e7c07e39ca820d): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](IT-Runtime-Helpers-2#helper-2218d689dd4a99fb): `bridge.GetAutoBuyDelay()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](IT-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`](IT-Runtime-Helpers-3#helper-352001114b04db6b): `bridge.GetGumpButtonsDescription(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.GumpLinesResult`](IT-Runtime-Helpers-0#helper-0ffacfc2b4f045e4): `GumpLinesResult(bridge.GetGumpShortLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`](IT-Runtime-Helpers-C#helper-c945c64a1da5990f): `bridge.GetGumpShortLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetGumpTextLines(Arg(0)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpTextLines`](IT-Runtime-Helpers-B#helper-be77d177108fe6c2): `bridge.GetGumpTextLines(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](IT-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](IT-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](IT-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Hidden`](IT-Runtime-Helpers-4#helper-4279efbf302dcf28): `bridge.Hidden(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](IT-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](IT-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](IT-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](IT-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](IT-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](IT-Runtime-Helpers-3#helper-37b931df20630f69): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](IT-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](IT-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(Arg(0))`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](IT-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`](IT-Runtime-Helpers-A#helper-ac3cd057f080e6dd): `WaitJournalLine(arguments, true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "waitjournallinesystem": return WaitJournalLine(arguments, true);
```

<a id="helper-e61e45c2b595e6b9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `name`, `arguments`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2814`.

`private InjectionValue ExecuteLegacyManualAlias(string name, params InjectionValue[] arguments)`

**Risultato:** `InjectionValue`.

**Risultato:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())))`; `InjectionValue.False`; `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")))`; `ExecuteEmptyContainer(arguments)`; `InjectionValue.Unit`.

**Chiamate:** `(name ?? string.Empty).Trim`, `normalizedName.Equals`, `SerializeRecordedLegacyAction`, `name.ToLowerInvariant`, `LegacyList(name).Add`, `LegacyList`, `string.Join`, `arguments.Select`.

**Condizioni:** `recordNextLegacyAction && !replayingLegacyAction

                && !normalizedName.Equals("SetRec", StringComparison.OrdinalIgnoreCase)

                && !normalizedName.Equals("UseRec", StringComparison.OrdinalIgnoreCase)`; `arguments.Length == 0`; `arguments.Length >= 2`; `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SerializeRecordedLegacyAction`](IT-Runtime-Helpers-9#helper-966a1e1442ff8159): `SerializeRecordedLegacyAction(normalizedName, arguments)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[index])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](IT-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](IT-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](IT-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](IT-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](IT-Runtime-Helpers-E#helper-ea8c1cf03da978bf): `MoveOff()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](IT-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[1].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](IT-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](IT-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](IT-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](IT-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](IT-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, 100)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`](IT-Runtime-Helpers-3#helper-3faa5230498c7973): `bridge.SetJournalLength(state.JournalLength)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](IT-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](IT-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](IT-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](IT-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](IT-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](IT-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](IT-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](IT-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](IT-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](IT-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](IT-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`](IT-Runtime-Helpers-D#helper-d3d5c7d77981178f): `bridge.RequestInteractiveObjectInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetObjectInfoText(id))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetObjectInfoText`](IT-Runtime-Helpers-5#helper-5cb77a1da579a5be): `bridge.GetObjectInfoText(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{bridge.GetColor(Arg(0, bridge.LastTarget)):X4}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](IT-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", LegacyList("AddFindList")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpInspector`](IT-Runtime-Helpers-B#helper-b1c7dda230ac9f72): `bridge.ShowGumpInspector(arguments.Length > 0 ? Arg(0) : -1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpInspector`](IT-Runtime-Helpers-B#helper-b1c7dda230ac9f72): `bridge.ShowGumpInspector(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowGumpListInspector`](IT-Runtime-Helpers-5#helper-563d21afbbedb0dc): `bridge.ShowGumpListInspector()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](IT-Runtime-Helpers-F#helper-fd3614fee3c8d926): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](IT-Runtime-Helpers-A#helper-ab39ba7d19f5ec47): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](IT-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](IT-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](IT-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](IT-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](IT-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](IT-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](IT-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](IT-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](IT-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](IT-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](IT-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectGump`](IT-Runtime-Helpers-7#helper-75060c8b443810f6): `bridge.SelectGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("C# Scripts IDE: use UO.* in scripts or the configured chat prefix. Open Options > C# Scripts IDE > Manual.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](IT-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](IT-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`](IT-Runtime-Helpers-C#helper-c158e4d8b9491df4): `bridge.Mount(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillAtTarget`](IT-Runtime-Helpers-4#helper-488264956963e523): `UseSkillAtTarget(new InjectionValue("Poisoning"), arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](IT-Runtime-Helpers-3#helper-3ebd18055033b48c): `UseSkill("Poisoning")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](IT-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](IT-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](IT-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2, 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(3, 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(4, bridge.GetX(bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(5, bridge.GetY(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](IT-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](IT-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](IT-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(NumberConversions.ToInt(arguments[0]), arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0, arguments.Length > 2 ? ResolveType(arguments[2]) : 0, arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1, arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]), NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]), NumberConversions.ToInt(arguments[3]), arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1, arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[7])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](IT-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](IT-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](IT-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](IT-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](IT-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Hat")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Neck")`.
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ring")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](IT-Runtime-Helpers-B#helper-b2188aa159bbcf8f): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](IT-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`](IT-Runtime-Helpers-1#helper-1a8ab3f50f01fd2c): `bridge.SetSeason(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](IT-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](IT-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](IT-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, arguments.Length > 1 && Arg(1) != 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](IT-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](IT-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "checkbox", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](IT-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.Say`](IT-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`](IT-Runtime-Helpers-9#helper-9e425a6d23b4daea): `SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject")`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](IT-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](IT-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](IT-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](IT-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](IT-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](IT-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.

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

Il file di origine contiene il codice completo; seguono estratti esatti.

<a id="helper-e2f033803e88ec43"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2889`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`](IT-Runtime-Helpers-2#helper-25c0883e925315b4): `bridge.Dismount()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](IT-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](IT-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a id="helper-e215608e1efc0d2c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExpandMobileFilters`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `filters`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3716`.

`private static IEnumerable<string> ExpandMobileFilters(IEnumerable<string> filters)`

**Risultato:** `IEnumerable<string>`.

**Chiamate:** `Array.Empty<string>`, `(filter ?? string.Empty).Split`.

**Condizioni:** `values.Length == 0`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3778`.

`public int Flying(InjectionValue id)`

**Risultato:** `int`.

**Risultato:** `bridge.Flying(GetObject(id))`.

**Chiamate:** `bridge.Flying`, `GetObject`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<a id="helper-e59ef452343e10c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.FunRunning`

Restituisce il valore dell’espressione seguente.

**Parametri:** `subrutineName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5914`.

`public int FunRunning(string subrutineName)`

**Risultato:** `int`.

**Risultato:** `bridge.FunRunning(subrutineName) ? 1 : 0`.

**Chiamate:** `bridge.FunRunning`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FunRunning`](IT-Runtime-Helpers-5#helper-5e623a5fe213fe14): `bridge.FunRunning(subrutineName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FunRunning(string subrutineName) => bridge.FunRunning(subrutineName) ? 1 : 0;
```

<a id="helper-ebc128cac63c03e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetMaxHP`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3595`.

`public int GetMaxHP()`

**Risultato:** `int`.

**Risultato:** `GetMaxHP("self")`.

**Chiamate:** `GetMaxHP`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetMaxHP`](IT-Runtime-Helpers-B#helper-bcc512da59f1e98f): `GetMaxHP("self")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP() => GetMaxHP("self");
```

<a id="helper-e8ae529f01cd0d22"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileLayer`

Restituisce il valore dell’espressione seguente.

**Parametri:** `group`, `tileId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6260`.

`public int GetTileLayer(InjectionValue group, InjectionValue tileId)`

**Risultato:** `int`.

**Risultato:** `tileGroup == 0 || properties.Length < 2 ? 0 : properties[1]`.

**Chiamate:** `NumberConversions.ToInt`, `bridge.GetTileDataProperties`, `Array.Empty<int>`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](IT-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `x`, `y`, `map`, `tileStart`, `tileEnd`, `uoPath`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6179`.

`public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)`

**Risultato:** `InjectionValue`.

**Risultato:** `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.

**Chiamate:** `ToArray`, `bridge.GetTileXYM`, `NumberConversions.ToInt`, `uoPath.ToString`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](IT-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](IT-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileStart)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileEnd)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<a id="helper-ec5432aa9ed31e8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3565`.

`public int GetY(int id)`

**Risultato:** `int`.

**Risultato:** `bridge.GetY(id)`.

**Chiamate:** `bridge.GetY`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a id="helper-e8282a0c2d91c7a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGumps`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `gump`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3213`.

`public void InfoGumps(InjectionValue gump)`

**Risultato:** `void`.

**Chiamate:** `InfoGump`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.InfoGump`](IT-Runtime-Helpers-A#helper-ad9dcd551330f98d): `InfoGump(gump)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void InfoGumps(InjectionValue gump)

        {

            InfoGump(gump);

        }
```

<a id="helper-e487a1d4bacc6e0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsOnline`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3743`.

`public int IsOnline()`

**Risultato:** `int`.

**Risultato:** `bridge.IsOnline()`.

**Chiamate:** `bridge.IsOnline`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<a id="helper-ef32ac7f2a10870a"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalTimestampToAge`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `timestamp`, `now`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5503`.

`private static int JournalTimestampToAge(int timestamp, int now)`

**Risultato:** `int`.

**Risultato:** `now`; `0`; `now - timestamp`.

**Condizioni:** `timestamp <= 0`; `timestamp >= now`.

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

**Parametri:** `key`, `count`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5277`.

`public void KeyPress(int key, int count)`

**Risultato:** `void`.

**Chiamate:** `KeyPress`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](IT-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a id="helper-ef038c5ed03de882"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4321`.

`public string LastTile()`

**Risultato:** `string`.

**Risultato:** `$"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}"`.

**Chiamate:** `NormalizeLastTile`, `bridge.LastTile`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](IT-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](IT-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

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

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3528`.

`public void MoveOff()`

**Risultato:** `void`.

**Chiamate:** `bridge.EnableMove`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](IT-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<a id="helper-e3833f35f4752c8a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5741`.

`public InjectionValue ObjAtLayer(string layer)`

**Risultato:** `InjectionValue`.

**Risultato:** `InjectionValue.Zero`; `new InjectionValue("0x" + id.ToString("X8"))`.

**Chiamate:** `bridge.ObjAtLayer`, `ConvertLayer`, `id.ToString`.

**Condizioni:** `id == 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](IT-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](IT-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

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

**Parametri:** `name`, `actionOnObject`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3820`.

`private void ObjectChecked(InjectionValue name, Action<int> actionOnObject)`

**Risultato:** `void`.

**Chiamate:** `TryGetObject`, `actionOnObject`, `SystemMessage`.

**Condizioni:** `TryGetObject(name, out int id)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"invalid object: {name}")`.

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

**Parametri:** `x`, `y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5240`.

`public void RClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:** `bridge.RClick`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](IT-Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<a id="helper-e006074de6c0411e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadEquipmentGroup`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `value`, `allowEmpty`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:62`.

`private static HashSet<int> ReadEquipmentGroup(InjectionValue value, bool allowEmpty)`

**Risultato:** `HashSet<int>`.

**Risultato:** `result`.

**Chiamate:** `values.Select`.

**Condizioni:** `!allowEmpty && result.Count == 0`.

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
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d): `AddInteger(() => getter(bridge.Self), names)`.
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](IT-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 1)`.
- [`InjectionScript.Runtime.Metadata.Add`](IT-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, (Func<InjectionValue, int>)(value => getter(GetObject(value)))))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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

Analizza o risolve l’argomento secondo le regole mostrate nel codice.

**Parametri:** `value`, `allowGround`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4462`.

`private int ResolveTransferObject(InjectionValue value, bool allowGround = false)`

**Risultato:** `int`.

**Risultato:** `0`; `bridge.Backpack`; `serial`.

**Chiamate:** `value.String.Equals`, `TryGetObject`.

**Condizioni:** `allowGround && value.Kind == InjectionValueKind.String

                && value.String.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `value.Kind == InjectionValueKind.String

                && value.String.Equals("my", StringComparison.OrdinalIgnoreCase)`; `TryGetObject(value, out int serial) && serial >= 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(value, out int serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `mobiles`, `rules`, `nearest`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:139`.

`private int SelectClassCandidate(IEnumerable<int> mobiles, EquipmentClassRule[] rules, bool nearest)`

**Risultato:** `int`.

**Risultato:** `selected`.

**Chiamate:** `ReadWornTypes`, `rules[priority].Matches`, `bridge.GetDistance`.

**Condizioni:** `rules != null`; `priority == rules.Length`; `priority < bestPriority || priority == bestPriority && nearest
                    && (distance < bestDistance || distance == bestDistance && mobile < selected)`; `!nearest && bestPriority == 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadWornTypes`](IT-Runtime-Helpers-9#helper-91c860f6d3ad7590): `ReadWornTypes(mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.EquipmentClassRule.Matches`](IT-Runtime-Helpers-D#helper-dd2a40ad4508835a): `rules[priority].Matches(worn)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(mobile)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `triggerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3183`.

`public int SendGumpSelect(string triggerId)`

**Risultato:** `int`.

**Risultato:** `SendGumpSelect(NumberConversions.ToInt(triggerId))`.

**Chiamate:** `SendGumpSelect`, `NumberConversions.ToInt`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`](IT-Runtime-Helpers-9#helper-9c12b0ec9806a1ed): `SendGumpSelect(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

<a id="helper-e68190c3f3ad0b29"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `index`, `text`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5415`.

`public void SetJournalLine(int index, string text)`

**Risultato:** `void`.

**Chiamate:** `bridge.SetJournalLine`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](IT-Runtime-Helpers-8#helper-8b45c5b28accf6aa): `bridge.SetJournalLine(index, text)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

<a id="helper-e3e25cb332a4d5d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeOpponent`

Restituisce il valore dell’espressione seguente.

**Parametri:** `windowIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3290`.

`public string TradeOpponent(InjectionValue windowIndex)`

**Risultato:** `string`.

**Risultato:** `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.

**Chiamate:** `NumberConversions.ToHex`, `bridge.TradeOpponent`, `NumberConversions.ToInt`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](IT-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<a id="helper-e9e9969b9c5d6118"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetArm`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5589`.

`public void UnsetArm(string name)`

**Risultato:** `void`.

**Chiamate:** `armSets.Remove`, `SystemMessage`.

**Chiamate:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](IT-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `type`, `color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4082`.

`public int UseFromGround(InjectionValue type, InjectionValue color)`

**Risultato:** `int`.

**Risultato:** `id`.

**Chiamate:** `bridge.FindType`, `ResolveType`, `NumberConversions.ToInt`, `UseObject`, `SystemMessage`.

**Condizioni:** `id != 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](IT-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6282`.

`public int UserStaticExists(InjectionValue id)`

**Risultato:** `int`.

**Risultato:** `state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0`.

**Chiamate:** `state.UserStatics.ContainsKey`, `NumberConversions.ToInt`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UserStaticExists(InjectionValue id)

            => state.UserStatics.ContainsKey(NumberConversions.ToInt(id)) ? 1 : 0;
```

<a id="helper-e1bada92fcb5c152"></a>
## `InjectionScript.Runtime.InjectionApiUO.Waiting`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3788`.

`public int Waiting()`

**Risultato:** `int`.

**Risultato:** `bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0`.

**Chiamate:** `bridge.GetWaitTargetQueue`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`](IT-Runtime-Helpers-6#helper-645bfb722a27829f): `bridge.GetWaitTargetQueue()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](IT-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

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
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](IT-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](IT-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](IT-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](IT-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(serial)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](IT-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a id="helper-e67c5ad95c8134c0"></a>
## `InjectionScript.Runtime.InjectionRuntime.CreateMessenger`

Restituisce il valore dell’espressione seguente.

**Parametri:** `provider`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:36`.

`private InjectionObject CreateMessenger(string provider)`

**Risultato:** `InjectionObject`.

**Risultato:** `resource`.

**Chiamate:** `owner.Checkpoint`, `MessengerFactory`, `owner.Track`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `arg`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeArrays.cs:6`.

`public static InjectionValue GetArrayLength(InjectionValue arg)`

**Risultato:** `InjectionValue`.

**Risultato:** `arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static InjectionValue GetArrayLength(InjectionValue arg) => arg.Kind==InjectionValueKind.Array?new InjectionValue(arg.Array.Length):InjectionValue.Zero;
```

<a id="helper-e96b85587a5d39f9"></a>
## `InjectionScript.Runtime.State.Globals.SetGlobal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`, `value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:14`.

`public void SetGlobal(string name, string value)`

**Risultato:** `void`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetGlobal(string name, string value)
        {
            lock (globalsLock)
                globals[name] = value;
        }
```
