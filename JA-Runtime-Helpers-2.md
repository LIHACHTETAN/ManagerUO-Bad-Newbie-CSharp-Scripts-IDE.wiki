[Українська](Runtime-Helpers-2) · [Русский](RU-Runtime-Helpers-2) · [English](EN-Runtime-Helpers-2) · [Deutsch](DE-Runtime-Helpers-2) · [Français](FR-Runtime-Helpers-2) · [Italiano](IT-Runtime-Helpers-2) · [Español](ES-Runtime-Helpers-2) · [繁體中文](ZH-TW-Runtime-Helpers-2) · [日本語](JA-Runtime-Helpers-2) · [한국어](KO-Runtime-Helpers-2)

# 補助関数 2

内部実装のコードです。単独のスクリプトとして実行できません。

<a id="helper-29a2deba6b49fe23"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:431`.

**結果:** `false`; `true`.

**条件:** `words.Length == 0`; `words.Length > offset && Exists(words[offset])`; `words.Length > offset && events is ICSharpScriptHost scriptHost && (offset == 1 || scriptHost.HasCSharpScript(words[offset]))`; `words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)`.

**呼び出し:**
- [`ClassicUO.CSharp.CSharpCallbacks.CommandWords`](JA-Runtime-Helpers-B#classicuocsharpcsharpcallbackscommandwords): `CommandWords(Convert.ToString(arguments[0]) ?? "")`.
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](JA-Runtime-Helpers-8#classicuocsharpcsharpcallbacksexists): `Exists(words[offset])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Start`](JA-Runtime-Helpers-D#classicuocsharpcsharpcallbacksstart): `Start(words[offset], words.Skip(offset + 1).ToArray())`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

<a id="helper-224030bee2c1a030"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:423`.

**結果:** `true`.

**呼び出し:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](JA-Runtime-Helpers-2#classicuocsharpcsharpcallbackssetstateevent): `SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]])`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

<a id="helper-26fe27ab5990004a"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Cancel`

示された呼び出しと状態更新を実行します。

**引数:** `string name`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:217`.

`public bool Cancel(string name)`

**結果:** `bool`.

**呼び出し:**

- `Verify`
- `active.Where(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)).ToArray`
- `active.Where`
- `call.Name.Equals`
- `(name ?? "").Trim`
- `call.Cancellation.Cancel`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public bool Cancel(string name)
    {
        Verify();
        Invocation[] calls;
        lock (sync) calls = active.Where(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)).ToArray();
        foreach (var call in calls)
            try { call.Cancellation.Cancel(); } catch (ObjectDisposedException) { }
        return calls.Length != 0;
    }
```


<a id="helper-2ae3bca7309bde4e"></a>
## `ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`

示された呼び出しと状態更新を実行します。

**引数:** `object?[] arguments`

**ソース:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:344`.

`private void SetStateEvent(object?[] arguments)`

**結果:** `void`.

**条件:**

- `name.Length == 0`
- `!Flag(arguments[1])`
- `sourceName == ""`
- `arguments.Length == 3`

**呼び出し:**

- `EventName`
- `RemoveState`
- `Flag`
- `name.ToLowerInvariant`
- `native`
- `Convert.ToString`
- `NumberConversions.TryStr2Int`
- `HandlerName`
- `name.Equals`
- `ReadMobiles`
- `ReadState`
- `Verify`
- `Subscribe`
- `Trigger`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void SetStateEvent(object?[] arguments)
    {
        string name = EventName(arguments[0]);
        if (name.Length == 0) return;
        RemoveState(name);
        if (!Flag(arguments[1])) return;
        string? sourceName = name.ToLowerInvariant() switch
        {
            "changehitpoints" => "UO.HitPointsChanged", "changemana" => "UO.ManaChanged", "changestamina" => "UO.StaminaChanged",
            "death" or "seenewplayer" => null,
            _ => ""
        };
        if (sourceName == "")
        {
            native("Print", [$"SetEvent: unsupported event '{name}'. Supported: SeeNewPlayer, Death, ChangeHitPoints, ChangeMana, ChangeStamina."]);
            return;
        }
        bool repeat = true;
        string handler = "";
        if (arguments.Length == 3)
        {
            string text = Convert.ToString(arguments[2]) ?? "";
            if (text.Length != 0 && !NumberConversions.TryStr2Int(text, out _) && arguments[2] is not bool)
                handler = HandlerName(arguments[2]);
            else repeat = Flag(arguments[2]);
        }
        if (arguments.Length == 4) { repeat = Flag(arguments[2]); handler = HandlerName(arguments[3]); }
        var state = new StateEvent(name, repeat, handler);
        if (events is null || sourceName is null)
        {
            if (name.Equals("SeeNewPlayer", StringComparison.OrdinalIgnoreCase)) state.Mobiles = ReadMobiles();
            else state.Last = ReadState(name);
        }
        lock (sync)
        {
            Verify();
            if (events is not null && sourceName is not null)
                state.Subscription = Subscribe(sourceName, _ => { Trigger(state); return Task.CompletedTask; });
            stateEvents[name] = state;
        }
    }
```


<a id="helper-2418e6bc305a9571"></a>
## `ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`

示された呼び出しと状態更新を実行します。

**引数:** `BackNewbieItemRule rule, string listId`

**ソース:** `Project_Full/src/ClassicUO.Client/Configuration/BackNewbieRuleList.cs:23`.

`internal static bool BelongsTo(BackNewbieItemRule rule, string listId)`

**結果:** `bool`.

**呼び出し:**

- `string.Equals`
- `string.IsNullOrEmpty`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal static bool BelongsTo(BackNewbieItemRule rule, string listId) => rule != null
            && string.Equals(string.IsNullOrEmpty(rule.ListId) ? DefaultId : rule.ListId,
                listId, StringComparison.Ordinal);
```


<a id="helper-2c1203a400624258"></a>
## `ClassicUO.Game.GameActions.RequestMobileStatus`

示された呼び出しと状態更新を実行します。

**引数:** `World world, uint serial, bool force = false`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:734`.

`public static void RequestMobileStatus(World world, uint serial, bool force = false)`

**結果:** `void`.

**条件:**

- `world.InGame`
- `ent != null`
- `force`
- `ent.HitsRequest >= HitsRequestStatus.Pending`

**呼び出し:**

- `world.Get`
- `SendCloseStatus`
- `SerialHelper.IsValid`
- `Socket.Send_StatusRequest`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static void RequestMobileStatus(World world, uint serial, bool force = false)
        {
            if (world.InGame)
            {
                Entity ent = world.Get(serial);

                if (ent != null)
                {
                    if (force)
                    {
                        if (ent.HitsRequest >= HitsRequestStatus.Pending)
                        {
                            SendCloseStatus(world, serial);
                        }
                    }

                    if (ent.HitsRequest < HitsRequestStatus.Received)
                    {
                        ent.HitsRequest = HitsRequestStatus.Pending;
                        force = true;
                    }
                }

                if (force && SerialHelper.IsValid(serial))
                {
                    //ent = ent ?? World.Player;
                    //ent.AddMessage(MessageType.Regular, $"PACKET SENT: 0x{serial:X8}", 3, 0x34, true, TextType.OBJECT);
                    Socket.Send_StatusRequest(serial);
                }
            }
        }
```


