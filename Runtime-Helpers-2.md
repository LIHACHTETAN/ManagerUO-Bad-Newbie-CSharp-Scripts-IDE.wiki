[Українська](Runtime-Helpers-2) · [Русский](RU-Runtime-Helpers-2) · [English](EN-Runtime-Helpers-2) · [Deutsch](DE-Runtime-Helpers-2) · [Français](FR-Runtime-Helpers-2) · [Italiano](IT-Runtime-Helpers-2) · [Español](ES-Runtime-Helpers-2) · [繁體中文](ZH-TW-Runtime-Helpers-2) · [日本語](JA-Runtime-Helpers-2) · [한국어](KO-Runtime-Helpers-2)

# Допоміжні функції 2

Внутрішній код реалізації, не самостійний скрипт.

<a id="helper-29a2deba6b49fe23"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:431`.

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

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:423`.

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

Повертає значення виразу нижче.

**Параметри:** `name`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:217`.

`public bool Cancel(string name)`

**Результат:** `bool`.

**Результат:** `calls.Length != 0`.

**Виклики:** `Verify`, `active.Where(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)).ToArray`, `active.Where`, `call.Cancellation.Cancel`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.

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

**Параметри:** `arguments`

**Джерело:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:344`.

`private void SetStateEvent(object?[] arguments)`

**Результат:** `void`.

**Виклики:** `EventName`, `RemoveState`, `Flag`, `name.ToLowerInvariant`, `native`, `Convert.ToString`, `NumberConversions.TryStr2Int`, `HandlerName`.

**Умови:** `name.Length == 0`; `!Flag(arguments[1])`; `sourceName == ""`; `arguments.Length == 3`.

**Виклики:**
- [`ClassicUO.CSharp.CSharpCallbacks.EventName`](Runtime-Helpers-4#helper-4e1b1aa3fcc543de): `EventName(arguments[0])`.
- [`ClassicUO.CSharp.CSharpCallbacks.RemoveState`](Runtime-Helpers-6#helper-63341463bcc61a9e): `RemoveState(name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Flag`](Runtime-Helpers-C#helper-c7627ac0afdaf07e): `Flag(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out _)`.
- [`ClassicUO.CSharp.CSharpCallbacks.HandlerName`](Runtime-Helpers-7#helper-7d7058e815357301): `HandlerName(arguments[2])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Flag`](Runtime-Helpers-C#helper-c7627ac0afdaf07e): `Flag(arguments[2])`.
- [`ClassicUO.CSharp.CSharpCallbacks.HandlerName`](Runtime-Helpers-7#helper-7d7058e815357301): `HandlerName(arguments[3])`.
- [`ClassicUO.CSharp.CSharpCallbacks.ReadMobiles`](Runtime-Helpers-5#helper-540efac6c3d98a71): `ReadMobiles()`.
- [`ClassicUO.CSharp.CSharpCallbacks.ReadState`](Runtime-Helpers-E#helper-e5f495f2b91baaff): `ReadState(name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.
- [`ClassicUO.CSharp.CSharpCallbacks.Subscribe`](Runtime-Helpers-F#helper-f59b50a9774532b9): `Subscribe(sourceName, _ => { Trigger(state); return Task.CompletedTask; })`.
- [`ClassicUO.CSharp.CSharpCallbacks.Trigger`](Runtime-Helpers-F#helper-fcf5fb380fc8cfda): `Trigger(state)`.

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
        }
    }
```

<a id="helper-2418e6bc305a9571"></a>
## `ClassicUO.Configuration.BackNewbieRuleLists.BelongsTo`

Повертає значення виразу нижче.

**Параметри:** `rule`, `listId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Configuration/BackNewbieRuleList.cs:23`.

`internal static bool BelongsTo(BackNewbieItemRule rule, string listId)`

**Результат:** `bool`.

**Виклики:** `string.Equals`, `string.IsNullOrEmpty`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal static bool BelongsTo(BackNewbieItemRule rule, string listId) => rule != null
            && string.Equals(string.IsNullOrEmpty(rule.ListId) ? DefaultId : rule.ListId,
                listId, StringComparison.Ordinal);
```

<a id="helper-2c1203a400624258"></a>
## `ClassicUO.Game.GameActions.RequestMobileStatus`

Виконує показані виклики та оновлення стану.

**Параметри:** `world`, `serial`, `force`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:734`.

`public static void RequestMobileStatus(World world, uint serial, bool force = false)`

**Результат:** `void`.

**Виклики:** `world.Get`, `SendCloseStatus`, `SerialHelper.IsValid`, `Socket.Send_StatusRequest`.

**Умови:** `world.InGame`; `ent != null`; `force`; `ent.HitsRequest >= HitsRequestStatus.Pending`.

**Виклики:**
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `world.Get(serial)`.
- [`ClassicUO.Game.SerialHelper.IsValid`](Runtime-Helpers-2#helper-283df44d6e62c317): `SerialHelper.IsValid(serial)`.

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

**Параметри:** `world`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:933`.

`public static void UsePrimaryAbility(World world)`

**Результат:** `void`.

**Виклики:** `SendAbility`.

**Умови:** `world?.Player == null`; `((byte) ability & 0x80) == 0`.

**Виклики:**
- [`ClassicUO.Game.GameActions.SendAbility`](Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, (byte)ability, true)`.
- [`ClassicUO.Game.GameActions.SendAbility`](Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, 0, true)`.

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

Повертає значення виразу нижче.

**Параметри:** `x`, `y`, `z`, `map`, `options`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3703`.

`public int CheckLosCell(int x, int y, int z, int map, int options)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; int algorithm = options & 0xFF; if (algorithm < 1 || algorithm > 4) algorithm = 3; bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0); bool allowWindow = algorithm == 4 && (options & 0x400) != 0; bool Blocks(StaticTiles data, int tileZ) { int height = Math.Max(1, (int)data.Height); bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2; if (!overlapsRay) return false; if (data.IsWindow && allowWindow) return false; return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) { if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20) return 0; continue; } if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z)) return 0; if (tile is Multi multi && Blocks(multi.ItemData, multi.Z)) return 0; if (tile is Item item && Blocks(item.ItemData, item.Z)) return 0; } return 1; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; int algorithm = options & 0xFF; if (algorithm < 1 || algorithm > 4) algorithm = 3; bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0); bool allowWindow = algorithm == 4 && (options & 0x400) != 0; bool Blocks(StaticTiles data, int tileZ) { int height = Math.Max(1, (int)data.Height); bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2; if (!overlapsRay) return false; if (data.IsWindow && allowWindow) return false; return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) { if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20) return 0; continue; } if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z)) return 0; if (tile is Multi multi && Blocks(multi.ItemData, multi.Z)) return 0; if (tile is Item item && Blocks(item.ItemData, item.Z)) return 0; } return 1; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(staticTile.ItemData, staticTile.Z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(multi.ItemData, multi.Z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(item.ItemData, item.Z)`.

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

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3468`.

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

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3812`.

`public void ClearUserStatics()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearUserStatics)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearUserStatics)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

