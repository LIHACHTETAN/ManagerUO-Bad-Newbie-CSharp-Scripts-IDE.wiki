[Українська](Runtime-Helpers-3) · [Русский](RU-Runtime-Helpers-3) · [English](EN-Runtime-Helpers-3) · [Deutsch](DE-Runtime-Helpers-3) · [Français](FR-Runtime-Helpers-3) · [Italiano](IT-Runtime-Helpers-3) · [Español](ES-Runtime-Helpers-3) · [繁體中文](ZH-TW-Runtime-Helpers-3) · [日本語](JA-Runtime-Helpers-3) · [한국어](KO-Runtime-Helpers-3)

# Funzioni ausiliarie 3

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-349ecec66fbf14e9"></a>
## `ClassicUO.Configuration.ProfileManager.ValidateFields`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Profile profile`

**Origine:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:414`.

`internal static void ValidateFields(Profile profile)`

**Risultato:** `void`.

**Condizioni:**

- `profile == null`
- `string.IsNullOrEmpty(profile.ServerName)`
- `string.IsNullOrEmpty(profile.Username)`
- `string.IsNullOrEmpty(profile.CharacterName)`

**Chiamate:**

- `Math.Clamp`
- `string.IsNullOrEmpty`
- `BackNewbieAutomationManager.ClampAutoLootDelay`
- `BackNewbieRuleLists.CreateDefault`
- `BackNewbieRuleLists.Normalize`
- `BackNewbieItemLabelManager.NormalizeProfile`
- `profile.BackNewbieSpellCastTimeOverrides.Remove`

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static void ValidateFields(Profile profile)
        {
            if (profile == null)
            {
                return;
            }

            profile.BackNewbieObstacleScanDistance = Math.Clamp(profile.BackNewbieObstacleScanDistance, 0, 5);
// …
            if (string.IsNullOrEmpty(profile.ServerName))
// …
                throw new InvalidDataException();
// …
            if (string.IsNullOrEmpty(profile.Username))
// …
                throw new InvalidDataException();
// …
            if (string.IsNullOrEmpty(profile.CharacterName))
// …
                throw new InvalidDataException();
// …
            if (profile.WindowClientBounds.X < 600)
// …
            if (profile.WindowClientBounds.Y < 480)
// …
                if (spellId <= 0)
// …
            profile.BadNewbieIdeCommandSidebarWidth = Math.Clamp(profile.BadNewbieIdeCommandSidebarWidth, 360, 560);
            profile.BadNewbieIdeInspectorApiHeight = Math.Clamp(profile.BadNewbieIdeInspectorApiHeight, 54, 260);
            profile.BadNewbieIdeInspectorCommandHeight = Math.Clamp(profile.BadNewbieIdeInspectorCommandHeight, 60, 520);
            profile.BadNewbieIdeBottomPrimaryPercent = Math.Clamp(profile.BadNewbieIdeBottomPrimaryPercent, 35, 70);
            profile.BadNewbieIdeBottomWatchPercent = Math.Clamp(profile.BadNewbieIdeBottomWatchPercent, 15, 35);
            profile.BadNewbieAutoloadWidth = Math.Clamp(profile.BadNewbieAutoloadWidth, 980, 1800);
            profile.BadNewbieAutoloadHeight = Math.Clamp(profile.BadNewbieAutoloadHeight, 620, 1200);
        }
```


<a id="helper-35dcfb73b56513e6"></a>
## `ClassicUO.Game.GameActions.RequestPartyInviteByTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:596`.

`public static void RequestPartyInviteByTarget()`

**Risultato:** `void`.

**Chiamate:**

- `Socket.Send_PartyInviteRequest`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static void RequestPartyInviteByTarget()
        {
            Socket.Send_PartyInviteRequest();
        }
```


<a id="helper-3762872d9bf17b0c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AttackLast`

Una richiesta dello script non apre la conferma dell'interfaccia per azioni criminali. Aggiorna LastAttack/NewTargetSystemSerial e invia la richiesta di attacco; il server ne decide accettazione e conseguenze. Gli attacchi manuali mantengono la conferma configurata.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:859`.

`public int AttackLast()`

**Risultato:** `int`.

**Condizioni:**

- `!last.IsEntity`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.Attack`](IT-Runtime-Helpers-B#helper-bae6455f81a15f1e)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int AttackLast() => Invoke(() =>

        {

            LastTargetInfo last = _world.TargetManager.LastTargetInfo;

            if (!last.IsEntity)

                return 0;



            GameActions.Attack(_world, last.Serial);

            return 1;

        });
```


<a id="helper-3ca1db594292222e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int spellId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2626`.

`public int Cast(int spellId)`

**Risultato:** `int`.

**Condizioni:**

- `spellId <= 0 || IsOnline() == 0 || Dead() != 0`

**Chiamate:**

