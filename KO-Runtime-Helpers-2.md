[Українська](Runtime-Helpers-2) · [Русский](RU-Runtime-Helpers-2) · [English](EN-Runtime-Helpers-2) · [Deutsch](DE-Runtime-Helpers-2) · [Français](FR-Runtime-Helpers-2) · [Italiano](IT-Runtime-Helpers-2) · [Español](ES-Runtime-Helpers-2) · [繁體中文](ZH-TW-Runtime-Helpers-2) · [日本語](JA-Runtime-Helpers-2) · [한국어](KO-Runtime-Helpers-2)

# 보조 함수 2

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

<a id="helper-29a2deba6b49fe23"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:431`.

**결과:** `false`; `true`.

**조건:** `words.Length == 0`; `words.Length > offset && Exists(words[offset])`; `words.Length > offset && events is ICSharpScriptHost scriptHost && (offset == 1 || scriptHost.HasCSharpScript(words[offset]))`; `words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)`.

**호출:**
- [`ClassicUO.CSharp.CSharpCallbacks.CommandWords`](KO-Runtime-Helpers-B#helper-bd8a0688d674ff72): `CommandWords(Convert.ToString(arguments[0]) ?? "")`.
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](KO-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(words[offset])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Start`](KO-Runtime-Helpers-D#helper-dd3e92df29981fde): `Start(words[offset], words.Skip(offset + 1).ToArray())`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:423`.

**결과:** `true`.

**호출:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](KO-Runtime-Helpers-2#helper-2ae3bca7309bde4e): `SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

<a id="helper-26fe27ab5990004a"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Cancel`

아래 식의 값을 반환합니다.

**매개변수:** `name`

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:217`.

`public bool Cancel(string name)`

**결과:** `bool`.

**결과:** `calls.Length != 0`.

**호출:** `Verify`, `active.Where(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)).ToArray`, `active.Where`, `call.Cancellation.Cancel`.

**호출:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](KO-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `arguments`

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:344`.

`private void SetStateEvent(object?[] arguments)`

**결과:** `void`.

**호출:** `EventName`, `RemoveState`, `Flag`, `name.ToLowerInvariant`, `native`, `Convert.ToString`, `NumberConversions.TryStr2Int`, `HandlerName`.

**조건:** `name.Length == 0`; `!Flag(arguments[1])`; `sourceName == ""`; `arguments.Length == 3`.

**호출:**
- [`ClassicUO.CSharp.CSharpCallbacks.EventName`](KO-Runtime-Helpers-4#helper-4e1b1aa3fcc543de): `EventName(arguments[0])`.
- [`ClassicUO.CSharp.CSharpCallbacks.RemoveState`](KO-Runtime-Helpers-6#helper-63341463bcc61a9e): `RemoveState(name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Flag`](KO-Runtime-Helpers-C#helper-c7627ac0afdaf07e): `Flag(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out _)`.
- [`ClassicUO.CSharp.CSharpCallbacks.HandlerName`](KO-Runtime-Helpers-7#helper-7d7058e815357301): `HandlerName(arguments[2])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Flag`](KO-Runtime-Helpers-C#helper-c7627ac0afdaf07e): `Flag(arguments[2])`.
- [`ClassicUO.CSharp.CSharpCallbacks.HandlerName`](KO-Runtime-Helpers-7#helper-7d7058e815357301): `HandlerName(arguments[3])`.
- [`ClassicUO.CSharp.CSharpCallbacks.ReadMobiles`](KO-Runtime-Helpers-5#helper-540efac6c3d98a71): `ReadMobiles()`.
- [`ClassicUO.CSharp.CSharpCallbacks.ReadState`](KO-Runtime-Helpers-E#helper-e5f495f2b91baaff): `ReadState(name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](KO-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.
- [`ClassicUO.CSharp.CSharpCallbacks.Subscribe`](KO-Runtime-Helpers-F#helper-f59b50a9774532b9): `Subscribe(sourceName, _ => { Trigger(state); return Task.CompletedTask; })`.
- [`ClassicUO.CSharp.CSharpCallbacks.Trigger`](KO-Runtime-Helpers-F#helper-fcf5fb380fc8cfda): `Trigger(state)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `rule`, `listId`

**소스:** `Project_Full/src/ClassicUO.Client/Configuration/BackNewbieRuleList.cs:23`.

`internal static bool BelongsTo(BackNewbieItemRule rule, string listId)`

**결과:** `bool`.

**호출:** `string.Equals`, `string.IsNullOrEmpty`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal static bool BelongsTo(BackNewbieItemRule rule, string listId) => rule != null
            && string.Equals(string.IsNullOrEmpty(rule.ListId) ? DefaultId : rule.ListId,
                listId, StringComparison.Ordinal);
```

<a id="helper-2c1203a400624258"></a>
## `ClassicUO.Game.GameActions.RequestMobileStatus`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `world`, `serial`, `force`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:734`.

`public static void RequestMobileStatus(World world, uint serial, bool force = false)`

**결과:** `void`.

**호출:** `world.Get`, `SendCloseStatus`, `SerialHelper.IsValid`, `Socket.Send_StatusRequest`.

**조건:** `world.InGame`; `ent != null`; `force`; `ent.HitsRequest >= HitsRequestStatus.Pending`.

**호출:**
- [`ClassicUO.Game.World.Get`](KO-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `world.Get(serial)`.
- [`ClassicUO.Game.SerialHelper.IsValid`](KO-Runtime-Helpers-2#helper-283df44d6e62c317): `SerialHelper.IsValid(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `world`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:933`.

`public static void UsePrimaryAbility(World world)`

**결과:** `void`.

**호출:** `SendAbility`.

**조건:** `world?.Player == null`; `((byte) ability & 0x80) == 0`.

**호출:**
- [`ClassicUO.Game.GameActions.SendAbility`](KO-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, (byte)ability, true)`.
- [`ClassicUO.Game.GameActions.SendAbility`](KO-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, 0, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `x`, `y`, `z`, `map`, `options`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3703`.

`public int CheckLosCell(int x, int y, int z, int map, int options)`

**결과:** `int`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; int algorithm = options & 0xFF; if (algorithm < 1 || algorithm > 4) algorithm = 3; bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0); bool allowWindow = algorithm == 4 && (options & 0x400) != 0; bool Blocks(StaticTiles data, int tileZ) { int height = Math.Max(1, (int)data.Height); bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2; if (!overlapsRay) return false; if (data.IsWindow && allowWindow) return false; return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) { if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20) return 0; continue; } if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z)) return 0; if (tile is Multi multi && Blocks(multi.ItemData, multi.Z)) return 0; if (tile is Item item && Blocks(item.ItemData, item.Z)) return 0; } return 1; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; int algorithm = options & 0xFF; if (algorithm < 1 || algorithm > 4) algorithm = 3; bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0); bool allowWindow = algorithm == 4 && (options & 0x400) != 0; bool Blocks(StaticTiles data, int tileZ) { int height = Math.Max(1, (int)data.Height); bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2; if (!overlapsRay) return false; if (data.IsWindow && allowWindow) return false; return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) { if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20) return 0; continue; } if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z)) return 0; if (tile is Multi multi && Blocks(multi.ItemData, multi.Z)) return 0; if (tile is Item item && Blocks(item.ItemData, item.Z)) return 0; } return 1; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](KO-Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(staticTile.ItemData, staticTile.Z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](KO-Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(multi.ItemData, multi.Z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](KO-Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(item.ItemData, item.Z)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `data`, `tileZ`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3468`.

`bool Blocks(StaticTiles data, int tileZ)`

**결과:** `bool`.

**결과:** `false`; `data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot`.

**호출:** `Math.Max`.

**조건:** `!overlapsRay`; `data.IsWindow && allowWindow`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3812`.

`public void ClearUserStatics()`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearUserStatics)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearUserStatics)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

<a id="helper-207c56325672a43e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1809`.

`public void ClientHide(int serial)`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)serial)) as Entity; if (entity == null || entity.IsDestroyed) { Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded."); return; } if (entity.Serial == _world.Player?.Serial) { Error("UO.ClientHide: refusing to hide the player locally."); return; } HideLocally(entity); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)serial)) as Entity; if (entity == null || entity.IsDestroyed) { Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded."); return; } if (entity.Serial == _world.Player?.Serial) { Error("UO.ClientHide: refusing to hide the player locally."); return; } HideLocally(entity); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.World.Get`](KO-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)serial))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](KO-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](KO-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.ClientHide: refusing to hide the player locally.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`](KO-Runtime-Helpers-D#helper-df164d5e0cb24e0a): `HideLocally(entity)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:429`.

`public void DisconnectClient()`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { // With AR enabled, let the automatic disconnect pause resume on // login. With AR disabled, this worker must reach its own Connect. if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)) _manager.BeginScriptControlledDisconnect(_scriptKey); if (_world.SessionControl is { } session) { session.RequestDisconnect(); _manager.PrepareForReconnect(); return; } LoginScene loginScene = Client.Game.GetScene<LoginScene>(); // Disconnect also cancels any active or in-flight transport. NetClient.Socket.Disconnect(); _manager.PrepareForReconnect(); // Socket.Disconnect detaches its callback, so it does not trigger // GameScene's normal connection-loss handler. Schedule the same // preserving transition explicitly when automatic reconnect is on. // With AR off, keep the worker alive for a later UO.Connect call. if (Settings.GlobalSettings.Reconnect) Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko(); if (loginScene != null) { loginScene.Reconnect = Settings.GlobalSettings.Reconnect; loginScene.PopupMessage = null; loginScene.CurrentLoginStep = LoginSteps.Main; } })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { // With AR enabled, let the automatic disconnect pause resume on // login. With AR disabled, this worker must reach its own Connect. if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)) _manager.BeginScriptControlledDisconnect(_scriptKey); if (_world.SessionControl is { } session) { session.RequestDisconnect(); _manager.PrepareForReconnect(); return; } LoginScene loginScene = Client.Game.GetScene<LoginScene>(); // Disconnect also cancels any active or in-flight transport. NetClient.Socket.Disconnect(); _manager.PrepareForReconnect(); // Socket.Disconnect detaches its callback, so it does not trigger // GameScene's normal connection-loss handler. Schedule the same // preserving transition explicitly when automatic reconnect is on. // With AR off, keep the worker alive for a later UO.Connect call. if (Settings.GlobalSettings.Reconnect) Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko(); if (loginScene != null) { loginScene.Reconnect = Settings.GlobalSettings.Reconnect; loginScene.PopupMessage = null; loginScene.CurrentLoginStep = LoginSteps.Main; } })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.YokoInjectionManager.BeginScriptControlledDisconnect`](KO-Runtime-Helpers-B#helper-bcf0e6fb88b3884f): `_manager.BeginScriptControlledDisconnect(_scriptKey)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.PrepareForReconnect`](KO-Runtime-Helpers-D#helper-d9d955156b40a8e3): `_manager.PrepareForReconnect()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:789`.

`public int Dismount()`

**결과:** `int`.

**호출:**

- `Invoke`
- `_manager.MountRequests.Request`
- `NetClient.Socket.Send_UseObjectRequest`
- `MountedLayerSerialUnsafe`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `sourceContainerId`, `targetContainerId`, `delayMs`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1405`.

`public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)`

**결과:** `int`.

**결과:** `0`; `result.Selected > 0 && result.Sent == result.Selected ? 1 : 0`.

**호출:** `Invoke`, `Stopwatch.StartNew`, `Wait`, `Error`, `MoveContainerItems`.

**조건:** `sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId`; `!ready`; `!requested`; `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source

                        && source.ContainerContentsReceived)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source && source.ContainerContentsReceived)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source && source.ContainerContentsReceived)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Item source = _world.Items.Get((uint)sourceContainerId); if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null || (!source.IsCorpse && !source.ItemData.IsContainer)) return false; GameActions.DoubleClick(_world, source.Serial); return true; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Item source = _world.Items.Get((uint)sourceContainerId); if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null || (!source.IsCorpse && !source.ItemData.IsContainer)) return false; GameActions.DoubleClick(_world, source.Serial); return true; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.World.Get`](KO-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)targetContainerId)`.
