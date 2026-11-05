[Українська](Runtime-Helpers-D) · [Русский](RU-Runtime-Helpers-D) · [English](EN-Runtime-Helpers-D) · [Deutsch](DE-Runtime-Helpers-D) · [Français](FR-Runtime-Helpers-D) · [Italiano](IT-Runtime-Helpers-D) · [Español](ES-Runtime-Helpers-D) · [繁體中文](ZH-TW-Runtime-Helpers-D) · [日本語](JA-Runtime-Helpers-D) · [한국어](KO-Runtime-Helpers-D)

# Fonctions auxiliaires D

Code interne de l’implémentation ; ce n’est pas un script autonome.

<a id="helper-dd3e92df29981fde"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Start`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name, params string[] arguments`

**Source:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:175`.

`public bool Start(string name, params string[] arguments)`

**Résultat:** `bool`.

**Conditions:**

- `!routines.TryGetValue(name, out routine!)`
- `active.Any(call => call.Name.Equals(name, StringComparison.OrdinalIgnoreCase))`
- `!IsDisposed`

**Appels:**

- `Verify`
- `(name ?? "").Trim`
- `routines.TryGetValue`
- `nameof`
- `active.Any`
- `call.Name.Equals`
- `active.Add`
- `arguments.Clone`
- `Task.Run`
- `BindWorker`
- `checkpoint`
- `routine.Handler(values).ConfigureAwait`
- `routine.Handler`
- `failures.Enqueue`
- `active.Remove`
- `invocation.Cancellation.Cancel`
- `invocation.Cancellation.Dispose`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:564`.

`public static void UnLoadProfile()`

**Résultat:** `void`.

**Appels:**

- `ClientFontManager.Invalidate`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `ushort g`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:276`.

`public static bool IsRock(ushort g)`

**Résultat:** `bool`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string text, ref byte font, ref bool unicode`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:462`.

`private static void NormalizeLocalDisplayFont(string text, ref byte font, ref bool unicode)`

**Résultat:** `void`.

**Conditions:**

- `fonts == null`

**Appels:**

- `ResolveLocalDisplayFont`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:724`.

`public static void RequestProfile(uint serial)`

**Résultat:** `void`.

**Appels:**

- `Socket.Send_ProfileRequest`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public static void RequestProfile(uint serial)
        {
            Socket.Send_ProfileRequest(serial);
        }
```


<a id="helper-d40a88a7d6ca9cc8"></a>
## `ClassicUO.Game.GameActions.SendAbility`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `World world, byte idx, bool primary`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:918`.

`private static void SendAbility(World world, byte idx, bool primary)`

**Résultat:** `void`.

**Conditions:**

- `(world.ClientLockedFeatures.Flags & LockedFeatureFlags.AOS) == 0`
- `primary`

**Appels:**

- `Socket.Send_StunRequest`
- `Socket.Send_DisarmRequest`
- `Socket.Send_UseCombatAbility`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `World world, uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/GameObjects/Item.cs:178`.

`public static Item Create(World world, uint serial)`

**Résultat:** `Item`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1296`.

`public void CancelWaitTarget()`

**Résultat:** `void`.

**Appels:**

- `Invoke`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```


<a id="helper-df67821e71bcc138"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2188`.

`public void ClearChatUserIgnore()`

**Résultat:** `void`.

**Appels:**

- `Invoke`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```


<a id="helper-d8671edf399a1709"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2554`.

`public void ClearMapFigures()`

**Résultat:** `void`.

**Appels:**

- `Invoke`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```


<a id="helper-d974c43074e2aa90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:932`.

`public int[] ClientTargetResponse()`

**Résultat:** `int[]`.

**Appels:**

- `_clientTargetResponse.ToArray`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```


<a id="helper-d1fd026ba4599c59"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2483`.

`public int FindQuantity()`

**Résultat:** `int`.

**Conditions:**

- `item != null && !item.IsDestroyed`

**Appels:**

- `Invoke`
- `_world.Items.Get`
- `_world.Mobiles.Get`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int clilocId, string[] parameters`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2690`.

`public string GetClilocById(int clilocId, string[] parameters)`

**Résultat:** `string`.

**Appels:**

- `Invoke`
- `.Translate`
- `string.Join`
- `Array.Empty<string>`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>

            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))

            ?? string.Empty);