- [`IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`Dead`](IT-Runtime-Helpers-C#helper-c9210c4308db32c5)
- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.CastSpell`](IT-Runtime-Helpers-C#helper-cd6399ec010df0cb)
- [`ToClassicUOCastIndex`](IT-Runtime-Helpers-6#helper-6396faf76b8c66a5)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Cast(int spellId)

        {

            if (spellId <= 0 || IsOnline() == 0 || Dead() != 0)

                return 0;

            Invoke(() => GameActions.CastSpell(ToClassicUOCastIndex(spellId)));

            return 1;

        }
```


<a id="helper-3c55a22e7586f433"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3982`.

`public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map)`

**Risultato:** `int[]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            var (passable, z) = CheckWorldStepCore(currentX, currentY, currentZ, destinationX, destinationY, map, default);
            return new[] { passable ? 1 : 0, z };
        });
```


<a id="helper-385eb9360b147d46"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int actionIndex, int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1649`.

`public void ClientMarkChar(int actionIndex, int id)`

**Risultato:** `void`.

**Condizioni:**

- `actionIndex is 1 or 3`
- `actionIndex is 2 or 3`
- `actionIndex < 1 || actionIndex > 3`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.LastTargetInfo.SetEntity`
- [`Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(int actionIndex, int id) => Invoke(() =>

        {

            if (actionIndex is 1 or 3)

            {

                _world.TargetManager.LastTargetInfo.SetEntity((uint)id);

            }

            if (actionIndex is 2 or 3)

            {

                _world.TargetManager.LastAttack = (uint)id;

            }

            if (actionIndex < 1 || actionIndex > 3)

            {

                Error("UO.ClientMarkChar: ActionIndex must be 1 (LastTarget), 2 (LastAttack), or 3 (both)");

            }

        });
```


<a id="helper-3422af6b90270cdd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:211`.

`public string ClientPath`

**Risultato:** `string`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string ClientPath => CUOEnviroment.ExecutablePath;
```


<a id="helper-3e7af55ca025133f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int[] types, int[] colors, int[] containers, bool recursive`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2900`.

`public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)`

**Risultato:** `int`.

**Condizioni:**

- `!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes)`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResetFindResults`](IT-Runtime-Helpers-D#helper-de55ff118ec40d75)
- `State.IgnoreTypeLists.FilterFor`
- [`BuildFindIdentityMask`](IT-Runtime-Helpers-9#helper-96667aa95b5e28a8)
- [`ResolveFindRange`](IT-Runtime-Helpers-A#helper-aa4f8d1550616c58)
- [`MatchesFindIdentity`](IT-Runtime-Helpers-B#helper-bb55b71da8d952dc) ([2](IT-Runtime-Helpers-E#helper-e34580175037abcd))
- [`MatchesFindContainer`](IT-Runtime-Helpers-F#helper-f7bc54d369cf0f6d)
- [`RegisterFound`](IT-Runtime-Helpers-2#helper-227b0c9a630ec160) ([2](IT-Runtime-Helpers-B#helper-b4cf216551555e4d))
- [`MatchesFindMobile`](IT-Runtime-Helpers-0#helper-087a9041e28ceb07) ([2](IT-Runtime-Helpers-8#helper-8ebb5cf079577d68))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindTypes(int[] types, int[] colors, int[] containers, bool recursive)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                HashSet<ushort> wantedTypes = BuildFindIdentityMask(types);
                HashSet<ushort> wantedColors = BuildFindIdentityMask(colors);
                ReadOnlySpan<int> wantedContainers = containers is { Length: > 0 } ? containers : [-1];
                int effectiveRange = ResolveFindRange(State.FindDistance);

                foreach (Item item in _world.Items.Values)
                {
                    if (!MatchesFindIdentity(item, wantedTypes, wantedColors, ignoredTypes))
                        continue;

                    foreach (int container in wantedContainers)
                    {
                        if (!MatchesFindContainer(item, container, effectiveRange, recursive))
                            continue;

                        RegisterFound(item);
                        break;
                    }
                }

                if (wantedContainers.Contains(1))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (!MatchesFindMobile(mobile, wantedTypes, wantedColors, effectiveRange, ignoredTypes))
                        {
                            continue;
                        }

                        RegisterFound(mobile);
                    }
                }

                return _findItem;
            });
        }
```


<a id="helper-317a2f2f2d849370"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4231`.

`public int GetAutoSellDelay()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetAutoSellDelay() => Invoke(() => GameplaySettings.BackNewbieAutoSellDelay);
```


<a id="helper-37c73cf1b3760623"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4239`.

`public string[] GetBuffBarInfo()`

**Risultato:** `string[]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `string.Join`
- `Math.Max`
- `Array.Empty<string>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons?.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```


<a id="helper-352001114b04db6b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpButtonsDescription`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3257`.

`public string[] GetGumpButtonsDescription(int index)`

**Risultato:** `string[]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `Array.Empty<string>`
- `Descendants(gump)

                .Where(IsButtonControl).Select(DescribeControl).ToArray`
- `Descendants(gump)

                .Where(IsButtonControl).Select`
- `Descendants(gump)

                .Where`
- `Descendants`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump)

                .Where(IsButtonControl).Select(DescribeControl).ToArray();

        });
```


<a id="helper-335a7ffc7dec04ca"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetJournalText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2343`.

`public string GetJournalText(int index)`

**Risultato:** `string`.

**Chiamate:**

- [`GetJournalEntry`](IT-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index) => GetJournalEntry(index)?.Text ?? string.Empty;
```


<a id="helper-3063d097ac255001"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y, int map`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3968`.

`public int GetSurfaceZ(int x, int y, int map)`

**Risultato:** `int`.

**Condizioni:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land land`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145)
- `_world.Map.GetTile`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetSurfaceZ(int x, int y, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetSurfaceZ: map {map} is not the currently loaded map {_world.MapIndex}");

                return 0;

            }



            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Land land) return land.AverageZ;

            }

            return 0;

        });
```


<a id="helper-3b3a2e4bb1083701"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int group, int tileId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4110`.

`public string GetTileDataName(int group, int tileId)`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandCount)
                return Client.UO.FileManager.TileData.GetLand(tileId).Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticCount)
                return Client.UO.FileManager.TileData.GetStatic(tileId).Name ?? string.Empty;
            return string.Empty;
        });
```


<a id="helper-3381bc5a5da7d9bf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y, int map, int tileStart, int tileEnd, string uoPath`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4137`.

`public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath)`

**Risultato:** `int[]`.

**Condizioni:**

- `_world.Map == null || map != _world.MapIndex`
- `tile.Graphic < tileStart || tile.Graphic > tileEnd`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145)
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");

                return Array.Empty<int>();

            }

            var result = new List<int>();

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)

                    continue;

                result.Add(tile.Graphic);

                result.Add(tile.X);

                result.Add(tile.Y);

                result.Add(tile.Z);

            }

            return result.ToArray();

        });
```


<a id="helper-39519c232bd67abc"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int LastStatus`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int LastStatus => Invoke(() => unchecked((int)_world.LastStatus));
```


<a id="helper-3233fd8bd13bf59f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:186`.

`public int Mana`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Mana => Invoke(() => CurrentPlayer?.Mana ?? 0);
```


<a id="helper-3e5bed6dcd51e7e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int delayMs, int quantity, int type, int price, int destination, int x, int y, int z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1595`.

`public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.CancelVendorPrices`
- `_manager.MassMover.Configure`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)

            => Invoke(() =>

            {

                _manager.CancelVendorPrices();

                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);

            });
```


<a id="helper-3b0194126ceaafa7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:188`.

`public int MaxWeight`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight => Invoke(() => CurrentPlayer?.WeightMax ?? 0);
```


<a id="helper-325b0fc7a7004202"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int direction, int speed`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1957`.

`public void MoveBoat(int direction, int speed)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.BoatMovingManager.MoveRequest`
- `Math.Max`
- `Math.Min`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveBoat(int direction, int speed) => Invoke(() =>

            _world.BoatMovingManager.MoveRequest((Direction)(direction & 7), (byte)Math.Max(0, Math.Min(byte.MaxValue, speed))));
```


<a id="helper-36856a299c9b6306"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string filePath`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2202`.

`public void OpenIDE(string filePath)`

