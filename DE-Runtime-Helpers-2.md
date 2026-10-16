[Українська](Runtime-Helpers-2) · [Русский](RU-Runtime-Helpers-2) · [English](EN-Runtime-Helpers-2) · [Deutsch](DE-Runtime-Helpers-2) · [Français](FR-Runtime-Helpers-2) · [Italiano](IT-Runtime-Helpers-2) · [Español](ES-Runtime-Helpers-2) · [繁體中文](ZH-TW-Runtime-Helpers-2) · [日本語](JA-Runtime-Helpers-2) · [한국어](KO-Runtime-Helpers-2)

# Hilfsfunktionen 2

Interner Implementierungscode; kein eigenständiges Skript.

<a id="helper-29a2deba6b49fe23"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:431`.

**Ergebnis:** `false`; `true`.

**Bedingungen:** `words.Length == 0`; `words.Length > offset && Exists(words[offset])`; `words.Length > offset && events is ICSharpScriptHost scriptHost && (offset == 1 || scriptHost.HasCSharpScript(words[offset]))`; `words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)`.

**Aufrufe:**
- [`ClassicUO.CSharp.CSharpCallbacks.CommandWords`](DE-Runtime-Helpers-B#helper-bd8a0688d674ff72): `CommandWords(Convert.ToString(arguments[0]) ?? "")`.
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](DE-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(words[offset])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Start`](DE-Runtime-Helpers-D#helper-dd3e92df29981fde): `Start(words[offset], words.Skip(offset + 1).ToArray())`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:423`.

**Ergebnis:** `true`.

**Aufrufe:**
- [`ClassicUO.CSharp.CSharpCallbacks.SetStateEvent`](DE-Runtime-Helpers-2#helper-2ae3bca7309bde4e): `SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "SetEventProc":
                SetStateEvent([arguments[0], !string.IsNullOrWhiteSpace(Convert.ToString(arguments[1])), true, arguments[1]]);
                return true;
```

<a id="helper-26fe27ab5990004a"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Cancel`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `name`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:217`.

`public bool Cancel(string name)`

**Ergebnis:** `bool`.

**Ergebnis:** `calls.Length != 0`.

**Aufrufe:** `Verify`, `active.Where(call => call.Name.Equals((name ?? "").Trim(), StringComparison.OrdinalIgnoreCase)).ToArray`, `active.Where`, `call.Cancellation.Cancel`.

**Aufrufe:**
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](DE-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `arguments`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:344`.

`private void SetStateEvent(object?[] arguments)`

**Ergebnis:** `void`.

**Aufrufe:** `EventName`, `RemoveState`, `Flag`, `name.ToLowerInvariant`, `native`, `Convert.ToString`, `NumberConversions.TryStr2Int`, `HandlerName`.

**Bedingungen:** `name.Length == 0`; `!Flag(arguments[1])`; `sourceName == ""`; `arguments.Length == 3`.

**Aufrufe:**
- [`ClassicUO.CSharp.CSharpCallbacks.EventName`](DE-Runtime-Helpers-4#helper-4e1b1aa3fcc543de): `EventName(arguments[0])`.
- [`ClassicUO.CSharp.CSharpCallbacks.RemoveState`](DE-Runtime-Helpers-6#helper-63341463bcc61a9e): `RemoveState(name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Flag`](DE-Runtime-Helpers-C#helper-c7627ac0afdaf07e): `Flag(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out _)`.
- [`ClassicUO.CSharp.CSharpCallbacks.HandlerName`](DE-Runtime-Helpers-7#helper-7d7058e815357301): `HandlerName(arguments[2])`.
- [`ClassicUO.CSharp.CSharpCallbacks.Flag`](DE-Runtime-Helpers-C#helper-c7627ac0afdaf07e): `Flag(arguments[2])`.
- [`ClassicUO.CSharp.CSharpCallbacks.HandlerName`](DE-Runtime-Helpers-7#helper-7d7058e815357301): `HandlerName(arguments[3])`.
- [`ClassicUO.CSharp.CSharpCallbacks.ReadMobiles`](DE-Runtime-Helpers-5#helper-540efac6c3d98a71): `ReadMobiles()`.
- [`ClassicUO.CSharp.CSharpCallbacks.ReadState`](DE-Runtime-Helpers-E#helper-e5f495f2b91baaff): `ReadState(name)`.
- [`ClassicUO.CSharp.CSharpCallbacks.Verify`](DE-Runtime-Helpers-1#helper-10c404164737c275): `Verify()`.
- [`ClassicUO.CSharp.CSharpCallbacks.Subscribe`](DE-Runtime-Helpers-F#helper-f59b50a9774532b9): `Subscribe(sourceName, _ => { Trigger(state); return Task.CompletedTask; })`.
- [`ClassicUO.CSharp.CSharpCallbacks.Trigger`](DE-Runtime-Helpers-F#helper-fcf5fb380fc8cfda): `Trigger(state)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `rule`, `listId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Configuration/BackNewbieRuleList.cs:23`.

`internal static bool BelongsTo(BackNewbieItemRule rule, string listId)`

**Ergebnis:** `bool`.

**Aufrufe:** `string.Equals`, `string.IsNullOrEmpty`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal static bool BelongsTo(BackNewbieItemRule rule, string listId) => rule != null
            && string.Equals(string.IsNullOrEmpty(rule.ListId) ? DefaultId : rule.ListId,
                listId, StringComparison.Ordinal);
```

<a id="helper-2c1203a400624258"></a>
## `ClassicUO.Game.GameActions.RequestMobileStatus`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `world`, `serial`, `force`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:734`.

`public static void RequestMobileStatus(World world, uint serial, bool force = false)`

**Ergebnis:** `void`.

**Aufrufe:** `world.Get`, `SendCloseStatus`, `SerialHelper.IsValid`, `Socket.Send_StatusRequest`.

**Bedingungen:** `world.InGame`; `ent != null`; `force`; `ent.HitsRequest >= HitsRequestStatus.Pending`.

**Aufrufe:**
- [`ClassicUO.Game.World.Get`](DE-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `world.Get(serial)`.
- [`ClassicUO.Game.SerialHelper.IsValid`](DE-Runtime-Helpers-2#helper-283df44d6e62c317): `SerialHelper.IsValid(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `world`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:933`.

`public static void UsePrimaryAbility(World world)`

**Ergebnis:** `void`.

**Aufrufe:** `SendAbility`.

**Bedingungen:** `world?.Player == null`; `((byte) ability & 0x80) == 0`.

**Aufrufe:**
- [`ClassicUO.Game.GameActions.SendAbility`](DE-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, (byte)ability, true)`.
- [`ClassicUO.Game.GameActions.SendAbility`](DE-Runtime-Helpers-D#helper-d40a88a7d6ca9cc8): `SendAbility(world, 0, true)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `x`, `y`, `z`, `map`, `options`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3703`.

`public int CheckLosCell(int x, int y, int z, int map, int options)`

**Ergebnis:** `int`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; int algorithm = options & 0xFF; if (algorithm < 1 || algorithm > 4) algorithm = 3; bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0); bool allowWindow = algorithm == 4 && (options & 0x400) != 0; bool Blocks(StaticTiles data, int tileZ) { int height = Math.Max(1, (int)data.Height); bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2; if (!overlapsRay) return false; if (data.IsWindow && allowWindow) return false; return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) { if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20) return 0; continue; } if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z)) return 0; if (tile is Multi multi && Blocks(multi.ItemData, multi.Z)) return 0; if (tile is Item item && Blocks(item.ItemData, item.Z)) return 0; } return 1; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return 0; int algorithm = options & 0xFF; if (algorithm < 1 || algorithm > 4) algorithm = 3; bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0); bool allowWindow = algorithm == 4 && (options & 0x400) != 0; bool Blocks(StaticTiles data, int tileZ) { int height = Math.Max(1, (int)data.Height); bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2; if (!overlapsRay) return false; if (data.IsWindow && allowWindow) return false; return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot; } for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land land) { if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20) return 0; continue; } if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z)) return 0; if (tile is Multi multi && Blocks(multi.ItemData, multi.Z)) return 0; if (tile is Item item && Blocks(item.ItemData, item.Z)) return 0; } return 1; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](DE-Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(staticTile.ItemData, staticTile.Z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](DE-Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(multi.ItemData, multi.Z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLosCell::Blocks`](DE-Runtime-Helpers-2#helper-2a71546cb3d81496): `Blocks(item.ItemData, item.Z)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `data`, `tileZ`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3468`.

`bool Blocks(StaticTiles data, int tileZ)`

**Ergebnis:** `bool`.

**Ergebnis:** `false`; `data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot`.

**Aufrufe:** `Math.Max`.

**Bedingungen:** `!overlapsRay`; `data.IsWindow && allowWindow`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3812`.

`public void ClearUserStatics()`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_manager.ClearUserStatics)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_manager.ClearUserStatics)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

<a id="helper-207c56325672a43e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1809`.

`public void ClientHide(int serial)`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)serial)) as Entity; if (entity == null || entity.IsDestroyed) { Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded."); return; } if (entity.Serial == _world.Player?.Serial) { Error("UO.ClientHide: refusing to hide the player locally."); return; } HideLocally(entity); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Entity entity = _world.Get(unchecked((uint)serial)) as Entity; if (entity == null || entity.IsDestroyed) { Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded."); return; } if (entity.Serial == _world.Player?.Serial) { Error("UO.ClientHide: refusing to hide the player locally."); return; } HideLocally(entity); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.World.Get`](DE-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)serial))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.ClientHide: object 0x{unchecked((uint)serial):X8} is not loaded.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.ClientHide: refusing to hide the player locally.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HideLocally`](DE-Runtime-Helpers-D#helper-df164d5e0cb24e0a): `HideLocally(entity)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:429`.

`public void DisconnectClient()`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { // With AR enabled, let the automatic disconnect pause resume on // login. With AR disabled, this worker must reach its own Connect. if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)) _manager.BeginScriptControlledDisconnect(_scriptKey); if (_world.SessionControl is { } session) { session.RequestDisconnect(); _manager.PrepareForReconnect(); return; } LoginScene loginScene = Client.Game.GetScene<LoginScene>(); // Disconnect also cancels any active or in-flight transport. NetClient.Socket.Disconnect(); _manager.PrepareForReconnect(); // Socket.Disconnect detaches its callback, so it does not trigger // GameScene's normal connection-loss handler. Schedule the same // preserving transition explicitly when automatic reconnect is on. // With AR off, keep the worker alive for a later UO.Connect call. if (Settings.GlobalSettings.Reconnect) Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko(); if (loginScene != null) { loginScene.Reconnect = Settings.GlobalSettings.Reconnect; loginScene.PopupMessage = null; loginScene.CurrentLoginStep = LoginSteps.Main; } })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { // With AR enabled, let the automatic disconnect pause resume on // login. With AR disabled, this worker must reach its own Connect. if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect)) _manager.BeginScriptControlledDisconnect(_scriptKey); if (_world.SessionControl is { } session) { session.RequestDisconnect(); _manager.PrepareForReconnect(); return; } LoginScene loginScene = Client.Game.GetScene<LoginScene>(); // Disconnect also cancels any active or in-flight transport. NetClient.Socket.Disconnect(); _manager.PrepareForReconnect(); // Socket.Disconnect detaches its callback, so it does not trigger // GameScene's normal connection-loss handler. Schedule the same // preserving transition explicitly when automatic reconnect is on. // With AR off, keep the worker alive for a later UO.Connect call. if (Settings.GlobalSettings.Reconnect) Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko(); if (loginScene != null) { loginScene.Reconnect = Settings.GlobalSettings.Reconnect; loginScene.PopupMessage = null; loginScene.CurrentLoginStep = LoginSteps.Main; } })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.YokoInjectionManager.BeginScriptControlledDisconnect`](DE-Runtime-Helpers-B#helper-bcf0e6fb88b3884f): `_manager.BeginScriptControlledDisconnect(_scriptKey)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.PrepareForReconnect`](DE-Runtime-Helpers-D#helper-d9d955156b40a8e3): `_manager.PrepareForReconnect()`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:789`.

`public int Dismount()`

**Ergebnis:** `int`.

**Aufrufe:**

- `Invoke`
- `_manager.MountRequests.Request`
- `NetClient.Socket.Send_UseObjectRequest`
- `MountedLayerSerialUnsafe`

Interner Implementierungscode; kein eigenständiges Skript.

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

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `sourceContainerId`, `targetContainerId`, `delayMs`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1405`.

`public int EmptyContainer(int sourceContainerId, int targetContainerId, int delayMs)`

**Ergebnis:** `int`.

**Ergebnis:** `0`; `result.Selected > 0 && result.Sent == result.Selected ? 1 : 0`.

**Aufrufe:** `Invoke`, `Stopwatch.StartNew`, `Wait`, `Error`, `MoveContainerItems`.

**Bedingungen:** `sourceContainerId == 0 || targetContainerId == 0 || sourceContainerId == targetContainerId`; `!ready`; `!requested`; `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source

                        && source.ContainerContentsReceived)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source && source.ContainerContentsReceived)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get((uint)sourceContainerId) is Item source && source.ContainerContentsReceived)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Item source = _world.Items.Get((uint)sourceContainerId); if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null || (!source.IsCorpse && !source.ItemData.IsContainer)) return false; GameActions.DoubleClick(_world, source.Serial); return true; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Item source = _world.Items.Get((uint)sourceContainerId); if (source == null || source.IsDestroyed || _world.Get((uint)targetContainerId) == null || (!source.IsCorpse && !source.ItemData.IsContainer)) return false; GameActions.DoubleClick(_world, source.Serial); return true; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.World.Get`](DE-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)targetContainerId)`.
- [`ClassicUO.Game.GameActions.DoubleClick`](DE-Runtime-Helpers-5#helper-5745986541241ad9): `GameActions.DoubleClick(_world, source.Serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(25)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](DE-Runtime-Helpers-7#helper-7643275ba2824145): `Error("UO.EmptyContainer: no complete container contents arrived within 3000 ms.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveContainerItems`](DE-Runtime-Helpers-C#helper-c56729f69408ad67): `MoveContainerItems(sourceContainerId, -1, -1, targetContainerId, -1, -1, 0, delayMs, false)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2252`.

`public void EquipLastWeapon()`

**Ergebnis:** `void`.

**Aufrufe:** `Equip`.

**Bedingungen:** `_lastRightHand != 0`; `_lastLeftHand != 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `Equip((int)Layer.OneHanded, _lastRightHand)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `Equip((int)Layer.TwoHanded, _lastLeftHand)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void EquipLastWeapon()

        {

            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);

            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);

        }
```

<a id="helper-285f6e41c91c8444"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindList::MatchesZ`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `entity`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2600`.

`bool MatchesZ(Entity entity)`

**Ergebnis:** `bool`.

**Ergebnis:** `true`; `Math.Abs(zEntity.Z - player.Z) <= effectiveMaxZ`.

**Aufrufe:** `_world.Get`, `Math.Abs`.

**Bedingungen:** `player == null || effectiveMaxZ < 0`; `entity is Item && containerId > 1`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `GameObject tile, int map`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1240`.

`private static string FormatTileInfo(GameObject tile, int map)`

**Ergebnis:** `string`.

**Aufrufe:**

- `tile.GetType`
- `FormatAvailableScalars`

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:244`.

`public string GetAltName(int id)`

**Ergebnis:** `string`.

**Ergebnis:** `GetTitle(id)`.

**Aufrufe:** `GetTitle`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](DE-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `GetTitle(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetAltName(int id) => GetTitle(id);
```

<a id="helper-2218d689dd4a99fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3877`.

`public int GetAutoBuyDelay()`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetAutoBuyDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoBuyDelay ?? 3);
```

<a id="helper-27a18aa011b7f9f7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `containerId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2480`.

`public int[] GetContent(int containerId)`

**Ergebnis:** `int[]`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId)) .Select(item => (int)item.Serial).ToArray())`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId)) .Select(item => (int)item.Serial).ToArray())`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-2b37a5768fb80c90"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `control`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4184`.

`private static string GetControlText(Control control)`

**Ergebnis:** `string`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2931`.

`public int GetGraphics(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `WithEntity(id, e => e.Graphic)`.

**Aufrufe:** `WithEntity`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](DE-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Graphic)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

<a id="helper-21db4f1b9aa0cfa5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:327`.

`public int GetNotoriety(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0)`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.World.Get`](DE-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

<a id="helper-27b53088f3dd3320"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3754`.

`public int[] GetQuestArrow()`

**Ergebnis:** `int[]`.

**Ergebnis:** `Invoke(() => _world.CharacterPanels.QuestArrow())`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.QuestArrow())`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.QuestArrow())`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetQuestArrow() => Invoke(() => _world.CharacterPanels.QuestArrow());
```

<a id="helper-23d42981a758d0ff"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2474`.

`public int[] GetWorldItems()`

**Ergebnis:** `int[]`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.OnGround) .Select(item => (int)item.Serial).ToArray())`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Values .Where(item => !item.IsDestroyed && item.OnGround) .Select(item => (int)item.Serial).ToArray())`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetWorldItems() => Invoke(() => _world.Items.Values

            .Where(item => !item.IsDestroyed && item.OnGround)

            .Select(item => (int)item.Serial).ToArray());
```

<a id="helper-281c6b26a9278cf2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetZ(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `WithEntity(id, e => e.Z)`.

**Aufrufe:** `WithEntity`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WithEntity`](DE-Runtime-Helpers-0#helper-06e8b3836a504850): `WithEntity(id, e => e.Z)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

<a id="helper-204cdca54887a032"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.NormalizeAbilityName`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `value`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2400`.

`private static string NormalizeAbilityName(string value)`

**Ergebnis:** `string`.

**Aufrufe:** `string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant`, `string.Concat`, `(value ?? string.Empty).Where`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeAbilityName(string value) => string.Concat(

            (value ?? string.Empty).Where(char.IsLetterOrDigit)).ToUpperInvariant();
```

<a id="helper-263734bf178089ea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string title, string text`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1118`.

`private void OpenInteractiveInfoGump(string title, string text)`

**Ergebnis:** `void`.

**Bedingungen:**

- `_interactiveCommands`

**Aufrufe:**

- `_infoGumpOpener`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1709`.

`public void PartyAcceptInvite()`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Party.Inviter == 0) return; GameActions.RequestPartyAccept(_world.Party.Inviter); _world.Party.Leader = _world.Party.Inviter; _world.Party.Inviter = 0; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Party.Inviter == 0) return; GameActions.RequestPartyAccept(_world.Party.Inviter); _world.Party.Leader = _world.Party.Inviter; _world.Party.Inviter = 0; })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.GameActions.RequestPartyAccept`](DE-Runtime-Helpers-8#helper-86bd223c571d45dd): `GameActions.RequestPartyAccept(_world.Party.Inviter)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `mobile`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4080`.

`private void RegisterFound(Mobile mobile)`

**Ergebnis:** `void`.

**Aufrufe:** `RegisterFoundSerial`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RegisterFoundSerial`](DE-Runtime-Helpers-0#helper-0d14971c426ae35a): `RegisterFoundSerial(unchecked((int)mobile.Serial))`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `tileTarget`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:901`.

`public void RequestClientTarget(bool tileTarget)`

**Ergebnis:** `void`.

**Aufrufe:** `Interlocked.Increment`, `Array.Empty<int>`, `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { _clientTargetCancellation.Unregister(); Action<GameObject> callback = target => { if (request != Volatile.Read(ref _clientTargetRequest)) return; _clientTargetCancellation.Unregister(); if (target == null || (!tileTarget && !(target is Entity))) _clientTargetResponse = Array.Empty<int>(); else { int serial = target is Entity entity ? (int)entity.Serial : 0; _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z }; } _clientTargetResponsePresent = true; }; _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral); // Cancellation may run on a worker thread. Queue ownership-checked // cleanup without waiting for the game thread or clearing a newer cursor. _clientTargetCancellation = _cancellationToken.Register( () => _manager.ReleaseObjectSelection(callback)); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { _clientTargetCancellation.Unregister(); Action<GameObject> callback = target => { if (request != Volatile.Read(ref _clientTargetRequest)) return; _clientTargetCancellation.Unregister(); if (target == null || (!tileTarget && !(target is Entity))) _clientTargetResponse = Array.Empty<int>(); else { int serial = target is Entity entity ? (int)entity.Serial : 0; _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z }; } _clientTargetResponsePresent = true; }; _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral); // Cancellation may run on a worker thread. Queue ownership-checked // cleanup without waiting for the game thread or clearing a newer cursor. _clientTargetCancellation = _cancellationToken.Register( () => _manager.ReleaseObjectSelection(callback)); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.YokoInjectionManager.ReleaseObjectSelection`](DE-Runtime-Helpers-9#helper-91def482a5f4b471): `_manager.ReleaseObjectSelection(callback)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Analysiert oder ermittelt den Argumentwert nach den im Code gezeigten Regeln.

**Parameter:** `spellNameOrId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2451`.

`public int ResolveSpell(string spellNameOrId)`

**Ergebnis:** `int`.

**Ergebnis:** `ResolveClassicUOSpellId(spellNameOrId)`.

**Aufrufe:** `ResolveClassicUOSpellId`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveClassicUOSpellId`](DE-Runtime-Helpers-3#helper-3323251b48c006f9): `ResolveClassicUOSpellId(spellNameOrId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ResolveSpell(string spellNameOrId) => ResolveClassicUOSpellId(spellNameOrId);
```

<a id="helper-2cf5f101752a3007"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetContextMenuHook`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `id`, `entry`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:708`.

`public void SetContextMenuHook(int id, int entry)`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.SetContextMenuHook((uint)id, entry))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.SetContextMenuHook((uint)id, entry))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.YokoInjectionManager.SetContextMenuHook`](DE-Runtime-Helpers-1#helper-142772e6d71400c7): `_manager.SetContextMenuHook((uint)id, entry)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetContextMenuHook(int id, int entry) => Invoke(() => _manager.SetContextMenuHook((uint)id, entry));
```

<a id="helper-2a14269a99e31840"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `name`, `quality`, `includeUi`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3901`.

`public int Snap(string name, int quality, bool includeUi)`

**Ergebnis:** `int`.

**Ergebnis:** `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](DE-Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("Snap")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality, bool includeUi)

            => Invoke(() => RequireGameView("Snap").TakeScreenshot(name, quality, includeUi));
```

<a id="helper-26c16927859ea765"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopAllScripts`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:325`.

`public void StopAllScripts()`

**Ergebnis:** `void`.

**Aufrufe:** `_manager.StopAll`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.StopAll`](DE-Runtime-Helpers-1#helper-1383297b29b6b892): `_manager.StopAll()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void StopAllScripts() => _manager.StopAll();
```

<a id="helper-2b08de49206f3314"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `subrutineName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2929`.

`public bool SubExists(string subrutineName)`

**Ergebnis:** `bool`.

**Ergebnis:** `_manager.FindProcedureByName(subrutineName) != null`.

**Aufrufe:** `_manager.FindProcedureByName`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.FindProcedureByName`](DE-Runtime-Helpers-B#helper-b7c6bac0fd0e772e): `_manager.FindProcedureByName(subrutineName)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public bool SubExists(string subrutineName) => _manager.FindProcedureByName(subrutineName) != null;
```

<a id="helper-2a9d86ffa1dfe9aa"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrackOff`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3904`.

`public void TrackOff()`

**Ergebnis:** `void`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0))`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TrackOff() => Invoke(() => _world.CharacterPanels.SetArrow(SessionCharacterPanels.TrackSerial, false, 0, 0));
```

<a id="helper-278d1f2efa1df76b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `windowIndex`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:641`.

`public int TradeContainer(int windowIndex)`

**Ergebnis:** `int`.

**Aufrufe:** `Invoke`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID1 ?? 0); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindTrade(windowIndex); return (int)(gump?.ID1 ?? 0); })`. Überladungskandidaten: die Quelle bestätigt keine Auswahl eines bestimmten Kandidaten.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTrade`](DE-Runtime-Helpers-B#helper-bb9b4edebd52ec71): `FindTrade(windowIndex)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TradeContainer(int windowIndex) => Invoke(() =>

        {

            ISessionTrade gump = FindTrade(windowIndex);

            return (int)(gump?.ID1 ?? 0);

        });