```


<a id="helper-d4242322ce171f1b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetIntelligence`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:237`.

`public int GetIntelligence(int id)`

**Résultat:** `int`.

**Appels:**

- `Invoke`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetIntelligence(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Intelligence : 0);
```


<a id="helper-de73435894a0a88c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:681`.

`public string GetLastMenuCaption()`

**Résultat:** `string`.

**Appels:**

- `Invoke`
- `_world.ServerMenus.Snapshot().LastOrDefault`
- `_world.ServerMenus.Snapshot`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetLastMenuCaption() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.YokoCaption ?? string.Empty);
```


<a id="helper-d074ec26f30ffa73"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:235`.

`public int GetMaxHP(int id)`

**Résultat:** `int`.

**Appels:**

- `WithEntity`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```


<a id="helper-df514fc24611d9e9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2499`.

`public int[] GetMobiles()`

**Résultat:** `int[]`.

**Appels:**

- `Invoke`
- `_world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray`
- `_world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select`
- `_world.Mobiles.Values

            .Where`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values

            .Where(mobile => !mobile.IsDestroyed)

            .Select(mobile => (int)mobile.Serial).ToArray());
```


<a id="helper-db7518b811eda830"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int x, int y`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2577`.

`public int[][] GetMultiPartsAtPosition(int x, int y)`

**Résultat:** `int[][]`.

**Appels:**

- `Invoke`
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

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:318`.

`public int GetScriptsCount()`

**Résultat:** `int`.

**Appels:**

- `_manager.GetScriptsCount`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetScriptsCount() => _manager.GetScriptsCount();
```


<a id="helper-dd71c8c75041b3cd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int x, int y, int map`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3637`.

`public int[] GetStaticTiles(int x, int y, int map)`

**Résultat:** `int[]`.

**Conditions:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Static or Multi or Item`

**Appels:**

- `Invoke`
- `Error`
- `Array.Empty<int>`
- `_world.Map.GetTile`
- `result.Add`
- `result.ToArray`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:834`.

`public void GetStatus(int id)`

**Résultat:** `void`.

**Appels:**

- `Invoke`
- `GameActions.RequestMobileStatus`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id)

        {

            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));

        }
```


<a id="helper-dd27d1460f41acd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int group, int tileId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3852`.

`public int[] GetTileDataProperties(int group, int tileId)`

**Résultat:** `int[]`.

**Conditions:**

- `group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length`
- `group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length`

**Appels:**

- `Invoke`
- `Array.Empty<int>`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:244`.

`public string GetTitle(int id)`

**Résultat:** `string`.

**Appels:**

- `Invoke`
- `_world.Get`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string GetTitle(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Title ?? string.Empty);
```


<a id="helper-df164d5e0cb24e0a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Entity entity`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1831`.

`private static void HideLocally(Entity entity)`

**Résultat:** `void`.

**Conditions:**

- `!entity.IsLocallyHiddenByScript`
- `ReferenceEquals(SelectedObject.Object, entity)`
- `entity is Item item`

**Appels:**