**Risultato:** `void`.

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.Combine`
- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`BadNewbieScriptEditorGump.Open`](IT-Runtime-Helpers-B#helper-b8575291c9fbd169)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(string filePath)

        {

            string requested = string.IsNullOrWhiteSpace(filePath)

                ? null

                : Path.IsPathRooted(filePath) ? filePath : Path.Combine(_manager.AutoloadPath, filePath);

            Invoke(() => BadNewbieScriptEditorGump.Open(_world, requested));

        }
```


<a id="helper-37aafedad230a938"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1681`.

`public void RClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:**

- [`WarpMouse`](IT-Runtime-Helpers-0#helper-0e0bf4a306794619)
- [`MouseButton`](IT-Runtime-Helpers-1#helper-1914c007988b35a2)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => RunWindowAction(new(DetachedRendererAction.RightClick, x, y), () =>
        {
            WarpMouse(x, y);
            MouseButton(0x0008, 0x0010);
        });
```


<a id="helper-317327557b75a109"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveUserStatic`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4158`.

`public void RemoveUserStatic(int id)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.RemoveUserStatic`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RemoveUserStatic(int id) => Invoke(() => _manager.RemoveUserStatic(id));
```


<a id="helper-33453f381be53e7c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string command`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4644`.

`private static GameController RequireGameView(string command)`

**Risultato:** `GameController`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static GameController RequireGameView(string command) => Client.Game

            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```


<a id="helper-3d375a1f8be97ca8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string abilityNameOrId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2597`.

`public int ResolveAbility(string abilityNameOrId)`

**Risultato:** `int`.

**Chiamate:**

- [`ResolveClassicUOAbilityId`](IT-Runtime-Helpers-B#helper-b083f7323bfa4e89)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```


<a id="helper-3323251b48c006f9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string spellNameOrId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2549`.

`internal static int ResolveClassicUOSpellId(string spellNameOrId)`

**Risultato:** `int`.

**Condizioni:**

- `int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId)`
- `normalized.Length == 0`
- `NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized`

**Chiamate:**

- `(spellNameOrId ?? string.Empty).Trim`
- `int.TryParse`
- `SpellDefinition.FullIndexGetSpell`
- `NormalizeSpellName`
- `EnumerateClassicUOSpells`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static int ResolveClassicUOSpellId(string spellNameOrId)

        {

            string requested = (spellNameOrId ?? string.Empty).Trim();

            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))

            {

                SpellDefinition numericSpell = SpellDefinition.FullIndexGetSpell(numericId);

                return numericSpell != null && numericSpell.ID == numericId ? numericId : 0;

            }



            string normalized = NormalizeSpellName(requested);

            if (normalized.Length == 0)

                return 0;



            foreach (SpellDefinition spell in EnumerateClassicUOSpells())

            {

                if (NormalizeSpellName(spell.Name) == normalized

                    || NormalizeSpellName(spell.PowerWords) == normalized)

                    return spell.ID;

            }



            return 0;

        }
```


<a id="helper-37b931df20630f69"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int value`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4232`.

`public void SetAutoSellDelay(int value)`

**Risultato:** `void`.

**Condizioni:**

- `GameplaySettings == null`
- `_csharpState != null`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Clamp`
- `PersistGameplaySettings`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (GameplaySettings == null) return;
            GameplaySettings.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            if (_csharpState != null) _csharpState.AutoSellDelay = GameplaySettings.BackNewbieAutoSellDelay;
            PersistGameplaySettings();
        });
```


<a id="helper-3faa5230498c7973"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLength`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int length`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4248`.

`public void SetJournalLength(int length)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.SetJournalLength`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```


<a id="helper-3943568c1fcaa32b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:632`.

`public int StealthCnt()`

**Risultato:** `int`.

**Condizioni:**

- `player == null || !player.IsHidden`
- `_lastStealthX >= 0 && _lastStealthY >= 0`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Max`
- `Math.Abs`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => Invoke(() =>

        {

            PlayerMobile player = _world.Player;

            if (player == null || !player.IsHidden)

            {

                _stealthCount = 0;

                _lastStealthX = player?.X ?? -1;

                _lastStealthY = player?.Y ?? -1;

                return 0;

            }



            if (_lastStealthX >= 0 && _lastStealthY >= 0)

            {

                _stealthCount += Math.Max(Math.Abs(player.X - _lastStealthX), Math.Abs(player.Y - _lastStealthY));

            }

            _lastStealthX = player.X;

            _lastStealthY = player.Y;

            return _stealthCount;

        });
```


<a id="helper-37051420ade6521c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1959`.

`public void StopBoat()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.BoatMovingManager.MoveRequest`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void StopBoat() => Invoke(() =>

            _world.BoatMovingManager.MoveRequest(_world.Player?.Direction ?? Direction.North, 0));
```


<a id="helper-316ddc6a2743f0f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Track`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4257`.

`public void Track(int x, int y)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.CharacterPanels.SetArrow`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Track(int x, int y) => Invoke(() =>
        {
            _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, true, x, y);
            _world.UoAssist.DetachedView?.ProjectRendererState(new(DetachedRendererAction.Track, x, y));
        });
```


<a id="helper-30d163f0a3f82410"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int windowIndex`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:678`.

`public string TradeName(int windowIndex)`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindTrade`](IT-Runtime-Helpers-B#helper-bb9b4edebd52ec71)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeName(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return gump?.OpponentName ?? string.Empty;

        });
```


<a id="helper-300738f8b2e1d3f3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1774`.

`public void UsePrimaryAbility()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UsePrimaryAbility`](IT-Runtime-Helpers-2#helper-22a8303679c3cd2e)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UsePrimaryAbility() => Invoke(() => GameActions.UsePrimaryAbility(_world));
```


<a id="helper-3d478c40d0adc9f0"></a>
## `ClassicUO.Game.Scenes.LoginScene.ResolveReconnectPassword`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string account`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Scenes/LoginScene.cs:339`.

`internal static string ResolveReconnectPassword(string account)`

**Risultato:** `string`.

**Condizioni:**

- `_hasCachedCredentials

                && string.Equals(account, _cachedAccount, StringComparison.Ordinal)`
- `string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal)`

**Chiamate:**

- `string.Equals`
- `Crypter.Decrypt`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static string ResolveReconnectPassword(string account)

        {

            if (_hasCachedCredentials

                && string.Equals(account, _cachedAccount, StringComparison.Ordinal))

            {

                return Crypter.Decrypt(_cachedPassword);

            }



            if (string.Equals(account, Settings.GlobalSettings.Username, StringComparison.Ordinal))

                return Crypter.Decrypt(Settings.GlobalSettings.Password);



            return string.Empty;

        }
```


<a id="helper-3fa4f449936d4630"></a>
## `ClassicUO.Game.UI.Gumps.WorldMapGump.RemoveBadNewbieMapFigure`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int figureId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs:96`.