<a id="helper-22a8303679c3cd2e"></a>
## `ClassicUO.Game.GameActions.UsePrimaryAbility`

示された呼び出しと状態更新を実行します。

**引数:** `World world`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:933`.

`public static void UsePrimaryAbility(World world)`

**結果:** `void`.

**条件:**

- `world?.Player == null`
- `((byte) ability & 0x80) == 0`

**呼び出し:**

- `SendAbility`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```


<a id="helper-291d8d111c8c766d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell`

示された呼び出しと状態更新を実行します。

**引数:** `int x, int y, int z, int map, int options`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3784`.

`public int CheckLosCell(int x, int y, int z, int map, int options)`

**結果:** `int`.

**条件:**

- `_world.Map == null || map != _world.MapIndex`
- `algorithm < 1 || algorithm > 4`
- `!overlapsRay`
- `data.IsWindow && allowWindow`

**呼び出し:**

- `Invoke`
- `Math.Max`
- `_world.Map.GetTile`
- `Math.Abs`
- `Blocks`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int CheckLosCell(int x, int y, int z, int map, int options) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

                return 0;



            int algorithm = options & 0xFF;

            if (algorithm < 1 || algorithm > 4)

                algorithm = 3;

            bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0);

            bool allowWindow = algorithm == 4 && (options & 0x400) != 0;



            bool Blocks(StaticTiles data, int tileZ)

            {

                int height = Math.Max(1, (int)data.Height);

                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;

                if (!overlapsRay)

                    return false;

                if (data.IsWindow && allowWindow)

                    return false;

                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;

            }



            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Land land)

                {

                    if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20)

                        return 0;

                    continue;

                }



                if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z))

                    return 0;

                if (tile is Multi multi && Blocks(multi.ItemData, multi.Z))

                    return 0;

                if (tile is Item item && Blocks(item.ItemData, item.Z))

                    return 0;

            }



            return 1;

        });
```


<a id="helper-2a71546cb3d81496"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`

以下の条件を確認し、示された結果を返します。

**引数:** `data`, `tileZ`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3468`.

`bool Blocks(StaticTiles data, int tileZ)`

**結果:** `bool`.

**結果:** `false`; `data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot`.

**呼び出し:** `Math.Max`.

**条件:** `!overlapsRay`; `data.IsWindow && allowWindow`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
bool Blocks(StaticTiles data, int tileZ)

            {

                int height = Math.Max(1, (int)data.Height);

                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;

                if (!overlapsRay)

                    return false;

                if (data.IsWindow && allowWindow)

                    return false;

                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;

            }
```

<a id="helper-2d31e6881aa2ee90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3893`.

`public void ClearUserStatics()`

**結果:** `void`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```


<a id="helper-207c56325672a43e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`

示された呼び出しと状態更新を実行します。

**引数:** `int serial`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1815`.

`public void ClientHide(int serial)`

**結果:** `void`.

**条件:**

- `entity == null || entity.IsDestroyed`
- `entity.Serial == _world.Player?.Serial`

**呼び出し:**

- `Invoke`
- `_world.Get`
- `Error`
- `HideLocally`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ClientHide(int serial) => Invoke(() =>

        {

            Entity entity = _world.Get(unchecked((uint)serial)) as Entity;

            if (entity == null || entity.IsDestroyed)

            {

                Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded.");

                return;

            }

            if (entity.Serial == _world.Player?.Serial)

            {

                Error("UO.ClientHide: refusing to hide the player locally.");

                return;

            }

            HideLocally(entity);

        });
```


<a id="helper-2a4afc6277ef0107"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:430`.

`public void DisconnectClient()`

**結果:** `void`.

**条件:**

- `!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)`
- `_world.SessionControl is { } session`
- `Settings.GlobalSettings.Reconnect`
- `loginScene != null`

**呼び出し:**

- `Invoke`
- `_manager.BeginScriptControlledDisconnect`
- `session.RequestDisconnect`
- `_manager.PrepareForReconnect`
- `Client.Game.GetScene<LoginScene>`
- `NetClient.Socket.Disconnect`
- `.GetScene<GameScene>`
- `.RequestReconnectPreservingYoko`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void DisconnectClient() => Invoke(() =>

        {

            // With AR enabled, let the automatic disconnect pause resume on

            // login. With AR disabled, this worker must reach its own Connect.

            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))

                _manager.BeginScriptControlledDisconnect(_scriptKey);

            if (_world.SessionControl is { } session)

            {

                session.RequestDisconnect();

                _manager.PrepareForReconnect();

                return;

            }

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();



            // Disconnect also cancels any active or in-flight transport.

            NetClient.Socket.Disconnect();

            _manager.PrepareForReconnect();



            // Socket.Disconnect detaches its callback, so it does not trigger

            // GameScene's normal connection-loss handler. Schedule the same

            // preserving transition explicitly when automatic reconnect is on.

            // With AR off, keep the worker alive for a later UO.Connect call.

            if (Settings.GlobalSettings.Reconnect)

                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();

            if (loginScene != null)

            {

                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;

                loginScene.PopupMessage = null;

                loginScene.CurrentLoginStep = LoginSteps.Main;

            }

        });
```


<a id="helper-25c0883e925315b4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dismount`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:790`.

`public int Dismount()`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_manager.MountRequests.Request`
- `NetClient.Socket.Send_UseObjectRequest`
- `MountedLayerSerialUnsafe`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Dismount() => Invoke(() =>

        {

            _manager.MountRequests.Request(

                _world, 0, mount: false,

                serial => NetClient.Socket.Send_UseObjectRequest(serial), Environment.TickCount64);

            return MountedLayerSerialUnsafe();

        });
```


<a id="helper-29d12fb5dad7fb86"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmptyContainer`

示された呼び出しと状態更新を実行します。

**引数:** `int sourceContainerId, int targetContainerId, int delayMs`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1409`.

`public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)`

**結果:** `int`.

**条件:**

- `sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId`
- `!ready`
- `source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null

                        || (!source.IsCorpse && !source.ItemData.IsContainer)`
- `!requested`

**呼び出し:**