- [`ClassicUO.Game.GameActions.DoubleClick`](KO-Runtime-Helpers-5#helper-5745986541241ad9): `GameActions.DoubleClick(_world, source.Serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(25)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](KO-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.EmptyContainer: no complete container contents arrived within 3000 ms.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveContainerItems`](KO-Runtime-Helpers-C#helper-c56729f69408ad67): `MoveContainerItems(sourceContainerId, -1, -1, targetContainerId, -1, -1, 0, delayMs, false)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2252`.

`public void EquipLastWeapon()`

**결과:** `void`.

**호출:** `Equip`.

**조건:** `_lastRightHand != 0`; `_lastLeftHand != 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `Equip((int)Layer.OneHanded, _lastRightHand)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `Equip((int)Layer.TwoHanded, _lastLeftHand)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void EquipLastWeapon()

        {

            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);

            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);

        }
```

<a id="helper-285f6e41c91c8444"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `entity`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2600`.

`bool MatchesZ(Entity entity)`

**결과:** `bool`.

**결과:** `true`; `Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ`.

**호출:** `_world.Get`, `Math.Abs`.

**조건:** `player == null || effectiveMaxZ < 0`; `entity is Item && containerId > 1`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `GameObject tile, int map`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1240`.

`private static string FormatTileInfo(GameObject tile, int map)`

**결과:** `string`.

**호출:**

- `tile.GetType`
- `FormatAvailableScalars`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:244`.

`public string GetAltName(int id)`

**결과:** `string`.

**결과:** `GetTitle(id)`.

**호출:** `GetTitle`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](KO-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `GetTitle(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetAltName(int id) => GetTitle(id);
```

<a id="helper-2218d689dd4a99fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3877`.

`public int GetAutoBuyDelay()`

**결과:** `int`.

**결과:** `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetAutoBuyDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3);
```

<a id="helper-27a18aa011b7f9f7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`

아래 식의 값을 반환합니다.

**매개변수:** `containerId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2480`.

`public int[] GetContent(int containerId)`

**결과:** `int[]`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId)) .Select(item => (int)item.Serial).ToArray())`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId)) .Select(item => (int)item.Serial).ToArray())`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-2b37a5768fb80c90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`

아래 식의 값을 반환합니다.

**매개변수:** `control`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4184`.

