[Українська](Runtime-Helpers-C) · [Русский](RU-Runtime-Helpers-C) · [English](EN-Runtime-Helpers-C) · [Deutsch](DE-Runtime-Helpers-C) · [Français](FR-Runtime-Helpers-C) · [Italiano](IT-Runtime-Helpers-C) · [Español](ES-Runtime-Helpers-C) · [繁體中文](ZH-TW-Runtime-Helpers-C) · [日本語](JA-Runtime-Helpers-C) · [한국어](KO-Runtime-Helpers-C)

# 補助関数 C

内部実装のコードです。単独のスクリプトとして実行できません。

<a id="helper-caa7d4eeab0ee40d"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:416`.

**結果:** `true`.

**条件:** `Exists(called)`; `events is ICSharpScriptHost host && host.HasCSharpScript(called)`.

**呼び出し:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](JA-Runtime-Helpers-8#classicuocsharpcsharpcallbacksexists): `Exists(called)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `object? value`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:342`.

`private static bool Flag(object? value)`

**結果:** `bool`.

**呼び出し:**

- `NumberConversions.ToInt`
- `CSharpScriptGlobals.ToNative`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static bool Flag(object? value) => NumberConversions.ToInt(CSharpScriptGlobals.ToNative(value)) != 0;
```


<a id="helper-c49046fb0849f0a1"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.Checkpoint`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:82`.

`public void Checkpoint()`

**結果:** `void`.

**呼び出し:**

- `Verify`
- `Callbacks.Process`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Checkpoint()
    {
        Verify();
        Callbacks.Process();
    }
```


<a id="helper-cd6399ec010df0cb"></a>
## `ClassicUO.Game.GameActions.CastSpell`

示された呼び出しと状態更新を実行します。

**引数:** `int index`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:797`.

`public static void CastSpell(int index)`

**結果:** `void`.

**条件:**

- `index >= 0`

**呼び出し:**

- `.BeginLocalCast`
- `Socket.Send_CastSpell`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `PlayerMobile player, bool war`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:30`.

`public static void RequestWarMode(PlayerMobile player, bool war)`

**結果:** `void`.

**条件:**

- `!player.IsDead && Client.Game?.Audio is { } audio`
- `war && ProfileManager.CurrentProfile != null && ProfileManager.CurrentProfile.EnableMusic`
- `!war`

**呼び出し:**

- `audio.PlayMusic`
- `RandomHelper.GetValue`
- `audio.StopWarMusic`
- `Socket.Send_ChangeWarMode`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int id, int graphic, int x, int y, int z, int hue, int map`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3890`.

`public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_manager.AddUserStatic`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>

            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```


<a id="helper-cc35463a1ff678fd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`

示された呼び出しと状態更新を実行します。

**引数:** `int id, int color, string msg`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2071`.

`public void CharPrint(int id, int color, string msg)`

**結果:** `void`.

**呼び出し:**

- `CharPrintEx`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => CharPrintEx(id, color, 3, msg);
```


<a id="helper-c0511d537dcbec22"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`

示された呼び出しと状態更新を実行します。

**引数:** `int timeoutMs`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:341`.

`public int CheckLag(int timeoutMs)`

**結果:** `int`.

**呼び出し:**

- `TryProbeServerPing`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLag(int timeoutMs)

            => TryProbeServerPing(timeoutMs, out _) ? 1 : 0;
```


<a id="helper-c1920a4db418e1d5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3909`.

`public void ClearAutoShopRules()`

**結果:** `void`.

**条件:**

- `profile == null`

**呼び出し:**

- `Invoke`
- `profile.BackNewbieAutoBuyRules.Clear`
- `profile.BackNewbieAutoSellRules.Clear`
- `UIManager.GetGump<OptionsGump>`
- `.SetBackNewbieAutomationEnabled`
- `ProfileManager.SaveCurrentProfile`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:777`.

`public void Click(int id)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `GameActions.SingleClick`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```


<a id="helper-c9210c4308db32c5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:560`.

`public int Dead()`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```


<a id="helper-c21f36c9e1bc73f4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`

示された呼び出しと状態更新を実行します。