<a id="helper-207c56325672a43e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`

Виконує показані виклики та оновлення стану.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1809`.

`public void ClientHide(int serial)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)serial)) as Entity; if (entity == null || entity.IsDestroyed) { Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded."); return; } if (entity.Serial == _world.Player?.Serial) { Error("UO.ClientHide: refusing to hide the player locally."); return; } HideLocally(entity); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)serial)) as Entity; if (entity == null || entity.IsDestroyed) { Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded."); return; } if (entity.Serial == _world.Player?.Serial) { Error("UO.ClientHide: refusing to hide the player locally."); return; } HideLocally(entity); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)serial))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.ClientHide: refusing to hide the player locally.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`](Runtime-Helpers-D#helper-df164d5e0cb24e0a): `HideLocally(entity)`.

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

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:429`.

`public void DisconnectClient()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { // With AR enabled, let the automatic disconnect pause resume on // login. With AR disabled, this worker must reach its own Connect. if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)) _manager.BeginScriptControlledDisconnect(_scriptKey); if (_world.SessionControl is { } session) { session.RequestDisconnect(); _manager.PrepareForReconnect(); return; } LoginScene loginScene = Client.Game.GetScene<LoginScene>(); // Disconnect also cancels any active or in-flight transport. NetClient.Socket.Disconnect(); _manager.PrepareForReconnect(); // Socket.Disconnect detaches its callback, so it does not trigger // GameScene's normal connection-loss handler. Schedule the same // preserving transition explicitly when automatic reconnect is on. // With AR off, keep the worker alive for a later UO.Connect call. if (Settings.GlobalSettings.Reconnect) Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko(); if (loginScene != null) { loginScene.Reconnect = Settings.GlobalSettings.Reconnect; loginScene.PopupMessage = null; loginScene.CurrentLoginStep = LoginSteps.Main; } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { // With AR enabled, let the automatic disconnect pause resume on // login. With AR disabled, this worker must reach its own Connect. if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)) _manager.BeginScriptControlledDisconnect(_scriptKey); if (_world.SessionControl is { } session) { session.RequestDisconnect(); _manager.PrepareForReconnect(); return; } LoginScene loginScene = Client.Game.GetScene<LoginScene>(); // Disconnect also cancels any active or in-flight transport. NetClient.Socket.Disconnect(); _manager.PrepareForReconnect(); // Socket.Disconnect detaches its callback, so it does not trigger // GameScene's normal connection-loss handler. Schedule the same // preserving transition explicitly when automatic reconnect is on. // With AR off, keep the worker alive for a later UO.Connect call. if (Settings.GlobalSettings.Reconnect) Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko(); if (loginScene != null) { loginScene.Reconnect = Settings.GlobalSettings.Reconnect; loginScene.PopupMessage = null; loginScene.CurrentLoginStep = LoginSteps.Main; } })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.BeginScriptControlledDisconnect`](Runtime-Helpers-B#helper-bcf0e6fb88b3884f): `_manager.BeginScriptControlledDisconnect(_scriptKey)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.PrepareForReconnect`](Runtime-Helpers-D#helper-d9d955156b40a8e3): `_manager.PrepareForReconnect()`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** `Немає параметрів.`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:789`.

`public int Dismount()`

**Результат:** `int`.

**Виклики:**

- `Invoke`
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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `sourceContainerId`, `targetContainerId`, `delayMs`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1405`.

`public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)`

**Результат:** `int`.

**Результат:** `0`; `result.Selected > 0 && result.Sent == result.Selected ? 1 : 0`.

**Виклики:** `Invoke`, `Stopwatch.StartNew`, `Wait`, `Error`, `MoveContainerItems`.

**Умови:** `sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId`; `!ready`; `!requested`; `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source

                        && source.ContainerContentsReceived)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source && source.ContainerContentsReceived)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source && source.ContainerContentsReceived)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Item source = _world.Items.Get((uint)sourceContainerId); if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null || (!source.IsCorpse && !source.ItemData.IsContainer)) return false; GameActions.DoubleClick(_world, source.Serial); return true; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Item source = _world.Items.Get((uint)sourceContainerId); if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null || (!source.IsCorpse && !source.ItemData.IsContainer)) return false; GameActions.DoubleClick(_world, source.Serial); return true; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)targetContainerId)`.
- [`ClassicUO.Game.GameActions.DoubleClick`](Runtime-Helpers-5#helper-5745986541241ad9): `GameActions.DoubleClick(_world, source.Serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(25)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.EmptyContainer: no complete container contents arrived within 3000 ms.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveContainerItems`](Runtime-Helpers-C#helper-c56729f69408ad67): `MoveContainerItems(sourceContainerId, -1, -1, targetContainerId, -1, -1, 0, delayMs, false)`.

Внутрішній код реалізації, не самостійний скрипт.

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

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2252`.

`public void EquipLastWeapon()`

**Результат:** `void`.

**Виклики:** `Equip`.

**Умови:** `_lastRightHand != 0`; `_lastLeftHand != 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `Equip((int)Layer.OneHanded, _lastRightHand)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `Equip((int)Layer.TwoHanded, _lastLeftHand)`.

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

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2600`.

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

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1240`.

`private static string FormatTileInfo(GameObject tile, int map)`

**Результат:** `string`.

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

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:244`.

`public string GetAltName(int id)`

**Результат:** `string`.

**Результат:** `GetTitle(id)`.

**Виклики:** `GetTitle`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `GetTitle(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetAltName(int id) => GetTitle(id);
```

<a id="helper-2218d689dd4a99fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3877`.

`public int GetAutoBuyDelay()`

**Результат:** `int`.

**Результат:** `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetAutoBuyDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3);
```

<a id="helper-27a18aa011b7f9f7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`

Повертає значення виразу нижче.

**Параметри:** `containerId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2480`.

`public int[] GetContent(int containerId)`

**Результат:** `int[]`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId)) .Select(item => (int)item.Serial).ToArray())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId)) .Select(item => (int)item.Serial).ToArray())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-2b37a5768fb80c90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`

Повертає значення виразу нижче.

**Параметри:** `control`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4184`.

