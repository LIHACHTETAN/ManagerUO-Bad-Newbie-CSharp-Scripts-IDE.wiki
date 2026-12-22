[Українська](Runtime-Helpers-2) · [Русский](RU-Runtime-Helpers-2) · [English](EN-Runtime-Helpers-2) · [Deutsch](DE-Runtime-Helpers-2) · [Français](FR-Runtime-Helpers-2) · [Italiano](IT-Runtime-Helpers-2) · [Español](ES-Runtime-Helpers-2) · [繁體中文](ZH-TW-Runtime-Helpers-2) · [日本語](JA-Runtime-Helpers-2) · [한국어](KO-Runtime-Helpers-2)

# Допоміжні функції 2

Внутрішній код реалізації, не самостійний скрипт.

<a id="helper-29a2deba6b49fe23"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:487`.

**Результат:** `false`; `true`.

**Умови:** `words.Length == 0`; `words.Length > offset && Exists(words[offset])`; `words.Length > offset && events is ICSharpScriptHost scriptHost && (offset == 1 || scriptHost.HasCSharpScript(words[offset]))`; `words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.CommandWords`](Runtime-Helpers-B#helper-bd8a0688d674ff72): `CommandWords(Convert.ToString(arguments[0]) ?? "")`.
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(words[offset])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Start`](Runtime-Helpers-D#helper-dd3e92df29981fde): `Start(words[offset], words.Skip(offset + 1).ToArray())`.

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:479`.

**Результат:** `true`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](Runtime-Helpers-2#helper-2ae3bca7309bde4e): `SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]])`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

<a id="helper-26fe27ab5990004a"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Cancel`

Виконує показані виклики та оновлення стану.

**Параметри:** `string name`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:267`.

`public bool Cancel(string name)`

**Результат:** `bool`.

**Виклики:**

- [`Verify`](Runtime-Helpers-1#helper-10c404164737c275)
- `active.Where(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)).ToArray`
- `active.Where`
- `call.Name.Equals`
- `(name ?? "").Trim`
- `call.Cancellation.Cancel`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `object?[] arguments`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:391`.

`private void SetStateEvent(object?[] arguments)`

**Результат:** `void`.

**Умови:**

- `name.Length == 0`
- `!Flag(arguments[1])`
- `sourceName == ""`
- `arguments.Length == 3`

**Виклики:**