**引数:** `int targetContainerId, int x, int y, int z`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1386`.

`public int DropDraggedItem(int targetContainerId, int x, int y, int z)`

**結果:** `int`.

**条件:**

- `item == 0`
- `hold == null || !hold.Enabled || hold.Serial != (uint)item || hold.IsFixedPosition

                    || targetContainerId == item

                    || (targetContainerId > 0 && _world.Get((uint)targetContainerId) == null)`
- `dropped`
- `dropped && State.GrabDelay > 0`

**呼び出し:**

- `Error`
- `Invoke`
- `_world.Get`
- `GameActions.DropItem`
- `Math.Max`
- `Wait`

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の式の値を返します。

**引数:** `types`, `colors`, `containerId`, `range`, `notorieties`, `nearest`, `maxZ`, `includeIgnored`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2553`.

`public int FindList(int[] types, int[] colors, int containerId, int range, int[] notorieties,

            bool nearest, int maxZ, bool includeIgnored)`

**結果:** `int`.

**呼び出し:** `Invoke`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int[] requestedTypes = types ?? Array.Empty<int>(); int[] requestedColors = colors ?? Array.Empty<int>(); // The runtime uses this sentinel for an invalid-only mask. // Removing all negatives below would otherwise turn it into a wildcard. if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0) return 0; int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length); if (pairCount == 0) return 0; int effectiveRange = ResolveFindRange(range); int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ); var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0)); var candidates = new List<(Entity Entity, int Priority, int Distance)>(); PlayerMobile player = _world.Player; bool IsIgnored(Entity entity) => !includeIgnored && entity != null && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue)); bool MatchesPair(Entity entity, out int priority) { priority = int.MaxValue; if (entity == null || entity.IsDestroyed || IsIgnored(entity)) return false; for (int index = 0; index < pairCount; index++) { int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1; int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1; bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType; bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor; if (typeOk && colorOk) { priority = index; return true; } } return false; } bool MatchesZ(Entity entity) { if (player == null || effectiveMaxZ < 0) return true; Entity zEntity = entity; if (entity is Item && containerId > 1) zEntity = _world.Get(unchecked((uint)containerId)) ?? entity; return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ; } foreach (Item item in _world.Items.Values) { // Notoriety is a Mobile-only property: a notoriety-filtered list // must never silently return an Item. if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority) // MatchesZ below applies the explicit maxZ override. Do not // pre-filter ground items using the runtime's default Z. || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false) || !MatchesZ(item)) continue; candidates.Add((item, priority, item.Distance)); } if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority) || mobile.Distance > effectiveRange || !MatchesZ(mobile) || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag)) continue; candidates.Add((mobile, priority, mobile.Distance)); } } IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority) .ThenBy(candidate => candidate.Entity.Serial) : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial); foreach (var (entity, _, _) in ordered) { if (entity is Item item) RegisterFound(item); else if (entity is Mobile mobile) RegisterFound(mobile); } return _findItem; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeinvoke): `Invoke(() => { ResetFindResults(); IgnoreTypeFilter ignoredTypes = State.IgnoreTypeLists.FilterFor(State.SelectedIgnoreList); int[] requestedTypes = types ?? Array.Empty<int>(); int[] requestedColors = colors ?? Array.Empty<int>(); // The runtime uses this sentinel for an invalid-only mask. // Removing all negatives below would otherwise turn it into a wildcard. if (notorieties != null && Array.IndexOf(notorieties, int.MinValue) >= 0) return 0; int pairCount = Math.Max(requestedTypes.Length, requestedColors.Length); if (pairCount == 0) return 0; int effectiveRange = ResolveFindRange(range); int effectiveMaxZ = maxZ < 0 ? Math.Max(0, State.FindVertical) : Math.Max(0, maxZ); var wantedNotorieties = new HashSet<int>((notorieties ?? Array.Empty<int>()).Where(value => value >= 0)); var candidates = new List<(Entity Entity, int Priority, int Distance)>(); PlayerMobile player = _world.Player; bool IsIgnored(Entity entity) => !includeIgnored && entity != null && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue)); bool MatchesPair(Entity entity, out int priority) { priority = int.MaxValue; if (entity == null || entity.IsDestroyed || IsIgnored(entity)) return false; for (int index = 0; index < pairCount; index++) { int wantedType = index < requestedTypes.Length ? requestedTypes[index] : -1; int wantedColor = index < requestedColors.Length ? requestedColors[index] : -1; bool typeOk = wantedType < 0 || wantedType == 0xFFFF || entity.Graphic == (ushort)wantedType; bool colorOk = wantedColor < 0 || wantedColor == 0xFFFF || entity.Hue == (ushort)wantedColor; if (typeOk && colorOk) { priority = index; return true; } } return false; } bool MatchesZ(Entity entity) { if (player == null || effectiveMaxZ < 0) return true; Entity zEntity = entity; if (entity is Item && containerId > 1) zEntity = _world.Get(unchecked((uint)containerId)) ?? entity; return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ; } foreach (Item item in _world.Items.Values) { // Notoriety is a Mobile-only property: a notoriety-filtered list // must never silently return an Item. if (wantedNotorieties.Count > 0 || !MatchesPair(item, out int priority) // MatchesZ below applies the explicit maxZ override. Do not // pre-filter ground items using the runtime's default Z. || !MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false) || !MatchesZ(item)) continue; candidates.Add((item, priority, item.Distance)); } if (IsGroundFindContainer(containerId)) { foreach (Mobile mobile in _world.Mobiles.Values) { if (IsSelfMobile(mobile) || !MatchesPair(mobile, out int priority) || mobile.Distance > effectiveRange || !MatchesZ(mobile) || wantedNotorieties.Count > 0 && !wantedNotorieties.Contains((int)mobile.NotorietyFlag)) continue; candidates.Add((mobile, priority, mobile.Distance)); } } IEnumerable<(Entity Entity, int Priority, int Distance)> ordered = nearest ? candidates.OrderBy(candidate => candidate.Distance).ThenBy(candidate => candidate.Priority) .ThenBy(candidate => candidate.Entity.Serial) : candidates.OrderBy(candidate => candidate.Priority).ThenBy(candidate => candidate.Entity.Serial); foreach (var (entity, _, _) in ordered) { if (entity is Item item) RegisterFound(item); else if (entity is Mobile mobile) RegisterFound(mobile); } return _findItem; })`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetFindResults`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeresetfindresults): `ResetFindResults()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeresolvefindrange): `ResolveFindRange(range)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::IsIgnored`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgefindlistisignored): `IsIgnored(entity)`.
- [`ClassicUO.Game.World.Get`](JA-Runtime-Helpers-2#classicuogameworldget): `_world.Get(unchecked((uint)containerId))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchespair): `MatchesPair(item, out int priority)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MatchesFindContainer`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgematchesfindcontainer): `MatchesFindContainer(item, containerId, effectiveRange, containerId == -1, checkVertical: false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchesz): `MatchesZ(item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsGroundFindContainer`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeisgroundfindcontainer): `IsGroundFindContainer(containerId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsSelfMobile`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeisselfmobile): `IsSelfMobile(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesPair`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchespair): `MatchesPair(mobile, out int priority)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgefindlistmatchesz): `MatchesZ(mobile)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(item)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(item)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(mobile)`. オーバーロード候補です。ソースは選択された候補を確定していません。
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`](JA-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeregisterfound): `RegisterFound(mobile)`. オーバーロード候補です。ソースは選択された候補を確定していません。

内部実装のコードです。単独のスクリプトとして実行できません。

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

完全なコードはソースファイルにあります。以下は正確な抜粋です。

<a id="helper-c1b48f77d1413e6a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::IsIgnored`

以下の式の値を返します。

**引数:** `entity`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2576`.

`bool IsIgnored(Entity entity)`

**結果:** `bool`.

**呼び出し:** `State.IgnoredSerials.Contains`, `ignoredTypes.Matches`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
bool IsIgnored(Entity entity) => !includeIgnored

                    && entity != null

                    && (State.IgnoredSerials.Contains(unchecked((int)entity.Serial)) || ignoredTypes.Matches(entity.Graphic, entity.Hue));
```

<a id="helper-c9d14589ade89e8a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatScriptPrintText`

示された呼び出しと状態更新を実行します。

**引数:** `string message`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2051`.

`internal static string FormatScriptPrintText(string message)`

**結果:** `string`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal static string FormatScriptPrintText(string message) => message ?? string.Empty;
```


<a id="helper-c945c64a1da5990f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpShortLines`

示された呼び出しと状態更新を実行します。

**引数:** `int index`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3061`.

`public string[] GetGumpShortLines(int index)`

**結果:** `string[]`.

**呼び出し:**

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

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y, int map`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3571`.

`public int[] GetLandscapeTile(int x, int y, int map)`

**結果:** `int[]`.

**条件:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land land`

**呼び出し:**

- `Invoke`
- `Error`
- `Array.Empty<int>`
- `_world.Map.GetTile`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:860`.

`public int GetTargetCursorId()`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```


<a id="helper-c5cd94bf01b57ed6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`

示された呼び出しと状態更新を実行します。

**引数:** `Action callback`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4350`.

`private void Invoke(Action callback)`

**結果:** `void`.

**呼び出し:**

- `_manager.InvokeOnGameThread`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void Invoke(Action callback) => _manager.InvokeOnGameThread(() =>
        {
            using var context = new ScriptGameActionContext(_world, _csharpState);
            callback();
        }, _cancellationToken);
```


<a id="helper-c9ef04ed1d7c0381"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsButtonControl`

示された呼び出しと状態更新を実行します。

**引数:** `Control control`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4286`.

`private static bool IsButtonControl(Control control)`

**結果:** `bool`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static bool IsButtonControl(Control control) => control is Button || control is SessionGumpControl { IsButton: true };
```


<a id="helper-cb32827cbd39bb26"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:561`.

`public int IsDead(int id)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_world.Get`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```


<a id="helper-c5014b34d35385e7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:336`.

`public int IsOnline()`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => Invoke(() =>

            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0

        );
```


<a id="helper-c82fb3eb29d3bb12"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsVisible`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:562`.

`public int IsVisible(int id)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_world.Get`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsVisible(int id) => Invoke(() =>

        {

            Entity entity = _world.Get(unchecked((uint)id));

            return entity != null && entity.CanDraw && !entity.IsHidden ? 1 : 0;

        });
```


<a id="helper-c158e4d8b9491df4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mount`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:780`.

`public int Mount(int id)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_manager.MountRequests.Request`
- `NetClient.Socket.Send_UseObjectRequest`
- `MountedLayerSerialUnsafe`

内部実装のコードです。単独のスクリプトとして実行できません。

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

以下の条件を確認し、示された結果を返します。

**引数:** `sourceContainerId`, `type`, `color`, `targetContainerId`, `x`, `y`, `z`, `delayMs`, `allowGround`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1287`.

`private (int Selected, int Sent) MoveContainerItems(int sourceContainerId, int type, int color,

            int targetContainerId, int x, int y, int z, int delayMs, bool allowGround = true)`

**結果:** `(int Selected, int Sent)`.

**結果:** `(0, 0)`; `(items.Length, moved)`.

**呼び出し:** `Error`, `Invoke`, `Wait`, `Math.Max`.

**条件:** `sourceContainerId == 0 || sourceContainerId == targetContainerId

                || (targetContainerId == 0 && (!allowGround || x < 0 || y < 0))`; `sent`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `string file`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1904`.

`public int PlayWav(string file)`

**結果:** `int`.

**条件:**

- `!File.Exists(path)`
- `!sound.Play()`

**呼び出し:**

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

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:169`.

`public int PoisonResistance`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int PoisonResistance => Invoke(() => CurrentPlayer?.PoisonResistance ?? 0);
```


<a id="helper-c717484eee38f833"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`

示された呼び出しと状態更新を実行します。

**引数:** `int color, string msg`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2054`.

`public void Print(int color, string msg)`

**結果:** `void`.

**呼び出し:**

- `PrintClientMessage`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Print(int color, string msg) => PrintClientMessage((ushort)color, msg);
```


<a id="helper-c9d10f51d414e453"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestStats`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2352`.

`public void RequestStats(int id)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `GameActions.RequestMobileStatus`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void RequestStats(int id) => Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
```


<a id="helper-ca8591b9bc40b00a"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpButtonUnsafe`

示された呼び出しと状態更新を実行します。

**引数:** `Gump gump, int triggerId, string missingMessage`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3029`.

`private int SendGumpButtonUnsafe(Gump gump, int triggerId, string missingMessage)`

**結果:** `int`.

**条件:**

- `gump == null || gump.IsDisposed || gump.ServerSerial == 0`
- `!string.IsNullOrWhiteSpace(missingMessage)`
- `ReferenceEquals(_selectedServerGump, gump)`

**呼び出し:**

- `string.IsNullOrWhiteSpace`
- `Error`
- `gump.OnButtonClick`
- `ReferenceEquals`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int enabled`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:463`.

`public void SetAutoReconnect(int enabled)`

**結果:** `void`.

**条件:**

- `_world.SessionControl is { } session`

**呼び出し:**

- `Invoke`
- `Settings.GlobalSettings.Save`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int direction, bool running`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3518`.

`public int Step(int direction, bool running)`

**結果:** `int`.

**条件:**

- `result == STEP_QUEUE_OVERFLOW`
- `result == STEP_QUEUE_CLIENT_BLOCKED`
- `result < 0`
- `result == STEP_QUEUE_TURN_ONLY`

**呼び出し:**

- `QueueStep`
- `Invoke`
- `ReferenceEquals`
- `walker.GetDenyGeneration`
- `walker.GetConfirmGeneration`
- `Wait`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2030`.

`public void TextClose()`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `UIManager.GetGump<YokoTextWindowGump>`
- `.Dispose`
- `ReportStatus`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `string account, string server`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/LastCharacterManager.cs:127`.

`public static string[] GetKnownCharacters(string account, string server)`

**結果:** `string[]`.

**呼び出し:**

- `_knownCharacters.TryGetValue`
- `values.ToArray`
- `Array.Empty<string>`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:792`.

`internal void RemoveUserStatic(int id)`

**結果:** `void`.

**呼び出し:**

- `_userStatics.TryRemove`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void RemoveUserStatic(int id) => _userStatics.TryRemove(id, out _);
```


<a id="helper-cbc72c0261a8d1b6"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetJournalLength`

示された呼び出しと状態更新を実行します。

**引数:** `int length`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:732`.

`internal void SetJournalLength(int length)`

**結果:** `void`.

**呼び出し:**

- `Math.Clamp`
- `JournalManager.SetYokoHistoryLimit`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void SetJournalLength(int length)

        {

            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);

            JournalManager.SetYokoHistoryLimit(_journalLength);

        }
```


<a id="helper-c27bb2a862356f8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddObject`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue name, InjectionValue objectRawId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3916`.

`public void AddObject(InjectionValue name, InjectionValue objectRawId)`

**結果:** `void`.

**呼び出し:**

- `ObjectChecked`
- `AddObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```


<a id="helper-c6b2d2eeab816add"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

示された呼び出しと状態更新を実行します。

**引数:** `int id, int color, string msg`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5457`.

`public void CharPrint(int id, int color, string msg)`

**結果:** `void`.

**呼び出し:**

- `bridge.CharPrint`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```


<a id="helper-c37e2908ba1bbb7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`

示された呼び出しと状態更新を実行します。

**引数:** `int value, int standardMinimum`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2503`.

`private static int ClampMoveTimer(int value, int standardMinimum)`

**結果:** `int`.

**呼び出し:**

- `Math.Max`
- `Math.Min`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static int ClampMoveTimer(int value, int standardMinimum) => Math.Max(standardMinimum, Math.Min(2000, value));
```


<a id="helper-c3c0e744ec0ddecc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Click`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4035`.

`public void Click(int id)`

**結果:** `void`.

**呼び出し:**

- `bridge.Click`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Click(int id) => bridge.Click(id);
```


<a id="helper-c93867236dc9ea37"></a>
## `InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue actionIndex, InjectionValue id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4050`.

`public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)`

**結果:** `void`.

**呼び出し:**

- `bridge.ClientMarkChar`
- `NumberConversions.ToInt`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```


