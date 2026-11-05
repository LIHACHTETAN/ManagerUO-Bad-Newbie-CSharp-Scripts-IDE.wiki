[Українська](Runtime-Helpers-A) · [Русский](RU-Runtime-Helpers-A) · [English](EN-Runtime-Helpers-A) · [Deutsch](DE-Runtime-Helpers-A) · [Français](FR-Runtime-Helpers-A) · [Italiano](IT-Runtime-Helpers-A) · [Español](ES-Runtime-Helpers-A) · [繁體中文](ZH-TW-Runtime-Helpers-A) · [日本語](JA-Runtime-Helpers-A) · [한국어](KO-Runtime-Helpers-A)

# 보조 함수 A

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

<a id="helper-ab1077c24570fa16"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:408`.

**결과:** `true`.

**호출:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](KO-Runtime-Helpers-8#classicuocsharpcsharpcallbacksexists): `Exists(requested)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "SubExists":
                string requested = Convert.ToString(arguments[0]) ?? "";
                result = Exists(requested) || events is ICSharpScriptHost known && known.HasCSharpScript(requested) ? 1 : 0;
                return true;
```

<a id="helper-a70b7441b189e55a"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.CSharpScriptGlobals`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:62`.

**조건:** `name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream`; `!stream.CanWrite`; `stream.CanSeek`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
if (name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream)
            {
                if (!stream.CanWrite) throw new ArgumentException("HTTP_Get requires a writable .NET stream.");
                // Adapt the existing binary response path without fetching the
                // response twice or converting its bytes through text encoding.
                var type = typeof(InjectionValue).Assembly.GetType("InjectionScript.Runtime.ObjectTypes.MemoryStreamObject", throwOnError: true)!;
                using var native = (IDisposable)Activator.CreateInstance(type, nonPublic: true)!;
                value = Invoke(name, [arguments[0], native]);
                var bytes = (InjectionValue)type.GetMethod("ToArray")!.Invoke(native, null)!;
                byte[] payload = bytes.Array.Select(item => checked((byte)item.Integer)).ToArray();
                if (stream.CanSeek) { stream.SetLength(0); stream.Position = 0; }
                stream.Write(payload);
                if (stream.CanSeek) stream.Position = 0;
            }
            else value = Invoke(name, arguments);
```

<a id="helper-a32c929c0739fc21"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.ToNative`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `object? value`

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:214`.

`internal static InjectionValue ToNative(object? value)`

**결과:** `InjectionValue`.

**호출:**

- `letter.ToString`
- `ToNative`
- `Convert.ChangeType`
- `Enum.GetUnderlyingType`
- `enumeration.GetType`
- `date.ToOADate`
- `nativeObject.Unwrap`
- `values.Cast<object?>().Select`
- `values.Cast<object?>`
- `value.GetType`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal static InjectionValue ToNative(object? value) => value switch
    {
        InjectionValue native => native,
        null => InjectionValue.Unit,
        bool flag => new InjectionValue(flag ? 1 : 0),
        byte number => new InjectionValue((int)number),
        sbyte number => new InjectionValue((int)number),
        short number => new InjectionValue((int)number),
        ushort number => new InjectionValue((int)number),
        int number => new InjectionValue(number),
        uint serial => new InjectionValue(unchecked((int)serial)),
        long number => new InjectionValue(checked((int)number)),
        ulong number => new InjectionValue(checked((int)number)),
        nint number => new InjectionValue(checked((int)number)),
        nuint number => new InjectionValue(checked((int)number)),
        double number => new InjectionValue(number),
        float number => new InjectionValue((double)number),
        decimal number => new InjectionValue((double)number),
        char letter => new InjectionValue(letter.ToString()),
        Enum enumeration => ToNative(Convert.ChangeType(enumeration, Enum.GetUnderlyingType(enumeration.GetType()))),
        DateTime date => new InjectionValue(date.ToOADate()),
        string text => new InjectionValue(text),
        CSharpNativeObject nativeObject => new InjectionValue(nativeObject.Unwrap()),
        InjectionObject nativeObject => new InjectionValue(nativeObject),
        System.Collections.IEnumerable values => new InjectionValue(values.Cast<object?>().Select(ToNative), typeof(InjectionValue[])),
        _ => new InjectionValue(value, value.GetType())
    };
```


<a id="helper-a56ae50d7d4259f4"></a>
## `ClassicUO.Configuration.ProfileShardIdentity.Resolve`

코드에 표시된 규칙에 따라 인수를 분석하거나 값을 찾습니다.

**매개변수:** `runtimeServerName`, `runtimeHost`, `runtimePort`, `selectedShardHost`, `defaultSettingsPath`, `authoritativeEndpoint`

**소스:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileShardIdentity.cs:18`.

`internal static string Resolve(
            string runtimeServerName,
            string runtimeHost,
            ushort runtimePort,
            string selectedShardHost,
            string defaultSettingsPath,
            bool authoritativeEndpoint = false
        )`

**결과:** `string`.

**호출:** `ReadDefaultSettings`, `ResolveFromValues`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal static string Resolve(
            string runtimeServerName,
            string runtimeHost,
            ushort runtimePort,
            string selectedShardHost,
            string defaultSettingsPath,
            bool authoritativeEndpoint = false
        )
        {
            DefaultSettingsEndpoint defaults = ReadDefaultSettings(defaultSettingsPath);
            return ResolveFromValues(
                runtimeServerName,
                runtimeHost,
                runtimePort,
                selectedShardHost,
                defaults.Host,
                defaults.Port,
                defaults.ServerName,
                authoritativeEndpoint
            );
        }
```

<a id="helper-a0b2a53a82852969"></a>
## `ClassicUO.Game.GameActions.GrabItem`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `World world, uint serial, ushort amount, uint bag = 0`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:994`.

`public static void GrabItem(World world, uint serial, ushort amount, uint bag = 0)`

**결과:** `void`.

**조건:**

- `backpack == null`
- `bag == 0`
- `!world.Items.Contains(bag)`

**호출:**

- `world.Player.FindItemByLayer`
- `world.Items.Contains`
- `Print`
- `PickUp`
- `DropItem`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public static void GrabItem(World world, uint serial, ushort amount, uint bag = 0)
        {
            //Socket.Send(new PPickUpRequest(serial, amount));

            Item backpack = world.Player.FindItemByLayer(Layer.Backpack);

            if (backpack == null)
            {
                return;
            }

            if (bag == 0)
            {
                bag = ProfileManager.CurrentProfile.GrabBagSerial == 0 ? backpack.Serial : ProfileManager.CurrentProfile.GrabBagSerial;
            }

            if (!world.Items.Contains(bag))
            {
                Print(world, ResGeneral.GrabBagNotFound);
                ProfileManager.CurrentProfile.GrabBagSerial = 0;
                bag = backpack.Serial;
            }

            PickUp(world, serial, 0, 0, amount);

            DropItem
            (
                serial,
                0xFFFF,
                0xFFFF,
                0,
                bag
            );
        }
```


<a id="helper-a054860957a21000"></a>
## `ClassicUO.Game.GameActions.OpenJournal`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `World world`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:111`.

`public static void OpenJournal(World world)`

**결과:** `void`.

**조건:**

- `ProfileManager.CurrentProfile.UseAlternateJournal`
- `journalGump == null`
- `journalGump.IsMinimized`

**호출:**