- `ReferenceEquals`
- `UIManager.GetGump<PaperDollGump>`
- `.RequestUpdateContents`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static void HideLocally(Entity entity)

        {

            if (!entity.IsLocallyHiddenByScript)

                entity.WasDrawableBeforeScriptHide = entity.AllowedToDraw;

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2195`.

`public string JournalColor(int index)`

**Résultat:** `string`.

**Appels:**

- `GetJournalEntry`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```


<a id="helper-d1c5e4d2e9f5248f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int index`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2192`.

`public string JournalSerial(int index)`

**Résultat:** `string`.

**Appels:**

- `GetJournalEntry`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```


<a id="helper-dc85d6b7f60a5bbd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int layer`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2279`.

`public int ObjAtLayer(int layer)`

**Résultat:** `int`.

**Appels:**

- `Invoke`
- `.FindItemByLayer`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int ObjAtLayer(int layer) => Invoke(() =>

            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank

                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)

                : 0);
```


<a id="helper-ddf8ee58689cc375"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1583`.

`public void OpenDoor()`

**Résultat:** `void`.

**Appels:**

- `Invoke`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```


<a id="helper-da6b3ab7c1fdb4cf"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1613`.

`public void QuestRequest()`

**Résultat:** `void`.

**Appels:**

- `Invoke`
- `GameActions.RequestQuestMenu`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void QuestRequest() => Invoke(() => GameActions.RequestQuestMenu(_world));
```


<a id="helper-d8aa8bddee0bd98d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`

Une demande explicite du script ne nécessite pas Maj et ignore la préférence d'interface HoldShiftForContext. Lisez la réponse séparément avec GetContextMenu ; aucune entrée n'est sélectionnée. Les clics ordinaires de l'interface conservent leur vérification de Maj.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:728`.

`public void RequestContextMenu(int id)`

**Résultat:** `void`.

**Appels:**

- `Invoke`
- `GameActions.OpenPopupMenu`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void RequestContextMenu(int id) => Invoke(() => GameActions.OpenPopupMenu((uint)id, shift: true));
```


<a id="helper-d3d5c7d77981178f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveObjectInfoTarget`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:944`.

`public int RequestInteractiveObjectInfoTarget()`

**Résultat:** `int`.

**Conditions:**

- `!_interactiveCommands`
- `valid`

**Appels:**

- `Invoke`
- `_world.TargetManager.SetTargeting`
- `FormatObjectInfo`
- `OpenInteractiveInfoGump`
- `PrintInteractiveResult`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4080`.

`private void ResetFindResults()`

**Résultat:** `void`.

**Appels:**

- `_foundItems.Clear`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1880`.

`public void Resync()`

**Résultat:** `void`.

**Conditions:**

- `entity.IsDestroyed || !entity.IsLocallyHiddenByScript`
- `entity is Item item`

**Appels:**

- `Invoke`
- `_world.Items.Values.Cast<Entity>().Concat`
- `_world.Items.Values.Cast<Entity>`
- `UIManager.GetGump<PaperDollGump>`
- `.RequestUpdateContents`
- `UIManager.GetGump<ContainerGump>`
- `NetClient.Socket.Send_Resync`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Resync() => Invoke(() =>

        {

            foreach (Entity entity in _world.Items.Values.Cast<Entity>().Concat(_world.Mobiles.Values))

            {

                if (entity.IsDestroyed || !entity.IsLocallyHiddenByScript) continue;

                entity.IsLocallyHiddenByScript = false;

                entity.AllowedToDraw = entity.WasDrawableBeforeScriptHide;

                if (entity is Item item)

                {

                    UIManager.GetGump<PaperDollGump>(item.Container)?.RequestUpdateContents();

                    UIManager.GetGump<ContainerGump>(item.Container)?.RequestUpdateContents();

                }

            }

            NetClient.Socket.Send_Resync();

        });
```


<a id="helper-d44a4e220647ecf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectObject`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:753`.

`private GameObject SelectObject()`

**Résultat:** `GameObject`.

**Conditions:**

- `!Invoke(() => _world.TargetManager.IsCallbackTarget(callback))`

**Appels:**

- `selected.TrySetResult`
- `Invoke`
- `_world.TargetManager.SetTargeting`
- `selected.Task.Wait`
- `_world.TargetManager.IsCallbackTarget`
- `_cancellationToken.ThrowIfCancellationRequested`
- `selected.Task.GetAwaiter().GetResult`
- `selected.Task.GetAwaiter`
- `_manager.ReleaseObjectSelection`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int type, int color, int quantity`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3907`.

`public void SetAutoSellRule(int type, int color, int quantity)`

**Résultat:** `void`.

**Appels:**

- `Invoke`
- `SetAutoShopRule`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetAutoSellRule(int type, int color, int quantity) =>
            Invoke(() => SetAutoShopRule(GameplaySettings?.BackNewbieAutoSellRules, false, type, color, quantity, 0, string.Empty));
```


<a id="helper-dea455047ce3c896"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetReceivingContainer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1304`.

`public void SetReceivingContainer(int id)`

**Résultat:** `void`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SetReceivingContainer(int id) => State.ReceivingContainer = id;
```


<a id="helper-de012349ac43ec5f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSkill`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int skillId`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2292`.

`public int UseSkill(int skillId)`

**Résultat:** `int`.

**Conditions:**

- `skillId <= 0 || IsOnline() == 0`

**Appels:**

- `IsOnline`
- `Invoke`
- `GameActions.UseSkill`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int triggerId, int timeoutMs`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2976`.

`public int WaitGumpSelect(int triggerId, int timeoutMs)`

**Résultat:** `int`.

**Conditions:**

- `sent != 0`
- `DateTime.UtcNow >= timeout`

**Appels:**

- `Invoke`
- `ServerGumpsUnsafe().ToHashSet`
- `ServerGumpsUnsafe`
- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- `SendGumpButtonUnsafe`
- `ServerGumpsUnsafe().FirstOrDefault`
- `existing.Contains`
- `Wait`
- `Error`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `uint serial`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/UIManager.cs:307`.

`public static Gump GetGump(uint serial)`

**Résultat:** `Gump`.

**Conditions:**

- `!c.IsDisposed && c.LocalSerial == serial`

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `bool paused`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:891`.

`private void ApplyDisconnectPauseState(bool paused)`

**Résultat:** `void`.

**Conditions:**

- `Interlocked.Exchange(ref _appliedDisconnectPause, desired) == desired`
- `changedRunningState`

**Appels:**

- `Interlocked.Exchange`
- `script.SetDisconnectPause`
- `MarkRuntimeStateChanged`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void ApplyDisconnectPauseState(bool paused)
        {
            bool disconnected = _disconnectTransitionPending || !_world.InGame;
            bool changedRunningState = false;
            foreach (YokoRunningScript script in _running.Values)
            {
                bool desired = script.ExecutionState?.PauseScriptsOnDisconnect == true && disconnected;
                bool before = script.DisconnectPaused;
                script.SetDisconnectPause(desired);
                changedRunningState |= before != script.DisconnectPaused;
            }
            if (changedRunningState) MarkRuntimeStateChanged();
        }
```


<a id="helper-d514cf7bacd1662e"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.CancelNextServerTarget`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `CancellationToken owner`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3311`.

`internal void CancelNextServerTarget(CancellationToken owner)`

**Résultat:** `void`.

**Conditions:**

- `HasServerTargetCursor()`

**Appels:**

- `owner.ThrowIfCancellationRequested`
- `_pendingTargets.TryDequeue`
- `HasServerTargetCursor`
- `_world.TargetManager.CancelTarget`
- `_pendingTargets.Enqueue`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string key`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3873`.

`internal YokoProcedureInfo FindProcedure(string key)`

**Résultat:** `YokoProcedureInfo`.

**Conditions:**

- `string.IsNullOrWhiteSpace(key)`
- `lookup.StartsWith("exec ", StringComparison.OrdinalIgnoreCase)`
- `lookup.EndsWith("()", StringComparison.Ordinal)`
- `subIndex >= 0`

**Appels:**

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

Le fichier source contient le code complet ; les extraits exacts suivent.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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
                if (_proceduresByKey.TryGetValue(lookup, out YokoProcedureInfo indexed))
                    return indexed;

                YokoProcedureInfo exact = _procedures.FirstOrDefault(p => p.Key.Equals(lookup, StringComparison.OrdinalIgnoreCase));
                if (exact != null)
                {
                    return exact;
                }

                YokoProcedureInfo[] byName = _procedures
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
## `ClassicUO.Game.Managers.YokoInjectionManager.MatchesProcedureSelector`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string selector, string key, string name = null`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:93`.

`private static bool MatchesProcedureSelector(string selector, string key, string name = null)`

**Résultat:** `bool`.

**Conditions:**

- `string.Equals(selector, key, StringComparison.OrdinalIgnoreCase)

                || string.Equals(selector, name, StringComparison.OrdinalIgnoreCase)`
- `string.IsNullOrEmpty(key) || selector.Contains("::", StringComparison.Ordinal)`
- `split < 0`
- `occurrence > 0`

**Appels:**

- `string.Equals`
- `string.IsNullOrEmpty`
- `selector.Contains`
- `key.LastIndexOf`
- `key.Substring`
- `declaredName.LastIndexOf`
- `declaredName.Substring`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:767`.

`internal void PrepareForReconnect()`

**Résultat:** `void`.

**Appels:**

- `ApplyDisconnectPauseState`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int milliseconds`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:55`.

`public void Wait(int milliseconds)`

**Résultat:** `void`.

**Conditions:**

- `milliseconds<0`
- `timerWait!=null`
- `bridge!=null`

**Appels:**

- `nameof`
- `.Invoke`
- `timerWait`
- `bridge.Wait`
- `Thread.Sleep`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4042`.

`public void Attack(string id)`

**Résultat:** `void`.

**Appels:**

- `Attack`
- `GetObject`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```


<a id="helper-ddfeb819996655c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CaptureLegacyEventSnapshot`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `LegacyEventSubscription subscription`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6188`.

`private void CaptureLegacyEventSnapshot(LegacyEventSubscription subscription)`

**Résultat:** `void`.

**Conditions:**

- `serial != 0 && serial != bridge.Self`

**Appels:**

- `bridge.GetHP`
- `bridge.Dead`
- `subscription.KnownMobiles.Clear`
- `bridge.GetMobiles`
- `Array.Empty<int>`
- `subscription.KnownMobiles.Add`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int enabled`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3903`.

`public void CircleTrans(int enabled)`

**Résultat:** `void`.

**Appels:**

- `bridge.CircleTrans`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```


<a id="helper-da4d05de92803668"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindList::AddEntry`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `typeValue`, `colorValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3411`.

`void AddEntry(InjectionValue typeValue, InjectionValue colorValue)`

**Résultat:** `void`.

**Appels:** `types.Add`, `ResolveType`, `colors.Add`, `NumberConversions.ToInt`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(colorValue)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
void AddEntry(InjectionValue typeValue, InjectionValue colorValue)

            {

                types.Add(ResolveType(typeValue));

                colors.Add(NumberConversions.ToInt(colorValue));

            }
```

<a id="helper-d2dcfa8f8037ede2"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactFindType`

Vérifie les conditions ci-dessous et renvoie le résultat indiqué.

**Paramètres:** `typeValue`, `colorValue`, `containerValue`, `distanceValue`, `notorietyValue`, `nearestValue`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4739`.

`private InjectionValue CompactFindType(InjectionValue typeValue, InjectionValue colorValue,

            InjectionValue containerValue, InjectionValue distanceValue, InjectionValue notorietyValue,

            InjectionValue nearestValue)`

**Résultat:** `InjectionValue`.

**Résultat:** `serial == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(serial))`; `fallback == 0 ? new InjectionValue(string.Empty) : new InjectionValue(NumberConversions.ToHex(fallback))`.

**Appels:** `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`, `ResolveCompactDistance`, `ToBoolean`, `ParseIntMask`, `FindFilteredMobileSerial`, `bridge.GetFindVertical`.

**Conditions:** `container <= 1 || hasNotorietyFilter`; `serial != 0 || hasNotorietyFilter`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](FR-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(typeValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](FR-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(colorValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](FR-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoconvertcontainer): `ConvertContainer(containerValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoresolvecompactdistance): `ResolveCompactDistance(distanceValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](FR-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotoboolean): `ToBoolean(nearestValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.ParseIntMask`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoparseintmask): `ParseIntMask(notorietyValue)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](FR-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuofindfilteredmobileserial): `FindFilteredMobileSerial(type, notorietyValue, distance, nearest, bridge.GetFindVertical(), color, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](FR-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#injectionscriptruntimenumberconversionstohex): `NumberConversions.ToHex(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](FR-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgefindtype): `bridge.FindType(type, color, container, distance, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](FR-Runtime-Helpers-C#injectionscriptruntimenumberconversionstohex): `NumberConversions.ToHex(fallback)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `HashSet<int> worn`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:20`.

`internal bool Matches(HashSet<int> worn)`

**Résultat:** `bool`.

**Appels:**

- `Forbidden.Overlaps`
- `Required.All`
- `group.Overlaps`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal bool Matches(HashSet<int> worn)
                => worn.Count > 0 && !Forbidden.Overlaps(worn) && Required.All(group => group.Overlaps(worn));
```