`private static string GetControlText(Control control)`

**결과:** `string`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2931`.

`public int GetGraphics(int id)`

**결과:** `int`.

**결과:** `WithEntity(id, e => e.Graphic)`.

**호출:** `WithEntity`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](KO-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Graphic)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

<a id="helper-21db4f1b9aa0cfa5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:327`.

`public int GetNotoriety(int id)`

**결과:** `int`.

**결과:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.World.Get`](KO-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

<a id="helper-27b53088f3dd3320"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3754`.

`public int[] GetQuestArrow()`

**결과:** `int[]`.

**결과:** `Invoke(() => _world.CharacterPanels.QuestArrow())`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.QuestArrow())`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.QuestArrow())`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] GetQuestArrow() => Invoke(() => _world.CharacterPanels.QuestArrow());
```

<a id="helper-23d42981a758d0ff"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2474`.

`public int[] GetWorldItems()`

**결과:** `int[]`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.OnGround) .Select(item => (int)item.Serial).ToArray())`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.OnGround) .Select(item => (int)item.Serial).ToArray())`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] GetWorldItems() => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-281c6b26a9278cf2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetZ(int id)`

**결과:** `int`.

**결과:** `WithEntity(id, e => e.Z)`.

**호출:** `WithEntity`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](KO-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Z)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

<a id="helper-204cdca54887a032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`