`private static string GetControlText(Control control)`

**Результат:** `string`.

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

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2931`.

`public int GetGraphics(int id)`

**Результат:** `int`.

**Результат:** `WithEntity(id, e => e.Graphic)`.

**Виклики:** `WithEntity`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Graphic)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

<a id="helper-21db4f1b9aa0cfa5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:327`.

`public int GetNotoriety(int id)`

**Результат:** `int`.

**Результат:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.World.Get`](Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

<a id="helper-27b53088f3dd3320"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3754`.

`public int[] GetQuestArrow()`

**Результат:** `int[]`.

**Результат:** `Invoke(() => _world.CharacterPanels.QuestArrow())`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.QuestArrow())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.QuestArrow())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetQuestArrow() => Invoke(() => _world.CharacterPanels.QuestArrow());
```

<a id="helper-23d42981a758d0ff"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2474`.

`public int[] GetWorldItems()`

**Результат:** `int[]`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.OnGround) .Select(item => (int)item.Serial).ToArray())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.OnGround) .Select(item => (int)item.Serial).ToArray())`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int[] GetWorldItems() => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-281c6b26a9278cf2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetZ(int id)`

**Результат:** `int`.

**Результат:** `WithEntity(id, e => e.Z)`.

**Виклики:** `WithEntity`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Z)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