- `UIManager.Add`
- `UIManager.GetGump<JournalGump>`
- `journalGump.SetInScreen`
- `journalGump.BringOnTop`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public static void OpenJournal(World world)
        {
            if (ProfileManager.CurrentProfile.UseAlternateJournal)
            {
                UIManager.Add(new ResizableJournal(world));
                return;
            }

            JournalGump journalGump = UIManager.GetGump<JournalGump>();

            if (journalGump == null)
            {
                UIManager.Add(new JournalGump(world) { X = 64, Y = 64 });
            }
            else
            {
                journalGump.SetInScreen();
                journalGump.BringOnTop();

                if (journalGump.IsMinimized)
                {
                    journalGump.IsMinimized = false;
                }
            }
        }
```


<a id="helper-a2baa8413e188c1e"></a>
## `ClassicUO.Game.GameActions.SingleClick`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `World world, uint serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:333`.

`public static void SingleClick(World world, uint serial)`

**결과:** `void`.

**조건:**

- `entity != null`

**호출:**

- `world.BackNewbieHoverNames.NotifyRequest`
- `Socket.Send_ClickRequest`
- `world.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public static void SingleClick(World world, uint serial)
        {
            // add  request context menu
            world.BackNewbieHoverNames.NotifyRequest(serial);
            Socket.Send_ClickRequest(serial);

            Entity entity = world.Get(serial);

            if (entity != null)
            {
                entity.IsClicked = true;
            }
        }
```


<a id="helper-a4c9a7424f4cc4c4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:591`.

`public int AlwaysRun()`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => State.AlwaysRun ? 1 : 0;
```


<a id="helper-a99463f681371ae4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:178`.

`public string CharacterTitle`

**결과:** `string`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```


<a id="helper-a14fab4d3fe06135"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlTypeName`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `Control control`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4288`.

`private static string ControlTypeName(Control control)`

**결과:** `string`.

**호출:**

- `control.GetType`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string ControlTypeName(Control control) => control is SessionGumpControl logical ? logical.TypeName : control.GetType().Name;
```


<a id="helper-a39e54070f27000e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2172`.

`public void DeleteSystemJournal()`

**결과:** `void`.

**조건:**

- `string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase)`

**호출:**

- `Invoke`
- `string.Equals`
- `JournalManager.Entries.RemoveAt`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void DeleteSystemJournal() => Invoke(() =>

        {

            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)

            {

                if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase))

                {

                    JournalManager.Entries.RemoveAt(i);

                }

            }

            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);

            _journalMatchCount = 0;

            _lastJournalMatch = null;

        });
```


<a id="helper-ae6f7f3f0ae62883"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int fromX, int fromY, int toX, int toY`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1552`.

`public void Drag(int fromX, int fromY, int toX, int toY)`

**결과:** `void`.

**호출:**

- `Invoke`
- `WarpMouse`
- `mouse_event`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => Invoke(() =>

        {

            WarpMouse(fromX, fromY);

            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);

            try { WarpMouse(toX, toY); }

            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }

        });
```


<a id="helper-a70cca2f6104a730"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id, int amount`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1374`.

`public int DragItem(int id, int amount)`

**결과:** `int`.

**조건:**

- `item == null`

**호출:**

- `Invoke`
- `_world.Items.Get`
- `Math.Min`
- `GameActions.PickUp`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int DragItem(int id, int amount)
        {
            bool picked = Invoke(() =>
            {
                Item item = _world.Items.Get((uint)id);
                if (item == null) return false;
                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);
                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount, ignoreDistanceCheck: State.IgnoreDistanceCheck);
            });
            _draggedItem = picked ? id : 0;
            return picked ? 1 : 0;
        }
```


<a id="helper-abbe6621ced40f26"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindJournal`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3999`.

`private int FindJournal(string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false)`

**결과:** `int`.

**조건:**

- `start.HasValue && entry.Time < start.Value || end.HasValue && entry.Time > end.Value`
- `limit >= 0 && examined++ >= limit`
- `systemOnly && !string.Equals(entry.Name, "System", StringComparison.OrdinalIgnoreCase)`
- `serial != -1 && entry.Serial != unchecked((uint)serial)`

**호출:**

- `SplitPatterns`
- `Invoke`
- `Math.Clamp`
- `string.Equals`
- `Matches`
- `CaptureJournalEntry`

전체 코드는 소스 파일에 있으며 아래는 정확한 발췌입니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int FindJournal(string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false)
        {
            string[] patterns = SplitPatterns(pattern);
            return Invoke(() =>
            {
                int first = Math.Clamp(_journalLine, 0, JournalManager.Entries.Count);
                int examined = 0;
                int firstMatch = 0;
                _journalMatchCount = 0;
                _lastJournalMatch = null;
                for (int i = JournalManager.Entries.Count - 1; i >= first; --i)
                {
                    JournalEntry entry = JournalManager.Entries[i];
                    if (start.HasValue && entry.Time < start.Value || end.HasValue && entry.Time > end.Value)
                    {
                        continue;
                    }
                    if (limit >= 0 && examined++ >= limit)
                    {
                        break;
                    }
                    if (systemOnly && !string.Equals(entry.Name, "System", StringComparison.OrdinalIgnoreCase))
                    {
                        continue;
                    }
                    if (serial != -1 && entry.Serial != unchecked((uint)serial))
                    {
                        continue;
                    }
                    if (color >= 0 && color != 0xFFFF && entry.Hue != (ushort)color)
                    {
                        continue;
                    }
                    if (Matches(entry.Text, patterns, ignoreCase))
                    {
                        _journalMatchCount++;
                        if (firstMatch == 0)
                        {
                            firstMatch = JournalManager.Entries.Count - i;
                            _lastJournalMatch = CaptureJournalEntry(entry, firstMatch - 1);
                        }
                        if (newestOnly)
                        {
                            break;
                        }
                    }
                }
                return firstMatch;
            });
        }
```


<a id="helper-ab512bc96574676c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindSkillUnsafe`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4311`.

`private Skill FindSkillUnsafe(string name)`

**결과:** `Skill`.

**조건:**

- `_world.Player?.Skills == null`
- `int.TryParse(name, NumberStyles.Integer, CultureInfo.InvariantCulture, out int index)`

**호출:**

- `int.TryParse`
- `(name ?? string.Empty).Replace("_", " ").Trim`
- `(name ?? string.Empty).Replace`
- `_world.Player.Skills.FirstOrDefault`
- `skill.Name.Equals`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private Skill FindSkillUnsafe(string name)

        {

            if (_world.Player?.Skills == null) return null;

            if (int.TryParse(name, NumberStyles.Integer, CultureInfo.InvariantCulture, out int index))

            {

                return index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index] : null;

            }

            string normalized = (name ?? string.Empty).Replace("_", " ").Trim();

            return _world.Player.Skills.FirstOrDefault(skill => skill != null && skill.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase));

        }
```


<a id="helper-a622243a4c42b56c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2968`.

`public int GetLayer(int id)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Items.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```


<a id="helper-a10a815b62b6f713"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:604`.

`public int GetRun(int id)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```


<a id="helper-ad680e5140d33730"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:322`.

`public int GetScriptState(int index)`

**결과:** `int`.

**호출:**

- `_manager.GetScriptState`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetScriptState(int index) => _manager.GetScriptState(index);
```


<a id="helper-ab39ba7d19f5ec47"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int x, int y, int map`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1043`.

`public string GetTileInfoText(int x, int y, int map)`

**결과:** `string`.

**조건:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land`

