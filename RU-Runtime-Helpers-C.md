[Українська](Runtime-Helpers-C) · [Русский](RU-Runtime-Helpers-C) · [English](EN-Runtime-Helpers-C) · [Deutsch](DE-Runtime-Helpers-C) · [Français](FR-Runtime-Helpers-C) · [Italiano](IT-Runtime-Helpers-C) · [Español](ES-Runtime-Helpers-C) · [繁體中文](ZH-TW-Runtime-Helpers-C) · [日本語](JA-Runtime-Helpers-C) · [한국어](KO-Runtime-Helpers-C)

# Вспомогательные функции C

Внутренний код реализации, не самостоятельный скрипт.

<a id="helper-caa7d4eeab0ee40d"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:416`.

**Результат:** `true`.

**Условия:** `Exists(called)`; `events is ICSharpScriptHost host && host.HasCSharpScript(called)`.

**Вызовы:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](RU-Runtime-Helpers-8#classicuocsharpcsharpcallbacksexists): `Exists(called)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `object? value`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:342`.

`private static bool Flag(object? value)`

**Результат:** `bool`.

**Вызовы:**

- `NumberConversions.ToInt`
- `CSharpScriptGlobals.ToNative`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static bool Flag(object? value) => NumberConversions.ToInt(CSharpScriptGlobals.ToNative(value)) != 0;
```


<a id="helper-c49046fb0849f0a1"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.Checkpoint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:82`.

`public void Checkpoint()`

**Результат:** `void`.

**Вызовы:**

- `Verify`
- `Callbacks.Process`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Checkpoint()
    {
        Verify();
        Callbacks.Process();
    }
```


<a id="helper-cd6399ec010df0cb"></a>
## `ClassicUO.Game.GameActions.CastSpell`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:797`.

`public static void CastSpell(int index)`

**Результат:** `void`.

**Условия:**

- `index >= 0`

**Вызовы:**

- `.BeginLocalCast`
- `Socket.Send_CastSpell`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `PlayerMobile player, bool war`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:30`.

`public static void RequestWarMode(PlayerMobile player, bool war)`

**Результат:** `void`.

**Условия:**

- `!player.IsDead && Client.Game?.Audio is { } audio`
- `war && ProfileManager.CurrentProfile != null && ProfileManager.CurrentProfile.EnableMusic`
- `!war`

**Вызовы:**

- `audio.PlayMusic`
- `RandomHelper.GetValue`
- `audio.StopWarMusic`
- `Socket.Send_ChangeWarMode`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id, int graphic, int x, int y, int z, int hue, int map`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3890`.

`public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**Результат:** `void`.

**Вызовы:**

- `Invoke`
- `_manager.AddUserStatic`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>

            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```


<a id="helper-cc35463a1ff678fd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id, int color, string msg`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2071`.

`public void CharPrint(int id, int color, string msg)`

**Результат:** `void`.

**Вызовы:**

- `CharPrintEx`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => CharPrintEx(id, color, 3, msg);
```


<a id="helper-c0511d537dcbec22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int timeoutMs`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:341`.

`public int CheckLag(int timeoutMs)`

**Результат:** `int`.

**Вызовы:**

- `TryProbeServerPing`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(int timeoutMs)

            => TryProbeServerPing(timeoutMs, out _) ? 1 : 0;
```


<a id="helper-c1920a4db418e1d5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3909`.

`public void ClearAutoShopRules()`

**Результат:** `void`.

**Условия:**

- `profile == null`

**Вызовы:**

- `Invoke`
- `profile.BackNewbieAutoBuyRules.Clear`
- `profile.BackNewbieAutoSellRules.Clear`
- `UIManager.GetGump<OptionsGump>`
- `.SetBackNewbieAutomationEnabled`
- `ProfileManager.SaveCurrentProfile`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = GameplaySettings;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;


            PersistGameplaySettings();
        });
```


<a id="helper-c79de219abf1a936"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Click`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:777`.

`public void Click(int id)`

**Результат:** `void`.

**Вызовы:**

- `Invoke`
- `GameActions.SingleClick`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```


<a id="helper-c9210c4308db32c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:560`.

`public int Dead()`

**Результат:** `int`.

**Вызовы:**