아래 식의 값을 반환합니다.

**매개변수:** `value`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2400`.

`private static string NormalizeAbilityName(string value)`

**결과:** `string`.

**호출:** `string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant`, `string.Concat`, `(value ?? string.Empty).Where`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeAbilityName(string value) => string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant();
```

<a id="helper-263734bf178089ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string title, string text`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1118`.

`private void OpenInteractiveInfoGump(string title, string text)`

**결과:** `void`.

**조건:**

- `_interactiveCommands`

**호출:**

- `_infoGumpOpener`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1709`.

`public void PartyAcceptInvite()`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Party.Inviter == 0) return; GameActions.RequestPartyAccept(_world.Party.Inviter); _world.Party.Leader = _world.Party.Inviter; _world.Party.Inviter = 0; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Party.Inviter == 0) return; GameActions.RequestPartyAccept(_world.Party.Inviter); _world.Party.Leader = _world.Party.Inviter; _world.Party.Inviter = 0; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.GameActions.RequestPartyAccept`](KO-Runtime-Helpers-8#helper-86bd223c571d45dd): `GameActions.RequestPartyAccept(_world.Party.Inviter)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `mobile`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4080`.

`private void RegisterFound(Mobile mobile)`

**결과:** `void`.

**호출:** `RegisterFoundSerial`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`](KO-Runtime-Helpers-0#helper-0d14971c426ae35a): `RegisterFoundSerial(unchecked((int)mobile.Serial))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `tileTarget`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:901`.

`public void RequestClientTarget(bool tileTarget)`

**결과:** `void`.

**호출:** `Interlocked.Increment`, `Array.Empty<int>`, `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _clientTargetCancellation.Unregister(); Action<GameObject> callback = target => { if (request != Volatile.Read(ref _clientTargetRequest)) return; _clientTargetCancellation.Unregister(); if (target == null || (!tileTarget && !(target is Entity))) _clientTargetResponse = Array.Empty<int>(); else { int serial = target is Entity entity ? (int)entity.Serial : 0; _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z }; } _clientTargetResponsePresent = true; }; _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral); // Cancellation may run on a worker thread. Queue ownership-checked // cleanup without waiting for the game thread or clearing a newer cursor. _clientTargetCancellation = _cancellationToken.Register( () => _manager.ReleaseObjectSelection(callback)); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _clientTargetCancellation.Unregister(); Action<GameObject> callback = target => { if (request != Volatile.Read(ref _clientTargetRequest)) return; _clientTargetCancellation.Unregister(); if (target == null || (!tileTarget && !(target is Entity))) _clientTargetResponse = Array.Empty<int>(); else { int serial = target is Entity entity ? (int)entity.Serial : 0; _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z }; } _clientTargetResponsePresent = true; }; _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral); // Cancellation may run on a worker thread. Queue ownership-checked // cleanup without waiting for the game thread or clearing a newer cursor. _clientTargetCancellation = _cancellationToken.Register( () => _manager.ReleaseObjectSelection(callback)); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`](KO-Runtime-Helpers-9#helper-91def482a5f4b471): `_manager.ReleaseObjectSelection(callback)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

코드에 표시된 규칙에 따라 인수를 분석하거나 값을 찾습니다.

**매개변수:** `spellNameOrId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2451`.

`public int ResolveSpell(string spellNameOrId)`

**결과:** `int`.

**결과:** `ResolveClassicUOSpellId(spellNameOrId)`.