```

<a id="helper-294ea44b4633c832"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.DiscoverProcedures`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `content`, `filePath`, `relativeFileName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3952`.

`internal static IReadOnlyList<YokoProcedureInfo> DiscoverProcedures(string content, string filePath, string relativeFileName)`

**Ergebnis:** `IReadOnlyList<YokoProcedureInfo>`.

**Ergebnis:** `DiscoverCompiledProcedures(filePath, relativeFileName)`; `DiscoverCSharpAutoloadProcedures(originalScript, filePath, relativeFileName)`; `Array.Empty<YokoProcedureInfo>()`.

**Aufrufe:** `IsCompiledScriptFilePath`, `DiscoverCompiledProcedures`, `IsSupportedScriptFilePath`, `DiscoverCSharpAutoloadProcedures`, `Array.Empty<YokoProcedureInfo>`.

**Bedingungen:** `IsCompiledScriptFilePath(filePath)`; `IsSupportedScriptFilePath(filePath)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `graphic`, `x`, `y`, `z`, `owner`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3296`.

`internal void QueueTargetTile(ushort graphic, ushort x, ushort y, short z, CancellationToken owner = default)`

**Ergebnis:** `void`.

**Aufrufe:** `owner.ThrowIfCancellationRequested`, `_pendingTargets.Enqueue`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string selector`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoExecutionControl.cs:110`.