<a id="helper-cd31cbfe4370e6c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CloseHandle`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5390`.

`public void CloseHandle()`

**結果:** `void`.

**呼び出し:**

- `bridge.CloseHandle`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```


<a id="helper-cb2465bf4d86e068"></a>
## `InjectionScript.Runtime.InjectionApiUO.DispatchLegacyEvents`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6219`.

`private void DispatchLegacyEvents()`

**結果:** `void`.

**条件:**

- `dispatchingLegacyEvents || legacyEvents.Count == 0`
- `!triggered`
- `!string.IsNullOrWhiteSpace(subscription.Handler) && bridge.SubExists(subscription.Handler)`
- `!subscription.Repeat`

**呼び出し:**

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

完全なコードはソースファイルにあります。以下は正確な抜粋です。

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4168`.

`private IEnumerable<int> EnumerateUseTypeItems(int container)`

**結果:** `IEnumerable<int>`.

**条件:**

- `container == 1`
- `root <= 0`
- `id <= 0 || !visited.Add(id)`

**呼び出し:**

- `bridge.GetWorldItems`
- `Array.Empty<int>`
- `pending.Push`
- `visited.Add`
- `pending.Pop`
- `bridge.GetContent`
- `result.Add`

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1239`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeprintformattedjournal): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(4)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<a id="helper-c03cec55412ccfa2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1738`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclearmapfigures): `bridge.ClearMapFigures()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<a id="helper-cf53488cc8e74306"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1778`.