**호출:** `ResolveClassicUOSpellId`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`](KO-Runtime-Helpers-3#helper-3323251b48c006f9): `ResolveClassicUOSpellId(spellNameOrId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ResolveSpell(string spellNameOrId) => ResolveClassicUOSpellId(spellNameOrId);
```

<a id="helper-2cf5f101752a3007"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `id`, `entry`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:708`.

`public void SetContextMenuHook(int id, int entry)`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetContextMenuHook((uint)id, entry))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetContextMenuHook((uint)id, entry))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetContextMenuHook`](KO-Runtime-Helpers-1#helper-142772e6d71400c7): `_manager.SetContextMenuHook((uint)id, entry)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetContextMenuHook(int id, int entry) => Invoke(() => _manager.SetContextMenuHook((uint)id, entry));
```

<a id="helper-2a14269a99e31840"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`

아래 식의 값을 반환합니다.

**매개변수:** `name`, `quality`, `includeUi`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3901`.

`public int Snap(string name, int quality, bool includeUi)`

**결과:** `int`.

**결과:** `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](KO-Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("Snap")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi));
```

<a id="helper-26c16927859ea765"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:325`.

`public void StopAllScripts()`

**결과:** `void`.

**호출:** `_manager.StopAll`.

**호출:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopAll`](KO-Runtime-Helpers-1#helper-1383297b29b6b892): `_manager.StopAll()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void StopAllScripts() => _manager.StopAll();
```

<a id="helper-2b08de49206f3314"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`

아래 식의 값을 반환합니다.

**매개변수:** `subrutineName`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2929`.

`public bool SubExists(string subrutineName)`

**결과:** `bool`.

**결과:** `_manager.FindProcedureByName(subrutineName) != null`.

**호출:** `_manager.FindProcedureByName`.

**호출:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`](KO-Runtime-Helpers-B#helper-b7c6bac0fd0e772e): `_manager.FindProcedureByName(subrutineName)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public bool SubExists(string subrutineName) => _manager.FindProcedureByName(subrutineName) != null;
```

<a id="helper-2a9d86ffa1dfe9aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3904`.

`public void TrackOff()`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TrackOff() => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0));
```

<a id="helper-278d1f2efa1df76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`

아래 식의 값을 반환합니다.

**매개변수:** `windowIndex`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:641`.

`public int TradeContainer(int windowIndex)`

**결과:** `int`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID1 ?? 0); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID1 ?? 0); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](KO-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(windowIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TradeContainer(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID1 ?? 0);

        });
```

<a id="helper-294ea44b4633c832"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.DiscoverProcedures`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `content`, `filePath`, `relativeFileName`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3952`.

`internal static IReadOnlyList<YokoProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName)`

**결과:** `IReadOnlyList<YokoProcedureInfo>`.

**결과:** `DiscoverCompiledProcedures(filePath, relativeFileName)`; `DiscoverCSharpAutoloadProcedures(originalScript, filePath, relativeFileName)`; `Array.Empty<YokoProcedureInfo>()`.

**호출:** `IsCompiledScriptFilePath`, `DiscoverCompiledProcedures`, `IsSupportedScriptFilePath`, `DiscoverCSharpAutoloadProcedures`, `Array.Empty<YokoProcedureInfo>`.

**조건:** `IsCompiledScriptFilePath(filePath)`; `IsSupportedScriptFilePath(filePath)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `graphic`, `x`, `y`, `z`, `owner`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3296`.

`internal void QueueTargetTile(ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default)`

**결과:** `void`.

**호출:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.Enqueue`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string selector`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:110`.

`internal int TerminateProcedures(string selector)`

**결과:** `int`.

**조건:**

- `all`
- `selector.Length == 0`
- `all || (selector.Length != 0
                        && MatchesProcedureSelector(selector, request.Selector))
                        || selected.Any(run => MatchesProcedureSelector(run.Key, request.Selector))`
- `run.TryStop()`

**호출:**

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

전체 코드는 소스 파일에 있으며 아래는 정확한 발췌입니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:10`.

`public static bool IsValid(uint serial)`

**결과:** `bool`.

**결과:** `serial > 0 && serial < 0x80000000`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsValid(uint serial)
        {
            return serial > 0 && serial < 0x80000000;
        }
```

<a id="helper-2db077d0d3fe1cb0"></a>
## `ClassicUO.Game.World.Get`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/World.cs:525`.

`public Entity Get(uint serial)`

**결과:** `Entity`.

**결과:** `ent`.

**호출:** `SerialHelper.IsMobile`, `Mobiles.Get`, `Items.Get`.

**조건:** `SerialHelper.IsMobile(serial)`; `ent == null`; `ent != null && ent.IsDestroyed`.