- `Invoke`
- `_world.Items.Get`
- `_world.Get`
- `GameActions.DoubleClick`
- `Stopwatch.StartNew`
- `Wait`
- `Error`
- `MoveContainerItems`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)

        {

            if (sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId)

                return 0;

            bool ready = Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source

                && source.ContainerContentsReceived);

            if (!ready)

            {

                bool requested = Invoke(() =>

                {

                    Item source = _world.Items.Get((uint)sourceContainerId);

                    if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null

                        || (!source.IsCorpse && !source.ItemData.IsContainer)) return false;

                    GameActions.DoubleClick(_world, source.Serial);

                    return true;

                });

                if (!requested) return 0;

                var elapsed = Stopwatch.StartNew();

                while (elapsed.ElapsedMilliseconds < 3000)

                {

                    Wait(25);

                    if (Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source

                        && source.ContainerContentsReceived))

                    { ready = true; break; }

                }

                if (!ready)

                {

                    Error("UO.EmptyContainer: no complete container contents arrived within 3000 ms.");

                    return 0;

                }

            }

            var result = MoveContainerItems(sourceContainerId, -1, -1, targetContainerId, -1, -1, 0, delayMs, false);

            return result.Selected > 0 && result.Sent == result.Selected ? 1 : 0;

        }
```


<a id="helper-21164259d1e26d57"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2274`.

`public void EquipLastWeapon()`

**結果:** `void`.

**条件:**

- `_lastRightHand != 0`
- `_lastLeftHand != 0`

**呼び出し:**

- `Equip`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void EquipLastWeapon()

        {

            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);

            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);

        }
```


<a id="helper-285f6e41c91c8444"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`

以下の条件を確認し、示された結果を返します。

**引数:** `entity`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2600`.

`bool MatchesZ(Entity entity)`

**結果:** `bool`.

**結果:** `true`; `Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ`.

**呼び出し:** `_world.Get`, `Math.Abs`.

**条件:** `player == null || effectiveMaxZ < 0`; `entity is Item && containerId > 1`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
bool MatchesZ(Entity entity)

                {

                    if (player == null || effectiveMaxZ < 0)

                        return true;

                    Entity zEntity = entity;

                    if (entity is Item && containerId > 1)

                        zEntity = _world.Get(unchecked((uint)containerId)) ?? entity;

                    return Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ;

                }
```

<a id="helper-218ac297b5b5a7be"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatTileInfo`

示された呼び出しと状態更新を実行します。

**引数:** `GameObject tile, int map`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1244`.

`private static string FormatTileInfo(GameObject tile, int map)`

**結果:** `string`.

**条件:**

- `tile is Land loadedLand`
- `tile is Static loadedStatic`

**呼び出し:**

- `tile.GetType`
- `FormatAvailableScalars`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string FormatTileInfo(GameObject tile, int map)

        {

            string details = $"ObjectType={tile.GetType().Name}\n"

                + $"Graphic/Tile=0x{tile.Graphic:X4} ({tile.Graphic})\n"

                + $"Hue/Colour=0x{tile.Hue:X4} ({tile.Hue})\n"

                + $"X={tile.X} Y={tile.Y} Z={tile.Z} Map={map}\n"

                + $"PriorityZ={tile.PriorityZ}\n"

                + $"Distance={tile.Distance}\n"

                + $"AllowedToDraw={tile.AllowedToDraw}\n"

                + $"AlphaHue={tile.AlphaHue}";

            string report = tile switch

            {

                Land land => details

                    + $"\nName={land.TileData.Name ?? string.Empty}"

                    + $"\nFlags={land.TileData.Flags}"

                    + $"\nIsFlat={!land.IsStretched}"

                    + $"\nNormalLeft={land.NormalLeft}"

                    + $"\nNormalRight={land.NormalRight}"

                    + $"\nNormalTop={land.NormalTop}"

                    + $"\nNormalBottom={land.NormalBottom}"

                    + $"\nMinZ={land.MinZ}"

                    + $"\nAverageZ={land.AverageZ}"

                    + $"\nYOffsets={land.YOffsets}",

                Static staticTile => details

                    + $"\nName={staticTile.ItemData.Name ?? string.Empty}"

                    + $"\nFlags={staticTile.ItemData.Flags}"

                    + $"\nHeight={staticTile.ItemData.Height}"

                    + $"\nIsVegetation={staticTile.IsVegetation}",

                Multi multi => details

                    + $"\nState={multi.State}"

                    + $"\nIsMovable={multi.IsMovable}",

                _ => details

            };

            report += "\n" + FormatAvailableScalars("Tile", tile);

            if (tile is Land loadedLand) report += FormatAvailableScalars("TileData", loadedLand.TileData);

            else if (tile is Static loadedStatic) report += FormatAvailableScalars("TileData", loadedStatic.ItemData);

            return report;

        }
```


<a id="helper-2fc6d2aa3b88d988"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:245`.

`public string GetAltName(int id)`

**結果:** `string`.

**呼び出し:**

- `GetTitle`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetAltName(int id) => GetTitle(id);
```


<a id="helper-2218d689dd4a99fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3958`.

`public int GetAutoBuyDelay()`

**結果:** `int`.

**呼び出し:**

- `Invoke`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetAutoBuyDelay() => Invoke(() => GameplaySettings.BackNewbieAutoBuyDelay);
```


<a id="helper-27a18aa011b7f9f7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`

示された呼び出しと状態更新を実行します。

**引数:** `int containerId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2502`.

`public int[] GetContent(int containerId)`

**結果:** `int[]`.

**呼び出し:**

- `Invoke`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select`
- `_world.Items.Values

            .Where`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray());
```


<a id="helper-2b37a5768fb80c90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`

示された呼び出しと状態更新を実行します。

**引数:** `Control control`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4274`.

`private static string GetControlText(Control control)`

**結果:** `string`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string GetControlText(Control control)

        {

            return control switch

            {

                SessionGumpControl logical => logical.Text,

                Label label => label.Text,

                HtmlControl html => html.Text,

                StbTextBox textBox => textBox.Text,

                Checkbox checkbox => checkbox.Text,

                _ => null

            };

        }
```


<a id="helper-25bd7917ecaf6417"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2965`.

`public int GetGraphics(int id)`

**結果:** `int`.

**呼び出し:**

- `WithEntity`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```


<a id="helper-21db4f1b9aa0cfa5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:328`.

`public int GetNotoriety(int id)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `_world.Get`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```


<a id="helper-27b53088f3dd3320"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3835`.

`public int[] GetQuestArrow()`

**結果:** `int[]`.

**呼び出し:**

- `Invoke`
- `_world.CharacterPanels.QuestArrow`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int[] GetQuestArrow() => Invoke(() => _world.CharacterPanels.QuestArrow());
```


<a id="helper-23d42981a758d0ff"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2496`.

`public int[] GetWorldItems()`

**結果:** `int[]`.

**呼び出し:**

- `Invoke`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select`
- `_world.Items.Values

            .Where`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int[] GetWorldItems() => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray());
```


<a id="helper-281c6b26a9278cf2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:232`.

`public int GetZ(int id)`

**結果:** `int`.

**呼び出し:**

- `WithEntity`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => WithEntity(id, e => e.Z);
```


<a id="helper-204cdca54887a032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`

示された呼び出しと状態更新を実行します。

