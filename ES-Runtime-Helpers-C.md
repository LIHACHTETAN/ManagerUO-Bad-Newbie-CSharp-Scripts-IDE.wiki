[uk](Runtime-Helpers-C) · [ru](RU-Runtime-Helpers-C) · [en](EN-Runtime-Helpers-C) · [de](DE-Runtime-Helpers-C) · [fr](FR-Runtime-Helpers-C) · [it](IT-Runtime-Helpers-C) · [es](ES-Runtime-Helpers-C) · [zh-tw](ZH-TW-Runtime-Helpers-C) · [ja](JA-Runtime-Helpers-C) · [ko](KO-Runtime-Helpers-C)

# Funciones auxiliares C

Código interno de implementación; no es un script independiente.

<a id="helper-caa7d4eeab0ee40d"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:416`.

**Resultado:** `true`.

**Condiciones:** `Exists(called)`; `events is ICSharpScriptHost host && host.HasCSharpScript(called)`.

**Llamadas:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](ES-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(called)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "CallSub":
                string called = Convert.ToString(arguments[0]) ?? "";
                if (Exists(called)) Start(called);
                else if (events is ICSharpScriptHost host && host.HasCSharpScript(called)) host.ExecuteCSharpScript("exec \"" + called + "\"");
                else throw new ArgumentException($"Register the C# routine or load a C# script entry named '{called}' before calling it.");
                return true;
```

<a id="helper-c7627ac0afdaf07e"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Flag`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `value`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:342`.

`private static bool Flag(object? value)`

**Resultado:** `bool`.

**Resultado:** `NumberConversions.ToInt(CSharpScriptGlobals.ToNative(value)) != 0`.

**Llamadas:** `NumberConversions.ToInt`, `CSharpScriptGlobals.ToNative`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(CSharpScriptGlobals.ToNative(value))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(CSharpScriptGlobals.ToNative(value))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.CSharp.CSharpScriptGlobals.ToNative`](ES-Runtime-Helpers-A#helper-a32c929c0739fc21): `CSharpScriptGlobals.ToNative(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static bool Flag(object? value) => NumberConversions.ToInt(CSharpScriptGlobals.ToNative(value)) != 0;
```

<a id="helper-c49046fb0849f0a1"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.Checkpoint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:82`.

`public void Checkpoint()`

**Resultado:** `void`.

**Llamadas:** `Verify`, `Callbacks.Process`.

**Llamadas:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.Verify`](ES-Runtime-Helpers-E#helper-e55b7fda02573619): `Verify()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Checkpoint()
    {
        Verify();
        Callbacks.Process();
    }
```

<a id="helper-cd6399ec010df0cb"></a>
## `ClassicUO.Game.GameActions.CastSpell`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:797`.

`public static void CastSpell(int index)`

**Resultado:** `void`.

**Llamadas:** `.BeginLocalCast`, `Socket.Send_CastSpell`.

**Condiciones:** `index >= 0`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void CastSpell(int index)
        {
            if (index >= 0)
            {
                LastSpellIndex = index;
                Client.UO.World?.BadNewbieCastBars?.BeginLocalCast(index);
                Socket.Send_CastSpell(index);
            }
        }
```

<a id="helper-ce847b2c49c17f73"></a>
## `ClassicUO.Game.GameActions.RequestWarMode`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `player`, `war`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:30`.

`public static void RequestWarMode(PlayerMobile player, bool war)`

**Resultado:** `void`.

**Llamadas:** `audio.PlayMusic`, `RandomHelper.GetValue`, `audio.StopWarMusic`, `Socket.Send_ChangeWarMode`.

**Condiciones:** `!player.IsDead && Client.Game?.Audio is { } audio`; `war && ProfileManager.CurrentProfile != null && ProfileManager.CurrentProfile.EnableMusic`; `!war`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static void RequestWarMode(PlayerMobile player, bool war)
        {
            if (!player.IsDead && Client.Game?.Audio is { } audio)
            {
                if (war && ProfileManager.CurrentProfile != null && ProfileManager.CurrentProfile.EnableMusic)
                {
                    audio.PlayMusic((RandomHelper.GetValue(0, 3) % 3) + 38, true);
                }
                else if (!war)
                {
                    audio.StopWarMusic();
                }
            }

            Socket.Send_ChangeWarMode(war);
        }
```

<a id="helper-c78f30c3286e9d1f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddUserStatic`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `graphic`, `x`, `y`, `z`, `hue`, `map`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3563`.

`public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.YokoInjectionManager.AddUserStatic`](ES-Runtime-Helpers-4#helper-4c86e11fb38a9bef): `_manager.AddUserStatic(id, graphic, x, y, z, hue, map)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>

            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

<a id="helper-cc35463a1ff678fd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `color`, `msg`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1844`.

`public void CharPrint(int id, int color, string msg)`

**Resultado:** `void`.

**Llamadas:** `CharPrintEx`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](ES-Runtime-Helpers-B#helper-bbd923faacaec229): `CharPrintEx(id, color, 3, msg)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => CharPrintEx(id, color, 3, msg);
```

<a id="helper-c0511d537dcbec22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `timeoutMs`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:335`.

`public int CheckLag(int timeoutMs)`

**Resultado:** `int`.

**Resultado:** `TryProbeServerPing(timeoutMs, out _) ? 1 : 0`.

**Llamadas:** `TryProbeServerPing`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryProbeServerPing`](ES-Runtime-Helpers-7#helper-77d599ee68442880): `TryProbeServerPing(timeoutMs, out _)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(int timeoutMs)

            => TryProbeServerPing(timeoutMs, out _) ? 1 : 0;
```

<a id="helper-c1920a4db418e1d5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3582`.

`public void ClearAutoShopRules()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Profile profile = ProfileManager.CurrentProfile; if (profile == null) return; profile.BackNewbieAutoBuyRules.Clear(); profile.BackNewbieAutoSellRules.Clear(); profile.BackNewbieAutoBuyEnabled = false; profile.BackNewbieAutoSellEnabled = false; UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false); UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false); ProfileManager.SaveCurrentProfile(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Profile profile = ProfileManager.CurrentProfile; if (profile == null) return; profile.BackNewbieAutoBuyRules.Clear(); profile.BackNewbieAutoSellRules.Clear(); profile.BackNewbieAutoBuyEnabled = false; profile.BackNewbieAutoSellEnabled = false; UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false); UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false); ProfileManager.SaveCurrentProfile(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Configuration.ProfileManager.SaveCurrentProfile`](ES-Runtime-Helpers-9#helper-9be8ea55ee371758): `ProfileManager.SaveCurrentProfile()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ClearAutoShopRules() => Invoke(() =>

        {

            Profile profile = ProfileManager.CurrentProfile;

            if (profile == null) return;

            profile.BackNewbieAutoBuyRules.Clear();

            profile.BackNewbieAutoSellRules.Clear();

            profile.BackNewbieAutoBuyEnabled = false;

            profile.BackNewbieAutoSellEnabled = false;

            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);

            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);

            ProfileManager.SaveCurrentProfile();

        });