<a id="helper-204cdca54887a032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`

Повертає значення виразу нижче.

**Параметри:** `value`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2400`.

`private static string NormalizeAbilityName(string value)`

**Результат:** `string`.

**Виклики:** `string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant`, `string.Concat`, `(value ?? string.Empty).Where`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeAbilityName(string value) => string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant();
```

<a id="helper-263734bf178089ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`

Виконує показані виклики та оновлення стану.

**Параметри:** `string title, string text`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1118`.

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

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1709`.

`public void PartyAcceptInvite()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Party.Inviter == 0) return; GameActions.RequestPartyAccept(_world.Party.Inviter); _world.Party.Leader = _world.Party.Inviter; _world.Party.Inviter = 0; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Party.Inviter == 0) return; GameActions.RequestPartyAccept(_world.Party.Inviter); _world.Party.Leader = _world.Party.Inviter; _world.Party.Inviter = 0; })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.GameActions.RequestPartyAccept`](Runtime-Helpers-8#helper-86bd223c571d45dd): `GameActions.RequestPartyAccept(_world.Party.Inviter)`.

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

**Параметри:** `mobile`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4080`.

`private void RegisterFound(Mobile mobile)`

**Результат:** `void`.

**Виклики:** `RegisterFoundSerial`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`](Runtime-Helpers-0#helper-0d14971c426ae35a): `RegisterFoundSerial(unchecked((int)mobile.Serial))`.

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

**Параметри:** `tileTarget`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:901`.

`public void RequestClientTarget(bool tileTarget)`

**Результат:** `void`.

**Виклики:** `Interlocked.Increment`, `Array.Empty<int>`, `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _clientTargetCancellation.Unregister(); Action<GameObject> callback = target => { if (request != Volatile.Read(ref _clientTargetRequest)) return; _clientTargetCancellation.Unregister(); if (target == null || (!tileTarget && !(target is Entity))) _clientTargetResponse = Array.Empty<int>(); else { int serial = target is Entity entity ? (int)entity.Serial : 0; _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z }; } _clientTargetResponsePresent = true; }; _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral); // Cancellation may run on a worker thread. Queue ownership-checked // cleanup without waiting for the game thread or clearing a newer cursor. _clientTargetCancellation = _cancellationToken.Register( () => _manager.ReleaseObjectSelection(callback)); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _clientTargetCancellation.Unregister(); Action<GameObject> callback = target => { if (request != Volatile.Read(ref _clientTargetRequest)) return; _clientTargetCancellation.Unregister(); if (target == null || (!tileTarget && !(target is Entity))) _clientTargetResponse = Array.Empty<int>(); else { int serial = target is Entity entity ? (int)entity.Serial : 0; _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z }; } _clientTargetResponsePresent = true; }; _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral); // Cancellation may run on a worker thread. Queue ownership-checked // cleanup without waiting for the game thread or clearing a newer cursor. _clientTargetCancellation = _cancellationToken.Register( () => _manager.ReleaseObjectSelection(callback)); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`](Runtime-Helpers-9#helper-91def482a5f4b471): `_manager.ReleaseObjectSelection(callback)`.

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

Розбирає або знаходить значення аргументу за правилами, показаними в коді.