`internal static int RemoveBadNewbieMapFigure(int figureId)`

**Risultato:** `int`.

**Chiamate:**

- `_badnewbieMapFigures.Remove`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static int RemoveBadNewbieMapFigure(int figureId) => _badnewbieMapFigures.Remove(figureId) ? 1 : 0;
```


<a id="helper-30ca52745a44fe4b"></a>
## `ClassicUO.Game.UI.Gumps.BadNewbieTextWindowGump.Show`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world, IReadOnlyList<string> lines`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/UI/Gumps/BadNewbieTextWindowGump.cs:52`.

`internal static BadNewbieTextWindowGump Show(World world, IReadOnlyList<string> lines)`

**Risultato:** `BadNewbieTextWindowGump`.

**Condizioni:**

- `gump == null || gump.IsDisposed`

**Chiamate:**

- `UIManager.Add`
- `gump.SetLines`
- `gump.SetInScreen`
- `gump.BringOnTop`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static BadNewbieTextWindowGump Show(World world, IReadOnlyList<string> lines)
        {
            BadNewbieTextWindowGump gump = Find(world);
            if (gump == null || gump.IsDisposed)
            {
                gump = new BadNewbieTextWindowGump(world);
                UIManager.Add(gump);
            }
            gump.SetLines(lines);
            gump.SetInScreen();
            gump.BringOnTop();
            return gump;
        }
```


<a id="helper-3eaa5219448f6758"></a>
## `ClassicUO.Game.World.RemoveItemFromContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Item obj`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/World.cs:723`.

`public void RemoveItemFromContainer(Item obj)`

**Risultato:** `void`.

**Condizioni:**

- `containerSerial != 0xFFFF_FFFF`
- `SerialHelper.IsMobile(containerSerial)`
- `SerialHelper.IsItem(containerSerial)`
- `container != null`

**Chiamate:**