**引数:** `string value`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2422`.

`private static string NormalizeAbilityName(string value)`

**結果:** `string`.

**呼び出し:**

- `string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant`
- `string.Concat`
- `(value ?? string.Empty).Where`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static string NormalizeAbilityName(string value) => string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant();
```


<a id="helper-263734bf178089ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`

示された呼び出しと状態更新を実行します。

**引数:** `string title, string text`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1119`.

`private void OpenInteractiveInfoGump(string title, string text)`

**結果:** `void`.

**条件:**

- `_interactiveCommands`

**呼び出し:**

- `_infoGumpOpener`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void OpenInteractiveInfoGump(string title, string text)

        {

            // The invocation origin determines presentation. Renderer presence

            // alone must never make ordinary script queries open windows.

            if (_interactiveCommands)

                _infoGumpOpener(_world, title, text);

        }
```


<a id="helper-27205c40bd7c2bd4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyAcceptInvite`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1715`.

`public void PartyAcceptInvite()`

**結果:** `void`.

**条件:**

- `_world.Party.Inviter == 0`

**呼び出し:**

- `Invoke`
- `GameActions.RequestPartyAccept`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void PartyAcceptInvite() => Invoke(() =>

        {

            if (_world.Party.Inviter == 0) return;

            GameActions.RequestPartyAccept(_world.Party.Inviter);

            _world.Party.Leader = _world.Party.Inviter;

            _world.Party.Inviter = 0;

        });
```


<a id="helper-227b0c9a630ec160"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFound`

示された呼び出しと状態更新を実行します。

**引数:** `Mobile mobile`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4161`.

`private void RegisterFound(Mobile mobile)`

**結果:** `void`.

**呼び出し:**

- `RegisterFoundSerial`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private void RegisterFound(Mobile mobile)

        {

            _findCount++;

            _findFullQuantity++;

            RegisterFoundSerial(unchecked((int)mobile.Serial));

        }
```


<a id="helper-2468e7f368bf3a7c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`

示された呼び出しと状態更新を実行します。

**引数:** `bool tileTarget`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:902`.

`public void RequestClientTarget(bool tileTarget)`

**結果:** `void`.

**条件:**

- `request != Volatile.Read(ref _clientTargetRequest)`
- `target == null || (!tileTarget && !(target is Entity))`

**呼び出し:**

- `Interlocked.Increment`
- `Array.Empty<int>`
- `Invoke`
- `_clientTargetCancellation.Unregister`
- `Volatile.Read`
- `_world.TargetManager.SetTargeting`
- `_cancellationToken.Register`
- `_manager.ReleaseObjectSelection`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void RequestClientTarget(bool tileTarget)

        {

            int request = Interlocked.Increment(ref _clientTargetRequest);

            _clientTargetResponsePresent = false;

            _clientTargetResponse = Array.Empty<int>();

            Invoke(() =>

            {

                _clientTargetCancellation.Unregister();

                Action<GameObject> callback = target =>

                {

                    if (request != Volatile.Read(ref _clientTargetRequest))

                        return;

                    _clientTargetCancellation.Unregister();

                    if (target == null || (!tileTarget && !(target is Entity)))

                        _clientTargetResponse = Array.Empty<int>();

                    else

                    {

                        int serial = target is Entity entity ? (int)entity.Serial : 0;

                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };

                    }

                    _clientTargetResponsePresent = true;

                };

                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);

                // Cancellation may run on a worker thread. Queue ownership-checked

                // cleanup without waiting for the game thread or clearing a newer cursor.

                _clientTargetCancellation = _cancellationToken.Register(

                    () => _manager.ReleaseObjectSelection(callback));

            });

        }
```


<a id="helper-2227732bc31b1be4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveSpell`

示された呼び出しと状態更新を実行します。

**引数:** `string spellNameOrId`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2473`.

`public int ResolveSpell(string spellNameOrId)`

**結果:** `int`.

**呼び出し:**

- `ResolveClassicUOSpellId`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int ResolveSpell(string spellNameOrId) => ResolveClassicUOSpellId(spellNameOrId);
```


<a id="helper-2cf5f101752a3007"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`

示された呼び出しと状態更新を実行します。

**引数:** `int id, int entry`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:709`.

`public void SetContextMenuHook(int id, int entry)`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_manager.SetContextMenuHook`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void SetContextMenuHook(int id, int entry) => Invoke(() => _manager.SetContextMenuHook((uint)id, entry));
```


<a id="helper-2a14269a99e31840"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`

示された呼び出しと状態更新を実行します。

**引数:** `string name, int quality, bool includeUi`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3982`.

`public int Snap(string name, int quality, bool includeUi)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `RequireGameView("Snap").TakeScreenshot`
- `RequireGameView`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi));
```


<a id="helper-26c16927859ea765"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:326`.

`public void StopAllScripts()`

**結果:** `void`.

**呼び出し:**

- `_manager.StopAll`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void StopAllScripts() => _manager.StopAll();
```


<a id="helper-2b08de49206f3314"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`

示された呼び出しと状態更新を実行します。

**引数:** `string subrutineName`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2963`.

`public bool SubExists(string subrutineName)`

**結果:** `bool`.

**呼び出し:**

- `_manager.FindProcedureByName`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public bool SubExists(string subrutineName) => _manager.FindProcedureByName(subrutineName) != null;
```


<a id="helper-2a9d86ffa1dfe9aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3985`.

`public void TrackOff()`

**結果:** `void`.

**呼び出し:**

- `Invoke`
- `_world.CharacterPanels.SetArrow`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void TrackOff() => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0));
```


<a id="helper-278d1f2efa1df76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`

示された呼び出しと状態更新を実行します。

**引数:** `int windowIndex`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:642`.

`public int TradeContainer(int windowIndex)`

**結果:** `int`.

**呼び出し:**

- `Invoke`
- `FindTrade`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int TradeContainer(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID1 ?? 0);

        });
```


<a id="helper-294ea44b4633c832"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.DiscoverProcedures`

示された呼び出しと状態更新を実行します。

**引数:** `string content, string filePath, string relativeFileName`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3954`.

`internal static IReadOnlyList<YokoProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName)`

**結果:** `IReadOnlyList<YokoProcedureInfo>`.

**条件:**

- `IsCompiledScriptFilePath(filePath)`
- `IsSupportedScriptFilePath(filePath)`

**呼び出し:**

- `IsCompiledScriptFilePath`
- `DiscoverCompiledProcedures`
- `IsSupportedScriptFilePath`
- `DiscoverCSharpAutoloadProcedures`
- `Array.Empty<YokoProcedureInfo>`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal static IReadOnlyList<YokoProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName, bool syntaxOnly = false,
            CancellationToken cancellationToken = default)
        {
            string originalScript = content ?? string.Empty;
            if (IsCompiledScriptFilePath(filePath)) return DiscoverCompiledProcedures(filePath, relativeFileName);
            if (IsSupportedScriptFilePath(filePath))
            {
                return DiscoverCSharpAutoloadProcedures(originalScript, filePath, relativeFileName, syntaxOnly, cancellationToken);
            }
            return Array.Empty<YokoProcedureInfo>();
        }