- `Invoke`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```


<a id="helper-c21f36c9e1bc73f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int targetContainerId, int x, int y, int z`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1386`.

`public int DropDraggedItem(int targetContainerId, int x, int y, int z)`

**Результат:** `int`.

**Условия:**

- `item == 0`
- `hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition

                    || targetContainerId == item

                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null)`
- `dropped`
- `dropped && State.GrabDelay > 0`

**Вызовы:**

- `Error`
- `Invoke`
- `_world.Get`
- `GameActions.DropItem`
- `Math.Max`
- `Wait`

Внутренний код реализации, не самостоятельный скрипт.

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

Возвращает значение выражения ниже.

**Параметры:** `types`, `colors`, `containerId`, `range`, `notorieties`, `nearest`, `maxZ`, `includeIgnored`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2553`.

`public int FindList(int[] types, int[] colors, int containerId, int range, int[] notorieties,

            bool nearest, int maxZ, bool includeIgnored)`

**Результат:** `int`.

**Вызовы:** `Invoke`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int[] requestedTypes = types ?? Array.Empty<int>(); int[] requestedColors = colors ?? Array.Empty<int>(); // The runtime uses this sentinel for an invalid-only mask. // Removing all negatives below would otherwise turn it into a wildcard. if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0) return 0; int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length); if (pairCount == 0) return 0; int effectiveRange = ResolveFindRange(range); int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ); var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0)); var candidates = new List<(Entity Entity, int Priority, int Distance)>(); PlayerMobile player = _world.Player; bool IsIgnored(Entity entity) => !includeIgnored && entity != null && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue)); bool MatchesPair(Entity entity, out int priority) { priority = int.MaxValue; if (entity == null || entity.IsDestroyed || IsIgnored(entity)) return false; for (int index = 0; index < pairCount; index++) { int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1; int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1; bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType; bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor; if (typeOk && colorOk) { priority = index; return true; } } return false; } bool MatchesZ(Entity entity) { if (player == null || effectiveMaxZ < 0) return true; Entity zEntity = entity; if (entity is Item && containerId > 1) zEntity = _world.Get(unchecked((uint)containerId)) ?? entity; return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ; } foreach (Item item in _world.Items.Values) { // Notoriety is a Mobile-only property: a notoriety-filtered list // must never silently return an Item. if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority) // MatchesZ below applies the explicit maxZ override. Do not // pre-filter ground items using the runtime's default Z. || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false) || !MatchesZ(item)) continue; candidates.Add((item, priority, item.Distance)); } if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority) || mobile.Distance > effectiveRange || !MatchesZ(mobile) || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag)) continue; candidates.Add((mobile, priority, mobile.Distance)); } } IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority) .ThenBy(candidate => candidate.Entity.Serial) : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial); foreach (var (entity, _, _) in ordered) { if (entity is Item item) RegisterFound(item); else if (entity is Mobile mobile) RegisterFound(mobile); } return _findItem; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int[] requestedTypes = types ?? Array.Empty<int>(); int[] requestedColors = colors ?? Array.Empty<int>(); // The runtime uses this sentinel for an invalid-only mask. // Removing all negatives below would otherwise turn it into a wildcard. if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0) return 0; int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length); if (pairCount == 0) return 0; int effectiveRange = ResolveFindRange(range); int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ); var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0)); var candidates = new List<(Entity Entity, int Priority, int Distance)>(); PlayerMobile player = _world.Player; bool IsIgnored(Entity entity) => !includeIgnored && entity != null && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue)); bool MatchesPair(Entity entity, out int priority) { priority = int.MaxValue; if (entity == null || entity.IsDestroyed || IsIgnored(entity)) return false; for (int index = 0; index < pairCount; index++) { int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1; int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1; bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType; bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor; if (typeOk && colorOk) { priority = index; return true; } } return false; } bool MatchesZ(Entity entity) { if (player == null || effectiveMaxZ < 0) return true; Entity zEntity = entity; if (entity is Item && containerId > 1) zEntity = _world.Get(unchecked((uint)containerId)) ?? entity; return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ; } foreach (Item item in _world.Items.Values) { // Notoriety is a Mobile-only property: a notoriety-filtered list // must never silently return an Item. if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority) // MatchesZ below applies the explicit maxZ override. Do not // pre-filter ground items using the runtime's default Z. || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false) || !MatchesZ(item)) continue; candidates.Add((item, priority, item.Distance)); } if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority) || mobile.Distance > effectiveRange || !MatchesZ(mobile) || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag)) continue; candidates.Add((mobile, priority, mobile.Distance)); } } IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority) .ThenBy(candidate => candidate.Entity.Serial) : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial); foreach (var (entity, _, _) in ordered) { if (entity is Item item) RegisterFound(item); else if (entity is Mobile mobile) RegisterFound(mobile); } return _findItem; })`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeresetfindresults): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`](RU-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeresolvefindrange): `ResolveFindRange(range)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::IsIgnored`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgefindlistisignored): `IsIgnored(entity)`.
- [`ClassicUO.Game.World.Get`](RU-Runtime-Helpers-2#classicuogameworldget): `_world.Get(unchecked((uint)containerId))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchespair): `MatchesPair(item, out int priority)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindContainer`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgematchesfindcontainer): `MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchesz): `MatchesZ(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeisgroundfindcontainer): `IsGroundFindContainer(containerId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeisselfmobile): `IsSelfMobile(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchespair): `MatchesPair(mobile, out int priority)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchesz): `MatchesZ(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(item)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(item)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(mobile)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(mobile)`. Кандидаты перегрузки: источник не подтверждает выбор конкретного варианта.

Внутренний код реализации, не самостоятельный скрипт.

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
                // Removing all negatives below would otherwise turn it into a wildcard.
                if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0)
                    return 0;
                int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length);
                if (pairCount == 0)
                    return 0;

                int effectiveRange = ResolveFindRange(range);
                int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ);
                var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0));
                var candidates = new List<(Entity Entity, int Priority, int Distance)>();
                PlayerMobile player = _world.Player;

                bool IsIgnored(Entity entity) => !includeIgnored
                    && entity != null
                    && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue));

                bool MatchesPair(Entity entity, out int priority)
                {
                    priority = int.MaxValue;
                    if (entity == null || entity.IsDestroyed || IsIgnored(entity))
                        return false;
                    for (int index = 0; index < pairCount; index++)
                    {
                        int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1;
                        int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1;
                        bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType;
                        bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor;
                        if (typeOk && colorOk)
                        {
                            priority = index;
                            return true;
                        }
                    }
                    return false;
                }

                bool MatchesZ(Entity entity)
                {
                    if (player == null || effectiveMaxZ < 0)
                        return true;
                    Entity zEntity = entity;
                    if (entity is Item && containerId > 1)
                        zEntity = _world.Get(unchecked((uint)containerId)) ?? entity;
                    return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ;
                }

                foreach (Item item in _world.Items.Values)
                {
                    // Notoriety is a Mobile-only property: a notoriety-filtered list
                    // must never silently return an Item.
                    if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority)
                        // MatchesZ below applies the explicit maxZ override. Do not
                        // pre-filter ground items using the runtime's default Z.
                        || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false)
                        || !MatchesZ(item))
                        continue;
                    candidates.Add((item, priority, item.Distance));
                }

                if (IsGroundFindContainer(containerId))
                {
                    foreach (Mobile mobile in _world.Mobiles.Values)
                    {
                        if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority)
                            || mobile.Distance > effectiveRange || !MatchesZ(mobile)
                            || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag))
                            continue;
                        candidates.Add((mobile, priority, mobile.Distance));
                    }
                }

                IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest
                    ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority)
                        .ThenBy(candidate => candidate.Entity.Serial)
                    : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial);

                foreach (var (entity, _, _) in ordered)
                {
                    if (entity is Item item) RegisterFound(item);
                    else if (entity is Mobile mobile) RegisterFound(mobile);
                }
                return _findItem;
            });
        }