**호출:**

- `Invoke`
- `_world.Map.GetTile`
- `FormatTileInfo`
- `OpenInteractiveInfoGump`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>

        {

            if (_world.Map == null || map != _world.MapIndex)

                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";



            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)

            {

                if (tile is Land)

                {

                    string result = FormatTileInfo(tile, map);

                    OpenInteractiveInfoGump("C# Tile Information", result);

                    return result;

                }

            }

            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";

        });
```


<a id="helper-a6274cedb9841759"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int objectId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2608`.

`public string GetTooltip(int objectId)`

**결과:** `string`.

**조건:**

- `serial == 0`
- `!_world.OPL.TryGetNameAndData(serial, out string name, out string data)`
- `string.IsNullOrWhiteSpace(name)`
- `string.IsNullOrWhiteSpace(data)`

**호출:**

- `Invoke`
- `_world.OPL.TryGetNameAndData`
- `string.IsNullOrWhiteSpace`
- `ReadTooltip`
- `_world.OPL.Contains`
- `_cancellationToken.WaitHandle.WaitOne`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetTooltip(int objectId)

        {

            uint serial = unchecked((uint)objectId);

            if (serial == 0)

                return string.Empty;



            string ReadTooltip() => Invoke(() =>

            {

                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))

                    return null;

                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;

                if (string.IsNullOrWhiteSpace(data)) return name;

                return name + Environment.NewLine + data;

            });



            string tooltip = ReadTooltip();

            if (tooltip != null)

                return tooltip;



            Invoke(() => _world.OPL.Contains(serial));

            const int timeoutMs = 200;

            const int pollMs = 10;

            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)

            {

                _cancellationToken.WaitHandle.WaitOne(pollMs);

                tooltip = ReadTooltip();

                if (tooltip != null)

                    return tooltip;

            }



            return string.Empty;

        }
```


<a id="helper-a07dd956e0152d3b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1736`.

`public void GlobalChatLeave()`

**결과:** `void`.

**호출:**

- `Invoke`
- `NetClient.Socket.Send_ChatLeaveChannelCommand`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatLeave() => Invoke(() => NetClient.Socket.Send_ChatLeaveChannelCommand());
```


<a id="helper-afe81d0015a0c741"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:247`.

`public int IsMovable(int id)`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.Items.Get`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsMovable(int id) => Invoke(() =>

            _world.Items.Get(unchecked((uint)id)) is Item item

            && !item.IsDestroyed && !item.IsMulti

            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```


<a id="helper-a46e9004df627c9d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:891`.

`public int IsTargeting()`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```


<a id="helper-a680f3457fe26ed6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Launch`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string fileName, string arguments, string workingDirectory, bool hidden`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1936`.

`public int Launch(string fileName, string arguments, string workingDirectory, bool hidden)`

**결과:** `int`.

**조건:**

- `hidden && !Path.IsPathRooted(executable)`
- `File.Exists(candidate)`

**호출:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.Combine`
- `File.Exists`
- `Process.Start`
- `Error`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Launch(string fileName, string arguments, string workingDirectory, bool hidden)

        {

            try

            {

                string executable = fileName ?? string.Empty;

                string cwd = string.IsNullOrWhiteSpace(workingDirectory)

                    ? Environment.CurrentDirectory

                    : workingDirectory;

                if (hidden && !Path.IsPathRooted(executable))

                {

                    string candidate = Path.Combine(cwd, executable);

                    if (File.Exists(candidate))

                        executable = candidate;

                }



                var info = new ProcessStartInfo

                {

                    FileName = executable,

                    Arguments = arguments ?? string.Empty,

                    WorkingDirectory = cwd,

                    UseShellExecute = !hidden,

                    CreateNoWindow = hidden,

                    WindowStyle = hidden ? ProcessWindowStyle.Hidden : ProcessWindowStyle.Normal

                };

                using Process process = Process.Start(info);

                return process != null ? 1 : 0;

            }

            catch (Exception exception)

            {

                Error($"UO.Launch: {exception.Message}");

                return 0;

            }

        }
```


<a id="helper-a792123dee121e06"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:165`.

`public int MaxStamina`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int MaxStamina => Invoke(() => CurrentPlayer?.StaminaMax ?? 0);
```


<a id="helper-a3ba5525b22895dd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:640`.

`public int Picking()`

**결과:** `int`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```


<a id="helper-abbca7b8e344f051"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int sound`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1902`.

`public void PlaySound(int sound)`

**결과:** `void`.

**호출:**

- `Invoke`
- `RequireGameView("PlaySound").Audio.PlaySound`
- `RequireGameView`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void PlaySound(int sound) => Invoke(() => RequireGameView("PlaySound").Audio.PlaySound(sound));
```


<a id="helper-afe83dff6caaf76f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:180`.

`public string ProfileName`

**결과:** `string`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string ProfileName => Invoke(() => ProfileManager.CurrentCharacterSerial == 0

            ? string.Empty

            : $"0x{ProfileManager.CurrentCharacterSerial:X8}");
```


<a id="helper-aa4f8d1550616c58"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int range`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4088`.

`private int ResolveFindRange(int range)`

**결과:** `int`.

**호출:**

- `Math.Max`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int ResolveFindRange(int range) => range < 0 ? State.FindDistance : Math.Max(0, range);
```


<a id="helper-a0531e710e3c33a8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:186`.

`public string RuntimeProductName`

**결과:** `string`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductName => "ClassicUO / BadNewbie / C# Scripts IDE";
```


<a id="helper-a3639fbb024ad35f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3991`.

`public void SaveHotkeys()`

**결과:** `void`.

**호출:**

- `Invoke`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SaveHotkeys() => Invoke(_world.Macros.Save);
```


<a id="helper-a57b7cbc80e78733"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4261`.

`private List<Gump> ServerGumpsUnsafe()`

**결과:** `List<Gump>`.

**호출:**

- `_world.ServerGumps.Snapshot`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private List<Gump> ServerGumpsUnsafe() => _world.ServerGumps.Snapshot();
```


<a id="helper-a346bde8beea23df"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string message`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2050`.

`public void ServerPrint(string message)`

**결과:** `void`.

**호출:**

- `PrintClientMessage`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, message);
```


<a id="helper-accff4580fc00941"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int value`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:210`.

`public void SetDropDelay(int value)`

**결과:** `void`.

**호출:**

- `Math.Clamp`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```


<a id="helper-a52b827070bd7eea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepControlled`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int direction, bool running, int timeoutMs, bool queue, bool waitForAck`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3477`.

`public int StepControlled(int direction, bool running, int timeoutMs, bool queue, bool waitForAck)`

**결과:** `int`.

**조건:**

- `result != STEP_QUEUE_OVERFLOW || timeout <= 0 || Environment.TickCount64 >= deadline`
- `result == STEP_QUEUE_OVERFLOW`
- `!waitForAck || result < 0 || result == STEP_QUEUE_TURN_ONLY`
- `walker == null`

**호출:**