```

<a id="helper-c79de219abf1a936"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Click`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:771`.

`public void Click(int id)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.SingleClick(_world, (uint)id))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.SingleClick(_world, (uint)id))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.GameActions.SingleClick`](ES-Runtime-Helpers-A#helper-a2baa8413e188c1e): `GameActions.SingleClick(_world, (uint)id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

<a id="helper-c9210c4308db32c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:554`.

`public int Dead()`

**Resultado:** `int`.

**Resultado:** `Invoke(() => _world.Player?.IsDead == true ? 1 : 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Player?.IsDead == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Player?.IsDead == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

<a id="helper-c21f36c9e1bc73f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `targetContainerId`, `x`, `y`, `z`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1215`.

`public int DropDraggedItem(int targetContainerId, int x, int y, int z)`

**Resultado:** `int`.

**Resultado:** `0`; `dropped ? 1 : 0`.

**Llamadas:** `Error`, `Invoke`, `Wait`.

**Condiciones:** `item == 0`; `dropped`; `dropped && State.GrabDelay > 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.DropItem: DragItem must successfully pick up an item first.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { var hold = Client.UO?.World?.ItemHold; if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition || targetContainerId == item || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null)) return false; GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId)); return hold.Dropped; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { var hold = Client.UO?.World?.ItemHold; if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition || targetContainerId == item || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null)) return false; GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId)); return hold.Dropped; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)targetContainerId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(State.GrabDelay)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int DropDraggedItem(int targetContainerId, int x, int y, int z)

        {

            int item = _draggedItem;

            if (item == 0)

            {

                Error("UO.DropItem: DragItem must successfully pick up an item first.");

                return 0;

            }

            bool dropped = Invoke(() =>

            {

                var hold = Client.UO?.World?.ItemHold;

                if (hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition

                    || targetContainerId == item

                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null))

                    return false;

                GameActions.DropItem((uint)item, x, y, z, (uint)Math.Max(0, targetContainerId));

                return hold.Dropped;

            });

            if (dropped) _draggedItem = 0;

            if (dropped && State.GrabDelay > 0)

                Wait(State.GrabDelay);

            return dropped ? 1 : 0;

        }
```

<a id="helper-cbde2da085cee5c8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `types`, `colors`, `containerId`, `range`, `notorieties`, `nearest`, `maxZ`, `includeIgnored`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2553`.

`public int FindList(int[] types, int[] colors, int containerId, int range, int[] notorieties,

            bool nearest, int maxZ, bool includeIgnored)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int[] requestedTypes = types ?? Array.Empty<int>(); int[] requestedColors = colors ?? Array.Empty<int>(); // The runtime uses this sentinel for an invalid-only mask. // Removing all negatives below would otherwise turn it into a wildcard. if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0) return 0; int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length); if (pairCount == 0) return 0; int effectiveRange = ResolveFindRange(range); int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ); var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0)); var candidates = new List<(Entity Entity, int Priority, int Distance)>(); PlayerMobile player = _world.Player; bool IsIgnored(Entity entity) => !includeIgnored && entity != null && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue)); bool MatchesPair(Entity entity, out int priority) { priority = int.MaxValue; if (entity == null || entity.IsDestroyed || IsIgnored(entity)) return false; for (int index = 0; index < pairCount; index++) { int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1; int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1; bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType; bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor; if (typeOk && colorOk) { priority = index; return true; } } return false; } bool MatchesZ(Entity entity) { if (player == null || effectiveMaxZ < 0) return true; Entity zEntity = entity; if (entity is Item && containerId > 1) zEntity = _world.Get(unchecked((uint)containerId)) ?? entity; return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ; } foreach (Item item in _world.Items.Values) { // Notoriety is a Mobile-only property: a notoriety-filtered list // must never silently return an Item. if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority) // MatchesZ below applies the explicit maxZ override. Do not // pre-filter ground items using the runtime's default Z. || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false) || !MatchesZ(item)) continue; candidates.Add((item, priority, item.Distance)); } if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority) || mobile.Distance > effectiveRange || !MatchesZ(mobile) || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag)) continue; candidates.Add((mobile, priority, mobile.Distance)); } } IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority) .ThenBy(candidate => candidate.Entity.Serial) : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial); foreach (var (entity, _, _) in ordered) { if (entity is Item item) RegisterFound(item); else if (entity is Mobile mobile) RegisterFound(mobile); } return _findItem; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int[] requestedTypes = types ?? Array.Empty<int>(); int[] requestedColors = colors ?? Array.Empty<int>(); // The runtime uses this sentinel for an invalid-only mask. // Removing all negatives below would otherwise turn it into a wildcard. if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0) return 0; int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length); if (pairCount == 0) return 0; int effectiveRange = ResolveFindRange(range); int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ); var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0)); var candidates = new List<(Entity Entity, int Priority, int Distance)>(); PlayerMobile player = _world.Player; bool IsIgnored(Entity entity) => !includeIgnored && entity != null && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue)); bool MatchesPair(Entity entity, out int priority) { priority = int.MaxValue; if (entity == null || entity.IsDestroyed || IsIgnored(entity)) return false; for (int index = 0; index < pairCount; index++) { int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1; int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1; bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType; bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor; if (typeOk && colorOk) { priority = index; return true; } } return false; } bool MatchesZ(Entity entity) { if (player == null || effectiveMaxZ < 0) return true; Entity zEntity = entity; if (entity is Item && containerId > 1) zEntity = _world.Get(unchecked((uint)containerId)) ?? entity; return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ; } foreach (Item item in _world.Items.Values) { // Notoriety is a Mobile-only property: a notoriety-filtered list // must never silently return an Item. if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority) // MatchesZ below applies the explicit maxZ override. Do not // pre-filter ground items using the runtime's default Z. || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false) || !MatchesZ(item)) continue; candidates.Add((item, priority, item.Distance)); } if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority) || mobile.Distance > effectiveRange || !MatchesZ(mobile) || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag)) continue; candidates.Add((mobile, priority, mobile.Distance)); } } IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority) .ThenBy(candidate => candidate.Entity.Serial) : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial); foreach (var (entity, _, _) in ordered) { if (entity is Item item) RegisterFound(item); else if (entity is Mobile mobile) RegisterFound(mobile); } return _findItem; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](ES-Runtime-Helpers-D#helper-de55ff118ec40d75): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`](ES-Runtime-Helpers-A#helper-aa4f8d1550616c58): `ResolveFindRange(range)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::IsIgnored`](ES-Runtime-Helpers-C#helper-c1b48f77d1413e6a): `IsIgnored(entity)`.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)containerId))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`](ES-Runtime-Helpers-5#helper-582252bb23cf93a0): `MatchesPair(item, out int priority)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindContainer`](ES-Runtime-Helpers-F#helper-f7bc54d369cf0f6d): `MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`](ES-Runtime-Helpers-2#helper-285f6e41c91c8444): `MatchesZ(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`](ES-Runtime-Helpers-5#helper-5a85861b5f11b03a): `IsGroundFindContainer(containerId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`](ES-Runtime-Helpers-F#helper-f9c40f5c90b53d69): `IsSelfMobile(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`](ES-Runtime-Helpers-5#helper-582252bb23cf93a0): `MatchesPair(mobile, out int priority)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`](ES-Runtime-Helpers-2#helper-285f6e41c91c8444): `MatchesZ(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(item)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(item)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-B#helper-b4cf216551555e4d): `RegisterFound(mobile)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](ES-Runtime-Helpers-2#helper-227b0c9a630ec160): `RegisterFound(mobile)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindList(int[] types, int[] colors, int containerId, int range, int[] notorieties,
            bool nearest, int maxZ, bool includeIgnored)
        {
            return Invoke(() =>
            {
                ResetFindResults();
                IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList);
                int[] requestedTypes = types ?? Array.Empty<int>();
                int[] requestedColors = colors ?? Array.Empty<int>();
                // The runtime uses this sentinel for an invalid-only mask.
// …
                if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0)
                    return 0;
// …
                if (pairCount == 0)
                    return 0;
// …
                    if (entity == null || entity.IsDestroyed || IsIgnored(entity))
                        return false;
// …
                        if (typeOk && colorOk)
// …
                            return true;
// …
                    return false;
// …
                    if (player == null || effectiveMaxZ < 0)
                        return true;
// …
                    if (entity is Item && containerId > 1)
// …
                    return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ;
// …
                    // must never silently return an Item.
                    if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority)