<a id="helper-dead15661a0b61b8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1662`.

**Résultat:** `CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False`; `InjectionValue.True`; `InjectionValue.False`.

**Conditions:** `arguments[0].Kind == InjectionValueKind.String`; `castAccepted != 0`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](FR-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocastattarget): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](FR-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuowaittargetobject): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](FR-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecast): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](FR-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotimer): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](FR-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgecanceltarget): `bridge.CancelTarget()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1644`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](FR-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgerequestclienttarget): `bridge.RequestClientTarget(true)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<a id="helper-df1c1690ada1d527"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1547`.

**Résultat:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetDropDelay())`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](FR-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgesetdropdelay): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](FR-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgegetdropdelay): `bridge.GetDropDelay()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a id="helper-defb9d7b84fbdaf5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1637`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](FR-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeequiplastweapon): `bridge.EquipLastWeapon()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<a id="helper-de65dd14de7e6575"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1261`.

**Résultat:** `new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)))`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoequip): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](FR-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeequip): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-d349da02eec52ab6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1575`.

**Résultat:** `new InjectionValue(bridge.GetDir(Arg(0)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](FR-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetdir): `bridge.GetDir(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getdirection": return new InjectionValue(bridge.GetDir(Arg(0)));
```

<a id="helper-d43a5d5e58f4574b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1592`.

**Résultat:** `StringArray(bridge.GetLastMenuItems())`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](FR-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GetLastMenuItems())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuItems`](FR-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetlastmenuitems): `bridge.GetLastMenuItems()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
```

<a id="helper-d1ff5c2d53324701"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1342`.