**Параметри:** `spellNameOrId`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2451`.

`public int ResolveSpell(string spellNameOrId)`

**Результат:** `int`.

**Результат:** `ResolveClassicUOSpellId(spellNameOrId)`.

**Виклики:** `ResolveClassicUOSpellId`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`](Runtime-Helpers-3#helper-3323251b48c006f9): `ResolveClassicUOSpellId(spellNameOrId)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int ResolveSpell(string spellNameOrId) => ResolveClassicUOSpellId(spellNameOrId);
```

<a id="helper-2cf5f101752a3007"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`, `entry`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:708`.

`public void SetContextMenuHook(int id, int entry)`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetContextMenuHook((uint)id, entry))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetContextMenuHook((uint)id, entry))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetContextMenuHook`](Runtime-Helpers-1#helper-142772e6d71400c7): `_manager.SetContextMenuHook((uint)id, entry)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetContextMenuHook(int id, int entry) => Invoke(() => _manager.SetContextMenuHook((uint)id, entry));
```

<a id="helper-2a14269a99e31840"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`

Повертає значення виразу нижче.

**Параметри:** `name`, `quality`, `includeUi`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3901`.

`public int Snap(string name, int quality, bool includeUi)`

**Результат:** `int`.

**Результат:** `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("Snap")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi));
```

<a id="helper-26c16927859ea765"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:325`.

`public void StopAllScripts()`

**Результат:** `void`.

**Виклики:** `_manager.StopAll`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopAll`](Runtime-Helpers-1#helper-1383297b29b6b892): `_manager.StopAll()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void StopAllScripts() => _manager.StopAll();
```

<a id="helper-2b08de49206f3314"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`

Повертає значення виразу нижче.

**Параметри:** `subrutineName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2929`.

`public bool SubExists(string subrutineName)`

**Результат:** `bool`.

**Результат:** `_manager.FindProcedureByName(subrutineName) != null`.

**Виклики:** `_manager.FindProcedureByName`.

**Виклики:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`](Runtime-Helpers-B#helper-b7c6bac0fd0e772e): `_manager.FindProcedureByName(subrutineName)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public bool SubExists(string subrutineName) => _manager.FindProcedureByName(subrutineName) != null;
```

<a id="helper-2a9d86ffa1dfe9aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`

Виконує показані виклики та оновлення стану.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3904`.

`public void TrackOff()`

**Результат:** `void`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0))`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void TrackOff() => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0));
```

<a id="helper-278d1f2efa1df76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`

Повертає значення виразу нижче.

**Параметри:** `windowIndex`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:641`.

`public int TradeContainer(int windowIndex)`

**Результат:** `int`.

**Виклики:** `Invoke`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID1 ?? 0); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID1 ?? 0); })`. Кандидати перевантаження: джерело не підтверджує вибір конкретного варіанта.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(windowIndex)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int TradeContainer(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID1 ?? 0);

        });
```

<a id="helper-294ea44b4633c832"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.DiscoverProcedures`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `content`, `filePath`, `relativeFileName`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3952`.

`internal static IReadOnlyList<YokoProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName)`

**Результат:** `IReadOnlyList<YokoProcedureInfo>`.

**Результат:** `DiscoverCompiledProcedures(filePath, relativeFileName)`; `DiscoverCSharpAutoloadProcedures(originalScript, filePath, relativeFileName)`; `Array.Empty<YokoProcedureInfo>()`.

**Виклики:** `IsCompiledScriptFilePath`, `DiscoverCompiledProcedures`, `IsSupportedScriptFilePath`, `DiscoverCSharpAutoloadProcedures`, `Array.Empty<YokoProcedureInfo>`.

**Умови:** `IsCompiledScriptFilePath(filePath)`; `IsSupportedScriptFilePath(filePath)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
internal static IReadOnlyList<YokoProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName)
        {
            string originalScript = content ?? string.Empty;
            if (IsCompiledScriptFilePath(filePath)) return DiscoverCompiledProcedures(filePath, relativeFileName);
            if (IsSupportedScriptFilePath(filePath))
            {
                return DiscoverCSharpAutoloadProcedures(originalScript, filePath, relativeFileName);
            }
            return Array.Empty<YokoProcedureInfo>();
        }
```

<a id="helper-2fc583c0add334f2"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.QueueTargetTile`

Виконує показані виклики та оновлення стану.

**Параметри:** `graphic`, `x`, `y`, `z`, `owner`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3296`.

`internal void QueueTargetTile(ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default)`

**Результат:** `void`.

**Виклики:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.Enqueue`.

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
## `ClassicUO.Game.Managers.YokoInjectionManager.TerminateProcedures`

Виконує показані виклики та оновлення стану.

**Параметри:** `string selector`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:110`.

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

Повертає значення виразу нижче.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:10`.

`public static bool IsValid(uint serial)`

**Результат:** `bool`.

**Результат:** `serial > 0 && serial < 0x80000000`.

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

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `serial`

**Джерело:** `Project_Full/src/ClassicUO.Client/Game/World.cs:525`.

`public Entity Get(uint serial)`