```

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

<a id="helper-c1b48f77d1413e6a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::IsIgnored`

Возвращает значение выражения ниже.

**Параметры:** `entity`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2576`.

`bool IsIgnored(Entity entity)`

**Результат:** `bool`.

**Вызовы:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
bool IsIgnored(Entity entity) => !includeIgnored

                    && entity != null

                    && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue));
```

<a id="helper-c9d14589ade89e8a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatScriptPrintText`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string message`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2051`.

`internal static string FormatScriptPrintText(string message)`

**Результат:** `string`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal static string FormatScriptPrintText(string message) => message ?? string.Empty;
```


<a id="helper-c945c64a1da5990f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int index`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3061`.

`public string[] GetGumpShortLines(int index)`

**Результат:** `string[]`.

**Вызовы:**

- `Invoke`
- `ServerGumpsUnsafe().ElementAtOrDefault`
- `ServerGumpsUnsafe`
- `Array.Empty<string>`
- `Descendants(gump)

                .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control))

                .Select(DescribeControl).ToArray`
- `Descendants(gump)

                .Where(control => !string.IsNullOrWhiteSpace(GetControlText(control)) || IsButtonControl(control))

                .Select`
- `Descendants(gump)

                .Where`
- `Descendants`
- `string.IsNullOrWhiteSpace`
- `GetControlText`
- `IsButtonControl`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int x, int y, int map`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3571`.

`public int[] GetLandscapeTile(int x, int y, int map)`

**Результат:** `int[]`.

**Условия:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land land`