**結果:** `InjectionValue.Unit`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "cleargumpsignore":

                    state.IgnoredGumpIds.Clear(); state.IgnoredGumpSerials.Clear(); return InjectionValue.Unit;
```

<a id="helper-cd6115196f08b7e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1314`.

**結果:** `new InjectionValue(bridge.ClientPath)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientpath): `bridge.ClientPath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<a id="helper-c42afa26aa1b7747"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1913`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgereplyserverprompt): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<a id="helper-ce33b78a55472106"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2016`.

**結果:** `new InjectionValue(DecodeEasyUoId(Text(0)))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](JA-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuodecodeeasyuoid): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<a id="helper-c8671ba0e30df4a1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1382`.

**結果:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindVertical())`.

**条件:** `arguments.Length > 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgesetfindvertical): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetfindvertical): `bridge.GetFindVertical()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a id="helper-c73e33b424a5fa35"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1425`.

**結果:** `new InjectionValue(bridge.GetTooltip(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgegettooltip): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<a id="helper-c35942ad08c6c1e4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1495`.

**結果:** `new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxMana`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetmaxmana): `bridge.GetMaxMana(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmaxmana": return new InjectionValue(bridge.GetMaxMana(Arg(0, bridge.Self)));
```

<a id="helper-cdfc110d7103dbb3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1576`.