**Résultat:** `new InjectionValue(state.RunUnmountTimer)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getrununmounttimer": return new InjectionValue(state.RunUnmountTimer);
```

<a id="helper-dd8d0b18b0a64089"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1459`.

**Résultat:** `new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)))`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](FR-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetsurfacez): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<a id="helper-d9c13e4475dd62d7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2036`.

**Résultat:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](FR-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgejournalentrycount): `bridge.JournalEntryCount()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "highjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : bridge.JournalEntryCount() - 1);
```

<a id="helper-d046fb270cdbc90f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1375`.

**Résultat:** `new InjectionValue(bridge.Mana)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](FR-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemana): `bridge.Mana`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<a id="helper-d6f4fb62dbe5bb03"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1588`.

**Résultat:** `new InjectionValue(bridge.MenuPresent())`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](FR-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgemenupresent): `bridge.MenuPresent()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<a id="helper-d00762d3636a1d0e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1584`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](FR-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgesetstatlockstate): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-dda0275558da7740"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1527`.

**Résultat:** `InjectionValue.Unit`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](FR-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgestopscript): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-d6e629239f63f115"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1311`.

**Résultat:** `new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<a id="helper-d6dec8cab8ecb4b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** `index`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2825`.

`string Text(int index)`

**Résultat:** `string`.