**Результат:** `Entity`.

**Результат:** `ent`.

**Виклики:** `SerialHelper.IsMobile`, `Mobiles.Get`, `Items.Get`.

**Умови:** `SerialHelper.IsMobile(serial)`; `ent == null`; `ent != null && ent.IsDestroyed`.

**Виклики:**
- [`ClassicUO.Game.SerialHelper.IsMobile`](Runtime-Helpers-6#helper-63ed1fa127b36fd3): `SerialHelper.IsMobile(serial)`.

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

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5371`.

`public void ActivateHandle()`

**Результат:** `void`.

**Виклики:** `bridge.ActivateHandle`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<a id="helper-2a732a826c4f3400"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddUserStatic`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `graphic`, `x`, `y`, `z`, `hue`, `map`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6385`.

`private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)`

**Результат:** `int`.

**Результат:** `-1`; `id`.

**Виклики:** `string.Join`, `bridge.AddUserStatic`.

**Умови:** `graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddUserStatic`](Runtime-Helpers-C#helper-c78f30c3286e9d1f): `bridge.AddUserStatic(id, graphic, x, y, z, hue, map)`.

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

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6076`.

`public void BandageSelf()`

**Результат:** `void`.

**Виклики:** `FindType`, `WaitTargetSelf`, `UseObject`, `SystemMessage`.

**Умови:** `foundBandages != string.Empty`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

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

**Параметри:** `id`, `color`, `msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg)`

**Результат:** `void`.

**Виклики:** `CharPrint`, `GetObject`, `NumberConversions.ToInt`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a id="helper-22d94c2148dcd0f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConsolePrint`

Виконує показані виклики та оновлення стану.

**Параметри:** `msg`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5434`.

`public void ConsolePrint(InjectionValue msg)`

**Результат:** `void`.

**Виклики:** `bridge.Print`, `msg.ToString`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<a id="helper-22a9a43fecdb5dc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `name`, `equipSets`, `supportedLayers`, `successMessage`, `missingMessage`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5741`.

`private int Equip(string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage)`

**Результат:** `int`.

**Результат:** `0`; `success ? 1 : 0`.

**Виклики:** `equipSets.TryGet`, `bridge.IsOnline`, `SystemMessage`, `equipSet.GetAtLayer`, `bridge.ObjAtLayer`, `actions.EquipSavedItem`, `bridge.Equip`, `bridge.UseObject`.

**Умови:** `equipSets.TryGet(name, out var equipSet)`; `bridge.IsOnline() == 0`; `id == current`; `id != 0`.