// …
                if (IsGroundFindContainer(containerId))
// …
                        if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority)
// …
                    if (entity is Item item) RegisterFound(item);
                    else if (entity is Mobile mobile) RegisterFound(mobile);
// …
                return _findItem;
// …
```

El archivo de origen contiene el código completo; siguen extractos exactos.

<a id="helper-c1b48f77d1413e6a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::IsIgnored`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `entity`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2576`.

`bool IsIgnored(Entity entity)`

**Resultado:** `bool`.

**Llamadas:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
bool IsIgnored(Entity entity) => !includeIgnored

                    && entity != null

                    && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue));
```

<a id="helper-c9d14589ade89e8a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatScriptPrintText`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `message`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1824`.

`internal static string FormatScriptPrintText(string message)`

**Resultado:** `string`.

**Resultado:** `message ?? string.Empty`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static string FormatScriptPrintText(string message) => message ?? string.Empty;
```

<a id="helper-c945c64a1da5990f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2822`.

`public string[] GetGumpShortLines(int index)`

**Resultado:** `string[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump) .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control)) .Select(DescribeControl).ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index); return gump == null ? Array.Empty<string>() : Descendants(gump) .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control)) .Select(DescribeControl).ToArray(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Descendants`](ES-Runtime-Helpers-5#helper-5a0da395fbb9a763): `Descendants(gump)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`](ES-Runtime-Helpers-2#helper-2b37a5768fb80c90): `GetControlText(control)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsButtonControl`](ES-Runtime-Helpers-C#helper-c9ef04ed1d7c0381): `IsButtonControl(control)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GetGumpShortLines(int index) => Invoke(() =>

        {

            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);

            return gump == null ? Array.Empty<string>() : Descendants(gump)

                .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control))

                .Select(DescribeControl).ToArray();

        });
```

<a id="helper-cf7e778e683274b1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `x`, `y`, `map`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3296`.

`public int[] GetLandscapeTile(int x, int y, int map)`

**Resultado:** `int[]`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) }; } return Array.Empty<int>(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) { Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}"); return Array.Empty<int>(); } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) }; } return Array.Empty<int>(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

            {

                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");

                return Array.Empty<int>();

            }

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Land land)

                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };

            }

            return Array.Empty<int>();

        });
```

<a id="helper-c3c0278903ac764d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:838`.

`public int GetTargetCursorId()`

**Resultado:** `int`.

**Resultado:** `Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId))`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

<a id="helper-c5cd94bf01b57ed6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`

Envía el trabajo al hilo del juego y respeta la cancelación.

**Parámetros:** `callback`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4014`.

`private void Invoke(Action callback)`

**Resultado:** `void`.

**Llamadas:** `_manager.InvokeOnGameThread`.

**Llamadas:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`](ES-Runtime-Helpers-7#helper-72227f05419d5088): `_manager.InvokeOnGameThread(callback, _cancellationToken)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`](ES-Runtime-Helpers-6#helper-6d69523cc2d50ec1): `_manager.InvokeOnGameThread(callback, _cancellationToken)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void Invoke(Action callback) => _manager.InvokeOnGameThread(callback, _cancellationToken);
```

<a id="helper-c9ef04ed1d7c0381"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsButtonControl`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `control`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3950`.

`private static bool IsButtonControl(Control control)`

**Resultado:** `bool`.

**Resultado:** `control is Button || control is SessionGumpControl { IsButton: true }`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static bool IsButtonControl(Control control) => control is Button || control is SessionGumpControl { IsButton: true };
```

<a id="helper-cb32827cbd39bb26"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:555`.

`public int IsDead(int id)`

**Resultado:** `int`.

**Resultado:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

<a id="helper-c5014b34d35385e7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:330`.

`public int IsOnline()`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.InGame && NetClient.Socket.IsConnected ? 1 : 0 )`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.InGame && NetClient.Socket.IsConnected ? 1 : 0 )`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => Invoke(() =>

            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0

        );
```

<a id="helper-c82fb3eb29d3bb12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:556`.

`public int IsVisible(int id)`

**Resultado:** `int`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)id)); return entity != null && entity.CanDraw && !entity.IsHidden ? 1 : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)id)); return entity != null && entity.CanDraw && !entity.IsHidden ? 1 : 0; })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.World.Get`](ES-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsVisible(int id) => Invoke(() =>

        {

            Entity entity = _world.Get(unchecked((uint)id));

            return entity != null && entity.CanDraw && !entity.IsHidden ? 1 : 0;

        });
```

<a id="helper-c158e4d8b9491df4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:774`.