```


<a id="helper-2fc583c0add334f2"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.QueueTargetTile`

示された呼び出しと状態更新を実行します。

**引数:** `ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3296`.

`internal void QueueTargetTile(ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default)`

**結果:** `void`.

**呼び出し:**

- `owner.ThrowIfCancellationRequested`
- `_pendingTargets.Enqueue`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal void QueueTargetTile(ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default)

        {

            lock (_pendingTargetLock)

            {

                owner.ThrowIfCancellationRequested();

                _pendingTargets.Enqueue(new PendingTarget(graphic, x, y, z, owner));

            }

        }
```


<a id="helper-21fbe6e486bed445"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.TerminateProcedures`

示された呼び出しと状態更新を実行します。

**引数:** `string selector`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:110`.

`internal int TerminateProcedures(string selector)`

**結果:** `int`.

**条件:**

- `all`
- `selector.Length == 0`
- `all || (selector.Length != 0

                        && MatchesProcedureSelector(selector, request.Selector))

                        || selected.Any(run => MatchesProcedureSelector(run.Key, request.Selector))`
- `run.TryStop()`

**呼び出し:**

- `.Trim`
- `selector.Equals`
- `.Stop`
- `.RequestStop`
- `_running.Values.Where(run => run.IsProcedure

                            && !run.Cancellation.IsCancellationRequested)

                        .OrderByDescending(run => run.Sequence).Take(1).ToArray`
- `_running.Values.Where(run => run.IsProcedure

                            && !run.Cancellation.IsCancellationRequested)

                        .OrderByDescending(run => run.Sequence).Take`
- `_running.Values.Where(run => run.IsProcedure

                            && !run.Cancellation.IsCancellationRequested)

                        .OrderByDescending`
- `_running.Values.Where`
- `_running.Values.Where(run => all

                        || MatchesProcedureSelector(selector, run.Key, run.Name)).ToArray`
- `MatchesProcedureSelector`
- `_pendingLaunches.ToArray`
- `selected.Any`
- `_pendingLaunches.Remove`
- `_queuedRuns.TryRemove`
- `run.TryStop`
- `_queuedRuns.Clear`
- `ClearPendingTargets`
- `ClearGumpAutomation`
- `SetStatus`
- `ClientLanguageManager.TranslateUi`
- `string.Format`

完全なコードはソースファイルにあります。以下は正確な抜粋です。

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
internal int TerminateProcedures(string selector)
        {
            selector = selector?.Trim() ?? string.Empty;
            bool all = selector.Equals("all", StringComparison.OrdinalIgnoreCase);
            if (all) _massMover?.Stop();
            if (all) _vendorPricer?.Stop();
            if (all) _follow?.RequestStop();
            YokoRunningScript[] selected;
// …
                if (all) _launchGeneration++;
                if (selector.Length == 0)
// …
                    if (all || (selector.Length != 0
// …
                if (run.TryStop())
// …
            if (all)
// …
            else if (selector.Length != 0) ClearGumpAutomation(selector);
            else foreach (var run in selected) ClearGumpAutomation(run.Key);
            SetStatus(stopped + cancelledPending == 0
                ? ClientLanguageManager.TranslateUi("No matching C# routines are running.")
                : string.Format(ClientLanguageManager.TranslateUi(
                    "Termination requested: {0} running, {1} pending."), stopped, cancelledPending));
            return stopped + cancelledPending;
        }
```


<a id="helper-283df44d6e62c317"></a>
## `ClassicUO.Game.SerialHelper.IsValid`

示された呼び出しと状態更新を実行します。

**引数:** `uint serial`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:10`.

`public static bool IsValid(uint serial)`

**結果:** `bool`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsValid(uint serial)
        {
            return serial > 0 && serial < 0x80000000;
        }
```


<a id="helper-2db077d0d3fe1cb0"></a>
## `ClassicUO.Game.World.Get`

示された呼び出しと状態更新を実行します。

**引数:** `uint serial`

**ソース:** `Project_Full/src/ClassicUO.Client/Game/World.cs:525`.

`public Entity Get(uint serial)`

**結果:** `Entity`.

**条件:**

- `SerialHelper.IsMobile(serial)`
- `ent == null`
- `ent != null && ent.IsDestroyed`

**呼び出し:**

- `SerialHelper.IsMobile`
- `Mobiles.Get`
- `Items.Get`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public Entity Get(uint serial)

        {

            Entity ent;



            if (SerialHelper.IsMobile(serial))

            {

                ent = Mobiles.Get(serial);



                if (ent == null)

                {

                    ent = Items.Get(serial);

                }

            }

            else

            {

                ent = Items.Get(serial);



                if (ent == null)

                {

                    ent = Mobiles.Get(serial);

                }

            }



            if (ent != null && ent.IsDestroyed)

            {

                ent = null;

            }



            return ent;

        }
```


<a id="helper-29cd54cec880ce23"></a>
## `InjectionScript.Runtime.InjectionApiUO.ActivateHandle`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5389`.

`public void ActivateHandle()`

**結果:** `void`.

**呼び出し:**

- `bridge.ActivateHandle`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```


<a id="helper-2a732a826c4f3400"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddUserStatic`

示された呼び出しと状態更新を実行します。

**引数:** `int graphic, int x, int y, int z, int hue, int map`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6403`.

`private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)`

**結果:** `int`.

**条件:**

- `graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0`

**呼び出し:**

- `string.Join`
- `bridge.AddUserStatic`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)

        {

            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)

                return -1;

            int id = state.NextUserStaticId++;

            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);

            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);

            return id;

        }
```


<a id="helper-257a7a7130e3fa8e"></a>
## `InjectionScript.Runtime.InjectionApiUO.BandageSelf`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6094`.

`public void BandageSelf()`

**結果:** `void`.

**条件:**

- `foundBandages != string.Empty`

**呼び出し:**

- `FindType`
- `WaitTargetSelf`
- `UseObject`
- `SystemMessage`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```


<a id="helper-23b284b581d4eff4"></a>
## `InjectionScript.Runtime.InjectionApiUO.CharPrint`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id, InjectionValue color, InjectionValue msg`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5458`.

`public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg)`

**結果:** `void`.

**呼び出し:**

- `CharPrint`
- `GetObject`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```


<a id="helper-22d94c2148dcd0f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConsolePrint`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue msg`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5452`.

`public void ConsolePrint(InjectionValue msg)`

**結果:** `void`.

**呼び出し:**