- [`EventName`](Runtime-Helpers-4#helper-4e1b1aa3fcc543de)
- [`RemoveState`](Runtime-Helpers-6#helper-63341463bcc61a9e)
- [`Flag`](Runtime-Helpers-C#helper-c7627ac0afdaf07e)
- `name.ToLowerInvariant`
- `native`
- `Convert.ToString`
- [`NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`HandlerName`](Runtime-Helpers-7#helper-7d7058e815357301)
- `name.Equals`
- [`ReadMobiles`](Runtime-Helpers-5#helper-540efac6c3d98a71)
- [`ReadState`](Runtime-Helpers-E#helper-e5f495f2b91baaff)
- [`Verify`](Runtime-Helpers-1#helper-10c404164737c275)
- [`Subscribe`](Runtime-Helpers-F#helper-f59b50a9774532b9)
- [`Trigger`](Runtime-Helpers-F#helper-fcf5fb380fc8cfda)

Внутрішній код реалізації, не самостійний скрипт.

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
            PublishPolledStates();
        }
    }
```


<a id="helper-2418e6bc305a9571"></a>
## `ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`

Виконує показані виклики та оновлення стану.

**Параметри:** `BackNewbieItemRule rule, string listId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Configuration/BackNewbieRuleList.cs:23`.

`internal static bool BelongsTo(BackNewbieItemRule rule, string listId)`

**Результат:** `bool`.

**Виклики:**

- `string.Equals`
- `string.IsNullOrEmpty`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal static bool BelongsTo(BackNewbieItemRule rule, string listId) => rule != null
            && string.Equals(string.IsNullOrEmpty(rule.ListId) ? DefaultId : rule.ListId,
                listId, StringComparison.Ordinal);
```


<a id="helper-2c1203a400624258"></a>
## `ClassicUO.Game.GameActions.RequestMobileStatus`

Виконує показані виклики та оновлення стану.

**Параметри:** `World world, uint serial, bool force = false`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:770`.

`public static void RequestMobileStatus(World world, uint serial, bool force = false)`

**Результат:** `void`.

**Умови:**

- `world.InGame`
- `ent != null`
- `force`
- `ent.HitsRequest >= HitsRequestStatus.Pending`

**Виклики:**

- `world.Get`
- `SendCloseStatus`
- [`SerialHelper.IsValid`](Runtime-Helpers-2#helper-283df44d6e62c317)
- `Socket.Send_StatusRequest`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `World world`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:969`.

`public static void UsePrimaryAbility(World world)`

**Результат:** `void`.

**Умови:**

- `world?.Player == null`
- `((byte) ability & 0x80) == 0`

**Виклики:**

- [`SendAbility`](Runtime-Helpers-D#helper-d40a88a7d6ca9cc8)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int x, int y, int z, int map, int options`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4050`.

`public int CheckLosCell(int x, int y, int z, int map, int options)`

**Результат:** `int`.

**Умови:**

- `_world.Map == null || map != _world.MapIndex`
- `algorithm < 1 || algorithm > 4`
- `!overlapsRay`
- `data.IsWindow && allowWindow`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Max`
- `_world.Map.GetTile`
- `Math.Abs`
- `Blocks`

Внутрішній код реалізації, не самостійний скрипт.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `data`, `tileZ`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4061`.

`bool Blocks(StaticTiles data, int tileZ)`

**Результат:** `bool`.

**Результат:** `false`; `data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot`.

**Виклики:** `Math.Max`.

**Умови:** `!overlapsRay`; `data.IsWindow && allowWindow`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4159`.

`public void ClearUserStatics()`

**Результат:** `void`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```


<a id="helper-207c56325672a43e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`

Виконує показані виклики та оновлення стану.

**Параметри:** `int serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1987`.

`public void ClientHide(int serial)`

**Результат:** `void`.

**Умови:**

- `entity == null || entity.IsDestroyed`
- `entity.Serial == _world.Player?.Serial`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- [`Error`](Runtime-Helpers-7#helper-7643275ba2824145)
- [`HideLocally`](Runtime-Helpers-D#helper-df164d5e0cb24e0a)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:462`.

`public void DisconnectClient()`

**Результат:** `void`.

**Умови:**

- `_world.SessionControl is { } session`
- `Settings.GlobalSettings.Reconnect`
- `loginScene != null`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `session.RequestDisconnect`
- `_manager.PrepareForReconnect`
- `Client.Game.GetScene<LoginScene>`
- `NetClient.Socket.Disconnect`
- `.GetScene<GameScene>`
- `.RequestReconnectPreservingBadNewbie`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void DisconnectClient() => Invoke(() =>
        {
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
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingBadNewbie();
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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:824`.

`public int Dismount()`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.MountRequests.Request`
- `NetClient.Socket.Send_UseObjectRequest`
- `MountedLayerSerialUnsafe`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int sourceContainerId, int targetContainerId, int delayMs`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1549`.

`public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)`

**Результат:** `int`.

**Умови:**

- `sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId`
- `!ready`
- `!requested`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`
- [`GameActions.DoubleClick`](Runtime-Helpers-5#helper-5745986541241ad9)
- `Stopwatch.StartNew`
- [`Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`Error`](Runtime-Helpers-7#helper-7643275ba2824145)
- [`MoveContainerItems`](Runtime-Helpers-C#helper-c56729f69408ad67)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)
        {
            if (sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId)
                return 0;
            bool IsContainer(int id) => _world.Items.Get((uint)id) is { IsDestroyed: false } item
                && (item.ContainerContentsReceived || item.IsCorpse || item.Layer is Layer.Backpack or Layer.Bank
                    || item.ItemData.IsContainer);
            var (ready, validDestination) = Invoke(() => (
                _world.Items.Get((uint)sourceContainerId) is { IsDestroyed: false, ContainerContentsReceived: true },
                IsContainer(targetContainerId)));
            if (!validDestination) return 0;
            if (!ready)
            {
                bool requested = Invoke(() =>
                {
                    Item source = _world.Items.Get((uint)sourceContainerId);
                    if (source == null || !IsContainer(sourceContainerId) || !IsContainer(targetContainerId))
                        return false;
                    GameActions.DoubleClick(_world, source.Serial);
                    return true;
                });
                if (!requested) return 0;
                var elapsed = Stopwatch.StartNew();
                while (elapsed.ElapsedMilliseconds < 3000)
                {
                    Wait(25);
                    if (Invoke(() => _world.Items.Get((uint)sourceContainerId)
                        is { IsDestroyed: false, ContainerContentsReceived: true }))
                    { ready = true; break; }
                }
                if (!ready)
                {
                    Error("UO.EmptyContainer: no complete container contents arrived within 3000 ms.");
                    return 0;
                }
                if (!Invoke(() => IsContainer(targetContainerId))) return 0;
            }
            var result = MoveContainerItems(sourceContainerId, -1, -1, targetContainerId, -1, -1, 0, delayMs, false);
            return result.Selected > 0 && result.Sent == result.Selected ? 1 : 0;
        }
```


<a id="helper-21164259d1e26d57"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2426`.

`public void EquipLastWeapon()`

**Результат:** `void`.

**Умови:**

- `_lastRightHand != 0`
- `_lastLeftHand != 0`

**Виклики:**

- [`Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void EquipLastWeapon()

        {

            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);

            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);

        }
```


<a id="helper-285f6e41c91c8444"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `entity`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3000`.

`bool MatchesZ(Entity entity)`

**Результат:** `bool`.

**Результат:** `true`; `Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ`.

**Виклики:** `_world.Get`, `Math.Abs`.

**Умови:** `player == null || effectiveMaxZ < 0`; `entity is Item && containerId > 1`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `GameObject tile, int map`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1382`.

`private static string FormatTileInfo(GameObject tile, int map)`

**Результат:** `string`.

**Умови:**

- `tile is Land loadedLand`
- `tile is Static loadedStatic`

**Виклики:**

- `tile.GetType`
- `FormatAvailableScalars`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:277`.

`public string GetAltName(int id)`

**Результат:** `string`.

**Виклики:**

- [`GetTitle`](Runtime-Helpers-D#helper-d7cc9f79cfb25bbc)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetAltName(int id) => GetTitle(id);
```


<a id="helper-2218d689dd4a99fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4223`.

`public int GetAutoBuyDelay()`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetAutoBuyDelay() => Invoke(() => GameplaySettings.BackNewbieAutoBuyDelay);
```


<a id="helper-27a18aa011b7f9f7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`

Виконує показані виклики та оновлення стану.

**Параметри:** `int containerId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2655`.

`public int[] GetContent(int containerId)`

**Результат:** `int[]`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select`
- `_world.Items.Values

            .Where`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray());
```


<a id="helper-2b37a5768fb80c90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`

Виконує показані виклики та оновлення стану.

**Параметри:** `Control control`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4560`.

`private static string GetControlText(Control control)`

**Результат:** `string`.

**Виклики:**

—

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3149`.

`public int GetGraphics(int id)`

**Результат:** `int`.

**Виклики:**

- [`WithEntity`](Runtime-Helpers-0#helper-06e8b3836a504850)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```


<a id="helper-21db4f1b9aa0cfa5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:360`.

`public int GetNotoriety(int id)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```


<a id="helper-27b53088f3dd3320"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4101`.

`public int[] GetQuestArrow()`

**Результат:** `int[]`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.CharacterPanels.QuestArrow`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetQuestArrow() => Invoke(() => _world.CharacterPanels.QuestArrow());
```


<a id="helper-23d42981a758d0ff"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2649`.

`public int[] GetWorldItems()`

**Результат:** `int[]`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray`
- `_world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select`
- `_world.Items.Values

            .Where`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetWorldItems() => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray());
```


<a id="helper-281c6b26a9278cf2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:264`.

`public int GetZ(int id)`

**Результат:** `int`.

**Виклики:**

- [`WithEntity`](Runtime-Helpers-0#helper-06e8b3836a504850)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => WithEntity(id, e => e.Z);
```


<a id="helper-204cdca54887a032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`

Виконує показані виклики та оновлення стану.

**Параметри:** `string value`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2574`.

`private static string NormalizeAbilityName(string value)`

**Результат:** `string`.

**Виклики:**

- `string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant`
- `string.Concat`
- `(value ?? string.Empty).Where`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeAbilityName(string value) => string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant();
```


<a id="helper-263734bf178089ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`

Виконує показані виклики та оновлення стану.

**Параметри:** `string title, string text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1257`.

`private void OpenInteractiveInfoGump(string title, string text)`

**Результат:** `void`.

**Умови:**

- `_interactiveCommands`

**Виклики:**

- `_infoGumpOpener`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1887`.

`public void PartyAcceptInvite()`

**Результат:** `void`.

**Умови:**

- `_world.Party.Inviter == 0`

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestPartyAccept`](Runtime-Helpers-8#helper-86bd223c571d45dd)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Mobile mobile`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4447`.

`private void RegisterFound(Mobile mobile)`

**Результат:** `void`.

**Виклики:**

- [`RegisterFoundSerial`](Runtime-Helpers-0#helper-0d14971c426ae35a)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `bool tileTarget`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:927`.

`public void RequestClientTarget(bool tileTarget)`

**Результат:** `void`.

**Умови:**

- `request != Volatile.Read(ref _clientTargetRequest)`
- `target == null || (!tileTarget && !(target is Entity))`

**Виклики:**

- `Interlocked.Increment`
- `Array.Empty<int>`
- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_clientTargetCancellation.Unregister`
- `Volatile.Read`
- `_world.TargetManager.SetTargeting`
- `_cancellationToken.Register`
- `_manager.ReleaseObjectSelection`

Внутрішній код реалізації, не самостійний скрипт.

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
                    _targetResponseReady.Signal();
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

Виконує показані виклики та оновлення стану.

**Параметри:** `string spellNameOrId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2625`.

`public int ResolveSpell(string spellNameOrId)`

**Результат:** `int`.

**Виклики:**

- [`ResolveClassicUOSpellId`](Runtime-Helpers-3#helper-3323251b48c006f9)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ResolveSpell(string spellNameOrId) => ResolveClassicUOSpellId(spellNameOrId);
```


<a id="helper-2cf5f101752a3007"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id, int entry`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:740`.

`public void SetContextMenuHook(int id, int entry)`

**Результат:** `void`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.SetContextMenuHook`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetContextMenuHook(int id, int entry) => Invoke(() => _manager.SetContextMenuHook((uint)id, entry));
```


<a id="helper-2a14269a99e31840"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`

Виконує показані виклики та оновлення стану.

**Параметри:** `string name, int quality, bool includeUi`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4249`.

`public int Snap(string name, int quality, bool includeUi)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `RequireGameView("Snap").TakeScreenshot`
- [`RequireGameView`](Runtime-Helpers-3#helper-33453f381be53e7c)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)
        {
            if (TryRunRendererCommand(new(DetachedRendererAction.Screenshot, Math.Clamp(quality, 1, 100),
                    includeUi ? 1 : 0, FileName: name), out int result))
                return result;

            return Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi));
        }
```


<a id="helper-26c16927859ea765"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:358`.

`public void StopAllScripts()`

**Результат:** `void`.

**Виклики:**

- `_manager.StopAll`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void StopAllScripts() => _manager.StopAll();
```


<a id="helper-2b08de49206f3314"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`

Виконує показані виклики та оновлення стану.

**Параметри:** `string subrutineName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3147`.

`public bool SubExists(string subrutineName)`

**Результат:** `bool`.

**Виклики:**

- `_manager.FindProcedureByName`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public bool SubExists(string subrutineName) => _manager.FindProcedureByName(subrutineName) != null;
```


<a id="helper-2a9d86ffa1dfe9aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4262`.

`public void TrackOff()`

**Результат:** `void`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.CharacterPanels.SetArrow`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TrackOff() => Invoke(() =>
        {
            _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0);
            _world.UoAssist.DetachedView?.ProjectRendererState(new(DetachedRendererAction.TrackOff, 0));
        });
```


<a id="helper-278d1f2efa1df76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`

Виконує показані виклики та оновлення стану.

**Параметри:** `int windowIndex`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:668`.

`public int TradeContainer(int windowIndex)`

**Результат:** `int`.

**Виклики:**

- [`Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindTrade`](Runtime-Helpers-B#helper-bb9b4edebd52ec71)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeContainer(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID1 ?? 0);

        });
```


<a id="helper-294ea44b4633c832"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.DiscoverProcedures`

Виконує показані виклики та оновлення стану.

**Параметри:** `content`, `filePath`, `relativeFileName`, `syntaxOnly`, `cancellationToken`, `requestedName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4459`.

`internal static IReadOnlyList<BadNewbieProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName, bool syntaxOnly = false,
            CancellationToken cancellationToken = default, string requestedName = null)`

**Результат:** `IReadOnlyList<BadNewbieProcedureInfo>`.

**Умови:**

- `IsCompiledScriptFilePath(filePath)`
- `IsSupportedScriptFilePath(filePath)`

**Виклики:**

- `IsCompiledScriptFilePath`
- `DiscoverCompiledProcedures`
- `IsSupportedScriptFilePath`
- `DiscoverCSharpAutoloadProcedures`
- `Array.Empty<BadNewbieProcedureInfo>`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal static IReadOnlyList<BadNewbieProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName, bool syntaxOnly = false,
            CancellationToken cancellationToken = default, string requestedName = null)
        {
            string originalScript = content ?? string.Empty;
            if (IsCompiledScriptFilePath(filePath))
            {
                var compiled = DiscoverCompiledProcedures(filePath, relativeFileName);
                return requestedName == null ? compiled : compiled
                    .Where(procedure => procedure.Name.Equals(requestedName, StringComparison.OrdinalIgnoreCase)).ToArray();
            }
            if (IsSupportedScriptFilePath(filePath))
            {
                return DiscoverCSharpAutoloadProcedures(originalScript, filePath, relativeFileName, syntaxOnly, cancellationToken, requestedName);
            }
            return Array.Empty<BadNewbieProcedureInfo>();
        }
```


<a id="helper-2fc583c0add334f2"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.QueueTargetTile`

Виконує показані виклики та оновлення стану.

**Параметри:** `ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3764`.

`internal void QueueTargetTile(ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default)`

**Результат:** `void`.

**Виклики:**

- `owner.ThrowIfCancellationRequested`
- `_pendingTargets.Enqueue`

Внутрішній код реалізації, не самостійний скрипт.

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
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.TerminateProcedures`

Виконує показані виклики та оновлення стану.

**Параметри:** `string selector`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieExecutionControl.cs:268`.

`internal int TerminateProcedures(string selector)`

**Результат:** `int`.

**Умови:**

- `all`
- `selector.Length == 0`
- `all || (selector.Length != 0

                        && MatchesProcedureSelector(selector, request.Selector))

                        || selected.Any(run => MatchesProcedureSelector(run.Key, request.Selector))`
- `run.TryStop()`

**Виклики:**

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

Повний код зберігається у файлі джерела; нижче наведено точні фрагменти.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal int TerminateProcedures(string selector)
        {
            selector = selector?.Trim() ?? string.Empty;
            bool all = selector.Equals("all", StringComparison.OrdinalIgnoreCase);
            if (all) _massMover?.Stop();
            if (all) _vendorPricer?.Stop();
            if (all) _follow?.RequestStop();
            BadNewbieRunningScript[] selected;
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

Виконує показані виклики та оновлення стану.

**Параметри:** `uint serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:10`.

`public static bool IsValid(uint serial)`

**Результат:** `bool`.

**Виклики:**

—

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsValid(uint serial)
        {
            return serial > 0 && serial < 0x80000000;
        }
```


<a id="helper-2db077d0d3fe1cb0"></a>
## `ClassicUO.Game.World.Get`

Виконує показані виклики та оновлення стану.

**Параметри:** `uint serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/World.cs:644`.

`public Entity Get(uint serial)`

**Результат:** `Entity`.

**Умови:**

- `SerialHelper.IsMobile(serial)`
- `ent == null`
- `ent != null && ent.IsDestroyed`

**Виклики:**

- [`SerialHelper.IsMobile`](Runtime-Helpers-6#helper-63ed1fa127b36fd3)
- `Mobiles.Get`
- `Items.Get`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5523`.

`public void ActivateHandle()`

**Результат:** `void`.

**Виклики:**

- [`bridge.ActivateHandle`](Runtime-Helpers-6#helper-6051ff22f14bcce9)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```


<a id="helper-2a732a826c4f3400"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddUserStatic`

Виконує показані виклики та оновлення стану.

**Параметри:** `int graphic, int x, int y, int z, int hue, int map`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6537`.

`private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)`

**Результат:** `int`.

**Умови:**

- `graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0`

**Виклики:**

- `string.Join`
- [`bridge.AddUserStatic`](Runtime-Helpers-C#helper-c78f30c3286e9d1f)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6228`.

`public void BandageSelf()`

**Результат:** `void`.

**Умови:**

- `foundBandages != string.Empty`

**Виклики:**

- [`FindType`](Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](Runtime-Helpers-2#helper-2ab81841a345092b) · [3](Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](Runtime-Helpers-7#helper-7de8216d2a645787) · [7](Runtime-Helpers-8#helper-8060738c230a8785) · [8](Runtime-Helpers-8#helper-8df9db3f1df05390))
- [`WaitTargetSelf`](Runtime-Helpers-D#helper-d4c5fc651b84da08)
- [`UseObject`](Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](Runtime-Helpers-9#helper-90cb4c05306cf655))
- [`SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id, InjectionValue color, InjectionValue msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5592`.

`public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg)`

**Результат:** `void`.

**Виклики:**

- [`CharPrint`](Runtime-Helpers-2#helper-23b284b581d4eff4) ([2](Runtime-Helpers-4#helper-4166d51365284e2d) · [3](Runtime-Helpers-C#helper-c6b2d2eeab816add) · [4](Runtime-Helpers-E#helper-e6466a2cd818449b))
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```


<a id="helper-22d94c2148dcd0f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConsolePrint`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5586`.

`public void ConsolePrint(InjectionValue msg)`

**Результат:** `void`.

**Виклики:**

- [`bridge.Print`](Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](Runtime-Helpers-C#helper-c717484eee38f833))
- `msg.ToString`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```


<a id="helper-22a9a43fecdb5dc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Виконує показані виклики та оновлення стану.

**Параметри:** `string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5893`.

`private int Equip(string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage)`

**Результат:** `int`.

**Умови:**

- `equipSets.TryGet(name, out var equipSet)`
- `bridge.IsOnline() == 0`
- `id == current`
- `id != 0`

**Виклики:**

- `equipSets.TryGet`
- [`bridge.IsOnline`](Runtime-Helpers-C#helper-c5014b34d35385e7)
- [`SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97)
- `equipSet.GetAtLayer`
- [`bridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd)
- `actions.EquipSavedItem`
- [`bridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68)
- [`bridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d)
- `actions.UnequipItem`
- [`bridge.Unequip`](Runtime-Helpers-F#helper-f94cf662ee168973)
- `injectionApi.Wait`

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1857`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2a86e37d17bcb40f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1321`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2101e20177ad39a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1671`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<a id="helper-2cda8d429a6a3bed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2074`.

**Результат:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-24336082f7e454b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1455`.

**Результат:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindDistance())`.

**Умови:** `arguments.Length > 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<a id="helper-2098720bb3eed1b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1399`.

**Результат:** `new InjectionValue(bridge.GetAutoSellDelay())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](Runtime-Helpers-3#helper-317a2f2f2d849370): `bridge.GetAutoSellDelay()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<a id="helper-298d95c7a9af2f69"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1463`.

**Результат:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-28cf92173b32bd1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1678`.

**Результат:** `new InjectionValue(bridge.GetGumpSerial(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<a id="helper-2e7fc7566c0f8715"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1646`.

**Результат:** `new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a id="helper-219b571561e31f7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1647`.

**Результат:** `new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a id="helper-23e6ac3843073b71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1574`.

**Результат:** `new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<a id="helper-21f819697225012f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1601`.

**Результат:** `new InjectionValue(bridge.GetScriptPath(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<a id="helper-29d518509a5bdef2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1599`.

**Результат:** `new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray())`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-22e59a9eced3b948"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2004`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<a id="helper-28cfda0722e95f0b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1996`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-2ea1efdd7dc33b9b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2042`.

**Результат:** `new InjectionValue(httpBody)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<a id="helper-26170c6b86d7e983"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1439`.

**Результат:** `new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<a id="helper-2772f611bcafdf79"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1572`.

**Результат:** `new InjectionValue(bridge.MaxStamina)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): [`bridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<a id="helper-28339a76fe87e261"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1341`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a id="helper-24ad0fd53c70d6a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1728`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<a id="helper-2e386a3a55928f91"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1760`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<a id="helper-2ac8d003e9261d3a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1754`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<a id="helper-20001757852bc73e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1726`.

**Результат:** `new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<a id="helper-2c17583001bab319"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1372`.

**Результат:** `new InjectionValue(bridge.LastAttack)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](Runtime-Helpers-5#helper-51dabedd8620f36b): [`bridge.LastAttack`](Runtime-Helpers-5#helper-51dabedd8620f36b).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-2dc73ae83515b4f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue[] values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4633`.

`private InjectionValue ExecuteEmptyContainer(InjectionValue[] values)`

**Результат:** `InjectionValue`.

**Умови:**

- `source == 0`

**Виклики:**

- `Math.Max`
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ResolveTransferObject`](Runtime-Helpers-E#helper-eda4ddf232b295f9)
- [`bridge.SelectContainer`](Runtime-Helpers-6#helper-634885cbcef1df94)
- [`ResolveTransferDestination`](Runtime-Helpers-2#helper-2fdb8b9792e2fa57)
- [`bridge.EmptyContainer`](Runtime-Helpers-2#helper-29d12fb5dad7fb86)

Внутрішній код реалізації, не самостійний скрипт.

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

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3094`.

**Умови:** `arguments.Length > 1`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a id="helper-28cf5f8d3d289284"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3128`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<a id="helper-2992e0807535c40d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5431`.

`public int FindCount(InjectionValue id)`

**Результат:** `int`.

**Виклики:**

- [`bridge.GetQuantity`](Runtime-Helpers-0#helper-0d54b184a9e6f7a0)
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```


<a id="helper-2ab81841a345092b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4821`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)`

**Результат:** `string`.

**Умови:**

- `container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase)`

**Виклики:**

- `container.String.Equals`
- [`FindType`](Runtime-Helpers-0#helper-0bcf4904598b7439) ([2](Runtime-Helpers-2#helper-2ab81841a345092b) · [3](Runtime-Helpers-3#helper-380ec0ced0eb342f) · [4](Runtime-Helpers-4#helper-4c39f6d71e8788ef) · [5](Runtime-Helpers-5#helper-5bf18893f49e3e3e) · [6](Runtime-Helpers-7#helper-7de8216d2a645787) · [7](Runtime-Helpers-8#helper-8060738c230a8785) · [8](Runtime-Helpers-8#helper-8df9db3f1df05390))
- [`ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4) ([2](Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`ConvertContainer`](Runtime-Helpers-B#helper-b322c83a37aeac47) ([2](Runtime-Helpers-E#helper-e8f71ea40db7e56e))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3788`.

`public int GetDistance(int id)`

**Результат:** `int`.

**Виклики:**

- [`bridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```


<a id="helper-205e7a43f3e4400d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEasyUO`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue number`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4006`.

`public string GetEasyUO(InjectionValue number)`

**Результат:** `string`.

**Виклики:**

- [`bridge.GetEasyUO`](Runtime-Helpers-8#helper-8487d2f608321491)
- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```


<a id="helper-2b2c43d5b6c03355"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5745`.

`public string GetFoundedTextColor()`

**Результат:** `string`.

**Виклики:**

—

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```


<a id="helper-233922806957f2b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

Виконує показані виклики та оновлення стану.

**Параметри:** `int id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3816`.

`public int GetNotoriety(int id)`

**Результат:** `int`.

**Виклики:**

- [`bridge.GetNotoriety`](Runtime-Helpers-2#helper-21db4f1b9aa0cfa5)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```


<a id="helper-27cc446e7a443f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Виконує показані виклики та оновлення стану.

**Параметри:** `string id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3776`.

`public int GetX(string id)`

**Результат:** `int`.

**Виклики:**

- [`GetX`](Runtime-Helpers-2#helper-27cc446e7a443f4f) ([2](Runtime-Helpers-3#helper-387ce7e60dc28bc5) · [3](Runtime-Helpers-D#helper-d2824ca78fc824ed))
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```


<a id="helper-20df63e0a5a77e91"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3779`.

`public int GetY()`

**Результат:** `int`.

**Виклики:**

- [`GetY`](Runtime-Helpers-2#helper-20df63e0a5a77e91) ([2](Runtime-Helpers-6#helper-69f7ecfa59f9715b) · [3](Runtime-Helpers-E#helper-ec5432aa9ed31e8a))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```


<a id="helper-2a5f4d88b41ec552"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Виконує показані виклики та оновлення стану.

**Параметри:** `int amount, string id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4586`.

`public int Grab(int amount, string id)`

**Результат:** `int`.

**Виклики:**

- [`CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```


<a id="helper-26e1d6fa19b455f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`

Виконує показані виклики та оновлення стану.

**Параметри:** `string source, InjectionValue mask`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5325`.

`private static bool MatchesTextMask(string source, InjectionValue mask)`

**Результат:** `bool`.

**Умови:**

- `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any`
- `mask.Kind != InjectionValueKind.String`
- `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)`
- `wanted.Length > 0 && haystack.IndexOf(wanted, StringComparison.OrdinalIgnoreCase) >= 0`

**Виклики:**

- [`NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `(mask.String ?? string.Empty).Trim`
- `raw.Equals`
- `raw.Split`
- `token.Trim`
- `haystack.IndexOf`

Внутрішній код реалізації, не самостійний скрипт.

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

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2228`.

`bool IsCurrentRequest()`

**Результат:** `bool`.

**Результат:** `ownership == null || ownership.IsMovementRequestCurrent(requestId)`.

**Виклики:** `ownership.IsMovementRequestCurrent`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
bool IsCurrentRequest() => ownership == null || ownership.IsMovementRequestCurrent(requestId);
```

<a id="helper-2fdb8b9792e2fa57"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue value, bool allowGround = false`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4643`.

`private int ResolveTransferDestination(InjectionValue value, bool allowGround = false)`

**Результат:** `int`.

**Умови:**

- `value.Kind == InjectionValueKind.String`
- `name.Equals("self", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("my", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`
- `bridge.Backpack > 0`
- `name.Equals("receiving", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("catchbag", StringComparison.OrdinalIgnoreCase)`

**Виклики:**

- `.Trim`
- `name.Equals`
- [`NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`TryGetObject`](Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`ResolveTransferObject`](Runtime-Helpers-E#helper-eda4ddf232b295f9)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3995`.

`public int StealthCnt()`

**Результат:** `int`.

**Виклики:**

- [`bridge.StealthCnt`](Runtime-Helpers-3#helper-3943568c1fcaa32b)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```


<a id="helper-2c708eba7e8f2261"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue value, out int container`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5133`.

`private bool TryResolveWorldItemQueryContainer(InjectionValue value, out int container)`

**Результат:** `bool`.

**Умови:**

- `value.Kind == InjectionValueKind.String`
- `text.Equals("ground", StringComparison.OrdinalIgnoreCase)`
- `text.Equals("my", StringComparison.OrdinalIgnoreCase) || text.Equals("backpack", StringComparison.OrdinalIgnoreCase)`
- `!NumberConversions.TryStr2Int(text, out literal)`

**Виклики:**

- `value.String.Trim`
- `text.Equals`
- [`NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`TryGetObject`](Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `int triggerId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3264`.

`public void WaitGump(int triggerId)`

**Результат:** `void`.

**Умови:**

- `bridge is IApiGumpAutomation automation`

**Виклики:**

- `automation.QueueGumpButtons`
- [`bridge.WaitGumpSelect`](Runtime-Helpers-D#helper-d350bc2bf683581e)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```


<a id="helper-20cd9b71fe8a3996"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Виконує показані виклики та оновлення стану.

**Параметри:** `string prompt1, string choice1, string prompt2, string choice2`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3486`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)`

**Результат:** `void`.

**Виклики:**

- [`bridge.WaitMenu`](Runtime-Helpers-4#helper-4f492f6405e8fa07)

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```


<a id="helper-2b069287c7aaf367"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

Виконує показані виклики та оновлення стану.

**Параметри:** `InjectionValue type`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4444`.

`public void WaitTargetGround(InjectionValue type)`

**Результат:** `void`.

**Виклики:**

- [`WaitTargetGround`](Runtime-Helpers-2#helper-2b069287c7aaf367) ([2](Runtime-Helpers-C#helper-c58b187a00fd3fc5))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```


<a id="helper-2ffb92e92dd69aeb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Виконує показані виклики та оновлення стану.

**Параметри:** `string id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4385`.

`public void WaitTargetObject(string id)`

**Результат:** `void`.

**Виклики:**

- [`WaitTargetObject`](Runtime-Helpers-0#helper-07761552562c6d2e) ([2](Runtime-Helpers-2#helper-2ffb92e92dd69aeb) · [3](Runtime-Helpers-7#helper-781ec0078ea6e9dd) · [4](Runtime-Helpers-B#helper-bc82b8d5576134d1))
- [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```


<a id="helper-2663962ee080d5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6003`.

`public int WarMode()`

**Результат:** `int`.

**Виклики:**

- [`bridge.WarMode`](Runtime-Helpers-0#helper-082bc053fa3c8409) ([2](Runtime-Helpers-E#helper-e56382f78bba2379))

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```


<a id="helper-25f1a82d3cec42ab"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1150`.

**Результат:** `bridge.CharacterTitle`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](Runtime-Helpers-A#helper-a99463f681371ae4): [`bridge.CharacterTitle`](Runtime-Helpers-A#helper-a99463f681371ae4).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

<a id="helper-28f4310893d7bccc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1135`.

**Результат:** `bridge.GetDir(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-2f88967e5a13c513"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1104`.

**Результат:** `bridge.GetMaxHP(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-28fa8b3532f8368e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4864`.

`values`

**Результат:** `values`.

**Результат:** `CompactGetMobiles(values)`.

**Виклики:** [`CompactGetMobiles`](Runtime-Helpers-A#helper-af8ac31ea719387b).

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a id="helper-285bed8c2820be8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1128`.

**Результат:** `bridge.FollowersMax`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](Runtime-Helpers-1#helper-1c8085a541f4961e): [`bridge.FollowersMax`](Runtime-Helpers-1#helper-1c8085a541f4961e).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-251466beab753bf2"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Результат:** `bridge.Armor`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): [`bridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-23d20c9b3caf4567"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1123`.

**Результат:** `bridge.ColdResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): [`bridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-25fcdaebcdd0153b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1125`.

**Результат:** `bridge.EnergyResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5): [`bridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-2bb7984554dd8617"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1132`.

**Результат:** `bridge.GetX(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

<a id="helper-257d48171c4454ff"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1133`.

**Результат:** `bridge.GetY(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

<a id="helper-25b0ad81b2febc54"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Результат:** `getter(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541).

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-2d0fa617d0df9666"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Виклики:** `getter`, [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d)).

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-20411d1e34bf6bde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Виклики:** `getter`, [`GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](Runtime-Helpers-9#helper-93966f714d89546d)).

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-2e1a32bd9977890e"></a>
## `InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`

Виконує показані виклики та оновлення стану.

**Параметри:** `int type, int hue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:17`.

`public bool Matches(int type, int hue)`

**Результат:** `bool`.

**Виклики:**

- `rules.Contains`

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public bool Matches(int type, int hue) => rules.Contains((type, hue)) || rules.Contains((type, -1))
            || rules.Contains((-1, hue)) || rules.Contains((-1, -1));
```


<a id="helper-2953e9b90d7902b2"></a>
## `InjectionScript.Runtime.State.NamedTypes.Set`

Виконує показані виклики та оновлення стану.

**Параметри:** `string name, int graphic`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:22`.

`public void Set(string name, int graphic)`

**Результат:** `void`.

**Умови:**

- `graphic < 0 || graphic > ushort.MaxValue`

**Виклики:**

- [`ValidateName`](Runtime-Helpers-3#helper-3bc5dc974a3b1bd4)

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `string name, string value`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:85`.

`public void Set(string name, string value)`

**Результат:** `void`.

**Умови:**

- `filePath == null`
- `File.Exists(temporary)`

**Виклики:**

- `ArgumentException.ThrowIfNullOrWhiteSpace`
- [`WithLock`](Runtime-Helpers-B#helper-b9c7e63ea67407ee)
- [`Read`](Runtime-Helpers-2#helper-2b56a5bc7d1c7c57)
- `Directory.CreateDirectory`
- `Path.GetDirectoryName`
- `Guid.NewGuid().ToString`
- `Guid.NewGuid`
- `JsonSerializer.Serialize`
- `stream.Flush`
- `File.Move`
- `File.Exists`
- `File.Delete`

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:119`.

`private Dictionary<string, string> Read()`

**Результат:** `Dictionary<string, string>`.

**Умови:**

- `!File.Exists(filePath)`
- `values == null`

**Виклики:**

- `File.Exists`
- `File.OpenRead`
- `JsonSerializer.Deserialize<Dictionary<string, string>>`

Внутрішній код реалізації, не самостійний скрипт.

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