`public void Mount(int id)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.MountRequests.Request( _world, unchecked((uint)id), mount: true, serial => NetClient.Socket.Send_DoubleClick(serial), Environment.TickCount64))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.MountRequests.Request( _world, unchecked((uint)id), mount: true, serial => NetClient.Socket.Send_DoubleClick(serial), Environment.TickCount64))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Mount(int id) => Invoke(() => _manager.MountRequests.Request(

            _world, unchecked((uint)id), mount: true,

            serial => NetClient.Socket.Send_DoubleClick(serial), Environment.TickCount64));
```

<a id="helper-c56729f69408ad67"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveContainerItems`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `sourceContainerId`, `type`, `color`, `targetContainerId`, `x`, `y`, `z`, `delayMs`, `allowGround`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1287`.

`private (int Selected, int Sent) MoveContainerItems(int sourceContainerId, int type, int color,

            int targetContainerId, int x, int y, int z, int delayMs, bool allowGround = true)`

**Resultado:** `(int Selected, int Sent)`.

**Resultado:** `(0, 0)`; `(items.Length, moved)`.

**Llamadas:** `Error`, `Invoke`, `Wait`, `Math.Max`.

**Condiciones:** `sourceContainerId == 0 || sourceContainerId == targetContainerId

                || (targetContainerId == 0 && (!allowGround || x < 0 || y < 0))`; `sent`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private (int Selected, int Sent) MoveContainerItems(int sourceContainerId, int type, int color,

            int targetContainerId, int x, int y, int z, int delayMs, bool allowGround = true)

        {

            if (sourceContainerId == 0 || sourceContainerId == targetContainerId

                || (targetContainerId == 0 && (!allowGround || x < 0 || y < 0)))

            {

                Error("UO.EmptyContainer/MoveItems: source and destination must be different valid containers.");

                return (0, 0);

            }

            int[] items = Invoke(() => _world.Items.Values

                .Where(item => !item.IsDestroyed && item.Container == (uint)sourceContainerId

                    && (type < 0 || type == 0xFFFF || item.Graphic == type)

                    && (color < 0 || color == 0xFFFF || item.Hue == color))

                .Select(item => (int)item.Serial).ToArray());

            int moved = 0;

            foreach (int item in items)

            {

                bool sent = Invoke(() => _world.Items.Get((uint)item) is Item current

                    && current.Container == (uint)sourceContainerId

                    && TryMoveItemRequest(item, 0, targetContainerId, x, y, z));

                if (sent)

                {

                    moved++;

                    // One pacing interval, including the last request so a caller's

                    // next action cannot overtake it. Do not add GrabDelay twice.

                    Wait(allowGround ? Math.Max(State.GrabDelay, Math.Max(0, delayMs)) : Math.Max(0, delayMs));

                }

            }

            return (items.Length, moved);

        }
```

<a id="helper-c05195e3122cc807"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlayWav`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `file`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1677`.

`public int PlayWav(string file)`

**Resultado:** `int`.

**Resultado:** `0`; `1`.

**Llamadas:** `Path.IsPathRooted`, `Path.Combine`, `File.Exists`, `Error`, `File.OpenRead`, `SoundEffect.FromStream`, `_sounds[0].Dispose`, `_sounds.RemoveAt`.

**Condiciones:** `!File.Exists(path)`; `!sound.Play()`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.PlayWav: file not found: {file}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.PlayWav: {error.Message}")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int PlayWav(string file)

        {

            string path = Path.IsPathRooted(file) ? file : Path.Combine(CUOEnviroment.ExecutablePath, file);

            if (!File.Exists(path))

            {

                Error($"UO.PlayWav: file not found: {file}");

                return 0;

            }

            try

            {

                using FileStream stream = File.OpenRead(path);

                SoundEffect sound = SoundEffect.FromStream(stream);

                while (_sounds.Count >= MaxRetainedSoundEffects)

                {

                    _sounds[0].Dispose();

                    _sounds.RemoveAt(0);

                }

                _sounds.Add(sound);

                if (!sound.Play())

                {

                    sound.Dispose();

                    _sounds.Remove(sound);

                    return 0;

                }

                return 1;

            }

            catch (Exception error)

            {

                Error($"UO.PlayWav: {error.Message}");

                return 0;

            }

        }
```

<a id="helper-c53f0f7e6b12691c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:163`.

`public int PoisonResistance`

**Resultado:** `int`.

**Resultado:** `Invoke(() => CurrentPlayer?.PoisonResistance ?? 0)`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.PoisonResistance ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.PoisonResistance ?? 0)`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int PoisonResistance => Invoke(() => CurrentPlayer?.PoisonResistance ?? 0);
```

<a id="helper-c717484eee38f833"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `color`, `msg`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1827`.

`public void Print(int color, string msg)`

**Resultado:** `void`.

**Llamadas:** `PrintClientMessage`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`](ES-Runtime-Helpers-9#helper-96ad213a51cad3f5): `PrintClientMessage((ushort)color, msg)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Print(int color, string msg) => PrintClientMessage((ushort)color, msg);
```

<a id="helper-c9d10f51d414e453"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2125`.

`public void RequestStats(int id)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.GameActions.RequestMobileStatus`](ES-Runtime-Helpers-2#helper-2c1203a400624258): `GameActions.RequestMobileStatus(_world, (uint)id, true)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void RequestStats(int id) => Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
```

<a id="helper-ca8591b9bc40b00a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `gump`, `triggerId`, `missingMessage`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2790`.

`private int SendGumpButtonUnsafe(Gump gump, int triggerId, string missingMessage)`

**Resultado:** `int`.

**Resultado:** `0`; `1`.

**Llamadas:** `string.IsNullOrWhiteSpace`, `Error`, `gump.OnButtonClick`, `ReferenceEquals`.

**Condiciones:** `gump == null || gump.IsDisposed || gump.ServerSerial == 0`; `!string.IsNullOrWhiteSpace(missingMessage)`; `ReferenceEquals(_selectedServerGump, gump)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](ES-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.SendGumpSelect: " + missingMessage)`.
- [`ClassicUO.Game.UI.Gumps.Gump.OnButtonClick`](ES-Runtime-Helpers-7#helper-7709df549ab14e0e): `gump.OnButtonClick(triggerId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int SendGumpButtonUnsafe(Gump gump, int triggerId, string missingMessage)

        {

            if (gump == null || gump.IsDisposed || gump.ServerSerial == 0)

            {

                if (!string.IsNullOrWhiteSpace(missingMessage))

                    Error("UO.SendGumpSelect: " + missingMessage);

                return 0;

            }



            gump.OnButtonClick(triggerId);

            if (ReferenceEquals(_selectedServerGump, gump))

                _selectedServerGump = null;

            return 1;

        }
```

<a id="helper-ccaa8e29ddc5215f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:457`.

`public void SetAutoReconnect(int enabled)`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.SessionControl is { } session) { session.AutoReconnect = enabled != 0; return; } Settings.GlobalSettings.Reconnect = enabled != 0; Settings.GlobalSettings.Save(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.SessionControl is { } session) { session.AutoReconnect = enabled != 0; return; } Settings.GlobalSettings.Reconnect = enabled != 0; Settings.GlobalSettings.Save(); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetAutoReconnect(int enabled) => Invoke(() =>

        {

            if (_world.SessionControl is { } session)

            {

                session.AutoReconnect = enabled != 0;

                return;

            }

            Settings.GlobalSettings.Reconnect = enabled != 0;

            Settings.GlobalSettings.Save();

        });
```

<a id="helper-c70034395d6b6275"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `direction`, `running`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3243`.

`public int Step(int direction, bool running)`

**Resultado:** `int`.

**Resultado:** `2`; `3`; `0`; `7`; `5`; `4`.

**Llamadas:** `QueueStep`, `Invoke`, `walker.GetDenyGeneration`, `walker.GetConfirmGeneration`, `Wait`.

**Condiciones:** `result == STEP_QUEUE_OVERFLOW`; `result == STEP_QUEUE_CLIENT_BLOCKED`; `result < 0`; `result == STEP_QUEUE_TURN_ONLY`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`](ES-Runtime-Helpers-E#helper-e59b2390859af562): `QueueStep(direction, running, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ReferenceEquals(_world.Player?.Walker, walker))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ReferenceEquals(_world.Player?.Walker, walker))`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(5)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Step(int direction, bool running)

        {

            var queued = QueueStep(direction, running, true);

            int result = queued.Result;

            if (result == STEP_QUEUE_OVERFLOW)

                return 2;

            if (result == STEP_QUEUE_CLIENT_BLOCKED)

                return 3;

            if (result < 0)

                return 0;

            if (result == STEP_QUEUE_TURN_ONLY)

                return 7;



            int sequence = result & 0xFF;

            WalkerManager walker = queued.Walker;

            if (walker == null)

                return 0;



            long deadline = Environment.TickCount64 + STEP_ACK_TIMEOUT_MS;

            while (Environment.TickCount64 < deadline)

            {

                if (!NetClient.Socket.IsConnected)

                    return 0;

                if (!Invoke(() => ReferenceEquals(_world.Player?.Walker, walker)))

                    return 0;



                if (walker.GetDenyGeneration((byte)sequence) != queued.DenyGeneration)

                    return 5;



                if (walker.GetConfirmGeneration((byte)sequence) != queued.ConfirmGeneration)

                    return 7;



                Wait(5);

            }



            return 4;

        }
```