`internal int TerminateProcedures(string selector)`

**Ergebnis:** `int`.

**Bedingungen:**

- `all`
- `selector.Length == 0`
- `all || (selector.Length != 0
                        && MatchesProcedureSelector(selector, request.Selector))
                        || selected.Any(run => MatchesProcedureSelector(run.Key, request.Selector))`
- `run.TryStop()`

**Aufrufe:**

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

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:10`.

`public static bool IsValid(uint serial)`

**Ergebnis:** `bool`.

**Ergebnis:** `serial > 0 && serial < 0x80000000`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsValid(uint serial)
        {
            return serial > 0 && serial < 0x80000000;
        }
```

<a id="helper-2db077d0d3fe1cb0"></a>
## `ClassicUO.Game.World.Get`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/World.cs:525`.

`public Entity Get(uint serial)`

**Ergebnis:** `Entity`.

**Ergebnis:** `ent`.

**Aufrufe:** `SerialHelper.IsMobile`, `Mobiles.Get`, `Items.Get`.

**Bedingungen:** `SerialHelper.IsMobile(serial)`; `ent == null`; `ent != null && ent.IsDestroyed`.

**Aufrufe:**
- [`ClassicUO.Game.SerialHelper.IsMobile`](DE-Runtime-Helpers-6#helper-63ed1fa127b36fd3): `SerialHelper.IsMobile(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5371`.

`public void ActivateHandle()`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.ActivateHandle`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](DE-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<a id="helper-2a732a826c4f3400"></a>
## `InjectionScript.Runtime.InjectionApiUO.AddUserStatic`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `graphic`, `x`, `y`, `z`, `hue`, `map`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6385`.

`private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)`

**Ergebnis:** `int`.

**Ergebnis:** `-1`; `id`.

**Aufrufe:** `string.Join`, `bridge.AddUserStatic`.

**Bedingungen:** `graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddUserStatic`](DE-Runtime-Helpers-C#helper-c78f30c3286e9d1f): `bridge.AddUserStatic(id, graphic, x, y, z, hue, map)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6076`.

`public void BandageSelf()`

**Ergebnis:** `void`.

**Aufrufe:** `FindType`, `WaitTargetSelf`, `UseObject`, `SystemMessage`.

**Bedingungen:** `foundBandages != string.Empty`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](DE-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](DE-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `id`, `color`, `msg`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5440`.

`public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg)`

**Ergebnis:** `void`.

**Aufrufe:** `CharPrint`, `GetObject`, `NumberConversions.ToInt`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a id="helper-22d94c2148dcd0f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConsolePrint`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `msg`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5434`.

`public void ConsolePrint(InjectionValue msg)`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.Print`, `msg.ToString`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<a id="helper-22a9a43fecdb5dc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equip`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `name`, `equipSets`, `supportedLayers`, `successMessage`, `missingMessage`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5741`.