**結果:** `new InjectionValue(bridge.ContainerOf(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<a id="helper-c4186dd529d7b722"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1920`.

**結果:** `InjectionValue.Unit`.

**条件:** `hasStream && !(arguments[1].Object is MemoryStreamObject)`; `!hasStream`; `arguments[1].Object is MemoryStreamObject memoryStream`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgehttprequest): `bridge.HttpRequest("GET", Text(0), string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`](JA-Runtime-Helpers-6#injectionscriptruntimeobjecttypesmemorystreamobjectreplacebytes): `memoryStream.ReplaceBytes(raw)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1501`.

**結果:** `new InjectionValue(bridge.Luck)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeluck): `bridge.Luck`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<a id="helper-cb77bbb81037f93d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1699`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgestopmoving): `bridge.StopMoving()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<a id="helper-cdc90c06e994f906"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1533`.

**結果:** `new InjectionValue(ReadPredictedCoordinate(0))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoreadpredictedcoordinate): `ReadPredictedCoordinate(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<a id="helper-c6ffe5e0aa185b36"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1316`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoReconnect`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgesetautoreconnect): `bridge.SetAutoReconnect(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "setarstatus": bridge.SetAutoReconnect(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-c95131d0d6e60f0d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1829`.

**結果:** `InjectionValue.Unit`.