**Вызовы:**

- `Invoke`
- `Error`
- `Array.Empty<int>`
- `_world.Map.GetTile`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:860`.

`public int GetTargetCursorId()`

**Результат:** `int`.

**Вызовы:**

- `Invoke`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```


<a id="helper-c5cd94bf01b57ed6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Action callback`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4350`.

`private void Invoke(Action callback)`

**Результат:** `void`.

**Вызовы:**

- `_manager.InvokeOnGameThread`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void Invoke(Action callback) => _manager.InvokeOnGameThread(() =>
        {
            using var context = new ScriptGameActionContext(_world, _csharpState);
            callback();
        }, _cancellationToken);
```


<a id="helper-c9ef04ed1d7c0381"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsButtonControl`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Control control`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4286`.

`private static bool IsButtonControl(Control control)`

**Результат:** `bool`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static bool IsButtonControl(Control control) => control is Button || control is SessionGumpControl { IsButton: true };
```


<a id="helper-cb32827cbd39bb26"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:561`.

`public int IsDead(int id)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `_world.Get`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```


<a id="helper-c5014b34d35385e7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:336`.

`public int IsOnline()`

**Результат:** `int`.

**Вызовы:**

- `Invoke`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => Invoke(() =>

            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0

        );
```


<a id="helper-c82fb3eb29d3bb12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:562`.

`public int IsVisible(int id)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `_world.Get`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsVisible(int id) => Invoke(() =>

        {

            Entity entity = _world.Get(unchecked((uint)id));

            return entity != null && entity.CanDraw && !entity.IsHidden ? 1 : 0;

        });
```


<a id="helper-c158e4d8b9491df4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:780`.

`public int Mount(int id)`

**Результат:** `int`.

**Вызовы:**

- `Invoke`
- `_manager.MountRequests.Request`
- `NetClient.Socket.Send_UseObjectRequest`
- `MountedLayerSerialUnsafe`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Mount(int id) => Invoke(() =>

        {

            _manager.MountRequests.Request(

                _world, unchecked((uint)id), mount: true,

                // Mounting must bypass the UI double-click policy.  Packet 0x06

                // is the official server-side use-object request.

                serial => NetClient.Socket.Send_UseObjectRequest(serial), Environment.TickCount64);

            return MountedLayerSerialUnsafe();

        });
```


<a id="helper-c56729f69408ad67"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveContainerItems`

Проверяет условия ниже и возвращает показанный результат.

**Параметры:** `sourceContainerId`, `type`, `color`, `targetContainerId`, `x`, `y`, `z`, `delayMs`, `allowGround`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1287`.

`private (int Selected, int Sent) MoveContainerItems(int sourceContainerId, int type, int color,

            int targetContainerId, int x, int y, int z, int delayMs, bool allowGround = true)`

**Результат:** `(int Selected, int Sent)`.

**Результат:** `(0, 0)`; `(items.Length, moved)`.

**Вызовы:** `Error`, `Invoke`, `Wait`, `Math.Max`.

**Условия:** `sourceContainerId == 0 || sourceContainerId == targetContainerId

                || (targetContainerId == 0 && (!allowGround || x < 0 || y < 0))`; `sent`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string file`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1904`.

`public int PlayWav(string file)`

**Результат:** `int`.

**Условия:**

- `!File.Exists(path)`
- `!sound.Play()`

**Вызовы:**

- `Path.IsPathRooted`
- `Path.Combine`
- `File.Exists`
- `Error`
- `File.OpenRead`
- `SoundEffect.FromStream`
- `_sounds[0].Dispose`
- `_sounds.RemoveAt`
- `_sounds.Add`
- `sound.Play`
- `sound.Dispose`
- `_sounds.Remove`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int PoisonResistance`

**Результат:** `int`.

**Вызовы:**

- `Invoke`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int PoisonResistance => Invoke(() => CurrentPlayer?.PoisonResistance ?? 0);
```


<a id="helper-c717484eee38f833"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int color, string msg`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2054`.

`public void Print(int color, string msg)`

**Результат:** `void`.

**Вызовы:**

- `PrintClientMessage`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(int color, string msg) => PrintClientMessage((ushort)color, msg);
```


<a id="helper-c9d10f51d414e453"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2352`.

`public void RequestStats(int id)`

**Результат:** `void`.

**Вызовы:**

- `Invoke`
- `GameActions.RequestMobileStatus`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void RequestStats(int id) => Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
```