**호출:**
- [`ClassicUO.Game.SerialHelper.IsMobile`](KO-Runtime-Helpers-6#helper-63ed1fa127b36fd3): `SerialHelper.IsMobile(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5371`.

`public void ActivateHandle()`

**결과:** `void`.

**호출:** `bridge.ActivateHandle`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](KO-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<a id="helper-2a732a826c4f3400"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddUserStatic`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `graphic`, `x`, `y`, `z`, `hue`, `map`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6385`.

`private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)`

**결과:** `int`.

**결과:** `-1`; `id`.

**호출:** `string.Join`, `bridge.AddUserStatic`.

**조건:** `graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddUserStatic`](KO-Runtime-Helpers-C#helper-c78f30c3286e9d1f): `bridge.AddUserStatic(id, graphic, x, y, z, hue, map)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6076`.

`public void BandageSelf()`

**결과:** `void`.

**호출:** `FindType`, `WaitTargetSelf`, `UseObject`, `SystemMessage`.

**조건:** `foundBandages != string.Empty`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](KO-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `id`, `color`, `msg`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg)`

**결과:** `void`.

**호출:** `CharPrint`, `GetObject`, `NumberConversions.ToInt`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](KO-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a id="helper-22d94c2148dcd0f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConsolePrint`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `msg`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5434`.

`public void ConsolePrint(InjectionValue msg)`

**결과:** `void`.

**호출:** `bridge.Print`, `msg.ToString`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](KO-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<a id="helper-22a9a43fecdb5dc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `name`, `equipSets`, `supportedLayers`, `successMessage`, `missingMessage`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5741`.

`private int Equip(string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage)`

**결과:** `int`.

**결과:** `0`; `success ? 1 : 0`.

**호출:** `equipSets.TryGet`, `bridge.IsOnline`, `SystemMessage`, `equipSet.GetAtLayer`, `bridge.ObjAtLayer`, `actions.EquipSavedItem`, `bridge.Equip`, `bridge.UseObject`.

**조건:** `equipSets.TryGet(name, out var equipSet)`; `bridge.IsOnline() == 0`; `id == current`; `id != 0`.