<a id="helper-ca59d5df4fb0f279"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1803`.

`public void TextClose()`

**Resultado:** `void`.

**Llamadas:** `Invoke`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { UIManager.GetGump<YokoTextWindowGump>()?.Dispose(); ReportStatus("UO.TextClose: text window closed"); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { UIManager.GetGump<YokoTextWindowGump>()?.Dispose(); ReportStatus("UO.TextClose: text window closed"); })`. Candidatos de sobrecarga: el origen no confirma cuál se selecciona.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus("UO.TextClose: text window closed")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextClose()

        {

            _textWindowOpen = false;

            Invoke(() =>

            {

                UIManager.GetGump<YokoTextWindowGump>()?.Dispose();

                ReportStatus("UO.TextClose: text window closed");

            });

        }
```

<a id="helper-c5df56a27bac5392"></a>
## `ClassicUO.Game.Managers.LastCharacterManager.GetKnownCharacters`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `account`, `server`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:127`.

`public static string[] GetKnownCharacters(string account, string server)`

**Resultado:** `string[]`.

**Llamadas:** `_knownCharacters.TryGetValue`, `values.ToArray`, `Array.Empty<string>`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static string[] GetKnownCharacters(string account, string server)
        {
            string key = (account ?? string.Empty) + "\u001F" + (server ?? string.Empty);
            lock (_knownCharactersSync)
            {
                return _knownCharacters.TryGetValue(key, out string[] values)
                    ? values.ToArray()
                    : Array.Empty<string>();
            }
        }
```

<a id="helper-c374fa5a922418c9"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.RemoveUserStatic`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:792`.

`internal void RemoveUserStatic(int id)`

**Resultado:** `void`.

**Llamadas:** `_userStatics.TryRemove`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void RemoveUserStatic(int id) => _userStatics.TryRemove(id, out _);
```

<a id="helper-cbc72c0261a8d1b6"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetJournalLength`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `length`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:732`.

`internal void SetJournalLength(int length)`

**Resultado:** `void`.