- `Math.Max`
- `QueueStep`
- `Wait`
- `Invoke`
- `ReferenceEquals`
- `walker.GetDenyGeneration`
- `walker.GetConfirmGeneration`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int StepControlled(int direction, bool running, int timeoutMs, bool queue, bool waitForAck)

        {

            int timeout = Math.Max(0, timeoutMs);

            long deadline = Environment.TickCount64 + timeout;

            int result;

            (int Result, int ConfirmGeneration, int DenyGeneration, WalkerManager Walker) queued;

            do

            {

                queued = QueueStep(direction, running, !queue);

                result = queued.Result;

                if (result != STEP_QUEUE_OVERFLOW || timeout <= 0 || Environment.TickCount64 >= deadline)

                    break;

                Wait(5);

            }

            while (true);



            if (result == STEP_QUEUE_OVERFLOW)

                return STEP_QUEUE_GENERAL_ERROR;

            if (!waitForAck || result < 0 || result == STEP_QUEUE_TURN_ONLY)

                return result;



            int sequence = result & 0xFF;

            WalkerManager walker = queued.Walker;

            if (walker == null)

                return STEP_QUEUE_GENERAL_ERROR;

            long ackDeadline = timeout > 0 ? Environment.TickCount64 + timeout : Environment.TickCount64 + STEP_ACK_TIMEOUT_MS;

            while (Environment.TickCount64 < ackDeadline)

            {

                if (!NetClient.Socket.IsConnected)

                    return STEP_QUEUE_GENERAL_ERROR;

                if (!Invoke(() => ReferenceEquals(_world.Player?.Walker, walker)))

                    return STEP_QUEUE_GENERAL_ERROR;

                if (walker.GetDenyGeneration((byte)sequence) != queued.DenyGeneration)

                    return 5;

                if (walker.GetConfirmGeneration((byte)sequence) != queued.ConfirmGeneration)

                    return 7;

                Wait(5);

            }

            return 4;

        }
```


<a id="helper-a8684079cf6de9b7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int targetKey, int serial, int targetType, int type, int x, int y, int z`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:861`.

`public void Target(int targetKey, int serial, int targetType, int type, int x, int y, int z)`

**결과:** `void`.

**조건:**

- `entity != null`

**호출:**

- `Invoke`
- `_world.Get`
- `NetClient.Socket.Send_TargetObject`
- `Math.Max`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Target(int targetKey, int serial, int targetType, int type, int x, int y, int z)

        {

            Invoke(() =>

            {

                Entity entity = serial > 0 ? _world.Get((uint)serial) : null;

                ushort graphic = (ushort)type;

                ushort targetX = (ushort)x;

                ushort targetY = (ushort)y;

                sbyte targetZ = (sbyte)z;



                if (entity != null)

                {

                    graphic = entity.Graphic;

                    targetX = entity.X;

                    targetY = entity.Y;

                    targetZ = entity.Z;

                }



                NetClient.Socket.Send_TargetObject

                (

                    (uint)Math.Max(0, serial),

                    graphic,

                    targetX,

                    targetY,

                    targetZ,

                    (uint)targetKey,

                    (byte)targetType

                );

            });

        }
```


<a id="helper-a85a2a8befb4e862"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:854`.

`public void TargetToObject(int id)`

**결과:** `void`.

**호출:**

- `Invoke`
- `_world.TargetManager.TargetServerObject`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```


<a id="helper-aafcb33b7ea9e8f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int gumpId, string identifier, int key, string state`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3189`.

`public int TrySetGumpValue(int gumpId, string identifier, int key, string state)`

**결과:** `int`.

**호출:**

- `Invoke`
- `TrySetGumpValueUnsafe`
- `ResolveGumpUnsafe`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)

            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```


<a id="helper-a8c1df64624a4cf0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2944`.

`public void Unignore(int id)`

**결과:** `void`.

**호출:**

- `State.IgnoredSerials.Remove`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Unignore(int id) => State.IgnoredSerials.Remove(id);
```


<a id="helper-a69013b2bfee3b54"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int maxWaitMs`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:933`.

`public int WaitForClientTargetResponse(int maxWaitMs)`

**결과:** `int`.

**조건:**

- `_clientTargetResponsePresent`
- `DateTime.UtcNow >= deadline`

**호출:**

- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- `Wait`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WaitForClientTargetResponse(int maxWaitMs)

        {

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));

            do

            {

                if (_clientTargetResponsePresent) return 1;

                if (DateTime.UtcNow >= deadline) return 0;

                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));

            } while (true);

        }
```


<a id="helper-ace2f0e0c4f1f2b4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int maxWaitMs`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:892`.

`public int WaitUntilTargeting(int maxWaitMs)`

**결과:** `int`.

**조건:**

- `IsTargeting() != 0`
- `DateTime.UtcNow >= deadline`

**호출:**

- `DateTime.UtcNow.AddMilliseconds`
- `Math.Max`
- `IsTargeting`
- `Wait`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WaitUntilTargeting(int maxWaitMs)

        {

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));

            do

            {

                if (IsTargeting() != 0) return 1;

                if (DateTime.UtcNow >= deadline) return 0;

                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));

            } while (true);

        }
```


<a id="helper-aaf35b54c1fdea1d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:680`.

`public int WaitingMenu()`

**결과:** `int`.

**호출:**

- `Invoke`
- `_world.ServerMenus.Snapshot`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => Invoke(() => _world.ServerMenus.Snapshot().Length != 0 ? 1 : 0);
```


<a id="helper-a0f7bf33e39ae75c"></a>
## `ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredUser`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:26`.

`internal static void AddYokoIgnoredUser(string name)`

**결과:** `void`.

**조건:**

- `!string.IsNullOrWhiteSpace(name)`

**호출:**

- `string.IsNullOrWhiteSpace`
- `_yokoIgnoredUsers.Add`
- `name.Trim`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```


<a id="helper-ada81dc119967e82"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.CancelVendorPrices`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3435`.

`internal void CancelVendorPrices()`

**결과:** `void`.

**호출:**

- `.CancelPending`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal void CancelVendorPrices() => _vendorPricer?.CancelPending();
```


<a id="helper-ab38093cb8f57230"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `T[] values, int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2915`.

`private static T ElementAt<T>(T[] values, int index)`

**결과:** `T`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static T ElementAt<T>(T[] values, int index) where T : class =>

            index >= 0 && index < values.Length ? values[index] : null;
```


<a id="helper-a449d3ddd037db37"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptPath`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2812`.

`internal string GetScriptPath(int index)`

**결과:** `string`.

**호출:**

- `ElementAt`
- `RunningScripts`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal string GetScriptPath(int index) => ElementAt(RunningScripts(), index)?.FilePath ?? string.Empty;
```


<a id="helper-afccc9448a0390f7"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ReadScriptContent`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string filePath`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoCompiledScripts.cs:15`.

`private static string ReadScriptContent(string filePath)`

**결과:** `string`.

**호출:**

- `IsCompiledScriptFilePath`
- `File.ReadAllText`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string ReadScriptContent(string filePath) => IsCompiledScriptFilePath(filePath)
        ? "// Compiled C# artifact. Source remains unavailable until explicit Decrypt or Decompile."
        : File.ReadAllText(filePath);
```


<a id="helper-ac455260eed42009"></a>
## `InjectionScript.Runtime.InjectionApiUO.AlwaysRun`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3890`.

`public int AlwaysRun()`

**결과:** `int`.

**호출:**