- `bridge.Print`
- `msg.ToString`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```


<a id="helper-22a9a43fecdb5dc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

示された呼び出しと状態更新を実行します。

**引数:** `string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5759`.

`private int Equip(string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage)`

**結果:** `int`.

**条件:**

- `equipSets.TryGet(name, out var equipSet)`
- `bridge.IsOnline() == 0`
- `id == current`
- `id != 0`

**呼び出し:**

- `equipSets.TryGet`
- `bridge.IsOnline`
- `SystemMessage`
- `equipSet.GetAtLayer`
- `bridge.ObjAtLayer`
- `actions.EquipSavedItem`
- `bridge.Equip`
- `bridge.UseObject`
- `actions.UnequipItem`
- `bridge.Unequip`
- `injectionApi.Wait`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private int Equip(string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage)

        {

            if (equipSets.TryGet(name, out var equipSet))

            {

                if (bridge.IsOnline() == 0)

                {

                    SystemMessage("Equipment set requires an active connection.");

                    return 0;

                }

                bool success = true;

                foreach (var layer in supportedLayers)

                {

                    var id = equipSet.GetAtLayer(layer);

                    int current = bridge.ObjAtLayer(layer);

                    if (id == current) continue;

                    int accepted;

                    if (id != 0)

                    {

                        if (bridge is IApiEquipmentSetActions actions)

                            accepted = actions.EquipSavedItem(layer, id, state.UseEquipForDress != 0);

                        else if (state.UseEquipForDress != 0)

                            accepted = bridge.Equip(layer, id);

                        else

                        {

                            // Older bridge implementations expose only a void

                            // use call; successful dispatch is all they report.

                            bridge.UseObject(id);

                            accepted = 1;

                        }

                    }

                    else

                    {

                        accepted = bridge is IApiEquipmentActions actions

                            ? actions.UnequipItem(current) : bridge.Unequip(layer);

                    }

                    success &= accepted != 0;

                    if (accepted != 0 && state.DressSpeed > 0)

                        injectionApi.Wait(state.DressSpeed);

                }



                SystemMessage(success ? successMessage : "Some equipment set requests were rejected.");

                return success ? 1 : 0;

            }



            SystemMessage(missingMessage);

            return 0;

        }
```


<a id="helper-2a3188f0d83c8372"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1776`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2a86e37d17bcb40f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1245`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeattack): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2101e20177ad39a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1593`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeclosemenu): `bridge.CloseMenu()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<a id="helper-2cda8d429a6a3bed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1987`.

**結果:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](JA-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoequip): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-24336082f7e454b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1379`.

**結果:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindDistance())`.

**条件:** `arguments.Length > 0`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](JA-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetfinddistance): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](JA-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetfinddistance): `bridge.GetFindDistance()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<a id="helper-2098720bb3eed1b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1323`.

**結果:** `new InjectionValue(bridge.GetAutoSellDelay())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](JA-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetautoselldelay): `bridge.GetAutoSellDelay()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<a id="helper-298d95c7a9af2f69"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1387`.

**結果:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetfounditems): `bridge.GetFoundItems()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-28cf92173b32bd1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1600`.

**結果:** `new InjectionValue(bridge.GetGumpSerial(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgegetgumpserial): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<a id="helper-2e7fc7566c0f8715"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1568`.

**結果:** `new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegethp): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a id="helper-219b571561e31f7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1569`.

**結果:** `new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmaxhp): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a id="helper-23e6ac3843073b71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1496`.

**結果:** `new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegetmaxstamina): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<a id="helper-21f819697225012f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1523`.

**結果:** `new InjectionValue(bridge.GetScriptPath(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](JA-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgegetscriptpath): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<a id="helper-29d518509a5bdef2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1521`.

**結果:** `new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray())`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetscriptslist): `bridge.GetScriptsList()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-22e59a9eced3b948"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1917`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeglobalchatjoin): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<a id="helper-28cfda0722e95f0b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1909`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](JA-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoqueuegumpcontrol): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-2ea1efdd7dc33b9b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1955`.

**結果:** `new InjectionValue(httpBody)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<a id="helper-26170c6b86d7e983"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1363`.

**結果:** `new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgepoisoned): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<a id="helper-2772f611bcafdf79"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1494`.

**結果:** `new InjectionValue(bridge.MaxStamina)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgemaxstamina): `bridge.MaxStamina`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<a id="helper-28339a76fe87e261"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1265`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](JA-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](JA-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoobjatlayer): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](JA-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](JA-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeobjatlayer): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a id="helper-24ad0fd53c70d6a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1650`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetargettotile): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<a id="helper-2e386a3a55928f91"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1682`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgetogglefly): `bridge.ToggleFly()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<a id="helper-2ac8d003e9261d3a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1676`.

**結果:** `InjectionValue.Unit`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<a id="helper-20001757852bc73e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1648`.

**結果:** `new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)))`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgewaitforclienttargetresponse): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<a id="helper-2c17583001bab319"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1296`.

**結果:** `new InjectionValue(bridge.LastAttack)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](JA-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgelastattack): `bridge.LastAttack`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-2dc73ae83515b4f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue[] values`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4536`.

`private InjectionValue ExecuteEmptyContainer(InjectionValue[] values)`

**結果:** `InjectionValue`.

**条件:**

- `source == 0`

**呼び出し:**

- `Math.Max`
- `NumberConversions.ToInt`
- `ResolveTransferObject`
- `bridge.SelectContainer`
- `ResolveTransferDestination`
- `bridge.EmptyContainer`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private InjectionValue ExecuteEmptyContainer(InjectionValue[] values)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(values[0]));

            int source = values.Length > 1 ? ResolveTransferObject(values[1]) : 0;

            if (source == 0) source = bridge.SelectContainer();

            if (source == 0) return InjectionValue.Zero;

            int destination = values.Length > 2 ? ResolveTransferDestination(values[2]) : bridge.Backpack;

            return new InjectionValue(bridge.EmptyContainer(source, destination, delay));

        }
```


<a id="helper-2425c091fcb37c46"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2942`.

**条件:** `arguments.Length > 1`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](JA-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgewaittargetobject): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](JA-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](JA-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetlastobject): `bridge.GetLastObject()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a id="helper-28cf5f8d3d289284"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

この分岐は指定されたコマンド名だけを処理します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2976`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeloadhotkeys): `bridge.LoadHotkeys()`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<a id="helper-2992e0807535c40d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5297`.

`public int FindCount(InjectionValue id)`

**結果:** `int`.

**呼び出し:**

- `bridge.GetQuantity`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```


<a id="helper-2ab81841a345092b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4724`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)`

**結果:** `string`.

**条件:**

- `container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase)`

**呼び出し:**

- `container.String.Equals`
- `FindType`
- `ResolveType`
- `NumberConversions.ToInt`
- `ConvertContainer`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)

        {

            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);

            else

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);

        }
```


<a id="helper-2a64e54479f50ccb"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3690`.

`public int GetDistance(int id)`

**結果:** `int`.

**呼び出し:**

- `bridge.GetDistance`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```


<a id="helper-205e7a43f3e4400d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEasyUO`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue number`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3908`.

`public string GetEasyUO(InjectionValue number)`

**結果:** `string`.

**呼び出し:**