**条件:** `type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1312`.

**結果:** `new InjectionValue(bridge.CurrentProfilePath)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgecurrentprofilepath): `bridge.CurrentProfilePath`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<a id="helper-c9871fdc0f4a45d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1373`.

**結果:** `new InjectionValue(bridge.Stamina)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgestamina): `bridge.Stamina`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "stam": return new InjectionValue(bridge.Stamina);
```

<a id="helper-cf55c9559afdaa21"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1636`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgewaittargetobject): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-ca2bf5c629352996"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1271`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitMenu`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgewaitmenu): `bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "waitmenu": bridge.WaitMenu(arguments.Select(value => value.ToString()).ToArray()); return InjectionValue.Unit;
```

<a id="helper-cef153fea5fceef5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1654`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuowaittargettile): `WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

<a id="helper-cdc8797b38537800"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2024`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuowaitwithevents): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-c09f3f2ebc4b068c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2924`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", LegacyList("AddFindList")))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](JA-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliaslegacylist): `LegacyList("AddFindList")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "infofindlist": SystemMessage(string.Join(" | ", LegacyList("AddFindList"))); break;
```

<a id="helper-c0d3da23d94e3998"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3018`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeopendoor): `bridge.OpenDoor()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<a id="helper-c9cec2dc5efa45f3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3021`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeresetprofile): `bridge.ResetProfile()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<a id="helper-c40cf04bc1df54c0"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue stateFilter, InjectionValue rangeFilter`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3777`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter)`

**結果:** `int`.

**呼び出し:**

- `FindMobile`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```


<a id="helper-c646d91f9c8089a5"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindPortableTiles::ScanSlice`