- `bridge.AlwaysRun`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => bridge.AlwaysRun();
```


<a id="helper-aead358980b7fa11"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildTileData`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int group, int tileId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2430`.

`private InjectionValue BuildTileData(int group, int tileId)`

**결과:** `InjectionValue`.

**호출:**

- `bridge.GetTileFlags`
- `bridge.GetTileDataName`
- `values.AddRange`
- `bridge.GetTileDataProperties(group, tileId).Select`
- `bridge.GetTileDataProperties`
- `values.ToArray`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private InjectionValue BuildTileData(int group, int tileId)

        {

            // Preserve the old [graphic, flags] indexes and append richer data.

            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].

            // Static: [graphic, flags, name, weight, layer, count, animId, hue,

            //          lightIndex, height, wet, impassable, surface, foliage,

            //          door, wall, container].

            var values = new List<InjectionValue>

            {

                new InjectionValue(tileId),

                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),

                new InjectionValue(bridge.GetTileDataName(group, tileId))

            };

            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));

            return new InjectionValue(values.ToArray());

        }
```


<a id="helper-af8ac31ea719387b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactGetMobiles`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue[] values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5034`.

`private InjectionValue CompactGetMobiles(InjectionValue[] values)`

**결과:** `InjectionValue`.

**조건:**

- `nearest`

**호출:**

- `ResolveCompactDistance`
- `ResolveCompactMaxZ`
- `ToBoolean`
- `FilterMobiles`
- `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`
- `mobiles.OrderBy`
- `bridge.GetDistance`
- `mobiles.Select(id => new InjectionValue(id)).ToArray`
- `mobiles.Select`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetMobiles(InjectionValue[] values)

        {

            int distance = values.Length > 0 ? ResolveCompactDistance(values[0]) : -1;

            InjectionValue notoriety = values.Length > 1 ? values[1] : InjectionValue.MinusOne;

            InjectionValue body = values.Length > 2 ? values[2] : InjectionValue.MinusOne;

            int maxZ = values.Length > 3 ? ResolveCompactMaxZ(values[3]) : -1;

            bool nearest = values.Length > 4 && ToBoolean(values[4]);

            bool includeSelf = values.Length > 5 && ToBoolean(values[5]);

            bool aliveOnly = values.Length > 6 && ToBoolean(values[6]);

            bool visibleOnly = values.Length > 7 && ToBoolean(values[7]);



            IEnumerable<int> mobiles = FilterMobiles(distance, notoriety, body, maxZ, -1, includeSelf,

                false, aliveOnly, visibleOnly);

            if (nearest)

                mobiles = mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);

            return new InjectionValue(mobiles.Select(id => new InjectionValue(id)).ToArray());

        }
```


<a id="helper-a4e473d71697583a"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue[] values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2270`.

`private int CompactNewMoveXY(InjectionValue[] values)`

**결과:** `int`.

**조건:**

- `values == null || values.Length < 5 || values.Length > 13`
- `values.Length > 5`
- `values[5].Kind == InjectionValueKind.String`
- `NumberConversions.ToInt(values[5]) != 0`

**호출:**

- `NumberConversions.ToInt`
- `Math.Max`
- `ToBoolean`
- `MoveToCanonical`
- `bridge.GetZ`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int CompactNewMoveXY(InjectionValue[] values)

        {

            if (values == null || values.Length < 5 || values.Length > 13)

                throw new NativeSubrutineException("UO.NewMoveXY expects x,y,optimized,accuracy,running[,callback[,timeout[,maxSteps[,maxDistance[,accuracyZ[,avoidMobiles[,openDoors[,stopOnStuck]]]]]]]].");

            string callback = null;

            if (values.Length > 5)

            {

                if (values[5].Kind == InjectionValueKind.String)

                    callback = values[5].String;

                else if (NumberConversions.ToInt(values[5]) != 0)

                    throw new NativeSubrutineException("UO.NewMoveXY callback must be 0/nil or a procedure/function name string.");

            }

            int timeout = values.Length > 6 ? Math.Max(0, NumberConversions.ToInt(values[6])) : 0;

            int maxSteps = values.Length > 7 ? Math.Max(0, NumberConversions.ToInt(values[7])) : 0;

            int maxDistance = values.Length > 8 ? Math.Max(0, NumberConversions.ToInt(values[8])) : 0;

            int accuracyZ = values.Length > 9 ? NumberConversions.ToInt(values[9]) : 255;

            bool? avoidMobiles = values.Length > 10 ? ToBoolean(values[10]) : (bool?)null;

            bool? openDoors = values.Length > 11 ? ToBoolean(values[11]) : (bool?)null;

            bool stopOnStuck = values.Length > 12 && ToBoolean(values[12]);

            return MoveToCanonical(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                bridge.GetZ(bridge.Self), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), accuracyZ,

                ToBoolean(values[2]), callback, timeout, maxSteps, maxDistance, avoidMobiles, openDoors, stopOnStuck);

        }
```


<a id="helper-ab22aefe4ec5e8b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string skillName`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6704`.

`private int? ConvertSkillName(string skillName)`

**결과:** `int?`.

**조건:**

- `skillNameToSkillId.TryGetValue(skillName, out var skillId)`

**호출:**

- `skillNameToSkillId.TryGetValue`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int? ConvertSkillName(string skillName)

        {

            if (skillNameToSkillId.TryGetValue(skillName, out var skillId))

                return skillId;



            return null;

        }
```


<a id="helper-ac7f8959d4405cc4"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `index`, `fallback`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1137`.

`int Arg(int index, int fallback = 0)`

**결과:** `int`.

**결과:** `fallback`; `serial`; `NumberConversions.ToInt(arguments[index])`.

**호출:** `TryGetObject`, `NumberConversions.ToInt`.

**조건:** `index >= arguments.Length`; `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuotrygetobject): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[index])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
int Arg(int index, int fallback = 0)

            {

                if (index >= arguments.Length) return fallback;

                if (arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial))

                    return serial;

                return NumberConversions.ToInt(arguments[index]);

            }
```

<a id="helper-a66c65e9431dafe7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1292`.

**결과:** `new InjectionValue(bridge.Backpack)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<a id="helper-abdb35ebecf059ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1508`.

**결과:** `new InjectionValue(bridge.CharacterTitle)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgecharactertitle): `bridge.CharacterTitle`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<a id="helper-a7ddadfc918f28b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1312`.

**결과:** `new InjectionValue(bridge.CurrentProfilePath)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgecurrentprofilepath): `bridge.CurrentProfilePath`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<a id="helper-aa5e997230af991e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1307`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgedisconnectclient): `bridge.DisconnectClient()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<a id="helper-ab2cb9723154b58e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1618`.

**결과:** `new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0)`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomoveitemchecked): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<a id="helper-a1d9f645af88ef54"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1815`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<a id="helper-ad0df7733ac8908e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1395`.

**결과:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray())`.

**조건:** `selection.Kind == InjectionValueKind.String`; `selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal`; `container < 0 || container == 0 && !ground && !explicitZero`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](KO-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetequipment): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetcontent): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgebackpack): `bridge.Backpack`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getcontent":

                case "getequipment":

                {

                    InjectionValue selection = arguments[0];

                    bool ground = false, explicitZero;

                    int container;

                    if (selection.Kind == InjectionValueKind.String)

                    {

                        string text = Text(0).Trim();

                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);

                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;

                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)

                            ? bridge.Backpack : GetObject(text);

                    }

                    else

                    {

                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)

                            return new InjectionValue(Array.Empty<InjectionValue>());

                        container = Arg(0);

                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;

                    }

                    // Only an explicit ground/zero selector may query world items.

                    if (container < 0 || container == 0 && !ground && !explicitZero)

                        return new InjectionValue(Array.Empty<InjectionValue>());

                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);

                    int[] items = equipment

                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)

                        : bridge.GetContent(container);

                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());

                }
```