<a id="helper-ca8591b9bc40b00a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Gump gump, int triggerId, string missingMessage`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3029`.

`private int SendGumpButtonUnsafe(Gump gump, int triggerId, string missingMessage)`

**Результат:** `int`.

**Условия:**

- `gump == null || gump.IsDisposed || gump.ServerSerial == 0`
- `!string.IsNullOrWhiteSpace(missingMessage)`
- `ReferenceEquals(_selectedServerGump, gump)`

**Вызовы:**

- `string.IsNullOrWhiteSpace`
- `Error`
- `gump.OnButtonClick`
- `ReferenceEquals`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int enabled`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:463`.

`public void SetAutoReconnect(int enabled)`

**Результат:** `void`.

**Условия:**

- `_world.SessionControl is { } session`

**Вызовы:**

- `Invoke`
- `Settings.GlobalSettings.Save`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int direction, bool running`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3518`.

`public int Step(int direction, bool running)`

**Результат:** `int`.

**Условия:**

- `result == STEP_QUEUE_OVERFLOW`
- `result == STEP_QUEUE_CLIENT_BLOCKED`
- `result < 0`
- `result == STEP_QUEUE_TURN_ONLY`

**Вызовы:**

- `QueueStep`
- `Invoke`
- `ReferenceEquals`
- `walker.GetDenyGeneration`
- `walker.GetConfirmGeneration`
- `Wait`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2030`.

`public void TextClose()`

**Результат:** `void`.

**Вызовы:**

- `Invoke`
- `UIManager.GetGump<YokoTextWindowGump>`
- `.Dispose`
- `ReportStatus`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string account, string server`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:127`.

`public static string[] GetKnownCharacters(string account, string server)`

**Результат:** `string[]`.

**Вызовы:**

- `_knownCharacters.TryGetValue`
- `values.ToArray`
- `Array.Empty<string>`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:792`.

`internal void RemoveUserStatic(int id)`

**Результат:** `void`.

**Вызовы:**

- `_userStatics.TryRemove`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal void RemoveUserStatic(int id) => _userStatics.TryRemove(id, out _);
```


<a id="helper-cbc72c0261a8d1b6"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetJournalLength`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int length`

**Источник:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:732`.

`internal void SetJournalLength(int length)`

**Результат:** `void`.

**Вызовы:**

- `Math.Clamp`
- `JournalManager.SetYokoHistoryLimit`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
internal void SetJournalLength(int length)

        {

            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);

            JournalManager.SetYokoHistoryLimit(_journalLength);

        }
```


<a id="helper-c27bb2a862356f8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue name, InjectionValue objectRawId`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3916`.

`public void AddObject(InjectionValue name, InjectionValue objectRawId)`

**Результат:** `void`.

**Вызовы:**

- `ObjectChecked`
- `AddObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```


<a id="helper-c6b2d2eeab816add"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id, int color, string msg`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5457`.

`public void CharPrint(int id, int color, string msg)`

**Результат:** `void`.

**Вызовы:**

- `bridge.CharPrint`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```


<a id="helper-c37e2908ba1bbb7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int value, int standardMinimum`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2503`.

`private static int ClampMoveTimer(int value, int standardMinimum)`

**Результат:** `int`.

**Вызовы:**

- `Math.Max`
- `Math.Min`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static int ClampMoveTimer(int value, int standardMinimum) => Math.Max(standardMinimum, Math.Min(2000, value));
```


<a id="helper-c3c0e744ec0ddecc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4035`.

`public void Click(int id)`

**Результат:** `void`.

**Вызовы:**

- `bridge.Click`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Click(int id) => bridge.Click(id);
```


<a id="helper-c93867236dc9ea37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue actionIndex, InjectionValue id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4050`.

`public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)`

**Результат:** `void`.

**Вызовы:**

- `bridge.ClientMarkChar`
- `NumberConversions.ToInt`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```


<a id="helper-cd31cbfe4370e6c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CloseHandle`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5390`.

`public void CloseHandle()`

**Результат:** `void`.

**Вызовы:**

- `bridge.CloseHandle`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```


<a id="helper-cb2465bf4d86e068"></a>
## `InjectionScript.Runtime.InjectionApiUO.DispatchLegacyEvents`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6219`.

`private void DispatchLegacyEvents()`

**Результат:** `void`.

**Условия:**