**Résultat:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**Appels:** `arguments[index].ToString`.

**Appels:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](FR-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `arguments[index].ToString()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-dd4b65ede3d144f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2946`.

**Conditions:** `arguments.Length > 1`; `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](FR-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](FR-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(Text(0), bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](FR-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetlastobject): `bridge.GetLastObject()`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a id="helper-d3563e5a8bb96ad2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2954`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](FR-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](FR-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetweatherfilter): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a id="helper-d3a33f11dfa9fd9d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Cette branche traite uniquement le nom de commande indiqué.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2950`.

**Conditions:** `arguments.Length > 0`.

**Appels:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](FR-Runtime-Helpers-C#injectionscriptruntimestateruntimedictionaryremove): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](FR-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<a id="helper-d9141fe30e2b7e6a"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue stateFilter`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3775`.

`public int FindMobile(InjectionValue stateFilter)`

**Résultat:** `int`.

**Appels:**

- `FindMobile`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-d377d3de4a07781d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListSize`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3413`.

`public int GListSize()`

**Résultat:** `int`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```


<a id="helper-d7cf481b45ce31a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetPing`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue timeout`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3863`.

`public int GetPing(InjectionValue timeout)`

**Résultat:** `int`.

**Appels:**

- `bridge.GetPing`
- `Math.Max`
- `NumberConversions.ToInt`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```


<a id="helper-db36dc7962fed657"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetQuantity`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3855`.

`public int GetQuantity(int id)`

**Résultat:** `int`.

**Appels:**

- `bridge.GetQuantity`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```


<a id="helper-d2824ca78fc824ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3679`.

`public int GetX(int id)`

**Résultat:** `int`.

**Appels:**

- `bridge.GetX`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```


<a id="helper-d270ddca2ddf12db"></a>
## `InjectionScript.Runtime.InjectionApiUO.GumpExists`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3358`.

`public int GumpExists(InjectionValue id)`

**Résultat:** `int`.

**Appels:**

- `bridge.GumpExists`
- `NumberConversions.ToInt`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```


<a id="helper-dbe2274817a55478"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournalBetweenTimes`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string pattern, int startTime, int endTime, int limit`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5500`.

`public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)`

**Résultat:** `int`.

**Appels:**

- `InJournalBetweenTimesCore`
- `Math.Max`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)

            => InJournalBetweenTimesCore(pattern, startTime, endTime,

                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```


<a id="helper-dc5c2005cb4a8ac5"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `double timestamp`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5633`.

`private int JournalEntryTime(double timestamp)`

**Résultat:** `int`.

**Conditions:**

- `timestamp <= 0d`
- `milliseconds <= 0d`

**Appels:**

- `DateTime.FromOADate`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string kind, int id, string value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3177`.

`private void QueueGumpControl(string kind, int id, string value)`

**Résultat:** `void`.

**Conditions:**

- `bridge is IApiGumpAutomation automation`

**Appels:**

- `automation.QueueGumpControl`
- `bridge.SetGumpValue`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void QueueGumpControl(string kind, int id, string value)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);

            else bridge.SetGumpValue(-1, kind, id, value);

        }
```


<a id="helper-dd3b909aab902f33"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`

Ces fonctions enregistrent l’API. Elles ne sont pas exécutées à nouveau pour chaque appel de commande.

**Paramètres:** `serial`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1017`.

`int IsDeadState(int serial)`

**Résultat:** `int`.

**Résultat:** `0`; `serial == bridge.Self ? bridge.Dead() : bridge.IsDead(serial)`.

**Appels:** `bridge.Dead`, `bridge.IsDead`.

**Conditions:** `serial <= 0`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](FR-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgedead): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](FR-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisdead): `bridge.IsDead(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6088`.