**Llamadas:** `Math.Clamp`, `JournalManager.SetYokoHistoryLimit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.JournalManager.SetYokoHistoryLimit`](ES-Runtime-Helpers-B#helper-b74ee01e27f6f947): `JournalManager.SetYokoHistoryLimit(_journalLength)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

<a id="helper-c27bb2a862356f8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`, `objectRawId`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3798`.

`public void AddObject(InjectionValue name, InjectionValue objectRawId)`

**Resultado:** `void`.

**Llamadas:** `ObjectChecked`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](ES-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](ES-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<a id="helper-c6b2d2eeab816add"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `color`, `msg`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5339`.

`public void CharPrint(int id, int color, string msg)`

**Resultado:** `void`.

**Llamadas:** `bridge.CharPrint`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](ES-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<a id="helper-c37e2908ba1bbb7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `value`, `standardMinimum`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2450`.

`private static int ClampMoveTimer(int value, int standardMinimum)`

**Resultado:** `int`.

**Resultado:** `Math.Max(standardMinimum, Math.Min(2000, value))`.

**Llamadas:** `Math.Max`, `Math.Min`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static int ClampMoveTimer(int value, int standardMinimum) => Math.Max(standardMinimum, Math.Min(2000, value));
```

<a id="helper-c3c0e744ec0ddecc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3917`.

`public void Click(int id)`

**Resultado:** `void`.

**Llamadas:** `bridge.Click`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Click`](ES-Runtime-Helpers-C#helper-c79de219abf1a936): `bridge.Click(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Click(int id) => bridge.Click(id);
```

<a id="helper-c93867236dc9ea37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `actionIndex`, `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3932`.

`public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)`

**Resultado:** `void`.

**Llamadas:** `bridge.ClientMarkChar`, `NumberConversions.ToInt`, `GetObject`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](ES-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<a id="helper-cd31cbfe4370e6c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CloseHandle`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5272`.

`public void CloseHandle()`

**Resultado:** `void`.

**Llamadas:** `bridge.CloseHandle`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](ES-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<a id="helper-cb2465bf4d86e068"></a>
## `InjectionScript.Runtime.InjectionApiUO.DispatchLegacyEvents`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6101`.

`private void DispatchLegacyEvents()`

**Resultado:** `void`.

**Llamadas:** `legacyEvents.Values.ToArray`, `subscription.Name.ToLowerInvariant`, `bridge.Dead`, `bridge.GetHP`, `(bridge.GetMobiles() ?? Array.Empty<int>())

                                .Where`, `bridge.GetMobiles`, `Array.Empty<int>`, `current.Any`.

**Condiciones:** `dispatchingLegacyEvents || legacyEvents.Count == 0`; `!triggered`; `!string.IsNullOrWhiteSpace(subscription.Handler) && bridge.SubExists(subscription.Handler)`; `!subscription.Repeat`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](ES-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](ES-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`](ES-Runtime-Helpers-2#helper-2b08de49206f3314): `bridge.SubExists(subscription.Handler)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](ES-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(subscription.Handler)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](ES-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private void DispatchLegacyEvents()
        {
            if (dispatchingLegacyEvents || legacyEvents.Count == 0)
                return;

            dispatchingLegacyEvents = true;
            try
            {
                foreach (LegacyEventSubscription subscription in legacyEvents.Values.ToArray())
                {
// …
                    if (!triggered)
// …
                    if (!string.IsNullOrWhiteSpace(subscription.Handler) && bridge.SubExists(subscription.Handler))
// …
                    if (!subscription.Repeat)
// …
```

El archivo de origen contiene el código completo; siguen extractos exactos.

<a id="helper-cc6e7d40a0e0de3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.EnumerateUseTypeItems`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `container`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4050`.

`private IEnumerable<int> EnumerateUseTypeItems(int container)`

**Resultado:** `IEnumerable<int>`.

**Resultado:** `bridge.GetWorldItems() ?? Array.Empty<int>()`; `Array.Empty<int>()`; `result`.

**Llamadas:** `bridge.GetWorldItems`, `Array.Empty<int>`, `pending.Push`, `visited.Add`, `pending.Pop`, `bridge.GetContent`, `result.Add`.

**Condiciones:** `container == 1`; `root <= 0`; `id <= 0 || !visited.Add(id)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](ES-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](ES-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(current)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](ES-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private IEnumerable<int> EnumerateUseTypeItems(int container)

        {

            if (container == 1)

                return bridge.GetWorldItems() ?? Array.Empty<int>();



            int root = container <= 0 ? bridge.Backpack : container;

            if (root <= 0)

                return Array.Empty<int>();



            var result = new List<int>();

            var visited = new HashSet<int>();

            var pending = new Stack<int>();

            pending.Push(root);

            visited.Add(root);



            while (pending.Count > 0)

            {

                int current = pending.Pop();

                int[] direct = bridge.GetContent(current) ?? Array.Empty<int>();

                foreach (int id in direct)

                {

                    if (id <= 0 || !visited.Add(id))

                        continue;

                    result.Add(id);

                    // Calling GetContent on a non-container safely returns an empty array; on a

                    // container it gives us recursive legacy-UseType semantics without a second selector.

                    pending.Push(id);

                }

            }

            return result;

        }
```

<a id="helper-cefdce47724a7b30"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1239`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](ES-Runtime-Helpers-8#helper-8981d83be496a9f8): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<a id="helper-c03cec55412ccfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1738`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](ES-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<a id="helper-cf53488cc8e74306"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1778`.

**Resultado:** `InjectionValue.Unit`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<a id="helper-cd6115196f08b7e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1314`.

**Resultado:** `new InjectionValue(bridge.ClientPath)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](ES-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<a id="helper-c42afa26aa1b7747"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1913`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](ES-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<a id="helper-ce33b78a55472106"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2016`.

**Resultado:** `new InjectionValue(DecodeEasyUoId(Text(0)))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](ES-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<a id="helper-c8671ba0e30df4a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1382`.

**Resultado:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindVertical())`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](ES-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](ES-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a id="helper-c73e33b424a5fa35"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1425`.

**Resultado:** `new InjectionValue(bridge.GetTooltip(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](ES-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<a id="helper-c35942ad08c6c1e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1495`.

**Resultado:** `new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](ES-Runtime-Helpers-B#helper-bf70d11a7da50361): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<a id="helper-cdfc110d7103dbb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1576`.

**Resultado:** `new InjectionValue(bridge.ContainerOf(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](ES-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<a id="helper-c4186dd529d7b722"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1920`.

**Resultado:** `InjectionValue.Unit`.

**Condiciones:** `hasStream && !(arguments[1].Object is MemoryStreamObject)`; `!hasStream`; `arguments[1].Object is MemoryStreamObject memoryStream`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](ES-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](ES-Runtime-Helpers-6#helper-6c6377ba1abc9714): `memoryStream.ReplaceBytes(raw)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_get":

                {

                    bool hasStream = arguments.Length > 1

                        && !(arguments[1].Kind == InjectionValueKind.Integer && arguments[1].Integer == 0)

                        && arguments[1].Kind != InjectionValueKind.Unit;

                    // Validate before network side effects and before changing the last response.

                    if (hasStream && !(arguments[1].Object is MemoryStreamObject))

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream, 0, or omitted.");



                    string[] response = bridge.HttpRequest("GET", Text(0), string.Empty);

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    httpBody = hasStream ? string.Empty : response.Length > 0 ? response[0] : string.Empty;

                    if (!hasStream)

                    {

                        return InjectionValue.Unit;

                    }



                    byte[] raw = response.Length > 3 && !string.IsNullOrEmpty(response[3])

                        ? Convert.FromBase64String(response[3])

                        : Array.Empty<byte>();

                    if (arguments[1].Object is MemoryStreamObject memoryStream)

                        memoryStream.ReplaceBytes(raw);

                    else

                        throw new NativeSubrutineException("UO.HTTP_Get: LStream must be a writable System.IO.Stream.");



                    // Stream overloads keep the response as bytes, not cached text.

                    return InjectionValue.Unit;

                }
```

<a id="helper-cfa7193494159889"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1501`.

**Resultado:** `new InjectionValue(bridge.Luck)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](ES-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<a id="helper-cb77bbb81037f93d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1699`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](ES-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<a id="helper-cdc90c06e994f906"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1533`.

**Resultado:** `new InjectionValue(ReadPredictedCoordinate(0))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](ES-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<a id="helper-c6ffe5e0aa185b36"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1316`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`](ES-Runtime-Helpers-C#helper-ccaa8e29ddc5215f): `bridge.SetAutoReconnect(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setarstatus": bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-c95131d0d6e60f0d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1829`.

**Resultado:** `InjectionValue.Unit`.

**Condiciones:** `type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setbadobject":

                {

                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);

                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");

                    state.BadObjects.Add(type + "," + hue + "," + radius);

                    return InjectionValue.Unit;

                }
```

<a id="helper-c573b56e1240b078"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1312`.

**Resultado:** `new InjectionValue(bridge.CurrentProfilePath)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](ES-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<a id="helper-c9871fdc0f4a45d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1373`.

**Resultado:** `new InjectionValue(bridge.Stamina)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "stam": return new InjectionValue(bridge.Stamina);
```

<a id="helper-cf55c9559afdaa21"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1636`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-ca2bf5c629352996"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1271`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](ES-Runtime-Helpers-4#helper-4f492f6405e8fa07): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a id="helper-cef153fea5fceef5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1654`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<a id="helper-cdc8797b38537800"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2024`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](ES-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-c09f3f2ebc4b068c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2924`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", LegacyList("AddFindList")))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "infofindlist": SystemMessage(string.Join(" | ", LegacyList("AddFindList"))); break;
```

<a id="helper-c0d3da23d94e3998"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3018`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](ES-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<a id="helper-c9cec2dc5efa45f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3021`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](ES-Runtime-Helpers-0#helper-0b4cbedf06f0c46b): `bridge.ResetProfile()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<a id="helper-c40cf04bc1df54c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `stateFilter`, `rangeFilter`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3659`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter)`

**Resultado:** `int`.

**Llamadas:** `FindMobile`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](ES-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, new InjectionValue("all"), new InjectionValue("all"))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```

<a id="helper-c646d91f9c8089a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindPortableTiles::ScanSlice`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2414`.

`void ScanSlice()`

**Resultado:** `void`.

**Llamadas:** `Stopwatch.GetTimestamp`, `bridge.GetLandscapeTile`, `wanted.Contains`, `result.Add`, `bridge.GetStaticTiles`.

**Condiciones:** `map != bridge.WorldNumber`; `cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000`; `!statics`; `tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0]))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](ES-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](ES-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
void ScanSlice()

            {

                // Read each cell on the game thread, but rendezvous once per

                // bounded group. A map change must never mix facets in one result.

                if (map != bridge.WorldNumber) { mapChanged = true; return; }

                long started = Stopwatch.GetTimestamp();

                for (int cells = 0; x <= lastX && cells < 32; cells++)

                {

                    if (cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000) break;

                    if (!statics)

                    {

                        int[] tile = bridge.GetLandscapeTile(x, y, map);

                        if (tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0])))

                            result.Add(new InjectionValue(new[] { new InjectionValue(tile[0]), new InjectionValue(x), new InjectionValue(y), new InjectionValue(tile[1]) }));

                    }

                    else

                    {

                        int[] records = bridge.GetStaticTiles(x, y, map);

                        for (int i = 0; i + 2 < records.Length; i += 3)

                            if (wanted.Count == 0 || wanted.Contains(records[i]))

                                result.Add(new InjectionValue(new[] { new InjectionValue(records[i]), new InjectionValue(x), new InjectionValue(y), new InjectionValue(records[i + 1]), new InjectionValue(records[i + 2]) }));

                    }

                    if (++y > lastY) { y = firstY; x++; }

                }

            }