- [`SerialHelper.IsMobile`](IT-Runtime-Helpers-6#helper-63ed1fa127b36fd3)
- `UIManager.GetGump<PaperDollGump>`
- `.RequestUpdateContents`
- [`SerialHelper.IsItem`](IT-Runtime-Helpers-E#helper-e74b2c6236acd8dc)
- `UIManager.GetGump<ContainerGump>`
- [`Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0)
- `container.Remove`
- `obj.RemoveFromTile`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RemoveItemFromContainer(Item obj)

        {

            uint containerSerial = obj.Container;



            // if entity is running the "dying" animation we have to reset container too.

            // SerialHelper.IsValid(containerSerial) is not ideal in this case

            if (containerSerial != 0xFFFF_FFFF)

            {

                if (SerialHelper.IsMobile(containerSerial))

                {

                    UIManager.GetGump<PaperDollGump>(containerSerial)?.RequestUpdateContents();

                }

                else if (SerialHelper.IsItem(containerSerial))

                {

                    UIManager.GetGump<ContainerGump>(containerSerial)?.RequestUpdateContents();

                }



                Entity container = Get(containerSerial);



                if (container != null)

                {

                    container.Remove(obj);

                }



                obj.Container = 0xFFFF_FFFF;

            }



            obj.Next = null;

            obj.Previous = null;

            obj.RemoveFromTile();

        }
```


<a id="helper-300ad5ea123b474b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, int argumentCount`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public int ApiSignatureExists(string name, int argumentCount)`

**Risultato:** `int`.

**Chiamate:**

- `metadata.NativeSubrutineExists`
- [`NormalizeApiName`](IT-Runtime-Helpers-6#helper-64f147eab42c6214)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```


<a id="helper-326cd9f5f9963fb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string kind, int serial, int graphic, int x, int y, int z, int hue, int group`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6573`.

`private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- [`bridge.GetTileDataProperties`](IT-Runtime-Helpers-D#helper-dd27d1460f41acd4)
- `Array.Empty<int>`
- [`bridge.GetTileFlags`](IT-Runtime-Helpers-E#helper-ee188dc314ab1eb5)
- [`bridge.GetTileDataName`](IT-Runtime-Helpers-3#helper-3b3a2e4bb1083701)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildWorldTileRecord(string kind, int serial, int graphic, int x, int y, int z, int hue, int group)

        {

            int[] properties = bridge.GetTileDataProperties(group, graphic) ?? Array.Empty<int>();

            int layer = group == 0 || properties.Length < 2 ? 0 : properties[1];

            int height = group == 0 || properties.Length < 7 ? 0 : properties[6];

            return new InjectionValue(new[]

            {

                new InjectionValue(kind), new InjectionValue(serial), new InjectionValue(graphic),

                new InjectionValue(x), new InjectionValue(y), new InjectionValue(z), new InjectionValue(hue),

                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, graphic))),

                new InjectionValue(bridge.GetTileDataName(group, graphic)),

                new InjectionValue(layer), new InjectionValue(height)

            });

        }
```


<a id="helper-3355be612a124ba3"></a>
## `InjectionScript.Runtime.InjectionApiUO.CastAtTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue spellName, InjectionValue target`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6110`.

`private int CastAtTarget(InjectionValue spellName, InjectionValue target)`

**Risultato:** `int`.

**Condizioni:**

- `!spellId.HasValue`
- `targetSerial <= 0`
- `accepted != 0`

**Chiamate:**

- [`ConvertSpellName`](IT-Runtime-Helpers-7#helper-7443d91d56d78e93)
- [`SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))
- [`WaitTargetObject`](IT-Runtime-Helpers-0#helper-07761552562c6d2e) ([2](IT-Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](IT-Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](IT-Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`bridge.Cast`](IT-Runtime-Helpers-3#helper-3ca1db594292222e)
- [`Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94)
- [`bridge.CancelTarget`](IT-Runtime-Helpers-9#helper-9022a5fcc749b807)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int CastAtTarget(InjectionValue spellName, InjectionValue target)

        {

            var spellId = ConvertSpellName((string)spellName);

            if (!spellId.HasValue)

            {

                SystemMessage("Unknown spell name");

                return 0;

            }



            int targetSerial = GetObject(target);

            if (targetSerial <= 0)

            {

                SystemMessage("UO.Cast: invalid target.");

                return 0;

            }



            // The target cursor must be prepared before ClassicUO sends the cast.

            // Fast shards can return the cursor immediately, so queuing it after

            // Cast would intermittently miss the target.

            WaitTargetObject(targetSerial);

            int accepted = bridge.Cast(spellId.Value);

            if (accepted != 0)

                ticksSpell = Timer();

            else

                bridge.CancelTarget();

            return accepted;

        }
```


<a id="helper-37be45f6071c39dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2144`.

`private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)`

**Risultato:** `bool`.

**Condizioni:**

- `fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue`
- `twice > -dy`
- `twice < dx`
- `state.BadLocations.Contains(x + "," + y)`

**Chiamate:**

- `Math.Abs`
- `state.BadLocations.Contains`
- [`bridge.CheckWorldStep`](IT-Runtime-Helpers-3#helper-3c55a22e7586f433)
- [`bridge.CheckLosCell`](IT-Runtime-Helpers-2#helper-291d8d111c8c766d)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)

        {

            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue

                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue

                || map < 0 || map > byte.MaxValue)

                return false;

            int x = fromX;

            int y = fromY;

            int z = fromZ;

            int dx = Math.Abs(toX - fromX);

            int dy = Math.Abs(toY - fromY);

            int sx = fromX < toX ? 1 : -1;

            int sy = fromY < toY ? 1 : -1;

            int error = dx - dy;

            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)

            {

                int oldX = x;

                int oldY = y;

                int twice = error * 2;

                if (twice > -dy) { error -= dy; x += sx; }

                if (twice < dx) { error += dx; y += sy; }

                if (state.BadLocations.Contains(x + "," + y)) return false;

                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);

                if (step.Length == 0 || step[0] == 0) return false;

                if (step.Length > 1) z = step[1];



                int losOptions = state.LosOptions;

                if (losOptions != 0)

                {

                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)

                        return false;



                    // Sphere corner-check compatibility: for diagonal ray steps,

                    // optionally require both adjacent cardinal cells to remain clear.

                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)

                    {

                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0

                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)

                            return false;

                    }

                }

            }

            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;

        }
```


<a id="helper-333d17afc18c5d7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactStepQ`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2391`.

`private int CompactStepQ(InjectionValue[] values)`

**Risultato:** `int`.

**Condizioni:**

- `values == null || values.Length < 2 || values.Length > 5`
- `state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0`
- `state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina`
- `state.MoveOpenDoor != 0`

**Chiamate:**

- [`bridge.IsOnline`](IT-Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- `Math.Max`
- [`bridge.TryOpenDoorForStep`](IT-Runtime-Helpers-B#helper-b3fbce0c537d7d22)
- [`bridge.OpenDoor`](IT-Runtime-Helpers-D#helper-ddf8ee58689cc375)
- [`bridge.StepQueued`](IT-Runtime-Helpers-0#helper-0dc4740f8b32d2ac)
- [`bridge.StepControlled`](IT-Runtime-Helpers-A#helper-a52b827070bd7eea)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int CompactStepQ(InjectionValue[] values)

        {

            if (values == null || values.Length < 2 || values.Length > 5)

                throw new NativeSubrutineException("UO.StepQ expects direction,run[,timeout[,queue[,waitForAck]]].");

            if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                return -1;

            if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                return -1;



            int direction = NumberConversions.ToInt(values[0]) & 7;

            bool running = ToBoolean(values[1]);

            int timeout = values.Length > 2 ? Math.Max(0, NumberConversions.ToInt(values[2])) : 0;

            bool queue = values.Length <= 3 || ToBoolean(values[3]);

            bool waitForAck = values.Length > 4 && ToBoolean(values[4]);



            state.LastStepUsedDoor = 0;

            if (state.MoveOpenDoor != 0)

            {

                state.LastStepUsedDoor = bridge.TryOpenDoorForStep(direction);

                if (state.LastStepUsedDoor == 0)

                    bridge.OpenDoor();

            }

            if (values.Length <= 2)

                return bridge.StepQueued(direction, running);

            return bridge.StepControlled(direction, running, timeout, queue, waitForAck);

        }
```


<a id="helper-3a9452d01780895a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type, InjectionValue color, InjectionValue container`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5464`.

`public int Count(InjectionValue type, InjectionValue color, InjectionValue container)`

**Risultato:** `int`.

**Chiamate:**

- [`Count`](IT-Runtime-Helpers-3#helper-3a9452d01780895a) ([2](IT-Runtime-Helpers-6#helper-65026387df1d63d1) · [3](IT-Runtime-Helpers-7#helper-73a4608ab82c8f8d) · [4](IT-Runtime-Helpers-8#helper-86286c7d9d442e61))
- [`ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4) ([2](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertContainer`](IT-Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](IT-Runtime-Helpers-E#helper-e8f71ea40db7e56e))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```


<a id="helper-35cf24539e81de11"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `index`, `fields`, `figureText`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1238`.

`bool TryMapFigureArg(int index, out int[] fields, out string figureText)`

**Risultato:** `bool`.

**Risultato:** `false`; `true`.

**Chiamate:** `Array.Empty<int>`, `Array.Empty<InjectionValue>`, `(value.String ?? string.Empty).Split`, `raw.Select(part => new InjectionValue(part)).ToArray`, `raw.Select`, [`NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91), [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), `parts[10].ToString`.

**Condizioni:** `index >= arguments.Length`; `value.Kind == InjectionValueKind.Array`; `value.Kind == InjectionValueKind.String`; `parts.Length < 9`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(parts[i].String, out fields[i])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(parts[i])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(parts[9].String, out fields[9])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(parts[9])`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `parts[10].ToString()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
bool TryMapFigureArg(int index, out int[] fields, out string figureText)
            {
                fields = Array.Empty<int>();
                figureText = string.Empty;
                if (index >= arguments.Length)
                    return false;

                InjectionValue value = arguments[index];
                InjectionValue[] parts;
                if (value.Kind == InjectionValueKind.Array)
// …
                else if (value.Kind == InjectionValueKind.String)
// …
                    return false;
// …
                if (parts.Length < 9)
                    return false;
// …
                    if (parts[i].Kind == InjectionValueKind.String)
// …
                        if (!NumberConversions.TryStr2Int(parts[i].String, out fields[i]))
                            return false;
// …
                if (parts.Length > 9)
// …
                    if (parts[9].Kind == InjectionValueKind.String)
// …
                        if (!NumberConversions.TryStr2Int(parts[9].String, out fields[9]))
                            return false;
// …
                if (parts.Length > 10)
// …
                return true;
// …
```

Il file di origine contiene il codice completo; seguono estratti esatti.

<a id="helper-32ffd4a835a5d606"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1616`.

**Risultato:** `new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](IT-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-3cd9c5950d82e4d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1899`.

**Risultato:** `new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](IT-Runtime-Helpers-3#helper-37be45f6071c39dd): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<a id="helper-3c581e99cee5b27f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1724`.

**Risultato:** `new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](IT-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-306d12871cfc2393"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1687`.

**Risultato:** `InjectionValue.Unit`.

**Condizioni:** `bridge is IApiGumpAccess gumpAccess`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](IT-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<a id="helper-370b10fb1e8f9df6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1570`.

**Risultato:** `new InjectionValue(bridge.Dexterity)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549): [`bridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dex": return new InjectionValue(bridge.Dexterity);
```

<a id="helper-302da9162eb9d8ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1694`.

**Risultato:** `new InjectionValue(bridge.DragItem(Arg(0), Arg(1)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](IT-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<a id="helper-37f9ac3837ce0734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1695`.

**Risultato:** `new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](IT-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<a id="helper-32658dbfd60faba1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1465`.

**Risultato:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](IT-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getfindedlist":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3787d50e993604b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1676`.

**Risultato:** `new InjectionValue(bridge.GetGumpCount())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](IT-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getgumpscount": return new InjectionValue(bridge.GetGumpCount());
```

<a id="helper-3dea6746a82d7400"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1525`.

**Risultato:** `new InjectionValue(value)).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](IT-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-30b91a6684eafd46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1413`.

**Risultato:** `new InjectionValue(state.RunMountTimer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getrunmounttimer": return new InjectionValue(state.RunMountTimer);
```

<a id="helper-360b98374ee0570c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1587`.

**Risultato:** `new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](IT-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<a id="helper-3ee46aa96884a1b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1467`.

**Risultato:** `new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](IT-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getworlditems":

                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-3cd57e690d4f6d37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1350`.

**Risultato:** `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)))`; `new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)))`.

**Condizioni:** `arguments.Length > 3`; `arguments.Length > 2`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](IT-Runtime-Helpers-D#helper-dbe2274817a55478): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](IT-Runtime-Helpers-B#helper-b775a713963ea1f5): `InJournalBetweenTimes(Text(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`](IT-Runtime-Helpers-0#helper-0c02891ca0c0f4fa): `InJournalBetweenTimes(Text(0), Arg(1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "injournalbetweentimes":

                    if (arguments.Length > 3)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));

                    if (arguments.Length > 2)

                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));

                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