`private int Equip(string name, RuntimeDictionary<EquipSet> equipSets, int[] supportedLayers, string successMessage, string missingMessage)`

**Ergebnis:** `int`.

**Ergebnis:** `0`; `success ? 1 : 0`.

**Aufrufe:** `equipSets.TryGet`, `bridge.IsOnline`, `SystemMessage`, `equipSet.GetAtLayer`, `bridge.ObjAtLayer`, `actions.EquipSavedItem`, `bridge.Equip`, `bridge.UseObject`.

**Bedingungen:** `equipSets.TryGet(name, out var equipSet)`; `bridge.IsOnline() == 0`; `id == current`; `id != 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](DE-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `equipSets.TryGet(name, out var equipSet)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Equipment set requires an active connection.")`.
- [`InjectionScript.Runtime.State.EquipSet.GetAtLayer`](DE-Runtime-Helpers-F#helper-f48425449bdcdf0f): `equipSet.GetAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](DE-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(layer)`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](DE-Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(state.DressSpeed)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(success ? successMessage : "Some equipment set requests were rejected.")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(missingMessage)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1776`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2a86e37d17bcb40f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1245`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](DE-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-2101e20177ad39a6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1593`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](DE-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<a id="helper-2cda8d429a6a3bed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1987`.

**Ergebnis:** `new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<a id="helper-24336082f7e454b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1379`.

**Ergebnis:** `InjectionValue.Unit`; `new InjectionValue(bridge.GetFindDistance())`.

**Bedingungen:** `arguments.Length > 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](DE-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<a id="helper-2098720bb3eed1b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1323`.

**Ergebnis:** `new InjectionValue(bridge.GetAutoSellDelay())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](DE-Runtime-Helpers-3#helper-317a2f2f2d849370): `bridge.GetAutoSellDelay()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<a id="helper-298d95c7a9af2f69"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1387`.

**Ergebnis:** `new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](DE-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getfounditems":

                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

<a id="helper-28cf92173b32bd1e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1600`.

**Ergebnis:** `new InjectionValue(bridge.GetGumpSerial(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`](DE-Runtime-Helpers-6#helper-6fdb3556f671bdc9): `bridge.GetGumpSerial(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

<a id="helper-2e7fc7566c0f8715"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1568`.

**Ergebnis:** `new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](DE-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gethp": return new InjectionValue(bridge.GetHP(Arg(0, bridge.Self)));
```

<a id="helper-219b571561e31f7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1569`.

**Ergebnis:** `new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](DE-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmaxhp": return new InjectionValue(bridge.GetMaxHP(Arg(0, bridge.Self)));
```

<a id="helper-23e6ac3843073b71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1496`.

**Ergebnis:** `new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxStamina`](DE-Runtime-Helpers-F#helper-f3d033d016b3d9e6): `bridge.GetMaxStamina(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmaxstam": return new InjectionValue(bridge.GetMaxStamina(Arg(0, bridge.Self)));
```

<a id="helper-21f819697225012f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1523`.

**Ergebnis:** `new InjectionValue(bridge.GetScriptPath(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`](DE-Runtime-Helpers-6#helper-6f6c1fa4aa5de610): `bridge.GetScriptPath(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getscriptpath": return new InjectionValue(bridge.GetScriptPath(Arg(0)));
```

<a id="helper-29d518509a5bdef2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1521`.

**Ergebnis:** `new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptsList`](DE-Runtime-Helpers-8#helper-81fff8c572040f2d): `bridge.GetScriptsList()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getscriptslist": return new InjectionValue(bridge.GetScriptsList().Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-22e59a9eced3b948"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1917`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](DE-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<a id="helper-28cfda0722e95f0b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1909`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.QueueGumpControl`](DE-Runtime-Helpers-D#helper-dd5498a9e1de6347): `QueueGumpControl("checkbox", Arg(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gumpautocheckbox": QueueGumpControl("checkbox", Arg(0), Text(1)); return InjectionValue.Unit;
```

<a id="helper-2ea1efdd7dc33b9b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1955`.

**Ergebnis:** `new InjectionValue(httpBody)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "http_body": return new InjectionValue(httpBody);
```

<a id="helper-26170c6b86d7e983"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1363`.

**Ergebnis:** `new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<a id="helper-2772f611bcafdf79"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1494`.

**Ergebnis:** `new InjectionValue(bridge.MaxStamina)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](DE-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<a id="helper-28339a76fe87e261"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1265`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(ObjAtLayer(Text(0)))`.
- [`InjectionScript.Runtime.InjectionApiUO.ObjAtLayer`](DE-Runtime-Helpers-E#helper-e3833f35f4752c8a): `ObjAtLayer(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "objatlayer":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String

                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

<a id="helper-24ad0fd53c70d6a9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1650`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](DE-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "targettotile":

                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

<a id="helper-2e386a3a55928f91"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1682`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](DE-Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<a id="helper-2ac8d003e9261d3a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1676`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<a id="helper-20001757852bc73e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1648`.

**Ergebnis:** `new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`](DE-Runtime-Helpers-A#helper-a69013b2bfee3b54): `bridge.WaitForClientTargetResponse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

<a id="helper-2c17583001bab319"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1296`.

**Ergebnis:** `new InjectionValue(bridge.LastAttack)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](DE-Runtime-Helpers-5#helper-51dabedd8620f36b): `bridge.LastAttack`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-2dc73ae83515b4f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4518`.

`private InjectionValue ExecuteEmptyContainer(InjectionValue[] values)`

**Ergebnis:** `InjectionValue`.

**Ergebnis:** `InjectionValue.Zero`; `new InjectionValue(bridge.EmptyContainer(source, destination, delay))`.

**Aufrufe:** `Math.Max`, `NumberConversions.ToInt`, `ResolveTransferObject`, `bridge.SelectContainer`, `ResolveTransferDestination`, `bridge.EmptyContainer`.

**Bedingungen:** `source == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`](DE-Runtime-Helpers-E#helper-eda4ddf232b295f9): `ResolveTransferObject(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectContainer`](DE-Runtime-Helpers-6#helper-634885cbcef1df94): `bridge.SelectContainer()`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmptyContainer`](DE-Runtime-Helpers-2#helper-29d12fb5dad7fb86): `bridge.EmptyContainer(source, destination, delay)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](DE-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2942`.

**Bedingungen:** `arguments.Length > 1`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](DE-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.GetLastObject())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](DE-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a id="helper-28cf5f8d3d289284"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2976`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](DE-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<a id="helper-2992e0807535c40d"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindCount`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5279`.

`public int FindCount(InjectionValue id)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.GetQuantity(GetObject(id))`.

**Aufrufe:** `bridge.GetQuantity`, `GetObject`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](DE-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

<a id="helper-2ab81841a345092b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindType`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `type`, `color`, `container`, `range`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4706`.

`public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)`

**Ergebnis:** `string`.

**Ergebnis:** `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`; `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false)`.

**Aufrufe:** `container.String.Equals`, `FindType`, `ResolveType`, `NumberConversions.ToInt`, `ConvertContainer`.

**Bedingungen:** `container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase)`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](DE-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(range)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3672`.