示された呼び出しと状態更新を実行します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2414`.

`void ScanSlice()`

**結果:** `void`.

**呼び出し:** `Stopwatch.GetTimestamp`, `bridge.GetLandscapeTile`, `wanted.Contains`, `result.Add`, `bridge.GetStaticTiles`.

**条件:** `map != bridge.WorldNumber`; `cells > 0 && Stopwatch.GetTimestamp() - started >= Stopwatch.Frequency / 1000`; `!statics`; `tile.Length >= 2 && (wanted.Count == 0 || wanted.Contains(tile[0]))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(x, y, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](JA-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue nameValue, InjectionValue value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3396`.

`public void GListSet(InjectionValue nameValue, InjectionValue value)`

**結果:** `void`.

**条件:**

- `index >= 0`

**呼び出し:**

- `nameValue.ToString`
- `globalList.FindIndex`
- `pair.Key.Equals`
- `globalList.Add`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3730`.

`public string GetName(int id)`

**結果:** `string`.

**呼び出し:**

- `bridge.GetName`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```


<a id="helper-cb7addcb2c79b773"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

示された呼び出しと状態更新を実行します。

**引数:** `string amount, string id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4490`.

`public int Grab(string amount, string id)`

**結果:** `int`.

**呼び出し:**

- `CompactGrab`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```


<a id="helper-c16646f8f796896c"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id, InjectionValue stateValue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5341`.

`public void Ignore(InjectionValue id, InjectionValue stateValue)`

**結果:** `void`.

**条件:**

- `enabled`

**呼び出し:**

- `GetObject`
- `NumberConversions.ToInt`
- `stateValue.String.Equals`
- `bridge.Ignore`
- `bridge.Unignore`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3759`.

`public int IsNpc()`

**結果:** `int`.

**呼び出し:**

- `IsNpc`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```


<a id="helper-c6ff602978ef5c0f"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItem`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4596`.

`public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)`

**結果:** `int`.

**呼び出し:**

- `CompactMoveItem`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```


<a id="helper-cd2f61ecfb215ff7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4046`.

`public void ReceiveObjectName(InjectionValue id)`

**結果:** `void`.

**呼び出し:**

- `bridge.ReceiveObjectName`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id) => bridge.ReceiveObjectName(GetObject(id), 0);
```


<a id="helper-c9f216be81e799dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetDress`

示された呼び出しと状態更新を実行します。

**引数:** `string name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5717`.

`public void SetDress(string name)`

**結果:** `void`.

**呼び出し:**

- `SetEquip`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetDress(string name)

            => SetEquip(name, dressSets, dressLayers, "Clothing set.");
```


<a id="helper-c1620738aec3f638"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`

示された呼び出しと状態更新を実行します。

**引数:** `int delayms`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5703`.

`public void SetDressSpeed(int delayms)`

**結果:** `void`.

**呼び出し:**

- `Math.Max`
- `Math.Min`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetDressSpeed(int delayms) => state.DressSpeed = Math.Max(10, Math.Min(10_000, delayms));
```


<a id="helper-cd2c5ac597adcd0a"></a>
## `InjectionScript.Runtime.InjectionApiUO.SkillVal`

示された呼び出しと状態更新を実行します。

**引数:** `string skillName`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5919`.

`public int SkillVal(string skillName)`

**結果:** `int`.

**呼び出し:**

- `SkillVal`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```


<a id="helper-c869807c1683b0ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextPrint`

示された呼び出しと状態更新を実行します。

**引数:** `string text`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5436`.

`public void TextPrint(string text)`

**結果:** `void`.

**呼び出し:**

- `bridge.TextPrint`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```


<a id="helper-c195d1df47f93812"></a>
## `InjectionScript.Runtime.InjectionApiUO.ToArray`

示された呼び出しと状態更新を実行します。