- `dispatchingLegacyEvents || legacyEvents.Count == 0`
- `!triggered`
- `!string.IsNullOrWhiteSpace(subscription.Handler) && bridge.SubExists(subscription.Handler)`
- `!subscription.Repeat`

**Вызовы:**

- `legacyEvents.Values.ToArray`
- `subscription.Name.ToLowerInvariant`
- `bridge.Dead`
- `bridge.GetHP`
- `(bridge.GetMobiles() ?? Array.Empty<int>())

                                .Where`
- `bridge.GetMobiles`
- `Array.Empty<int>`
- `current.Any`
- `subscription.KnownMobiles.Contains`
- `subscription.KnownMobiles.Clear`
- `subscription.KnownMobiles.Add`
- `string.IsNullOrWhiteSpace`
- `bridge.SubExists`
- `bridge.Exec`
- `legacyEvents.Remove`

Полный код сохранён в файле источника; ниже приведены точные фрагменты.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private void DispatchLegacyEvents()
        {
            if (dispatchingLegacyEvents || legacyEvents.Count == 0)
                return;

            dispatchingLegacyEvents = true;
            try
            {
// …
                    if (!triggered)
// …
                    if (!string.IsNullOrWhiteSpace(subscription.Handler) && bridge.SubExists(subscription.Handler))
// …
                    if (!subscription.Repeat)
// …
                    }
                }
            }
            finally
            {
                dispatchingLegacyEvents = false;
            }
        }
```


<a id="helper-cc6e7d40a0e0de3f"></a>
## `InjectionScript.Runtime.InjectionApiUO.EnumerateUseTypeItems`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int container`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4168`.

`private IEnumerable<int> EnumerateUseTypeItems(int container)`

**Результат:** `IEnumerable<int>`.

**Условия:**

- `container == 1`
- `root <= 0`
- `id <= 0 || !visited.Add(id)`

**Вызовы:**

- `bridge.GetWorldItems`
- `Array.Empty<int>`
- `pending.Push`
- `visited.Add`
- `pending.Pop`
- `bridge.GetContent`
- `result.Add`

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1239`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeprintformattedjournal): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(4)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<a id="helper-c03cec55412ccfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1738`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclearmapfigures): `bridge.ClearMapFigures()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<a id="helper-cf53488cc8e74306"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1778`.

**Результат:** `InjectionValue.Unit`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<a id="helper-cd6115196f08b7e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1314`.

**Результат:** `new InjectionValue(bridge.ClientPath)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientpath): `bridge.ClientPath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<a id="helper-c42afa26aa1b7747"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1913`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<a id="helper-ce33b78a55472106"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2016`.

**Результат:** `new InjectionValue(DecodeEasyUoId(Text(0)))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuodecodeeasyuoid): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<a id="helper-c8671ba0e30df4a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1382`.

**Результат:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindVertical())`.

**Условия:** `arguments.Length > 0`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesetfindvertical): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a id="helper-c73e33b424a5fa35"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1425`.

**Результат:** `new InjectionValue(bridge.GetTooltip(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](RU-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgegettooltip): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<a id="helper-c35942ad08c6c1e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1495`.

**Результат:** `new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetmaxmana): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<a id="helper-cdfc110d7103dbb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1576`.

**Результат:** `new InjectionValue(bridge.ContainerOf(Arg(0)))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<a id="helper-c4186dd529d7b722"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1920`.

**Результат:** `InjectionValue.Unit`.

**Условия:** `hasStream && !(arguments[1].Object is MemoryStreamObject)`; `!hasStream`; `arguments[1].Object is MemoryStreamObject memoryStream`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgehttprequest): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](RU-Runtime-Helpers-6#injectionscriptruntimeobjecttypesmemorystreamobjectreplacebytes): `memoryStream.ReplaceBytes(raw)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1501`.

**Результат:** `new InjectionValue(bridge.Luck)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeluck): `bridge.Luck`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<a id="helper-cb77bbb81037f93d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1699`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgestopmoving): `bridge.StopMoving()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<a id="helper-cdc90c06e994f906"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1533`.

**Результат:** `new InjectionValue(ReadPredictedCoordinate(0))`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<a id="helper-c6ffe5e0aa185b36"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1316`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgesetautoreconnect): `bridge.SetAutoReconnect(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setarstatus": bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-c95131d0d6e60f0d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1829`.

**Результат:** `InjectionValue.Unit`.

**Условия:** `type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

Внутренний код реализации, не самостоятельный скрипт.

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

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1312`.

**Результат:** `new InjectionValue(bridge.CurrentProfilePath)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgecurrentprofilepath): `bridge.CurrentProfilePath`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<a id="helper-c9871fdc0f4a45d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1373`.

**Результат:** `new InjectionValue(bridge.Stamina)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "stam": return new InjectionValue(bridge.Stamina);
```

<a id="helper-cf55c9559afdaa21"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1636`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](RU-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgewaittargetobject): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-ca2bf5c629352996"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1271`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgewaitmenu): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a id="helper-cef153fea5fceef5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1654`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuowaittargettile): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<a id="helper-cdc8797b38537800"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2024`.