**호출:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](KO-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `equipSets.TryGet(name, out var equipSet)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Equipment set requires an active connection.")`.
- [`InjectionScript.Runtime.State.EquipSet.GetAtLayer`](KO-Runtime-Helpers-F#helper-f48425449bdcdf0f): `equipSet.GetAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](KO-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](KO-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(layer)`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](KO-Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(state.DressSpeed)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(success ? successMessage : "Some equipment set requests were rejected.")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(missingMessage)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1776`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2a86e37d17bcb40f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1245`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](KO-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2101e20177ad39a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1593`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](KO-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<a id="helper-2cda8d429a6a3bed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1987`.

**결과:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](KO-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-24336082f7e454b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1379`.

**결과:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindDistance())`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](KO-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](KO-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<a id="helper-2098720bb3eed1b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1323`.

**결과:** `new InjectionValue(bridge.GetAutoSellDelay())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](KO-Runtime-Helpers-3#helper-317a2f2f2d849370): `bridge.GetAutoSellDelay()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<a id="helper-298d95c7a9af2f69"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1387`.

**결과:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](KO-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-28cf92173b32bd1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1600`.

**결과:** `new InjectionValue(bridge.GetGumpSerial(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](KO-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<a id="helper-2e7fc7566c0f8715"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1568`.

**결과:** `new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a id="helper-219b571561e31f7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1569`.

**결과:** `new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a id="helper-23e6ac3843073b71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1496`.

**결과:** `new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](KO-Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<a id="helper-21f819697225012f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1523`.

**결과:** `new InjectionValue(bridge.GetScriptPath(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](KO-Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<a id="helper-29d518509a5bdef2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1521`.

**결과:** `new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](KO-Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-22e59a9eced3b948"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1917`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](KO-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<a id="helper-28cfda0722e95f0b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1909`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](KO-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-2ea1efdd7dc33b9b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1955`.

**결과:** `new InjectionValue(httpBody)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<a id="helper-26170c6b86d7e983"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1363`.

**결과:** `new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](KO-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<a id="helper-2772f611bcafdf79"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1494`.

**결과:** `new InjectionValue(bridge.MaxStamina)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](KO-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<a id="helper-28339a76fe87e261"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1265`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](KO-Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](KO-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a id="helper-24ad0fd53c70d6a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1650`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](KO-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<a id="helper-2e386a3a55928f91"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1682`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](KO-Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<a id="helper-2ac8d003e9261d3a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1676`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<a id="helper-20001757852bc73e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1648`.

**결과:** `new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](KO-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<a id="helper-2c17583001bab319"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1296`.

**결과:** `new InjectionValue(bridge.LastAttack)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](KO-Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-2dc73ae83515b4f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4518`.

`private InjectionValue ExecuteEmptyContainer(InjectionValue[] values)`

**결과:** `InjectionValue`.

**결과:** `InjectionValue.Zero`; `new InjectionValue(bridge.EmptyContainer(source, destination, delay))`.

**호출:** `Math.Max`, `NumberConversions.ToInt`, `ResolveTransferObject`, `bridge.SelectContainer`, `ResolveTransferDestination`, `bridge.EmptyContainer`.

**조건:** `source == 0`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`](KO-Runtime-Helpers-E#helper-eda4ddf232b295f9): `ResolveTransferObject(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectContainer`](KO-Runtime-Helpers-6#helper-634885cbcef1df94): `bridge.SelectContainer()`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmptyContainer`](KO-Runtime-Helpers-2#helper-29d12fb5dad7fb86): `bridge.EmptyContainer(source, destination, delay)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2942`.

**조건:** `arguments.Length > 1`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](KO-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](KO-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a id="helper-28cf5f8d3d289284"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2976`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](KO-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<a id="helper-2992e0807535c40d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5279`.

`public int FindCount(InjectionValue id)`

**결과:** `int`.

**결과:** `bridge.GetQuantity(GetObject(id))`.

**호출:** `bridge.GetQuantity`, `GetObject`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](KO-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

<a id="helper-2ab81841a345092b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `type`, `color`, `container`, `range`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4706`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)`

**결과:** `string`.

**결과:** `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`; `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false)`.

**호출:** `container.String.Equals`, `FindType`, `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`.

**조건:** `container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase)`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](KO-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(range)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3672`.

`public int GetDistance(int id)`

**결과:** `int`.

**결과:** `bridge.GetDistance(id)`.

**호출:** `bridge.GetDistance`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](KO-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```

<a id="helper-205e7a43f3e4400d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEasyUO`

아래 식의 값을 반환합니다.

**매개변수:** `number`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3890`.

`public string GetEasyUO(InjectionValue number)`

**결과:** `string`.

**결과:** `bridge.GetEasyUO(NumberConversions.ToInt(number))`.

**호출:** `bridge.GetEasyUO`, `NumberConversions.ToInt`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](KO-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<a id="helper-2b2c43d5b6c03355"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5593`.

`public string GetFoundedTextColor()`

**결과:** `string`.

**결과:** `selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000"`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

<a id="helper-233922806957f2b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3700`.

`public int GetNotoriety(int id)`

**결과:** `int`.

**결과:** `bridge.GetNotoriety(id)`.

**호출:** `bridge.GetNotoriety`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](KO-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a id="helper-27cc446e7a443f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3660`.

`public int GetX(string id)`

**결과:** `int`.

**결과:** `GetX(GetObject(id))`.

**호출:** `GetX`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](KO-Runtime-Helpers-D#helper-d2824ca78fc824ed): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<a id="helper-20df63e0a5a77e91"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3663`.

`public int GetY()`

**결과:** `int`.

**결과:** `GetY("self")`.

**호출:** `GetY`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-6#helper-69f7ecfa59f9715b): `GetY("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a id="helper-2a5f4d88b41ec552"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

아래 식의 값을 반환합니다.

**매개변수:** `amount`, `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4471`.

`public int Grab(int amount, string id)`

**결과:** `int`.

**결과:** `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

**호출:** `CompactGrab`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](KO-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a id="helper-26e1d6fa19b455f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `source`, `mask`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5173`.

`private static bool MatchesTextMask(string source, InjectionValue mask)`

**결과:** `bool`.

**결과:** `true`; `NumberConversions.ToInt(mask) <= 0`; `false`.

**호출:** `NumberConversions.ToInt`, `(mask.String ?? string.Empty).Trim`, `raw.Equals`, `raw.Split`, `token.Trim`, `haystack.IndexOf`.

**조건:** `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any`; `mask.Kind != InjectionValueKind.String`; `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)`; `wanted.Length > 0 && haystack.IndexOf(wanted, StringComparison.OrdinalIgnoreCase) >= 0`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(mask)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2135`.

`bool IsCurrentRequest()`

**결과:** `bool`.

**결과:** `ownership == null || ownership.IsMovementRequestCurrent(requestId)`.

**호출:** `ownership.IsMovementRequestCurrent`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
bool IsCurrentRequest() => ownership == null || ownership.IsMovementRequestCurrent(requestId);
```

<a id="helper-2fdb8b9792e2fa57"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`

코드에 표시된 규칙에 따라 인수를 분석하거나 값을 찾습니다.

**매개변수:** `value`, `allowGround`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4528`.

`private int ResolveTransferDestination(InjectionValue value, bool allowGround = false)`

**결과:** `int`.

**결과:** `bridge.Backpack`; `receiving`; `0`; `serial`; `ResolveTransferObject(value, allowGround)`.

**호출:** `.Trim`, `name.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`, `ResolveTransferObject`.

**조건:** `value.Kind == InjectionValueKind.String`; `name.Equals("self", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("my", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`; `bridge.Backpack > 0`; `name.Equals("receiving", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("catchbag", StringComparison.OrdinalIgnoreCase)`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](KO-Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name, out int serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`](KO-Runtime-Helpers-E#helper-eda4ddf232b295f9): `ResolveTransferObject(value, allowGround)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3879`.

`public int StealthCnt()`

**결과:** `int`.

**결과:** `bridge.StealthCnt()`.

**호출:** `bridge.StealthCnt`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](KO-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<a id="helper-2c708eba7e8f2261"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `value`, `container`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4988`.

`private bool TryResolveWorldItemQueryContainer(InjectionValue value, out int container)`

**결과:** `bool`.

**결과:** `true`; `container > 0`; `TryGetObject(new InjectionValue(text), out container) && container > 0`; `false`.

**호출:** `value.String.Trim`, `text.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`.

**조건:** `value.Kind == InjectionValueKind.String`; `text.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `text.Equals("my", StringComparison.OrdinalIgnoreCase) || text.Equals("backpack", StringComparison.OrdinalIgnoreCase)`; `!NumberConversions.TryStr2Int(text, out literal)`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](KO-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(new InjectionValue(text), out container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `triggerId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3143`.

`public void WaitGump(int triggerId)`

**결과:** `void`.

**호출:** `automation.QueueGumpButtons`, `bridge.WaitGumpSelect`.

**조건:** `bridge is IApiGumpAutomation automation`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](KO-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

<a id="helper-20cd9b71fe8a3996"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `prompt1`, `choice1`, `prompt2`, `choice2`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3361`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)`

**결과:** `void`.

**호출:** `bridge.WaitMenu`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a id="helper-2b069287c7aaf367"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `type`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4328`.

`public void WaitTargetGround(InjectionValue type)`

**결과:** `void`.

**호출:** `WaitTargetGround`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](KO-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a id="helper-2ffb92e92dd69aeb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4269`.

`public void WaitTargetObject(string id)`

**결과:** `void`.

**호출:** `WaitTargetObject`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](KO-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a id="helper-2663962ee080d5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5851`.

`public int WarMode()`

**결과:** `int`.

**결과:** `bridge.WarMode()`.

**호출:** `bridge.WarMode`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](KO-Runtime-Helpers-0#helper-082bc053fa3c8409): `bridge.WarMode()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a id="helper-25f1a82d3cec42ab"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1071`.

**결과:** `bridge.CharacterTitle`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](KO-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

<a id="helper-28f4310893d7bccc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**결과:** `bridge.GetDir(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](KO-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-2f88967e5a13c513"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1025`.

**결과:** `bridge.GetMaxHP(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-28fa8b3532f8368e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4649`.

`values`

**결과:** `values`.

**결과:** `CompactGetMobiles(values)`.

**호출:** `CompactGetMobiles`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](KO-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a id="helper-285bed8c2820be8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**결과:** `bridge.FollowersMax`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](KO-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-251466beab753bf2"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**결과:** `bridge.Armor`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](KO-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-23d20c9b3caf4567"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**결과:** `bridge.ColdResistance`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](KO-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-25fcdaebcdd0153b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**결과:** `bridge.EnergyResistance`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](KO-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-2bb7984554dd8617"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1053`.

**결과:** `bridge.GetX(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

<a id="helper-257d48171c4454ff"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1054`.

**결과:** `bridge.GetY(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

<a id="helper-25b0ad81b2febc54"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-2d0fa617d0df9666"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**결과:** `value`.

**결과:** `getter(GetObject(value))`.

**호출:** `getter`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-20411d1e34bf6bde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**결과:** `value`.

**결과:** `getter(GetObject(value))`.

**호출:** `getter`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-2e1a32bd9977890e"></a>
## `InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`

아래 식의 값을 반환합니다.

**매개변수:** `type`, `hue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:17`.

`public bool Matches(int type, int hue)`

**결과:** `bool`.

**호출:** `rules.Contains`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public bool Matches(int type, int hue) => rules.Contains((type, hue)) || rules.Contains((type, -1))
            || rules.Contains((-1, hue)) || rules.Contains((-1, -1));
```

<a id="helper-2953e9b90d7902b2"></a>
## `InjectionScript.Runtime.State.NamedTypes.Set`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `name`, `graphic`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:22`.

`public void Set(string name, int graphic)`

**결과:** `void`.

**호출:** `ValidateName`.

**조건:** `graphic < 0 || graphic > ushort.MaxValue`.

**호출:**
- [`InjectionScript.Runtime.State.NamedTypes.ValidateName`](KO-Runtime-Helpers-3#helper-3bc5dc974a3b1bd4): `ValidateName(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, string value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:85`.

`public void Set(string name, string value)`

**결과:** `void`.

**호출:**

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

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:119`.

`private Dictionary<string, string> Read()`

**결과:** `Dictionary<string, string>`.

**호출:**

- `File.Exists`
- `File.OpenRead`
- `JsonSerializer.Deserialize<Dictionary<string, string>>`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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