**引数:** `IEnumerable<int> values`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6460`.

`private static InjectionValue ToArray(IEnumerable<int> values)`

**結果:** `InjectionValue`.

**呼び出し:**

- `(values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray`
- `(values ?? Array.Empty<int>()).Select`
- `Array.Empty<int>`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static InjectionValue ToArray(IEnumerable<int> values)

            => new InjectionValue((values ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-cfd336780e1cc50d"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6106`.

`public void Track()`

**結果:** `void`.

**呼び出し:**

- `Track`
- `GetX`
- `GetY`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```


<a id="helper-cad298ba9bb0c0ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

示された呼び出しと状態更新を実行します。

**引数:** `string type`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4088`.

`public int UseType(string type)`

**結果:** `int`.

**呼び出し:**

- `UseType`
- `ResolveType`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```


<a id="helper-c58b187a00fd3fc5"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type, InjectionValue color`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4347`.

`public void WaitTargetGround(InjectionValue type, InjectionValue color)`

**結果:** `void`.

**条件:**

- `item <= 0`

**呼び出し:**

- `bridge.FindType`
- `ResolveType`
- `NumberConversions.ToInt`
- `SystemMessage`
- `bridge.CancelNextTarget`
- `bridge.WaitTargetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue x, InjectionValue y, InjectionValue z`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4320`.

`public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)`

**結果:** `void`.

**呼び出し:**

- `WaitTargetTile`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)

            => WaitTargetTile(new InjectionValue(0), x, y, z);
```


<a id="helper-ce2381fc2620aeb5"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

示された呼び出しと状態更新を実行します。

**引数:** `int startTime, int maxDelay, string text, int equals, int ignoreCase`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5539`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)`

**結果:** `void`.

**呼び出し:**

- `WaitingForJournalText`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)

            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```


<a id="helper-c266c0e309441c25"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue delay`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3439`.

`public int WaitingForMenu(InjectionValue delay)`

**結果:** `int`.

**呼び出し:**

- `WaitingForMenu`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay) => WaitingForMenu(delay, InjectionValue.Zero, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```


<a id="helper-c7580d9a1421cf06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Weight`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4019`.

`public int Weight()`

**結果:** `int`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```


<a id="helper-c5537f2d211ea9d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:364`.

`values`

**結果:** `values`.

**呼び出し:** `FindMobile`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](JA-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuofindmobile): `FindMobile(values[0], values[1], values[2], values[3])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a id="helper-c5e273cf908a5395"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetArmor]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**結果:** `bridge.Armor`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgearmor): `bridge.Armor`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-cf70a7a4f293c135"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistEnergy]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**結果:** `bridge.EnergyResistance`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](JA-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeenergyresistance): `bridge.EnergyResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-c761fc769fa9a1d3"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [HP]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1024`.

**結果:** `bridge.GetHP(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegethp): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

<a id="helper-ccadf3846778b17a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [InJournal]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:635`.

`values`

**結果:** `values`.

**結果:** `new InjectionValue(CompactInJournal(values))`.

**呼び出し:** `CompactInJournal`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactInJournal`](JA-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuocompactinjournal): `CompactInJournal(values)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactInJournal(values))
```

<a id="helper-c58ba8b32c9a0765"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1025`.

**結果:** `bridge.GetMaxHP(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmaxhp): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-ca87f1a438835003"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1069`.

**結果:** `bridge.IsOnline()`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](JA-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

<a id="helper-c7460e4e98ab99f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**結果:** `value`.

**結果:** `getter(GetObject(value))`.

**呼び出し:** `getter`, `GetObject`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-c203c9d1727f4137"></a>
## `InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`

示された呼び出しと状態更新を実行します。

**引数:** `string command`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:347`.

`private static string NormalizeConsoleAlias(string command)`

**結果:** `string`.

**条件:**

- `command.Equals("sayu", StringComparison.OrdinalIgnoreCase)`
- `command.Equals("closeuo", StringComparison.OrdinalIgnoreCase)`
- `command.Equals("CountOnGround", StringComparison.OrdinalIgnoreCase)`
- `command.Equals("clearignorelist", StringComparison.OrdinalIgnoreCase)`

**呼び出し:**

- `command.Equals`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `string value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:331`.

`private static InjectionValue ToConsoleValue(string value)`

**結果:** `InjectionValue`.

**条件:**

- `NumberConversions.TryStr2Int(value, out int number)`
- `double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out double decimalNumber)`

**呼び出し:**

- `NumberConversions.TryStr2Int`
- `double.TryParse`

内部実装のコードです。単独のスクリプトとして実行できません。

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

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:79`.

`public static string ToHex(int id)`

**結果:** `string`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static string ToHex(int id) => $"0x{id:X8}";
```


<a id="helper-c398e54996674988"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.Remove`

示された呼び出しと状態更新を実行します。

**引数:** `string name`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:88`.

`public void Remove(string name)`

**結果:** `void`.

**条件:**

- `items.ContainsKey(name)`
- `notify`

**呼び出し:**

- `items.ContainsKey`
- `items.Remove`
- `.Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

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