**Результат:** `InjectionValue.Unit`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuowaitwithevents): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-c09f3f2ebc4b068c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2924`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", LegacyList("AddFindList")))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliaslegacylist): `LegacyList("AddFindList")`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "infofindlist": SystemMessage(string.Join(" | ", LegacyList("AddFindList"))); break;
```

<a id="helper-c0d3da23d94e3998"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3018`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<a id="helper-c9cec2dc5efa45f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Ветка обрабатывает только указанное имя команды.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3021`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeresetprofile): `bridge.ResetProfile()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<a id="helper-c40cf04bc1df54c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue stateFilter, InjectionValue rangeFilter`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3777`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter)`

**Результат:** `int`.

**Вызовы:**

- `FindMobile`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-c646d91f9c8089a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindPortableTiles::ScanSlice`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2414`.

`void ScanSlice()`

**Результат:** `void`.

**Вызовы:** `Stopwatch.GetTimestamp`, `bridge.GetLandscapeTile`, `wanted.Contains`, `result.Add`, `bridge.GetStaticTiles`.

**Условия:** `map != bridge.WorldNumber`; `cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000`; `!statics`; `tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0]))`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue nameValue, InjectionValue value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3396`.

`public void GListSet(InjectionValue nameValue, InjectionValue value)`

**Результат:** `void`.

**Условия:**

- `index >= 0`

**Вызовы:**

- `nameValue.ToString`
- `globalList.FindIndex`
- `pair.Key.Equals`
- `globalList.Add`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3730`.

`public string GetName(int id)`

**Результат:** `string`.

**Вызовы:**

- `bridge.GetName`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```


<a id="helper-cb7addcb2c79b773"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string amount, string id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4490`.

`public int Grab(string amount, string id)`

**Результат:** `int`.

**Вызовы:**

- `CompactGrab`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```


<a id="helper-c16646f8f796896c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue id, InjectionValue stateValue`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5341`.

`public void Ignore(InjectionValue id, InjectionValue stateValue)`

**Результат:** `void`.

**Условия:**

- `enabled`

**Вызовы:**

- `GetObject`
- `NumberConversions.ToInt`
- `stateValue.String.Equals`
- `bridge.Ignore`
- `bridge.Unignore`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3759`.

`public int IsNpc()`

**Результат:** `int`.

**Вызовы:**

- `IsNpc`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```


<a id="helper-c6ff602978ef5c0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4596`.

`public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)`

**Результат:** `int`.

**Вызовы:**

- `CompactMoveItem`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```


<a id="helper-cd2f61ecfb215ff7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4046`.

`public void ReceiveObjectName(InjectionValue id)`

**Результат:** `void`.

**Вызовы:**

- `bridge.ReceiveObjectName`
- `GetObject`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```


<a id="helper-c9f216be81e799dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetDress`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5717`.

`public void SetDress(string name)`

**Результат:** `void`.

**Вызовы:**

- `SetEquip`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```


<a id="helper-c1620738aec3f638"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int delayms`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5703`.

`public void SetDressSpeed(int delayms)`

**Результат:** `void`.

**Вызовы:**

- `Math.Max`
- `Math.Min`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```


<a id="helper-cd2c5ac597adcd0a"></a>
## `InjectionScript.Runtime.InjectionApiUO.SkillVal`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string skillName`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5919`.

`public int SkillVal(string skillName)`

**Результат:** `int`.

**Вызовы:**

- `SkillVal`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```


<a id="helper-c869807c1683b0ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextPrint`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string text`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5436`.

`public void TextPrint(string text)`

**Результат:** `void`.

**Вызовы:**