`public void SaveConfig()`

**Résultat:** `void`.

**Appels:**

- `bridge.SaveConfig`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```


<a id="helper-dc807891033dd955"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6038`.

`public int Snap()`

**Résultat:** `int`.

**Appels:**

- `bridge.Snap`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```


<a id="helper-df92ca5d6a13eed2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Snap`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6039`.

`public int Snap(string name)`

**Résultat:** `int`.

**Appels:**

- `bridge.Snap`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```


<a id="helper-da043bae27ec249f"></a>
## `InjectionScript.Runtime.InjectionApiUO.StringArray`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `IEnumerable<string> values`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2567`.

`private static InjectionValue StringArray(IEnumerable<string> values)`

**Résultat:** `InjectionValue`.

**Appels:**

- `(values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray`
- `(values ?? Array.Empty<string>()).Select`
- `Array.Empty<string>`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue StringArray(IEnumerable<string> values)

            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-da88028ce0608a94"></a>
## `InjectionScript.Runtime.InjectionApiUO.Timer`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6044`.

`public int Timer()`

**Résultat:** `int`.

**Appels:**

- `Math.Max`
- `Math.Min`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```


<a id="helper-d641fd02d4c58eac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToBoolean`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue value`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5223`.

`private static bool ToBoolean(InjectionValue value)`

**Résultat:** `bool`.

**Conditions:**

- `value.Kind == InjectionValueKind.String`
- `bool.TryParse(text, out bool flag)`

**Appels:**

- `(value.String ?? string.Empty).Trim`
- `bool.TryParse`
- `NumberConversions.ToInt`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name, out int id`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3971`.

`public bool TryGetObject(string name, out int id)`

**Résultat:** `bool`.

**Conditions:**

- `name.Equals("finditem", StringComparison.OrdinalIgnoreCase) && bridge.FindItem != 0`
- `name.Equals("self", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("lastcorpse", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("lasttarget", StringComparison.OrdinalIgnoreCase)`

**Appels:**

- `name.Equals`
- `bridge.GetLastObject`
- `bridge.GetLastContainer`
- `objects.TryGet`
- `NumberConversions.TryStr2Int`

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValue mask, out EquipmentClassRule[] rules`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs:98`.

`private bool TryResolveClassRules(InjectionValue mask, out EquipmentClassRule[] rules)`

**Résultat:** `bool`.

**Conditions:**

- `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any
                || mask.Kind == InjectionValueKind.Integer && mask.Integer == -1`
- `mask.Kind == InjectionValueKind.String`
- `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)
                    || raw.Equals("all", StringComparison.OrdinalIgnoreCase)`
- `mask.Kind != InjectionValueKind.Array || mask.Array.Length == 0`

**Appels:**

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

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `int type`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4092`.

`public int UseType(int type)`

**Résultat:** `int`.

**Appels:**

- `UseType`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```