```

<a id="helper-c6196ee8d35de5e7"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListSet`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `nameValue`, `value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3266`.

`public void GListSet(InjectionValue nameValue, InjectionValue value)`

**Resultado:** `void`.

**Llamadas:** `nameValue.ToString`, `globalList.FindIndex`, `globalList.Add`.

**Condiciones:** `index >= 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `nameValue.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<a id="helper-c7c70e739cf45b1d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetName`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3612`.

`public string GetName(int id)`

**Resultado:** `string`.

**Resultado:** `bridge.GetName(id)`.

**Llamadas:** `bridge.GetName`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](ES-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```

<a id="helper-cb7addcb2c79b773"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `amount`, `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4372`.

`public int Grab(string amount, string id)`

**Resultado:** `int`.

**Resultado:** `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

**Llamadas:** `CompactGrab`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a id="helper-c16646f8f796896c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`, `stateValue`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5223`.

`public void Ignore(InjectionValue id, InjectionValue stateValue)`

**Resultado:** `void`.

**Llamadas:** `GetObject`, `NumberConversions.ToInt`, `stateValue.String.Equals`, `bridge.Ignore`, `bridge.Unignore`.

**Condiciones:** `enabled`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](ES-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`](ES-Runtime-Helpers-A#helper-a8c1df64624a4cf0): `bridge.Unignore(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Ignore(InjectionValue id, InjectionValue stateValue)

        {

            int serial = GetObject(id);

            bool enabled = stateValue.Kind != InjectionValueKind.String

                ? NumberConversions.ToInt(stateValue) != 0

                : !stateValue.String.Equals("off", StringComparison.OrdinalIgnoreCase)

                    && !stateValue.String.Equals("false", StringComparison.OrdinalIgnoreCase)

                    && stateValue.String != "0";



            if (enabled)

                bridge.Ignore(serial);

            else

                bridge.Unignore(serial);

        }
```

<a id="helper-cced734cec54aba1"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsNpc`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3641`.

`public int IsNpc()`

**Resultado:** `int`.

**Resultado:** `IsNpc(bridge.Self)`.

**Llamadas:** `IsNpc`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](ES-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a id="helper-c6ff602978ef5c0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`, `amount`, `targetContainer`, `x`, `y`, `z`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4478`.

`public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)`

**Resultado:** `int`.

**Resultado:** `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

**Llamadas:** `CompactMoveItem`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](ES-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a id="helper-cd2f61ecfb215ff7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3928`.

`public void ReceiveObjectName(InjectionValue id)`

**Resultado:** `void`.

**Llamadas:** `bridge.ReceiveObjectName`, `GetObject`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`](ES-Runtime-Helpers-6#helper-6ede7c066513a832): `bridge.ReceiveObjectName(GetObject(id), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```

<a id="helper-c9f216be81e799dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetDress`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5599`.

`public void SetDress(string name)`

**Resultado:** `void`.

**Llamadas:** `SetEquip`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](ES-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, dressSets, dressLayers, "Clothing set.")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```

<a id="helper-c1620738aec3f638"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `delayms`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5585`.

`public void SetDressSpeed(int delayms)`

**Resultado:** `void`.

**Llamadas:** `Math.Max`, `Math.Min`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```

<a id="helper-cd2c5ac597adcd0a"></a>
## `InjectionScript.Runtime.InjectionApiUO.SkillVal`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `skillName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5801`.

`public int SkillVal(string skillName)`

**Resultado:** `int`.

**Resultado:** `SkillVal(skillName, 0)`.

**Llamadas:** `SkillVal`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](ES-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a id="helper-c869807c1683b0ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextPrint`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `text`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5318`.

`public void TextPrint(string text)`

**Resultado:** `void`.

**Llamadas:** `bridge.TextPrint`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](ES-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<a id="helper-c195d1df47f93812"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToArray`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `values`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6342`.

`private static InjectionValue ToArray(IEnumerable<int> values)`

**Resultado:** `InjectionValue`.

**Resultado:** `new InjectionValue((values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())`.

**Llamadas:** `(values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray`, `(values ?? Array.Empty<int>()).Select`, `Array.Empty<int>`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue ToArray(IEnumerable<int> values)

            => new InjectionValue((values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-cfd336780e1cc50d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5988`.

`public void Track()`

**Resultado:** `void`.

**Llamadas:** `Track`, `GetX`, `GetY`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](ES-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](ES-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](ES-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a id="helper-cad298ba9bb0c0ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3970`.

`public int UseType(string type)`

**Resultado:** `int`.

**Resultado:** `UseType(ResolveType(type))`.

**Llamadas:** `UseType`, `ResolveType`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](ES-Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a id="helper-c58b187a00fd3fc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `type`, `color`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4229`.

`public void WaitTargetGround(InjectionValue type, InjectionValue color)`

**Resultado:** `void`.

**Llamadas:** `bridge.FindType`, `ResolveType`, `NumberConversions.ToInt`, `SystemMessage`, `bridge.CancelNextTarget`, `bridge.WaitTargetObject`.

**Condiciones:** `item <= 0`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No ground item found. Next target request will be canceled")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`](ES-Runtime-Helpers-1#helper-144c9f8a441eb698): `bridge.CancelNextTarget()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](ES-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(item)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type, InjectionValue color)

        {

            int item = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (item <= 0)

            {

                SystemMessage("No ground item found. Next target request will be canceled");

                bridge.CancelNextTarget();

            }

            else

                bridge.WaitTargetObject(item);

        }
```

<a id="helper-cbbadbdf9fb639ac"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `x`, `y`, `z`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4202`.

`public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)`

**Resultado:** `void`.

**Llamadas:** `WaitTargetTile`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](ES-Runtime-Helpers-A#helper-a9bda87af54bd258): `WaitTargetTile(new InjectionValue(0), x, y, z)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

<a id="helper-ce2381fc2620aeb5"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `startTime`, `maxDelay`, `text`, `equals`, `ignoreCase`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5421`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)`

**Resultado:** `void`.

**Llamadas:** `WaitingForJournalText`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](ES-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

<a id="helper-c266c0e309441c25"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `delay`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3309`.

`public int WaitingForMenu(InjectionValue delay)`

**Resultado:** `int`.

**Resultado:** `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

**Llamadas:** `WaitingForMenu`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`](ES-Runtime-Helpers-6#helper-60bebe6b17e89fb4): `WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```

<a id="helper-c7580d9a1421cf06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Weight`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3901`.

`public int Weight()`

**Resultado:** `int`.

**Resultado:** `bridge.Weight`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](ES-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```

<a id="helper-c5537f2d211ea9d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:364`.

`values`

**Resultado:** `values`.

**Llamadas:** `FindMobile`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](ES-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(values[0], values[1], values[2], values[3])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a id="helper-c5e273cf908a5395"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Resultado:** `bridge.Armor`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-cf70a7a4f293c135"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**Resultado:** `bridge.EnergyResistance`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](ES-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-c761fc769fa9a1d3"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1024`.

**Resultado:** `bridge.GetHP(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

<a id="helper-ccadf3846778b17a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:635`.

`values`

**Resultado:** `values`.

**Resultado:** `new InjectionValue(CompactInJournal(values))`.

**Llamadas:** `CompactInJournal`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](ES-Runtime-Helpers-0#helper-0d76122aea36d629): `CompactInJournal(values)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a id="helper-c58ba8b32c9a0765"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1025`.

**Resultado:** `bridge.GetMaxHP(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](ES-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-ca87f1a438835003"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1069`.

**Resultado:** `bridge.IsOnline()`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ES-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

<a id="helper-c7460e4e98ab99f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Resultado:** `value`.

**Resultado:** `getter(GetObject(value))`.

**Llamadas:** `getter`, `GetObject`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-c203c9d1727f4137"></a>
## `InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `command`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:269`.

`private static string NormalizeConsoleAlias(string command)`

**Resultado:** `string`.

**Resultado:** `"Say"`; `"CloseHandle"`; `"CountGround"`; `"IgnoreReset"`; `"CancelTarget"`; `"MoveOff"`.

**Llamadas:** `command.Equals`.

**Condiciones:** `command.Equals("sayu", StringComparison.OrdinalIgnoreCase)`; `command.Equals("closeuo", StringComparison.OrdinalIgnoreCase)`; `command.Equals("CountOnGround", StringComparison.OrdinalIgnoreCase)`; `command.Equals("clearignorelist", StringComparison.OrdinalIgnoreCase)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeConsoleAlias(string command)
        {
            if (command.Equals("sayu", StringComparison.OrdinalIgnoreCase)) return "Say";
            if (command.Equals("closeuo", StringComparison.OrdinalIgnoreCase)) return "CloseHandle";
            if (command.Equals("CountOnGround", StringComparison.OrdinalIgnoreCase)) return "CountGround";
            if (command.Equals("clearignorelist", StringComparison.OrdinalIgnoreCase)) return "IgnoreReset";
            if (command.Equals("canceltarget", StringComparison.OrdinalIgnoreCase)) return "CancelTarget";
            if (command.Equals("cancelmove", StringComparison.OrdinalIgnoreCase)) return "MoveOff";
            return command;
        }
```

<a id="helper-c19541b157b986d7"></a>
## `InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:253`.

`private static InjectionValue ToConsoleValue(string value)`

**Resultado:** `InjectionValue`.

**Resultado:** `new InjectionValue(number)`; `new InjectionValue(decimalNumber)`; `new InjectionValue(value)`.

**Llamadas:** `NumberConversions.TryStr2Int`, `double.TryParse`.

**Condiciones:** `NumberConversions.TryStr2Int(value, out int number)`; `double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out double decimalNumber)`.

**Llamadas:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(value, out int number)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue ToConsoleValue(string value)
        {
            if (NumberConversions.TryStr2Int(value, out int number))
                return new InjectionValue(number);
            if (double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out double decimalNumber))
                return new InjectionValue(decimalNumber);
            return new InjectionValue(value);
        }
```

<a id="helper-ca6d04a4be1afbf0"></a>
## `InjectionScript.Runtime.NumberConversions.ToHex`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:79`.

`public static string ToHex(int id)`

**Resultado:** `string`.

**Resultado:** `$"0x{id:X8}"`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public static string ToHex(int id) => $"0x{id:X8}";
```

<a id="helper-c398e54996674988"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Remove`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `name`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:88`.

`public void Remove(string name)`

**Resultado:** `void`.

**Llamadas:** `items.ContainsKey`, `items.Remove`, `.Invoke`.

**Condiciones:** `items.ContainsKey(name)`; `notify`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Remove(string name)

        {

            bool notify = false;

            lock (itemsLock)

            {

                if (items.ContainsKey(name))

                {

                    notify = true;

                    items.Remove(name);

                }

            }



            if (notify)

                KeyRemoved?.Invoke(name);

        }
```