- `bridge.GetEasyUO`
- `NumberConversions.ToInt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```


<a id="helper-2b2c43d5b6c03355"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5611`.

`public string GetFoundedTextColor()`

**結果:** `string`.

**呼び出し:**

—

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```


<a id="helper-233922806957f2b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

示された呼び出しと状態更新を実行します。

**引数:** `int id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3718`.

`public int GetNotoriety(int id)`

**結果:** `int`.

**呼び出し:**

- `bridge.GetNotoriety`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```


<a id="helper-27cc446e7a443f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

示された呼び出しと状態更新を実行します。

**引数:** `string id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3678`.

`public int GetX(string id)`

**結果:** `int`.

**呼び出し:**

- `GetX`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```


<a id="helper-20df63e0a5a77e91"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3681`.

`public int GetY()`

**結果:** `int`.

**呼び出し:**

- `GetY`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```


<a id="helper-2a5f4d88b41ec552"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

示された呼び出しと状態更新を実行します。

**引数:** `int amount, string id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4489`.

`public int Grab(int amount, string id)`

**結果:** `int`.

**呼び出し:**

- `CompactGrab`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```


<a id="helper-26e1d6fa19b455f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`

示された呼び出しと状態更新を実行します。

**引数:** `string source, InjectionValue mask`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5191`.

`private static bool MatchesTextMask(string source, InjectionValue mask)`

**結果:** `bool`.

**条件:**

- `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any`
- `mask.Kind != InjectionValueKind.String`
- `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)`
- `wanted.Length > 0 && haystack.IndexOf(wanted, StringComparison.OrdinalIgnoreCase) >= 0`

**呼び出し:**

- `NumberConversions.ToInt`
- `(mask.String ?? string.Empty).Trim`
- `raw.Equals`
- `raw.Split`
- `token.Trim`
- `haystack.IndexOf`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private static bool MatchesTextMask(string source, InjectionValue mask)

        {

            if (mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any)

                return true;

            if (mask.Kind != InjectionValueKind.String)

                return NumberConversions.ToInt(mask) <= 0;



            string raw = (mask.String ?? string.Empty).Trim();

            if (raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase))

                return true;

            string haystack = source ?? string.Empty;

            foreach (string token in raw.Split(new[] { '|', ',', ';' }, StringSplitOptions.RemoveEmptyEntries))

            {

                string wanted = token.Trim();

                if (wanted.Length > 0 && haystack.IndexOf(wanted, StringComparison.OrdinalIgnoreCase) >= 0)

                    return true;

            }

            return false;

        }
```


<a id="helper-2bc0657030c1388e"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveToCanonical::IsCurrentRequest`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2135`.

`bool IsCurrentRequest()`

**結果:** `bool`.

**結果:** `ownership == null || ownership.IsMovementRequestCurrent(requestId)`.