<a id="helper-df4f6aff12c81042"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitGump`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string triggerId`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3159`.

`public void WaitGump(string triggerId)`

**Résultat:** `void`.

**Conditions:**

- `text.Contains('|') || text.Contains(',')`

**Appels:**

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

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4299`.

`public void WaitTargetSelf()`

**Résultat:** `void`.

**Appels:**

- `WaitTargetObject`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetSelf() => WaitTargetObject("self");
```


<a id="helper-de42215e00170610"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1048`.

**Résultat:** `bridge.Followers`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](FR-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgefollowers): `bridge.Followers`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

<a id="helper-d5cdfc18df78e077"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1062`.

`serial`

**Résultat:** `serial`.

**Résultat:** `bridge.Poisoned(serial)`.

**Appels:** `bridge.Poisoned`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](FR-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgepoisoned): `bridge.Poisoned(serial)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-dccedb2ab265720d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`

L’appel exécute le delegate du gestionnaire enregistré. La méthode d’enregistrement crée ce delegate lors de la construction de l’API.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:841`.

`values`

**Résultat:** `values`.

**Résultat:** `new InjectionValue(CompactNewMoveXY(values))`.

**Appels:** `CompactNewMoveXY`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](FR-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactnewmovexy): `CompactNewMoveXY(values)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a id="helper-d35b2334249500dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d11307f8bb1ac9c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d7ecc654c635a9e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d27c0376e06b53de"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-ded22418210aa33d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d63df6285de649f8"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Résultat:** `value`.

**Résultat:** `getter(GetObject(value))`.

**Appels:** `getter`, `GetObject`.

**Appels:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](FR-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-d7ddb55b1954e5a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Renvoie la valeur de l’expression ci-dessous.

**Paramètres:** Aucun paramètre.

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Résultat:** `getter(bridge.Self)`.

**Appels:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](FR-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-d102ef4abc7e6e44"></a>
## `InjectionScript.Runtime.InjectionRuntime.Checkpoint`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `Aucun paramètre.`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs:45`.

`private void Checkpoint()`

**Résultat:** `void`.

**Appels:**

- `.Invoke`
- `.ThrowIfCancellationRequested`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
private void Checkpoint(){cancellation?.Invoke()?.ThrowIfCancellationRequested();checkpoint?.Invoke();cancellation?.Invoke()?.ThrowIfCancellationRequested();}
```


<a id="helper-d49ac42dff61a3a7"></a>
## `InjectionScript.Runtime.InjectionValue.ConvertTo`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `InjectionValueKind targetKind`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:93`.

`internal object ConvertTo(InjectionValueKind targetKind)`

**Résultat:** `object`.

**Appels:**

—

Code interne de l’implémentation ; ce n’est pas un script autonome.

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

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name,int argumentCount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:21`.

`public bool NativeSubrutineExists(string name,int argumentCount)`

**Résultat:** `bool`.

**Appels:**

- `nativeSubrutines.Exists`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public bool NativeSubrutineExists(string name,int argumentCount) => nativeSubrutines.Exists(name,argumentCount);
```


<a id="helper-d414b24f94857f42"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Exists`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name, int argumentCount`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:69`.

`internal bool Exists(string name, int argumentCount)`

**Résultat:** `bool`.

**Appels:**

- `byName.TryGetValue`
- `arities.ContainsKey`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
internal bool Exists(string name, int argumentCount)
            => byName.TryGetValue(name, out var arities) && arities.ContainsKey(argumentCount);
```


<a id="helper-dab7f422de5f5bc2"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.FilterFor`

Exécute les appels et les modifications d’état indiqués.

**Paramètres:** `string name`

**Source:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:26`.

`public IgnoreTypeFilter FilterFor(string name)`

**Résultat:** `IgnoreTypeFilter`.

**Appels:**

- `string.IsNullOrWhiteSpace`
- `lists.TryGetValue`
- `name.Trim`

Code interne de l’implémentation ; ce n’est pas un script autonome.

```csharp INTERNALIMPLEMENTATION
public IgnoreTypeFilter FilterFor(string name)
        {
            lock (sync)
                return !string.IsNullOrWhiteSpace(name) && lists.TryGetValue(name.Trim(), out var filter) ? filter : IgnoreTypeFilter.Empty;
        }
```