<a id="helper-39f3a6828881564b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1776`.

**Risultato:** `new InjectionValue(bridge.InParty())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InParty`](IT-Runtime-Helpers-F#helper-f143eb7f3ad9292f): `bridge.InParty()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "inparty": return new InjectionValue(bridge.InParty());
```

<a id="helper-31ceefd5d2745d00"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1591`.

**Risultato:** `new InjectionValue(bridge.IsHouse(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](IT-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<a id="helper-3168d49df456227a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2122`.

**Risultato:** `new InjectionValue(GetJournalText(Arg(0)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](IT-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a id="helper-30302ce04e3fb103"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1571`.

**Risultato:** `new InjectionValue(bridge.MaxMana)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](IT-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): [`bridge.MaxMana`](IT-Runtime-Helpers-7#helper-761d2d1a6c5d63f8).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<a id="helper-3eee58472c3d56a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1991`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](IT-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<a id="helper-375a2e2749cb27c5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1812`.

**Risultato:** `new InjectionValue(removed)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](IT-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<a id="helper-3681766f89a6de1f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1707`.

**Risultato:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](IT-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<a id="helper-30393936340ab850"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3086`.

**Condizioni:** `arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveTileInfoTarget`](IT-Runtime-Helpers-F#helper-fd3614fee3c8d926): `bridge.RequestInteractiveTileInfoTarget()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`](IT-Runtime-Helpers-A#helper-ab39ba7d19f5ec47): `bridge.GetTileInfoText( arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self), arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self), bridge.WorldNumber)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "infotile":

                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)

                        break;

                    SystemMessage(bridge.GetTileInfoText(

                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),

                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),

                        bridge.WorldNumber));

                    break;
```

<a id="helper-3f06b7493510c8ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3174`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip("Ear")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "removeearrings": Unequip("Ear"); break;
```

<a id="helper-3a60414d2527c7fc"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3129`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](IT-Runtime-Helpers-A#helper-a3639fbb024ad35f): `bridge.SaveHotkeys()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<a id="helper-3990a714d447d5bb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3184`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<a id="helper-37309b211b6d5c48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3207`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`](IT-Runtime-Helpers-A#helper-abbca7b8e344f051): `bridge.PlaySound(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "sound": bridge.PlaySound(Arg(0)); break;
```

<a id="helper-33895f859f1c4a3d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3053`.

**Condizioni:** `arguments.Length >= 2`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](IT-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](IT-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](IT-Runtime-Helpers-6#helper-66c382322d6c1cea).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a id="helper-37310f1df27789e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Restituisce il valore dell’espressione seguente.

**Parametri:** `stateFilter`, `rangeFilter`, `verticalFilter`, `directionOrKind`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3879`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)`

**Risultato:** `int`.

**Risultato:** `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

**Chiamate:** [`FindMobile`](IT-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](IT-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](IT-Runtime-Helpers-8#helper-82c664293d06153a) · [4](IT-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](IT-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](IT-Runtime-Helpers-D#helper-d9141fe30e2b7e6a)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](IT-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter,

            InjectionValue directionOrKind)

            => FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind, new InjectionValue("all"));
```

<a id="helper-380ec0ced0eb342f"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int type, int color, int containerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4818`.

`public string FindType(int type, int color, int containerId)`

**Risultato:** `string`.

**Chiamate:**

- [`FindType`](IT-Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](IT-Runtime-Helpers-2#helper-2ab81841a345092b) · [3](IT-Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](IT-Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](IT-Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](IT-Runtime-Helpers-7#helper-7de8216d2a645787) · [7](IT-Runtime-Helpers-8#helper-8060738c230a8785) · [8](IT-Runtime-Helpers-8#helper-8df9db3f1df05390))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string FindType(int type, int color, int containerId)

            => FindType(type, color, containerId, -1, false);
```


<a id="helper-3927ec42cdd5cad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFlags`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3996`.

`public int GetFlags(InjectionValue id)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetFlags`](IT-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce)
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```


<a id="helper-3a7f7a6a10f3a52f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGraphics`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3832`.

`public string GetGraphics(int id)`

**Risultato:** `string`.

**Chiamate:**

- [`bridge.GetGraphics`](IT-Runtime-Helpers-2#helper-25bd7917ecaf6417)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```