**Виклики:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](Runtime-Helpers-1#helper-13a639ed21dbbdd3): `equipSets.TryGet(name, out var equipSet)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Equipment set requires an active connection.")`.
- [`InjectionScript.Runtime.State.EquipSet.GetAtLayer`](Runtime-Helpers-F#helper-f48425449bdcdf0f): `equipSet.GetAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(layer)`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(state.DressSpeed)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(success ? successMessage : "Some equipment set requests were rejected.")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(missingMessage)`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1776`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1245`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1593`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1987`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1379`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1323`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1387`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1600`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1568`.

**Результат:** `new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a id="helper-219b571561e31f7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1569`.

**Результат:** `new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a id="helper-23e6ac3843073b71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1496`.

**Результат:** `new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<a id="helper-21f819697225012f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1523`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1521`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1917`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1909`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1955`.

**Результат:** `new InjectionValue(httpBody)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<a id="helper-26170c6b86d7e983"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1363`.

**Результат:** `new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)))`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<a id="helper-2772f611bcafdf79"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1494`.

**Результат:** `new InjectionValue(bridge.MaxStamina)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<a id="helper-28339a76fe87e261"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1265`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1650`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1682`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1676`.

**Результат:** `InjectionValue.Unit`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<a id="helper-20001757852bc73e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Гілка обробляє лише вказане ім’я команди.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1648`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1296`.

**Результат:** `new InjectionValue(bridge.LastAttack)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-2dc73ae83515b4f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `values`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4518`.

`private InjectionValue ExecuteEmptyContainer(InjectionValue[] values)`

**Результат:** `InjectionValue`.

**Результат:** `InjectionValue.Zero`; `new InjectionValue(bridge.EmptyContainer(source, destination, delay))`.

**Виклики:** `Math.Max`, `NumberConversions.ToInt`, `ResolveTransferObject`, `bridge.SelectContainer`, `ResolveTransferDestination`, `bridge.EmptyContainer`.

**Умови:** `source == 0`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`](Runtime-Helpers-E#helper-eda4ddf232b295f9): `ResolveTransferObject(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectContainer`](Runtime-Helpers-6#helper-634885cbcef1df94): `bridge.SelectContainer()`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmptyContainer`](Runtime-Helpers-2#helper-29d12fb5dad7fb86): `bridge.EmptyContainer(source, destination, delay)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2942`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2976`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<a id="helper-2992e0807535c40d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5279`.

`public int FindCount(InjectionValue id)`

**Результат:** `int`.

**Результат:** `bridge.GetQuantity(GetObject(id))`.

**Виклики:** `bridge.GetQuantity`, `GetObject`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

<a id="helper-2ab81841a345092b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `type`, `color`, `container`, `range`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4706`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)`

**Результат:** `string`.

**Результат:** `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`; `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false)`.

**Виклики:** `container.String.Equals`, `FindType`, `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`.

**Умови:** `container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase)`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(range)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false)`.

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

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3672`.

`public int GetDistance(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetDistance(id)`.

**Виклики:** `bridge.GetDistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```

<a id="helper-205e7a43f3e4400d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEasyUO`

Повертає значення виразу нижче.

**Параметри:** `number`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3890`.

`public string GetEasyUO(InjectionValue number)`

**Результат:** `string`.

**Результат:** `bridge.GetEasyUO(NumberConversions.ToInt(number))`.

**Виклики:** `bridge.GetEasyUO`, `NumberConversions.ToInt`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<a id="helper-2b2c43d5b6c03355"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5593`.

`public string GetFoundedTextColor()`

**Результат:** `string`.

**Результат:** `selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000"`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

<a id="helper-233922806957f2b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3700`.

`public int GetNotoriety(int id)`

**Результат:** `int`.

**Результат:** `bridge.GetNotoriety(id)`.

**Виклики:** `bridge.GetNotoriety`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a id="helper-27cc446e7a443f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Повертає значення виразу нижче.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3660`.

`public int GetX(string id)`

**Результат:** `int`.

**Результат:** `GetX(GetObject(id))`.

**Виклики:** `GetX`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](Runtime-Helpers-D#helper-d2824ca78fc824ed): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<a id="helper-20df63e0a5a77e91"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3663`.

`public int GetY()`

**Результат:** `int`.

**Результат:** `GetY("self")`.

**Виклики:** `GetY`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](Runtime-Helpers-6#helper-69f7ecfa59f9715b): `GetY("self")`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a id="helper-2a5f4d88b41ec552"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Повертає значення виразу нижче.

**Параметри:** `amount`, `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4471`.

`public int Grab(int amount, string id)`

**Результат:** `int`.

**Результат:** `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

**Виклики:** `CompactGrab`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a id="helper-26e1d6fa19b455f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `source`, `mask`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5173`.

`private static bool MatchesTextMask(string source, InjectionValue mask)`

**Результат:** `bool`.

**Результат:** `true`; `NumberConversions.ToInt(mask) <= 0`; `false`.

**Виклики:** `NumberConversions.ToInt`, `(mask.String ?? string.Empty).Trim`, `raw.Equals`, `raw.Split`, `token.Trim`, `haystack.IndexOf`.

**Умови:** `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any`; `mask.Kind != InjectionValueKind.String`; `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)`; `wanted.Length > 0 && haystack.IndexOf(wanted, StringComparison.OrdinalIgnoreCase) >= 0`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(mask)`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2135`.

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

Розбирає або знаходить значення аргументу за правилами, показаними в коді.

**Параметри:** `value`, `allowGround`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4528`.

`private int ResolveTransferDestination(InjectionValue value, bool allowGround = false)`

**Результат:** `int`.

**Результат:** `bridge.Backpack`; `receiving`; `0`; `serial`; `ResolveTransferObject(value, allowGround)`.

**Виклики:** `.Trim`, `name.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`, `ResolveTransferObject`.

**Умови:** `value.Kind == InjectionValueKind.String`; `name.Equals("self", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("my", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`; `bridge.Backpack > 0`; `name.Equals("receiving", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("catchbag", StringComparison.OrdinalIgnoreCase)`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name, out int serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`](Runtime-Helpers-E#helper-eda4ddf232b295f9): `ResolveTransferObject(value, allowGround)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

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

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3879`.

`public int StealthCnt()`

**Результат:** `int`.

**Результат:** `bridge.StealthCnt()`.

**Виклики:** `bridge.StealthCnt`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<a id="helper-2c708eba7e8f2261"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`

Перевіряє умови нижче й повертає показаний результат.

**Параметри:** `value`, `container`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4988`.

`private bool TryResolveWorldItemQueryContainer(InjectionValue value, out int container)`

**Результат:** `bool`.

**Результат:** `true`; `container > 0`; `TryGetObject(new InjectionValue(text), out container) && container > 0`; `false`.

**Виклики:** `value.String.Trim`, `text.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`.

**Умови:** `value.Kind == InjectionValueKind.String`; `text.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `text.Equals("my", StringComparison.OrdinalIgnoreCase) || text.Equals("backpack", StringComparison.OrdinalIgnoreCase)`; `!NumberConversions.TryStr2Int(text, out literal)`.

**Виклики:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(new InjectionValue(text), out container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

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

**Параметри:** `triggerId`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3143`.

`public void WaitGump(int triggerId)`

**Результат:** `void`.

**Виклики:** `automation.QueueGumpButtons`, `bridge.WaitGumpSelect`.

**Умови:** `bridge is IApiGumpAutomation automation`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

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

**Параметри:** `prompt1`, `choice1`, `prompt2`, `choice2`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3361`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)`

**Результат:** `void`.

**Виклики:** `bridge.WaitMenu`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a id="helper-2b069287c7aaf367"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

Виконує показані виклики та оновлення стану.

**Параметри:** `type`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4328`.

`public void WaitTargetGround(InjectionValue type)`

**Результат:** `void`.

**Виклики:** `WaitTargetGround`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a id="helper-2ffb92e92dd69aeb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Виконує показані виклики та оновлення стану.

**Параметри:** `id`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4269`.

`public void WaitTargetObject(string id)`

**Результат:** `void`.

**Виклики:** `WaitTargetObject`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a id="helper-2663962ee080d5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5851`.

`public int WarMode()`

**Результат:** `int`.

**Результат:** `bridge.WarMode()`.

**Виклики:** `bridge.WarMode`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](Runtime-Helpers-0#helper-082bc053fa3c8409): `bridge.WarMode()`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a id="helper-25f1a82d3cec42ab"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1071`.

**Результат:** `bridge.CharacterTitle`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

<a id="helper-28f4310893d7bccc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Результат:** `bridge.GetDir(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-2f88967e5a13c513"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1025`.

**Результат:** `bridge.GetMaxHP(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-28fa8b3532f8368e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4649`.

`values`

**Результат:** `values`.

**Результат:** `CompactGetMobiles(values)`.

**Виклики:** `CompactGetMobiles`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**Результат:** `bridge.FollowersMax`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-23d20c9b3caf4567"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**Результат:** `bridge.ColdResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-25fcdaebcdd0153b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**Результат:** `bridge.EnergyResistance`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-2bb7984554dd8617"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1053`.

**Результат:** `bridge.GetX(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

<a id="helper-257d48171c4454ff"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`

Виклик виконує збережений delegate обробника. Метод реєстрації створює цей delegate під час побудови API.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1054`.

**Результат:** `bridge.GetY(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

<a id="helper-25b0ad81b2febc54"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Результат:** `getter(bridge.Self)`.

**Виклики:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-2d0fa617d0df9666"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Повертає значення виразу нижче.

**Параметри:** Немає параметрів.

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Виклики:** `getter`, `GetObject`.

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

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Результат:** `value`.

**Результат:** `getter(GetObject(value))`.

**Виклики:** `getter`, `GetObject`.

**Виклики:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-2e1a32bd9977890e"></a>
## `InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`

Повертає значення виразу нижче.

**Параметри:** `type`, `hue`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:17`.

`public bool Matches(int type, int hue)`

**Результат:** `bool`.

**Виклики:** `rules.Contains`.

Внутрішній код реалізації, не самостійний скрипт.

```csharp INTERNALIMPLEMENTATION
public bool Matches(int type, int hue) => rules.Contains((type, hue)) || rules.Contains((type, -1))
            || rules.Contains((-1, hue)) || rules.Contains((-1, -1));
```

<a id="helper-2953e9b90d7902b2"></a>
## `InjectionScript.Runtime.State.NamedTypes.Set`

Виконує показані виклики та оновлення стану.

**Параметри:** `name`, `graphic`

**Джерело:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:22`.

`public void Set(string name, int graphic)`

**Результат:** `void`.

**Виклики:** `ValidateName`.

**Умови:** `graphic < 0 || graphic > ushort.MaxValue`.

**Виклики:**
- [`InjectionScript.Runtime.State.NamedTypes.ValidateName`](Runtime-Helpers-3#helper-3bc5dc974a3b1bd4): `ValidateName(name)`.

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

**Виклики:**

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