`public int GetDistance(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.GetDistance(id)`.

**Aufrufe:** `bridge.GetDistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```

<a id="helper-205e7a43f3e4400d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetEasyUO`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `number`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3890`.

`public string GetEasyUO(InjectionValue number)`

**Ergebnis:** `string`.

**Ergebnis:** `bridge.GetEasyUO(NumberConversions.ToInt(number))`.

**Aufrufe:** `bridge.GetEasyUO`, `NumberConversions.ToInt`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](DE-Runtime-Helpers-8#helper-8487d2f608321491): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<a id="helper-2b2c43d5b6c03355"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextColor`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5593`.

`public string GetFoundedTextColor()`

**Ergebnis:** `string`.

**Ergebnis:** `selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000"`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetFoundedTextColor() => selectedJournalEntry != null ? $"0x{selectedJournalEntry.Color:X4}" : "0x0000";
```

<a id="helper-233922806957f2b4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetNotoriety`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3700`.

`public int GetNotoriety(int id)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.GetNotoriety(id)`.

**Aufrufe:** `bridge.GetNotoriety`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a id="helper-27cc446e7a443f4f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetX`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3660`.

`public int GetX(string id)`

**Ergebnis:** `int`.

**Ergebnis:** `GetX(GetObject(id))`.

**Aufrufe:** `GetX`, `GetObject`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-D#helper-d2824ca78fc824ed): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<a id="helper-20df63e0a5a77e91"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3663`.

`public int GetY()`

**Ergebnis:** `int`.

**Ergebnis:** `GetY("self")`.

**Aufrufe:** `GetY`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-6#helper-69f7ecfa59f9715b): `GetY("self")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a id="helper-2a5f4d88b41ec552"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `amount`, `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4471`.

`public int Grab(int amount, string id)`

**Ergebnis:** `int`.

**Ergebnis:** `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

**Aufrufe:** `CompactGrab`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a id="helper-26e1d6fa19b455f0"></a>
## `InjectionScript.Runtime.InjectionApiUO.MatchesTextMask`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `source`, `mask`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5173`.

`private static bool MatchesTextMask(string source, InjectionValue mask)`

**Ergebnis:** `bool`.

**Ergebnis:** `true`; `NumberConversions.ToInt(mask) <= 0`; `false`.

**Aufrufe:** `NumberConversions.ToInt`, `(mask.String ?? string.Empty).Trim`, `raw.Equals`, `raw.Split`, `token.Trim`, `haystack.IndexOf`.

**Bedingungen:** `mask.Kind == InjectionValueKind.Unit || mask.Kind == InjectionValueKind.Any`; `mask.Kind != InjectionValueKind.String`; `raw.Length == 0 || raw == "-1" || raw.Equals("any", StringComparison.OrdinalIgnoreCase)`; `wanted.Length > 0 && haystack.IndexOf(wanted, StringComparison.OrdinalIgnoreCase) >= 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(mask)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2135`.

`bool IsCurrentRequest()`

**Ergebnis:** `bool`.

**Ergebnis:** `ownership == null || ownership.IsMovementRequestCurrent(requestId)`.

**Aufrufe:** `ownership.IsMovementRequestCurrent`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
bool IsCurrentRequest() => ownership == null || ownership.IsMovementRequestCurrent(requestId);
```

<a id="helper-2fdb8b9792e2fa57"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`

Analysiert oder ermittelt den Argumentwert nach den im Code gezeigten Regeln.

**Parameter:** `value`, `allowGround`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4528`.

`private int ResolveTransferDestination(InjectionValue value, bool allowGround = false)`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.Backpack`; `receiving`; `0`; `serial`; `ResolveTransferObject(value, allowGround)`.

**Aufrufe:** `.Trim`, `name.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`, `ResolveTransferObject`.

**Bedingungen:** `value.Kind == InjectionValueKind.String`; `name.Equals("self", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("my", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("backpack", StringComparison.OrdinalIgnoreCase)`; `bridge.Backpack > 0`; `name.Equals("receiving", StringComparison.OrdinalIgnoreCase)

                    || name.Equals("catchbag", StringComparison.OrdinalIgnoreCase)`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(name, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](DE-Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name, out int serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferObject`](DE-Runtime-Helpers-E#helper-eda4ddf232b295f9): `ResolveTransferObject(value, allowGround)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](DE-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3879`.

`public int StealthCnt()`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.StealthCnt()`.

**Aufrufe:** `bridge.StealthCnt`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](DE-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<a id="helper-2c708eba7e8f2261"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryResolveWorldItemQueryContainer`

Prüft die folgenden Bedingungen und liefert das gezeigte Ergebnis.

**Parameter:** `value`, `container`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4988`.

`private bool TryResolveWorldItemQueryContainer(InjectionValue value, out int container)`

**Ergebnis:** `bool`.

**Ergebnis:** `true`; `container > 0`; `TryGetObject(new InjectionValue(text), out container) && container > 0`; `false`.

**Aufrufe:** `value.String.Trim`, `text.Equals`, `NumberConversions.TryStr2Int`, `TryGetObject`.

**Bedingungen:** `value.Kind == InjectionValueKind.String`; `text.Equals("ground", StringComparison.OrdinalIgnoreCase)`; `text.Equals("my", StringComparison.OrdinalIgnoreCase) || text.Equals("backpack", StringComparison.OrdinalIgnoreCase)`; `!NumberConversions.TryStr2Int(text, out literal)`.

**Aufrufe:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](DE-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(new InjectionValue(text), out container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](DE-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `triggerId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3143`.

`public void WaitGump(int triggerId)`

**Ergebnis:** `void`.

**Aufrufe:** `automation.QueueGumpButtons`, `bridge.WaitGumpSelect`.

**Bedingungen:** `bridge is IApiGumpAutomation automation`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](DE-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

<a id="helper-20cd9b71fe8a3996"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `prompt1`, `choice1`, `prompt2`, `choice2`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3361`.

`public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)`

**Ergebnis:** `void`.

**Aufrufe:** `bridge.WaitMenu`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt1, string choice1, string prompt2, string choice2)

            => bridge.WaitMenu(prompt1, choice1, prompt2, choice2);
```

<a id="helper-2b069287c7aaf367"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4328`.

`public void WaitTargetGround(InjectionValue type)`

**Ergebnis:** `void`.

**Aufrufe:** `WaitTargetGround`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetGround`](DE-Runtime-Helpers-C#helper-c58b187a00fd3fc5): `WaitTargetGround(type, new InjectionValue(-1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetGround(InjectionValue type) => WaitTargetGround(type, new InjectionValue(-1));
```

<a id="helper-2ffb92e92dd69aeb"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4269`.

`public void WaitTargetObject(string id)`

**Ergebnis:** `void`.

**Aufrufe:** `WaitTargetObject`, `GetObject`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](DE-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

<a id="helper-2663962ee080d5f2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WarMode`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5851`.

`public int WarMode()`

**Ergebnis:** `int`.

**Ergebnis:** `bridge.WarMode()`.

**Aufrufe:** `bridge.WarMode`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarMode`](DE-Runtime-Helpers-0#helper-082bc053fa3c8409): `bridge.WarMode()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WarMode() => bridge.WarMode();
```

<a id="helper-25f1a82d3cec42ab"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [CharacterTitle]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1071`.

**Ergebnis:** `bridge.CharacterTitle`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](DE-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.CharacterTitle
```

<a id="helper-28f4310893d7bccc"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1056`.

**Ergebnis:** `bridge.GetDir(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](DE-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

<a id="helper-2f88967e5a13c513"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetMaxLife]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1025`.

**Ergebnis:** `bridge.GetMaxHP(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](DE-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

<a id="helper-28fa8b3532f8368e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetMobiles]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4649`.

`values`

**Ergebnis:** `values`.

**Ergebnis:** `CompactGetMobiles(values)`.

**Aufrufe:** `CompactGetMobiles`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`](DE-Runtime-Helpers-A#helper-af8ac31ea719387b): `CompactGetMobiles(values)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetMobiles(values)
```

<a id="helper-285bed8c2820be8d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1049`.

**Ergebnis:** `bridge.FollowersMax`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](DE-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-251466beab753bf2"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetResistPhysical]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1042`.

**Ergebnis:** `bridge.Armor`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

<a id="helper-23d20c9b3caf4567"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistCold]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1044`.

**Ergebnis:** `bridge.ColdResistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.ColdResistance
```

<a id="helper-25fcdaebcdd0153b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [ResistEnergy]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1046`.

**Ergebnis:** `bridge.EnergyResistance`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](DE-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.EnergyResistance
```

<a id="helper-2bb7984554dd8617"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [X]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1053`.

**Ergebnis:** `bridge.GetX(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetX(bridge.Self)
```

<a id="helper-257d48171c4454ff"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Y]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1054`.

**Ergebnis:** `bridge.GetY(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetY(bridge.Self)
```

<a id="helper-25b0ad81b2febc54"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Ergebnis:** `getter(bridge.Self)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-2d0fa617d0df9666"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, `GetObject`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-20411d1e34bf6bde"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, `GetObject`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-2e1a32bd9977890e"></a>
## `InjectionScript.Runtime.State.IgnoreTypeFilter.Matches`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `type`, `hue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:17`.

`public bool Matches(int type, int hue)`

**Ergebnis:** `bool`.

**Aufrufe:** `rules.Contains`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public bool Matches(int type, int hue) => rules.Contains((type, hue)) || rules.Contains((type, -1))
            || rules.Contains((-1, hue)) || rules.Contains((-1, -1));
```

<a id="helper-2953e9b90d7902b2"></a>
## `InjectionScript.Runtime.State.NamedTypes.Set`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `name`, `graphic`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedTypes.cs:22`.

`public void Set(string name, int graphic)`

**Ergebnis:** `void`.

**Aufrufe:** `ValidateName`.

**Bedingungen:** `graphic < 0 || graphic > ushort.MaxValue`.

**Aufrufe:**
- [`InjectionScript.Runtime.State.NamedTypes.ValidateName`](DE-Runtime-Helpers-3#helper-3bc5dc974a3b1bd4): `ValidateName(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name, string value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:85`.

`public void Set(string name, string value)`

**Ergebnis:** `void`.

**Aufrufe:**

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

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:119`.

`private Dictionary<string, string> Read()`

**Ergebnis:** `Dictionary<string, string>`.

**Aufrufe:**

- `File.Exists`
- `File.OpenRead`
- `JsonSerializer.Deserialize<Dictionary<string, string>>`

Interner Implementierungscode; kein eigenständiges Skript.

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