- `bridge.TextPrint`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```


<a id="helper-c195d1df47f93812"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToArray`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `IEnumerable<int> values`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6460`.

`private static InjectionValue ToArray(IEnumerable<int> values)`

**Результат:** `InjectionValue`.

**Вызовы:**

- `(values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray`
- `(values ?? Array.Empty<int>()).Select`
- `Array.Empty<int>`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
private static InjectionValue ToArray(IEnumerable<int> values)

            => new InjectionValue((values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-cfd336780e1cc50d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6106`.

`public void Track()`

**Результат:** `void`.

**Вызовы:**

- `Track`
- `GetX`
- `GetY`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```


<a id="helper-cad298ba9bb0c0ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string type`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4088`.

`public int UseType(string type)`

**Результат:** `int`.

**Вызовы:**

- `UseType`
- `ResolveType`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```


<a id="helper-c58b187a00fd3fc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue type, InjectionValue color`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4347`.

`public void WaitTargetGround(InjectionValue type, InjectionValue color)`

**Результат:** `void`.

**Условия:**

- `item <= 0`

**Вызовы:**

- `bridge.FindType`
- `ResolveType`
- `NumberConversions.ToInt`
- `SystemMessage`
- `bridge.CancelNextTarget`
- `bridge.WaitTargetObject`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue x, InjectionValue y, InjectionValue z`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4320`.

`public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)`

**Результат:** `void`.

**Вызовы:**

- `WaitTargetTile`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```


<a id="helper-ce2381fc2620aeb5"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int startTime, int maxDelay, string text, int equals, int ignoreCase`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5539`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)`

**Результат:** `void`.

**Вызовы:**

- `WaitingForJournalText`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```


<a id="helper-c266c0e309441c25"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `InjectionValue delay`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3439`.

`public int WaitingForMenu(InjectionValue delay)`

**Результат:** `int`.

**Вызовы:**

- `WaitingForMenu`

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```


<a id="helper-c7580d9a1421cf06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Weight`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `Параметров нет.`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4019`.

`public int Weight()`

**Результат:** `int`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```


<a id="helper-c5537f2d211ea9d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:364`.

`values`

**Результат:** `values`.

**Вызовы:** `FindMobile`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(values[0], values[1], values[2], values[3])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a id="helper-c5e273cf908a5395"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Результат:** `bridge.Armor`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](RU-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgearmor): `bridge.Armor`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-cf70a7a4f293c135"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**Результат:** `bridge.EnergyResistance`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeenergyresistance): `bridge.EnergyResistance`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-c761fc769fa9a1d3"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1024`.

**Результат:** `bridge.GetHP(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegethp): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

<a id="helper-ccadf3846778b17a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:635`.

`values`

**Результат:** `values`.

**Результат:** `new InjectionValue(CompactInJournal(values))`.

**Вызовы:** `CompactInJournal`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactinjournal): `CompactInJournal(values)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a id="helper-c58ba8b32c9a0765"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1025`.

**Результат:** `bridge.GetMaxHP(bridge.Self)`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmaxhp): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-ca87f1a438835003"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1069`.

**Результат:** `bridge.IsOnline()`.

**Вызовы:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

<a id="helper-c7460e4e98ab99f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Возвращает значение выражения ниже.

**Параметры:** Параметров нет.

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Вызовы:** `getter`, `GetObject`.

**Вызовы:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-c203c9d1727f4137"></a>
## `InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string command`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:347`.

`private static string NormalizeConsoleAlias(string command)`

**Результат:** `string`.

**Условия:**

- `command.Equals("sayu", StringComparison.OrdinalIgnoreCase)`
- `command.Equals("closeuo", StringComparison.OrdinalIgnoreCase)`
- `command.Equals("CountOnGround", StringComparison.OrdinalIgnoreCase)`
- `command.Equals("clearignorelist", StringComparison.OrdinalIgnoreCase)`

**Вызовы:**

- `command.Equals`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string value`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:331`.

`private static InjectionValue ToConsoleValue(string value)`

**Результат:** `InjectionValue`.

**Условия:**

- `NumberConversions.TryStr2Int(value, out int number)`
- `double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out double decimalNumber)`

**Вызовы:**

- `NumberConversions.TryStr2Int`
- `double.TryParse`

Внутренний код реализации, не самостоятельный скрипт.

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

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `int id`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:79`.

`public static string ToHex(int id)`

**Результат:** `string`.

**Вызовы:**

—

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public static string ToHex(int id) => $"0x{id:X8}";
```


<a id="helper-c398e54996674988"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Remove`

Выполняет показанные вызовы и обновления состояния.

**Параметры:** `string name`

**Источник:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:88`.

`public void Remove(string name)`

**Результат:** `void`.

**Условия:**

- `items.ContainsKey(name)`
- `notify`

**Вызовы:**

- `items.ContainsKey`
- `items.Remove`
- `.Invoke`

Внутренний код реализации, не самостоятельный скрипт.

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