**呼び出し:** `ownership.IsMovementRequestCurrent`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
bool IsCurrentRequest() => ownership == null || ownership.IsMovementRequestCurrent(requestId);
```

<a id="helper-2fdb8b9792e2fa57"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue value, bool allowGround = false`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4546`.

`private int ResolveTransferDestination(InjectionValue value, bool allowGround = false)`

**結果:** `int`.

**条件:**

- `value.Kind == InjectionValueKind.String`
- `name.Equals("self", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("my", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`
- `bridge.Backpack > 0`
- `name.Equals("receiving", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("catchbag", StringComparison.OrdinalIgnoreCase)`

**呼び出し:**

- `.Trim`
- `name.Equals`
- `NumberConversions.TryStr2Int`
- `TryGetObject`
- `ResolveTransferObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private int ResolveTransferDestination(InjectionValue value, bool allowGround = false)

        {

            // "self" as a transfer destination means the player's inventory.

            // Keep normal object lookup unchanged: GetX('self') still means the player.

            if (value.Kind == InjectionValueKind.String)

            {

                string name = value.String?.Trim() ?? string.Empty;

                if (name.Equals("self", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("my", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("backpack", StringComparison.OrdinalIgnoreCase))

                {

                    if (bridge.Backpack > 0) return bridge.Backpack;

                    throw new NativeSubrutineException("No player backpack is available.");

                }

                if (name.Equals("receiving", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("catchbag", StringComparison.OrdinalIgnoreCase))

                {

                    int receiving = state.ReceivingContainer > 0 ? state.ReceivingContainer : bridge.Backpack;

                    if (receiving > 0) return receiving;

                    throw new NativeSubrutineException("No receiving container or player backpack is available.");

                }

                if (allowGround && name.Equals("ground", StringComparison.OrdinalIgnoreCase)) return 0;

                // A missing named target must never become a ground drop merely

                // because coordinates were supplied. Only explicit ground/0 does.

                if (!NumberConversions.TryStr2Int(name, out int literal))

                {

                    if (TryGetObject(name, out int serial) && serial > 0) return serial;

                    throw new NativeSubrutineException("Unknown transfer destination: " + name);

                }

                value = new InjectionValue(literal);

            }

            return ResolveTransferObject(value, allowGround);

        }
```


<a id="helper-23e4362d84b102fd"></a>
## `InjectionScript.Runtime.InjectionApiUO.StealthCnt`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3897`.

`public int StealthCnt()`

**結果:** `int`.

**呼び出し:**

- `bridge.StealthCnt`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```


<a id="helper-2c708eba7e8f2261"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue value, out int container`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5006`.

`private bool TryResolveWorldItemQueryContainer(InjectionValue value, out int container)`

**結果:** `bool`.

**条件:**

- `value.Kind == InjectionValueKind.String`
- `text.Equals("ground", StringComparison.OrdinalIgnoreCase)`
- `text.Equals("my", StringComparison.OrdinalIgnoreCase) || text.Equals("backpack", StringComparison.OrdinalIgnoreCase)`
- `!NumberConversions.TryStr2Int(text, out literal)`

**呼び出し:**

- `value.String.Trim`
- `text.Equals`
- `NumberConversions.TryStr2Int`
- `TryGetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private bool TryResolveWorldItemQueryContainer(InjectionValue value, out int container)

        {

            container = 0;

            int literal;

            if (value.Kind == InjectionValueKind.String)

            {

                string text = value.String.Trim();

                if (text.Equals("ground", StringComparison.OrdinalIgnoreCase))

                    return true;

                if (text.Equals("my", StringComparison.OrdinalIgnoreCase) || text.Equals("backpack", StringComparison.OrdinalIgnoreCase))

                {

                    container = bridge.Backpack;

                    return container > 0;

                }

                if (!NumberConversions.TryStr2Int(text, out literal))

                    return TryGetObject(new InjectionValue(text), out container) && container > 0;

            }

            else if (value.Kind == InjectionValueKind.Integer)

                literal = value.Integer;

            else

                return false;

            // Preserve explicit numeric ground selectors; -1 is the legacy bag selector.

            if (literal == 0 || literal == 1)

                return true;

            container = literal == -1 ? bridge.Backpack : literal;

            return container > 0;

        }
```


<a id="helper-2405752653d8f98a"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitGump`

示された呼び出しと状態更新を実行します。

**引数:** `int triggerId`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3171`.

`public void WaitGump(int triggerId)`

**結果:** `void`.

**条件:**

- `bridge is IApiGumpAutomation automation`

**呼び出し:**

- `automation.QueueGumpButtons`
- `bridge.WaitGumpSelect`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```


<a id="helper-20cd9b71fe8a3996"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

示された呼び出しと状態更新を実行します。

**引数:** `string prompt1, string choice1, string prompt2, string choice2`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3391`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)`

**結果:** `void`.

**呼び出し:**

- `bridge.WaitMenu`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```


<a id="helper-2b069287c7aaf367"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

示された呼び出しと状態更新を実行します。

**引数:** `InjectionValue type`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4346`.

`public void WaitTargetGround(InjectionValue type)`

**結果:** `void`.

**呼び出し:**

- `WaitTargetGround`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```


<a id="helper-2ffb92e92dd69aeb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

示された呼び出しと状態更新を実行します。

**引数:** `string id`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4287`.

`public void WaitTargetObject(string id)`

**結果:** `void`.

**呼び出し:**

- `WaitTargetObject`
- `GetObject`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```


<a id="helper-2663962ee080d5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5869`.

`public int WarMode()`

**結果:** `int`.

**呼び出し:**

- `bridge.WarMode`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```


<a id="helper-25f1a82d3cec42ab"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1071`.

**結果:** `bridge.CharacterTitle`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](JA-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgecharactertitle): `bridge.CharacterTitle`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

<a id="helper-28f4310893d7bccc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**結果:** `bridge.GetDir(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](JA-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetdir): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-2f88967e5a13c513"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`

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

<a id="helper-28fa8b3532f8368e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4649`.

`values`

**結果:** `values`.

**結果:** `CompactGetMobiles(values)`.

**呼び出し:** `CompactGetMobiles`.

**呼び出し:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](JA-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuocompactgetmobiles): `CompactGetMobiles(values)`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a id="helper-285bed8c2820be8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**結果:** `bridge.FollowersMax`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](JA-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgefollowersmax): `bridge.FollowersMax`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-251466beab753bf2"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`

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

<a id="helper-23d20c9b3caf4567"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**結果:** `bridge.ColdResistance`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](JA-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgecoldresistance): `bridge.ColdResistance`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-25fcdaebcdd0153b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`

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

<a id="helper-2bb7984554dd8617"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1053`.

**結果:** `bridge.GetX(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](JA-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

<a id="helper-257d48171c4454ff"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`

呼び出し時には保存済みのハンドラー delegate を実行します。登録メソッドは API の構築時にこの delegate を作成します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1054`.

**結果:** `bridge.GetY(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

<a id="helper-25b0ad81b2febc54"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

以下の式の値を返します。

**引数:** 引数はありません。

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**結果:** `getter(bridge.Self)`.

**呼び出し:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](JA-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-2d0fa617d0df9666"></a>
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

<a id="helper-20411d1e34bf6bde"></a>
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

<a id="helper-2e1a32bd9977890e"></a>
## `InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`

示された呼び出しと状態更新を実行します。

**引数:** `int type, int hue`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:17`.

`public bool Matches(int type, int hue)`

**結果:** `bool`.

**呼び出し:**

- `rules.Contains`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public bool Matches(int type, int hue) => rules.Contains((type, hue)) || rules.Contains((type, -1))
            || rules.Contains((-1, hue)) || rules.Contains((-1, -1));
```


<a id="helper-2953e9b90d7902b2"></a>
## `InjectionScript.Runtime.State.NamedTypes.Set`

示された呼び出しと状態更新を実行します。

**引数:** `string name, int graphic`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:22`.

`public void Set(string name, int graphic)`

**結果:** `void`.

**条件:**

- `graphic < 0 || graphic > ushort.MaxValue`

**呼び出し:**

- `ValidateName`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int graphic)
        {
            string key = ValidateName(name);
            if (graphic < 0 || graphic > ushort.MaxValue)
                throw new NativeSubrutineException("UO.AddType requires a graphic in 0..65535, not an object serial.");
            lock (gate) values[key] = graphic;
        }
```


<a id="helper-2b04b57be6653635"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.Set`

示された呼び出しと状態更新を実行します。

**引数:** `string name, string value`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:85`.

`public void Set(string name, string value)`

**結果:** `void`.

**条件:**

- `filePath == null`
- `File.Exists(temporary)`

**呼び出し:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- `WithLock`
- `Read`
- `Directory.CreateDirectory`
- `Path.GetDirectoryName`
- `Guid.NewGuid().ToString`
- `Guid.NewGuid`
- `JsonSerializer.Serialize`
- `stream.Flush`
- `File.Move`
- `File.Exists`
- `File.Delete`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string value)

        {

            ArgumentException.ThrowIfNullOrWhiteSpace(name);

            value ??= string.Empty;

            if (filePath == null) { lock (memoryLock) memory[name] = value; return; }

            WithLock(() =>

            {

                var values = Read(); values[name] = value;

                Directory.CreateDirectory(Path.GetDirectoryName(filePath));

                string temporary = filePath + "." + Guid.NewGuid().ToString("N") + ".tmp";

                try

                {

                    using (var stream = new FileStream(temporary, FileMode.CreateNew, FileAccess.Write, FileShare.None))

                    {

                        JsonSerializer.Serialize(stream, values);

                        stream.Flush(flushToDisk: true);

                    }

                    File.Move(temporary, filePath, overwrite: true);

                }

                finally { if (File.Exists(temporary)) File.Delete(temporary); }

                return 0;

            });

        }
```


<a id="helper-2b56a5bc7d1c7c57"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.Read`

示された呼び出しと状態更新を実行します。

**引数:** `引数はありません。`

**ソース:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:119`.

`private Dictionary<string, string> Read()`

**結果:** `Dictionary<string, string>`.

**条件:**

- `!File.Exists(filePath)`
- `values == null`

**呼び出し:**

- `File.Exists`
- `File.OpenRead`
- `JsonSerializer.Deserialize<Dictionary<string, string>>`

内部実装のコードです。単独のスクリプトとして実行できません。

```csharp INTERNALIMPLEMENTATION
private Dictionary<string, string> Read()

        {

            if (!File.Exists(filePath)) return new Dictionary<string, string>(StringComparer.Ordinal);

            try

            {

                using var stream = File.OpenRead(filePath);

                var values = JsonSerializer.Deserialize<Dictionary<string, string>>(stream);

                if (values == null) throw new InvalidDataException("The shared C# global store contains no object.");

                return new Dictionary<string, string>(values, StringComparer.Ordinal);

            }

            catch (JsonException error)

            { throw new InvalidDataException("The shared C# global store is invalid; existing data was preserved.", error); }

        }
```