<a id="helper-a666d9f923c5829a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2021`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getglobal":
    return new InjectionValue(globals.GetGlobal(Text(0) + "\u001F" + Text(1)));
```

<a id="helper-af1b3c5f8d25a804"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1864`.

`new []`

**결과:** `[]`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegetname): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegethp): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmaxhp): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetnotoriety): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](KO-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetdir): `bridge.GetDir(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmobile":

                {

                    int id = Arg(0);

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),

                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),

                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))

                    });

                }
```

<a id="helper-a77295c6341adaf1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1877`.

**결과:** `new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](KO-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetmultiallparts): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<a id="helper-a5a455f20bc891e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1880`.

**결과:** `new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetmultipartsatposition): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<a id="helper-ab4f4e8aec086a7e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1518`.

**결과:** `new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`](KO-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetpausescriptondisconnectstatus): `bridge.GetPauseScriptOnDisconnectStatus()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

<a id="helper-ab74fdfd527bab1a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1850`.

**결과:** `BuildTileData(1, Arg(0))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuobuildtiledata): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<a id="helper-a65e60c1ddd251d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1858`.

**결과:** `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(5)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<a id="helper-a9168436bca9384f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1515`.

**결과:** `new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegettradecontainer): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<a id="helper-a422fc033dd56d44"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1517`.

**결과:** `new InjectionValue(bridge.GetTradeOpponentName(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegettradeopponentname): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<a id="helper-a1c6fff6233af7f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1562`.

**결과:** `new InjectionValue(bridge.GetX(Arg(0, bridge.Self)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a id="helper-ab8887dbb9e34da5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1916`.

**결과:** `StringArray(bridge.GlobalChatChannels())`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuostringarray): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgeglobalchatchannels): `bridge.GlobalChatChannels()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<a id="helper-a7652629a4d66010"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1948`.

**결과:** `new InjectionValue(httpBody)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgehttprequest): `bridge.HttpRequest("POST", Text(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "http_post":

                {

                    string[] response = bridge.HttpRequest("POST", Text(0), Text(1));

                    httpBody = response.Length > 0 ? response[0] : string.Empty;

                    httpHeader = response.Length > 1 ? response[1] : string.Empty;

                    return new InjectionValue(httpBody);

                }
```

<a id="helper-a0ef094f08888bdb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1439`.

**결과:** `new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0)`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoconvertspellname): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](KO-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeisactivespell): `bridge.IsActiveSpell(spellId.Value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<a id="helper-a5b0db07c0e3ce69"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1361`.

**결과:** `new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisdead): `bridge.IsDead(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgedead): `bridge.Dead()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isdead": return new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead());
```

<a id="helper-a658a6365e8b74ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1468`.

`new []`

**결과:** `[]`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](KO-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(6)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<a id="helper-a186b54dc25a72ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1489`.

**결과:** `new InjectionValue(bridge.GetHP(bridge.Self))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegethp): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<a id="helper-a7a56a0cf5b45d41"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2042`.

**결과:** `new InjectionValue(selectedJournalEntry?.MessageType ?? 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<a id="helper-a21f1e736cd3677b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2037`.

**결과:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgejournalentrycount): `bridge.JournalEntryCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

<a id="helper-a6a1e8c278b5c4b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1499`.

**결과:** `new InjectionValue(bridge.PoisonResistance)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](KO-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgepoisonresistance): `bridge.PoisonResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "poisonresist": return new InjectionValue(bridge.PoisonResistance);
```

<a id="helper-af6cc269e52fb6a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1556`.

**결과:** `new InjectionValue(bridge.ShardName)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<a id="helper-a6d8fc3e1551d9d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1554`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgerequestvirtuesgump): `bridge.RequestVirtuesGump()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<a id="helper-ac9022e71a13c767"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1293`.

**결과:** `new InjectionValue(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "self": return new InjectionValue(bridge.Self);
```

<a id="helper-ab5aff54196d1699"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1584`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgesetstatlockstate): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-a0626f26deffd451"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1348`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclampmovetimer): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesetmovementtimers): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-a943393601a7ed0b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1506`.

**결과:** `new InjectionValue(bridge.Sex)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgesex): `bridge.Sex`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sex": return new InjectionValue(bridge.Sex);
```

<a id="helper-a6bbf283af267e7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1581`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](KO-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgesetskilllockstate): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-a5d9c9fbd6ef904b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1649`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](KO-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgetargettoobject): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-a3af1f402d37b20e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1626`.

**결과:** `new InjectionValue(bridge.Equip(Arg(0), Arg(1)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](KO-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgeequip): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "wearitem": return new InjectionValue(bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-aed77d8ac966e6e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3011`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a id="helper-a6261e0cd4f823c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2894`.

**결과:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")))`; `InjectionValue.False`.

**조건:** `arguments.Length > 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](KO-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuomoveitem-1): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a id="helper-a6a019538844062c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2901`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](KO-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgesetautosellrule): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a id="helper-a8f7074a0b563cc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3036`.

**조건:** `!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`; `bridge != null`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuotrydeserializerecordedlegacyaction): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<a id="helper-ab6c551967ac809e"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindMobile`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3779`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter)`

**결과:** `int`.

**호출:**

- `FindMobile`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```


<a id="helper-ae7ded435b32a801"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListPosValue`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3415`.

`public InjectionValue GListPosValue(int index)`

**결과:** `InjectionValue`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```


<a id="helper-a117d7a67f05eab0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetColor`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3736`.

`public string GetColor()`

**결과:** `string`.

**호출:**

- `GetColor`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```


<a id="helper-a277787ed3cf56a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3689`.

`public int GetDistance(string id)`

**결과:** `int`.

**호출:**

- `GetDistance`
- `GetObject`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(string id) => GetDistance(GetObject(id));
```


<a id="helper-a606847703f4d62d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGumpCount`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3356`.

`public int GetGumpCount()`

**결과:** `int`.

**호출:**

- `bridge.GetGumpCount`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```


<a id="helper-aacb1df14a10e80c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue x, InjectionValue y, InjectionValue map`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6309`.

`public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)`

**결과:** `InjectionValue`.

**호출:**

- `NumberConversions.ToInt`
- `bridge.GetLandscapeTile`
- `Array.Empty<int>`
- `BuildWorldTileRecord`
- `Array.Empty<InjectionValue>`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int world = NumberConversions.ToInt(map);

            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();

            return land.Length >= 2

                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```


<a id="helper-a0bf85e9c2a4a7d5"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserStatics`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6395`.

`public InjectionValue GetUserStatics()`

**결과:** `InjectionValue`.

**호출:**

- `state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray`
- `state.UserStatics.OrderBy(pair => pair.Key)

                .Select`
- `state.UserStatics.OrderBy`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```