<a id="helper-3483b7adf5b7a959"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6425`.

`public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- [`ToArray`](IT-Runtime-Helpers-C#helper-c195d1df47f93812)
- [`bridge.GetLandscapeTile`](IT-Runtime-Helpers-C#helper-cf7e778e683274b1)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```


<a id="helper-3d1ad995edb94a90"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3815`.

`public int GetNotoriety(string id)`

**Risultato:** `int`.

**Chiamate:**

- [`GetNotoriety`](IT-Runtime-Helpers-2#helper-233922806957f2b4) ([2](IT-Runtime-Helpers-3#helper-3d1ad995edb94a90))
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```


<a id="helper-3bb5c75fbeec5653"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3960`.

`public int GetPing()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetPing`](IT-Runtime-Helpers-7#helper-7899f3921eaa1062) ([2](IT-Runtime-Helpers-F#helper-fb7713c0209f6d32))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```


<a id="helper-379443e621178acc"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetShopList`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6590`.

`public InjectionValue GetShopList()`

**Risultato:** `InjectionValue`.

**Chiamate:**

- `(bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray`
- `(bridge.GetShopList() ?? Array.Empty<string>()).Select`
- [`bridge.GetShopList`](IT-Runtime-Helpers-B#helper-b861abcc841afd40)
- `Array.Empty<string>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```


<a id="helper-387ce7e60dc28bc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3775`.

`public int GetX()`

**Risultato:** `int`.

**Chiamate:**

- [`GetX`](IT-Runtime-Helpers-2#helper-27cc446e7a443f4f) ([2](IT-Runtime-Helpers-3#helper-387ce7e60dc28bc5) · [3](IT-Runtime-Helpers-D#helper-d2824ca78fc824ed))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```


<a id="helper-3488b2e2badf1f09"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMineTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue x, InjectionValue y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3530`.

`public int IsMineTile(InjectionValue x, InjectionValue y)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.IsMineTile`](IT-Runtime-Helpers-5#helper-51970045b9265b56)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-3926f7f50155d8c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsMoving`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3987`.

`public int IsMoving()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.IsMoving`](IT-Runtime-Helpers-F#helper-f441b7694ce5c2a7)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```


<a id="helper-390b4557b5fb67a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveOn`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3743`.

`public void MoveOn()`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.EnableMove`](IT-Runtime-Helpers-4#helper-4522f6fec946a11c)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```


<a id="helper-32a7e0e316faee7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeLegacyEventHandler`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string handler`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6312`.

`private static string NormalizeLegacyEventHandler(string handler)`

**Risultato:** `string`.

**Condizioni:**

- `value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase)`

**Chiamate:**

- `(handler ?? string.Empty).Trim`
- `value.StartsWith`
- `value.Substring(5).Trim`
- `value.Substring`
- `value.Substring(6).Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeLegacyEventHandler(string handler)

        {

            string value = (handler ?? string.Empty).Trim();

            if (value.StartsWith("exec ", StringComparison.OrdinalIgnoreCase))

                value = value.Substring(5).Trim();

            else if (value.StartsWith("_exec ", StringComparison.OrdinalIgnoreCase))

                value = value.Substring(6).Trim();

            return value;

        }
```


<a id="helper-315706dd791672f4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveType`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4154`.

`private int ResolveType(InjectionValue type)`

**Risultato:** `int`.

**Condizioni:**

- `type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic)`

**Chiamate:**

- `state.Types.TryGet`
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ResolveType(InjectionValue type)

        {

            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))

                return graphic;

            return NumberConversions.ToInt(type);

        }
```


<a id="helper-38b2c70842d3db41"></a>
## `InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int result, string pattern, bool ignoreCase`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5730`.

`private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)`

**Risultato:** `void`.

**Condizioni:**

- `selectedJournalEntry != null`

**Chiamate:**

- [`SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4)
- `reader.ReadJournalSearchResult`
- [`ReadJournalSnapshot`](IT-Runtime-Helpers-F#helper-f57873b3e2886c31)
- [`FindJournalPatternId`](IT-Runtime-Helpers-F#helper-f79bf12bbaa43b6e)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void SelectJournalSearchResult(int result, string pattern, bool ignoreCase)

        {

            SelectJournalEntry(result <= 0 ? null : bridge is IApiJournalReader reader

                ? reader.ReadJournalSearchResult() : ReadJournalSnapshot(result - 1));

            if (selectedJournalEntry != null)

                foundedTextId = FindJournalPatternId(selectedJournalEntry.Text, pattern, false, ignoreCase);

        }
```


<a id="helper-31e45ff9f13dd58b"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendGumpSelect`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3448`.

`public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.SendGumpSelect`](IT-Runtime-Helpers-1#helper-1e8f154c5b817182) ([2](IT-Runtime-Helpers-7#helper-7f6262f238ee69ed) · [3](IT-Runtime-Helpers-8#helper-8489c61cbb8d66e4) · [4](IT-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4))
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)

            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),

                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-3d406969f53fec95"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetClassMask`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] args`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:71`.

`private int SetClassMask(InjectionValue[] args)`

**Risultato:** `int`.

**Condizioni:**

- `groups.Any(group => group.All(forbidden.Contains))`

**Chiamate:**

- [`ReadClassName`](IT-Runtime-Helpers-F#helper-f745a2499208f808)
- `required.Array.Any`
- `required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray`
- `required.Array.Select`
- [`ReadEquipmentGroup`](IT-Runtime-Helpers-E#helper-e006074de6c0411e)
- `groups.Any`
- `group.All`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int SetClassMask(InjectionValue[] args)
        {
            string name = ReadClassName(args[0]);
            InjectionValue required = args[1];
            HashSet<int>[] groups = required.Kind == InjectionValueKind.Array && required.Array.Any(v => v.Kind == InjectionValueKind.Array)
                ? required.Array.Select(v => ReadEquipmentGroup(v, false)).ToArray()
                : new[] { ReadEquipmentGroup(required, false) };
            HashSet<int> forbidden = args.Length == 3 ? ReadEquipmentGroup(args[2], true) : new HashSet<int>();
            if (groups.Any(group => group.All(forbidden.Contains)))
                throw new StatementFailedException("ClassMask: a required equipment group is entirely forbidden.");
            // Construct fully before replacing; invalid edits preserve the previous rule.
            var rule = new EquipmentClassRule(groups, forbidden);
            lock (classRulesSync) classRules[name] = rule;
            return 1;
        }
```


<a id="helper-3f3fc06f0774abbf"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEquip`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`, `equipSet`, `supportedLayers`, `successMessage`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5885`.

`private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)`

**Risultato:** `void`.

**Chiamate:** `equipSet.Set`, [`GetEquips`](IT-Runtime-Helpers-9#helper-9cc85319d5610697), [`SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97).

**Chiamate:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](IT-Runtime-Helpers-7#helper-7a1287893d4f497e): `equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetEquips`](IT-Runtime-Helpers-9#helper-9cc85319d5610697): `GetEquips(supportedLayers)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(successMessage)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void SetEquip(string name, RuntimeDictionary<EquipSet> equipSet, int[] supportedLayers,

            string successMessage)

        {

            equipSet.Set(name, new EquipSet(GetEquips(supportedLayers)));



            SystemMessage(successMessage);

        }
```

<a id="helper-3d8a5f52e74cacb2"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetReceivingContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4576`.

`public void SetReceivingContainer(int id)`

**Risultato:** `void`.

**Condizioni:**

- `id <= 0`

**Chiamate:**

- [`bridge.UnsetReceivingContainer`](IT-Runtime-Helpers-7#helper-77f7bed12f84aed1)
- [`bridge.SetReceivingContainer`](IT-Runtime-Helpers-D#helper-dea455047ce3c896)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id)

        {

            if (id <= 0)

                bridge.UnsetReceivingContainer();

            else

                bridge.SetReceivingContainer(id);

        }
```


<a id="helper-3de91eb0fe7f52a4"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue windowIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3517`.

`public int TradeCheck(InjectionValue windowIndex)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.TradeCheck`](IT-Runtime-Helpers-F#helper-fb1485e00b69450c)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```


<a id="helper-3e1aa8178a082c81"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue windowIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3514`.

`public string TradeContainer(InjectionValue windowIndex)`

**Risultato:** `string`.

**Chiamate:**

- [`NumberConversions.ToHex`](IT-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`bridge.TradeContainer`](IT-Runtime-Helpers-2#helper-278d1f2efa1df76b)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```


<a id="helper-3ebd18055033b48c"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseSkill`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string skillName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6005`.

`public int UseSkill(string skillName)`

**Risultato:** `int`.

**Chiamate:**

- [`UseSkillCore`](IT-Runtime-Helpers-F#helper-fdd3c128357cc5f2)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```


<a id="helper-313e2091bc968b14"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1135`.

**Risultato:** `bridge.GetDir(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-3bed05febef9b825"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4912`.

`values`

**Risultato:** `values`.

**Chiamate:** [`FindFilteredMobileSerial`](IT-Runtime-Helpers-1#helper-10f9deb95a1e9e5b), [`CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e), [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5)), [`bridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](IT-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](IT-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a id="helper-3b33ff494f4be826"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:379`.

`values`

**Risultato:** `values`.

**Chiamate:** [`FindMobile`](IT-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](IT-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](IT-Runtime-Helpers-8#helper-82c664293d06153a) · [4](IT-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](IT-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](IT-Runtime-Helpers-D#helper-d9141fe30e2b7e6a)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](IT-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<a id="helper-349450745b0ef0ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4855`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactFindNotoriety(values))`.

**Chiamate:** [`CompactFindNotoriety`](IT-Runtime-Helpers-F#helper-fd1bfe16034773e2).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](IT-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a id="helper-382e3a79cf31bede"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetColdResist]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1123`.

**Risultato:** `bridge.ColdResistance`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](IT-Runtime-Helpers-7#helper-7be00ad6a37ef491): [`bridge.ColdResistance`](IT-Runtime-Helpers-7#helper-7be00ad6a37ef491).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-32d7aea6182bd4ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetInt]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Risultato:** `bridge.Intelligence`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](IT-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](IT-Runtime-Helpers-0#helper-0a24187e0c144474).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-32bc987b795fa389"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.GetLocked(serial)`.

**Chiamate:** [`bridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-3745760ae2b1009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:966`.

`values`

**Risultato:** `values`.

**Risultato:** `CompactGetPathArray3D(values)`.

**Chiamate:** [`CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](IT-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a id="helper-3e83ff8d4824923d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1131`.

**Risultato:** `bridge.WorldNumber`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): [`bridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

<a id="helper-32330721e3724d05"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1149`.

**Risultato:** `bridge.GetName(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

<a id="helper-3f96de6c201325eb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1136`.

**Risultato:** `bridge.GetNotoriety(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

<a id="helper-301bc1ded0b9d173"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterClassMaskApi [SetClassMask]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:29`.

`args`

**Risultato:** `args`.

**Risultato:** `new InjectionValue(SetClassMask(args))`.

**Chiamate:** [`SetClassMask`](IT-Runtime-Helpers-3#helper-3d406969f53fec95).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SetClassMask`](IT-Runtime-Helpers-3#helper-3d406969f53fec95): `SetClassMask(args)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
args => new InjectionValue(SetClassMask(args))
```

<a id="helper-38bcdd043d862343"></a>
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

<a id="helper-3e35189ea9b694e5"></a>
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

<a id="helper-3af2b32770c25baa"></a>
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

<a id="helper-340ac0ae7b240ab4"></a>
## `InjectionScript.Runtime.NumberConversions.ToInt`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:19`.

`public static int ToInt(InjectionValue value)`

**Risultato:** `int`.

**Chiamate:**

- [`ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static int ToInt(InjectionValue value)
        {
            switch (value.Kind)
            {
                case InjectionValueKind.Integer:
                    return value.Integer;
                case InjectionValueKind.String:
                    return ToInt(value.String);
                case InjectionValueKind.Array:
                    return 0;
                case InjectionValueKind.Decimal:
                    // Keep truncation toward zero, but reject NaN, infinities
                    // and overflow before a typed assignment or API call can
                    // store/use a runtime-dependent, silently corrupted value.
                    return checked((int)value.Decimal);
                case InjectionValueKind.Unit:
                    return 0;
                default:
                    throw new InvalidCastException($"Cannot convert {value.Kind} to Integer.");
            }
        }
```


<a id="helper-3bc5dc974a3b1bd4"></a>
## `InjectionScript.Runtime.State.NamedTypes.ValidateName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:13`.

`public static string ValidateName(string name)`

**Risultato:** `string`.

**Condizioni:**

- `key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase)`

**Chiamate:**

- `(name ?? string.Empty).Trim`
- `key.Any`
- `key.Contains`
- [`NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `key.Equals`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static string ValidateName(string name)
        {
            string key = (name ?? string.Empty).Trim();
            if (key.Length == 0 || key.Any(char.IsControl) || key.Contains("|")
                || NumberConversions.TryStr2Int(key, out _) || key.Equals("any", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.AddType requires a nonempty name, not a number, 'any', or a | mask.");
            return key;
        }
```


<a id="helper-3cf9192f0044e883"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.Get`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:108`.

`public string Get(string name)`

**Risultato:** `string`.

**Chiamate:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- [`Snapshot`](IT-Runtime-Helpers-A#helper-a3b47afdacf8e42b)
- `values.TryGetValue`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string Get(string name)

        {

            ArgumentException.ThrowIfNullOrWhiteSpace(name);

            var values = Snapshot();

            return values.TryGetValue(name, out var value) ? value : "N/A";

        }
```