<a id="helper-a8c34f17abe1edec"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6013`.

`public InjectionValue GetWeaponAbilities()`

**결과:** `InjectionValue`.

**호출:**

- `(bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray`
- `(bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select`
- `bridge.GetWeaponAbilities`
- `Array.Empty<int>`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-a959b48bda6cece1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetYellowBar`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3899`.

`public int GetYellowBar(InjectionValue id)`

**결과:** `int`.

**호출:**

- `bridge.GetYellowBar`
- `GetObject`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```


<a id="helper-a02791b3a003926a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hex2Int`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3904`.

`public int Hex2Int(InjectionValue value)`

**결과:** `int`.

**호출:**

- `NumberConversions.ToInt`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```


<a id="helper-ad9dcd551330f98d"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGump`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue gump`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3324`.

`public string InfoGump(InjectionValue gump)`

**결과:** `string`.

**호출:**

- `gump.String.Trim`
- `selector.Equals`
- `NumberConversions.ToInt`
- `bridge.GetGumpInspectorText`
- `bridge.ShowGumpInspector`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string InfoGump(InjectionValue gump)

        {

            string selector = gump.Kind == InjectionValueKind.String ? gump.String.Trim() : string.Empty;

            int id = selector.Equals("last", StringComparison.OrdinalIgnoreCase)

                || selector.Equals("lastgump", StringComparison.OrdinalIgnoreCase)

                || selector.Equals("last gump", StringComparison.OrdinalIgnoreCase)

                ? -1 : NumberConversions.ToInt(gump);

            string document = bridge.GetGumpInspectorText(id);

            bridge.ShowGumpInspector(id);

            return document;

        }
```


<a id="helper-a7aa0244cda16d72"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTargetX`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3913`.

`public int LastTargetX()`

**결과:** `int`.

**호출:**

- `bridge.GetX`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```


<a id="helper-a1e741a1e7ef9294"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4446`.

`public int LastTile(InjectionValue index)`

**결과:** `int`.

**조건:**

- `i < 0 || i > 3`

**호출:**

- `NumberConversions.ToInt`
- `NormalizeLastTile`
- `.LastTile`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```


<a id="helper-aebaaef72362cdc2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Poisoned`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3887`.

`public int Poisoned()`

**결과:** `int`.

**호출:**

- `bridge.Poisoned`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Poisoned() => bridge.Poisoned(bridge.Self);
```


<a id="helper-a21a08da92d099ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int key, int count, int delay`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5393`.

`public void Press(int key, int count, int delay)`

**결과:** `void`.

**호출:**

- `KeyPress`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```


<a id="helper-a767e5ec40eb6013"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int max`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6058`.

`public int Random(int max)`

**결과:** `int`.

**호출:**

- `random.Next`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Random(int max)

        {

            lock (randomSync) return random.Next(max);

        }
```


<a id="helper-a0aed13176f44d44"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4022`.

`private InjectionValue ReadGoldValue()`

**결과:** `InjectionValue`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private InjectionValue ReadGoldValue()

        {

            // The existing bridge carries all 32 unsigned status-counter bits in

            // an Int32. Keep small results Integer; Double exactly represents

            // every UInt32 and avoids returning a negative large gold amount.

            uint amount = unchecked((uint)bridge.Gold);

            return amount <= int.MaxValue ? new InjectionValue((int)amount)

                : new InjectionValue((double)amount);

        }
```


<a id="helper-ac096816286b3ce8"></a>
## `InjectionScript.Runtime.InjectionApiUO.SendShopReply`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue reply`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6458`.

`public void SendShopReply(InjectionValue reply)`

**결과:** `void`.

**호출:**

- `bridge.SendShopReply`
- `reply.ToString`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```


<a id="helper-ae035b8db8f18f06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, string valueStr`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3671`.

`public void Set(string name, string valueStr)`

**결과:** `void`.

**호출:**

- `NumberConversions.TryStr2Int`
- `Set`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```


<a id="helper-a3c6ad4e4efe6b33"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEasyUO`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue number, InjectionValue value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3909`.

`public void SetEasyUO(InjectionValue number, InjectionValue value)`

**결과:** `void`.

**호출:**

- `bridge.SetEasyUO`
- `NumberConversions.ToInt`
- `value.ToString`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```


<a id="helper-ac989b0985111711"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetGump`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3370`.

`public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)`

**결과:** `void`.

**호출:**

- `bridge.SetGumpValue`
- `NumberConversions.ToInt`
- `identifier.ToString`
- `stateValue.ToString`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```


<a id="helper-ae980b23d1c98929"></a>
## `InjectionScript.Runtime.InjectionApiUO.Time`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6051`.

`public int Time()`

**결과:** `int`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Time()

        {

            var now = timeSource.Now;

            return now.Hour * 10000 + now.Minute * 100 + now.Second;

        }
```


<a id="helper-a38dd701b305e764"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeName`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue windowIndex`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3421`.

`public string TradeName(InjectionValue windowIndex)`

**결과:** `string`.

**호출:**

- `bridge.TradeName`
- `NumberConversions.ToInt`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```


<a id="helper-a8d69e725c1f48c7"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string field, out InjectionValue value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2812`.

`private static bool TryDeserializeRecordedValue(string field, out InjectionValue value)`

**결과:** `bool`.

**조건:**

- `field == null || field.Length < 2 || field[1] != ':'`
- `!int.TryParse(payload, NumberStyles.Integer, CultureInfo.InvariantCulture, out int integer)`
- `!double.TryParse(payload, NumberStyles.Float, CultureInfo.InvariantCulture, out double number)`
- `decoded.Length == 0`

**호출:**

- `field.Substring`
- `int.TryParse`
- `double.TryParse`
- `DecodeRecordingText`
- `Array.Empty<InjectionValue>`
- `decoded.Split`
- `TryDeserializeRecordedValue`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static bool TryDeserializeRecordedValue(string field, out InjectionValue value)

        {

            value = InjectionValue.Unit;

            if (field == null || field.Length < 2 || field[1] != ':') return false;

            string payload = field.Substring(2);

            switch (field[0])

            {

                case 'I':

                    if (!int.TryParse(payload, NumberStyles.Integer, CultureInfo.InvariantCulture, out int integer)) return false;

                    value = new InjectionValue(integer);

                    return true;

                case 'D':

                    if (!double.TryParse(payload, NumberStyles.Float, CultureInfo.InvariantCulture, out double number)) return false;

                    value = new InjectionValue(number);

                    return true;

                case 'S':

                    value = new InjectionValue(DecodeRecordingText(payload));

                    return true;

                case 'A':

                    string decoded = DecodeRecordingText(payload);

                    if (decoded.Length == 0)

                    {

                        value = new InjectionValue(Array.Empty<InjectionValue>());

                        return true;

                    }

                    string[] nestedFields = decoded.Split(new[] { '\n' }, StringSplitOptions.None);

                    var nested = new InjectionValue[nestedFields.Length];

                    for (int index = 0; index < nestedFields.Length; index++)

                        if (!TryDeserializeRecordedValue(nestedFields[index], out nested[index])) return false;

                    value = new InjectionValue(nested);

                    return true;

                case 'U':

                    value = InjectionValue.Unit;

                    return true;

                default:

                    return false;

            }

        }
```


<a id="helper-a5cd17d603d3b216"></a>
## `InjectionScript.Runtime.InjectionApiUO.Unequip`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string layer`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5834`.

`public int Unequip(string layer)`

**결과:** `int`.

**호출:**

- `bridge.Unequip`
- `ConvertLayer`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```


<a id="helper-a3843a800423009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitForMoveConfirmation`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `id`, `originalQuantity`, `expectedMoved`, `targetContainer`, `hasCoordinates`, `x`, `y`, `z`, `timeoutMs`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4531`.

`private bool WaitForMoveConfirmation(int id, int originalQuantity, int expectedMoved,

            int targetContainer, bool hasCoordinates, int x, int y, int z, int timeoutMs)`

**결과:** `bool`.

**결과:** `true`; `false`.

**호출:** `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `bridge.GetQuantity`, `bridge.Exists`, `bridge.ContainerOf`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`.

**조건:** `known && !fullStack && currentQuantity <= Math.Max(0, originalQuantity - expectedMoved)`; `known && fullStack`; `containerMatches`; `!hasCoordinates || targetContainer != 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetquantity): `bridge.GetQuantity(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeexists): `bridge.Exists(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](KO-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecontainerof): `bridge.ContainerOf(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](KO-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgewait): `bridge.Wait(10)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private bool WaitForMoveConfirmation(int id, int originalQuantity, int expectedMoved,

            int targetContainer, bool hasCoordinates, int x, int y, int z, int timeoutMs)

        {

            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));

            do

            {

                int currentQuantity = bridge.GetQuantity(id);

                bool known = bridge.Exists(id) != 0;

                bool fullStack = originalQuantity <= 0 || expectedMoved <= 0 || expectedMoved >= originalQuantity;

                if (known && !fullStack && currentQuantity <= Math.Max(0, originalQuantity - expectedMoved))

                    return true;



                if (known && fullStack)

                {

                    int currentContainer = bridge.ContainerOf(id);

                    bool containerMatches = targetContainer == 0

                        ? currentContainer == 0 || currentContainer == -1

                        : currentContainer == targetContainer;

                    if (containerMatches)

                    {

                        if (!hasCoordinates || targetContainer != 0)

                            return true;

                        if (bridge.GetX(id) == x && bridge.GetY(id) == y && bridge.GetZ(id) == z)

                            return true;

                    }

                }



                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);

            return false;

        }
```

<a id="helper-ac3cd057f080e6dd"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitJournalLine`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue[] arguments, bool systemOnly`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2538`.

`private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)`

**결과:** `InjectionValue`.

**조건:**

- `result > 0`
- `timeout > 0 && timeSource.Now >= deadline`

**호출:**

- `arguments[1].ToString`
- `Math.Max`
- `NumberConversions.ToInt`
- `GetJournalStartAge`
- `timeSource.Now.AddMilliseconds`
- `Math.Min`
- `bridge.InJournalSystemBetweenTimes`
- `bridge.InJournalBetweenTimes`
- `SelectJournalSearchResult`
- `bridge.Wait`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)

        {

            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;

            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;

            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);

            DateTime startedAt = timeSource.Now;

            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);



            do

            {

                int currentStartAge = (int)Math.Min(int.MaxValue,

                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));

                int result = systemOnly

                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)

                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);

                SelectJournalSearchResult(result, pattern, ignoreCase: true);

                if (result > 0)

                {

                    return InjectionValue.True;

                }

                if (timeout > 0 && timeSource.Now >= deadline)

                {

                    return InjectionValue.False;

                }

                bridge.Wait(25);

            }

            while (true);

        }
```


<a id="helper-a9bda87af54bd258"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4323`.

`public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)`

**결과:** `void`.

**호출:**

- `bridge.WaitTargetTile`
- `ResolveType`
- `NumberConversions.ToInt`
- `Timer`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```


<a id="helper-a2530ebebb1f3490"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5541`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)`

**결과:** `void`.

**조건:**

- `lineTime < 0 || lineTime < startTime`
- `matchId >= 0`
- `timeSource.Now >= deadline`

**호출:**

- `Math.Max`
- `timeSource.Now.AddMilliseconds`
- `SelectJournalEntry`
- `TriggerWaitAction`
- `bridge.JournalEntryCount`
- `ReadJournalSnapshot`
- `JournalEntryTime`
- `FindJournalPatternId`
- `bridge.Wait`
- `Math.Min`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)

        {

            int timeout = Math.Max(0, maxDelay);

            bool exactMatch = equals != 0;

            bool caseInsensitive = ignoreCase != 0;

            string pattern = text ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            SelectJournalEntry(null);



            TriggerWaitAction(skillNameOrObjectId);



            do

            {

                int journalCount = Math.Max(0, bridge.JournalEntryCount());

                for (int index = 0; index < journalCount; index++)

                {

                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);

                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);

                    if (lineTime < 0 || lineTime < startTime)

                        continue;



                    string journalText = entry.Text;

                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);

                    if (matchId >= 0)

                    {

                        SelectJournalEntry(entry);

                        foundedTextId = matchId;

                        return;

                    }

                }

                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));

            }

            while (true);

        }
```


<a id="helper-a8acc412a4772961"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1059`.

`serial`

**결과:** `serial`.

**결과:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**호출:** `bridge.Exists`, `IsDeadState`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeexists): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](KO-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesisdeadstate): `IsDeadState(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-ab10d4cba05146e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDex]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**결과:** `bridge.Dexterity`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgedexterity): `bridge.Dexterity`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-ab80724025fec0e7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1047`.

**결과:** `bridge.Luck`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](KO-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeluck): `bridge.Luck`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

<a id="helper-a64048af6a052cfa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4658`.

`values`

**결과:** `values`.

**결과:** `CompactGetWorldItems(values)`.

**호출:** `CompactGetWorldItems`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](KO-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuocompactgetworlditems): `CompactGetWorldItems(values)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a id="helper-aecfe80af7fdacd9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Grab]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:535`.

`values`

**결과:** `values`.

**결과:** `new InjectionValue(CompactGrab(values))`.

**호출:** `CompactGrab`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuocompactgrab): `CompactGrab(values)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a id="helper-a91c321795602930"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**결과:** `serial`.

**결과:** `bridge.GetLocked(serial)`.

**호출:** `bridge.GetLocked`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegetlocked): `bridge.GetLocked(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-ae0a936722d56b88"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**결과:** `serial`.

**결과:** `bridge.GetLocked(serial)`.

**호출:** `bridge.GetLocked`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgegetlocked): `bridge.GetLocked(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-a062bbe7c25d344e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**결과:** `value`.

**결과:** `getter(GetObject(value))`.

**호출:** `getter`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-a38e6e48f17ea8cb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**결과:** `value`.

**결과:** `getter(GetObject(value))`.

**호출:** `getter`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-aa28816391286f39"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**결과:** `getter(bridge.Self)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-a777730657afb62d"></a>
## `ClassicUO.Game.Managers.NativeMountController.Clear`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:18`.

`internal void Clear()`

**결과:** `void`.

**호출:**

—

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal void Clear()
        {
            _pendingPlayer = null;
            _pendingLayer = 0;
            _pendingUntil = 0;
        }
```


<a id="helper-a3b47afdacf8e42b"></a>
## `InjectionScript.Runtime.State.SharedGlobalStore.Snapshot`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `매개변수가 없습니다.`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:114`.

`public Dictionary<string, string> Snapshot()`

**결과:** `Dictionary<string, string>`.

**조건:**

- `filePath == null`

**호출:**

- `WithLock`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public Dictionary<string, string> Snapshot()

        {

            if (filePath == null) { lock (memoryLock) return new Dictionary<string, string>(memory, StringComparer.Ordinal); }

            return WithLock(Read);

        }
```
