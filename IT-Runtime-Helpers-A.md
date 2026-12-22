[Українська](Runtime-Helpers-A) · [Русский](RU-Runtime-Helpers-A) · [English](EN-Runtime-Helpers-A) · [Deutsch](DE-Runtime-Helpers-A) · [Français](FR-Runtime-Helpers-A) · [Italiano](IT-Runtime-Helpers-A) · [Español](ES-Runtime-Helpers-A) · [繁體中文](ZH-TW-Runtime-Helpers-A) · [日本語](JA-Runtime-Helpers-A) · [한국어](KO-Runtime-Helpers-A)

# Funzioni ausiliarie A

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-ab1077c24570fa16"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:464`.

**Risultato:** `true`.

**Chiamate:**
- [`ClassicUO.CSharp.CSharpCallbacks.Exists`](IT-Runtime-Helpers-8#helper-8072c760856f7bb8): `Exists(requested)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "SubExists":
                string requested = Convert.ToString(arguments[0]) ?? "";
                result = Exists(requested) || events is ICSharpScriptHost known && known.HasCSharpScript(requested) ? 1 : 0;
                return true;
```

<a id="helper-a70b7441b189e55a"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.CSharpScriptGlobals`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:117`.

**Condizioni:** `name == "HTTP_Get" && arguments.Length == 2 && arguments[1] is Stream stream`; `!stream.CanWrite`; `stream.CanSeek`.

Codice interno di implementazione; non è uno script autonomo.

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
            else value = Invoke(name, arguments, managedCall);
```

<a id="helper-a32c929c0739fc21"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.ToNative`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `object? value`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:351`.

`internal static InjectionValue ToNative(object? value)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- `letter.ToString`
- [`ToNative`](IT-Runtime-Helpers-A#helper-a32c929c0739fc21)
- `Convert.ChangeType`
- `Enum.GetUnderlyingType`
- `enumeration.GetType`
- `date.ToOADate`
- `nativeObject.Unwrap`
- `values.Cast<object?>().Select`
- `values.Cast<object?>`
- `value.GetType`

Codice interno di implementazione; non è uno script autonomo.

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

Analizza o risolve l’argomento secondo le regole mostrate nel codice.

**Parametri:** `runtimeServerName`, `runtimeHost`, `runtimePort`, `selectedShardHost`, `defaultSettingsPath`, `authoritativeEndpoint`

**Origine:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileShardIdentity.cs:18`.

`internal static string Resolve(
            string runtimeServerName,
            string runtimeHost,
            ushort runtimePort,
            string selectedShardHost,
            string defaultSettingsPath,
            bool authoritativeEndpoint = false
        )`

**Risultato:** `string`.

**Chiamate:** `ReadDefaultSettings`, `ResolveFromValues`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world, uint serial, ushort amount, uint bag = 0`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:1030`.

`public static void GrabItem(World world, uint serial, ushort amount, uint bag = 0)`

**Risultato:** `void`.

**Condizioni:**

- `backpack == null`
- `bag == 0`
- `!world.Items.Contains(bag)`

**Chiamate:**

- `world.Player.FindItemByLayer`
- `world.Items.Contains`
- [`Print`](IT-Runtime-Helpers-4#helper-44b170b4329ed744) ([2](IT-Runtime-Helpers-8#helper-89cbe387e77a228d))
- `PickUp`
- `DropItem`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:107`.

`public static void OpenJournal(World world)`

**Risultato:** `void`.

**Condizioni:**

- `ProfileManager.CurrentProfile.UseAlternateJournal`
- `journalGump == null`
- `journalGump.IsMinimized`

**Chiamate:**

- `UIManager.Add`
- `UIManager.GetGump<JournalGump>`
- `journalGump.SetInScreen`
- `journalGump.BringOnTop`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static void OpenJournal(World world)
        {
            if (ProfileManager.CurrentProfile.UseAlternateJournal)
            {
                if (UIManager.GetGump<ResizableJournal>() is { } alternateJournal)
                    alternateJournal.BringOnTop();
                else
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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world, uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:328`.

`public static void SingleClick(World world, uint serial)`

**Risultato:** `void`.

**Condizioni:**

- `entity != null`

**Chiamate:**

- `world.BackNewbieHoverNames.NotifyRequest`
- `Socket.Send_ClickRequest`
- `world.Get`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:627`.

`public int AlwaysRun()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => State.AlwaysRun ? 1 : 0;
```


<a id="helper-a99463f681371ae4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:204`.

`public string CharacterTitle`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```


<a id="helper-a14fab4d3fe06135"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlTypeName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Control control`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4574`.

`private static string ControlTypeName(Control control)`

**Risultato:** `string`.

**Chiamate:**

- `control.GetType`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string ControlTypeName(Control control) => control is SessionGumpControl logical ? logical.TypeName : control.GetType().Name;
```


<a id="helper-a39e54070f27000e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2330`.

`public void DeleteSystemJournal()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Min`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void DeleteSystemJournal() => Invoke(() =>
        {
            _world.Journal.RemoveEntries(entry => entry.IsSystem);
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```


<a id="helper-ae6f7f3f0ae62883"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int fromX, int fromY, int toX, int toY`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1698`.

`public void Drag(int fromX, int fromY, int toX, int toY)`

**Risultato:** `void`.

**Chiamate:**

- [`WarpMouse`](IT-Runtime-Helpers-0#helper-0e0bf4a306794619)
- `mouse_event`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) =>
            RunWindowAction(new(DetachedRendererAction.Drag, fromX, fromY, toX, toY), () =>
        {
            WarpMouse(fromX, fromY);
            mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero);
            try { WarpMouse(toX, toY); }
            finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); }
        });
```


<a id="helper-a70cca2f6104a730"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id, int amount`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1514`.

`public int DragItem(int id, int amount)`

**Risultato:** `int`.

**Condizioni:**

- `item == null`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`
- `Math.Min`
- `GameActions.PickUp`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4280`.

`private int FindJournal(string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false)`

**Risultato:** `int`.

**Condizioni:**

- `start.HasValue && entry.Time < start.Value || end.HasValue && entry.Time > end.Value`
- `limit >= 0 && examined++ >= limit`
- `serial != -1 && entry.Serial != unchecked((uint)serial)`

**Chiamate:**

- [`SplitPatterns`](IT-Runtime-Helpers-7#helper-754697a929f033e8)
- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Clamp`
- [`Matches`](IT-Runtime-Helpers-9#helper-9052005eeac1af12)
- `CaptureJournalEntry`

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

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
                    if (systemOnly && !entry.IsSystem)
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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4597`.

`private Skill FindSkillUnsafe(string name)`

**Risultato:** `Skill`.

**Condizioni:**

- `_world.Player?.Skills == null`
- `int.TryParse(name, NumberStyles.Integer, CultureInfo.InvariantCulture, out int index)`

**Chiamate:**

- `int.TryParse`
- `(name ?? string.Empty).Replace("_", " ").Trim`
- `(name ?? string.Empty).Replace`
- `_world.Player.Skills.FirstOrDefault`
- `skill.Name.Equals`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3152`.

`public int GetLayer(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```


<a id="helper-a10a815b62b6f713"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:630`.

`public int GetRun(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```


<a id="helper-ad680e5140d33730"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:354`.

`public int GetScriptState(int index)`

**Risultato:** `int`.

**Chiamate:**

- `_manager.GetScriptState`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetScriptState(int index) => _manager.GetScriptState(index);
```


<a id="helper-ab39ba7d19f5ec47"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y, int map`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1131`.

`public string GetTileInfoText(int x, int y, int map)`

**Risultato:** `string`.

**Condizioni:**

- `_world.Map == null || map != _world.MapIndex`
- `tile is Land`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Map.GetTile`
- [`FormatTileInfo`](IT-Runtime-Helpers-2#helper-218ac297b5b5a7be)
- [`OpenInteractiveInfoGump`](IT-Runtime-Helpers-2#helper-263734bf178089ea)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return ReportUnavailableInfo($"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.");

            if (!AreInfoMapAssetsAvailable(map))
                return ReportUnavailableInfo($"UO.InfoTile: map data is unavailable for map {map}.");

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("C# Tile Information", result);
                    return result;
                }
            }
            return ReportUnavailableInfo($"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.");
        });
```


<a id="helper-a6274cedb9841759"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int objectId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2761`.

`public string GetTooltip(int objectId)`

**Risultato:** `string`.

**Condizioni:**

- `serial == 0`
- `!_world.OPL.TryGetNameAndData(serial, out string name, out string data)`
- `string.IsNullOrWhiteSpace(name)`
- `string.IsNullOrWhiteSpace(data)`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.OPL.TryGetNameAndData`
- `string.IsNullOrWhiteSpace`
- `ReadTooltip`
- `_world.OPL.Contains`
- `_cancellationToken.WaitHandle.WaitOne`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1908`.

`public void GlobalChatLeave()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `NetClient.Socket.Send_ChatLeaveChannelCommand`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatLeave() => Invoke(() => NetClient.Socket.Send_ChatLeaveChannelCommand());
```


<a id="helper-afe81d0015a0c741"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:279`.

`public int IsMovable(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMovable(int id) => Invoke(() =>

            _world.Items.Get(unchecked((uint)id)) is Item item

            && !item.IsDestroyed && !item.IsMulti

            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```


<a id="helper-a46e9004df627c9d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:925`.

`public int IsTargeting()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```


<a id="helper-a680f3457fe26ed6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Launch`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string fileName, string arguments, string workingDirectory, bool hidden`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2114`.

`public int Launch(string fileName, string arguments, string workingDirectory, bool hidden)`

**Risultato:** `int`.

**Condizioni:**

- `hidden && !Path.IsPathRooted(executable)`
- `File.Exists(candidate)`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `Path.IsPathRooted`
- `Path.Combine`
- `File.Exists`
- `Process.Start`
- [`Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:191`.

`public int MaxStamina`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MaxStamina => Invoke(() => CurrentPlayer?.StaminaMax ?? 0);
```


<a id="helper-a3ba5525b22895dd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:666`.

`public int Picking()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```


<a id="helper-abbca7b8e344f051"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int sound`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2079`.

`public void PlaySound(int sound)`

**Risultato:** `void`.

**Chiamate:**

- `RequireGameView("PlaySound").Audio.PlaySound`
- [`RequireGameView`](IT-Runtime-Helpers-3#helper-33453f381be53e7c)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PlaySound(int sound) => RunWindowAction(new(DetachedRendererAction.Sound, sound),
            () => RequireGameView("PlaySound").Audio.PlaySound(sound));
```


<a id="helper-afe83dff6caaf76f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:206`.

`public string ProfileName`

**Risultato:** `string`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string ProfileName => Invoke(() => ProfileManager.CurrentCharacterSerial == 0

            ? string.Empty

            : $"0x{ProfileManager.CurrentCharacterSerial:X8}");
```


<a id="helper-aa4f8d1550616c58"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int range`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4374`.

`private int ResolveFindRange(int range)`

**Risultato:** `int`.

**Chiamate:**

- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ResolveFindRange(int range) => range < 0 ? State.FindDistance : Math.Max(0, range);
```


<a id="helper-a0531e710e3c33a8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:212`.

`public string RuntimeProductName`

**Risultato:** `string`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductName => "ClassicUO / BadNewbie / C# Scripts IDE";
```


<a id="helper-a3639fbb024ad35f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4272`.

`public void SaveHotkeys()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SaveHotkeys() => Invoke(_world.Macros.Save);
```


<a id="helper-a57b7cbc80e78733"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4547`.

`private List<Gump> ServerGumpsUnsafe()`

**Risultato:** `List<Gump>`.

**Chiamate:**

- `_world.ServerGumps.Snapshot`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private List<Gump> ServerGumpsUnsafe() => _world.ServerGumps.Snapshot();
```


<a id="helper-a346bde8beea23df"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string message`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2212`.

`public void ServerPrint(string message)`

**Risultato:** `void`.

**Chiamate:**

- [`PrintClientMessage`](IT-Runtime-Helpers-9#helper-96ad213a51cad3f5)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, message);
```


<a id="helper-accff4580fc00941"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int value`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:236`.

`public void SetDropDelay(int value)`

**Risultato:** `void`.

**Chiamate:**

- `Math.Clamp`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```


<a id="helper-a52b827070bd7eea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepControlled`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int direction, bool running, int timeoutMs, bool queue, bool waitForAck`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3700`.

`public int StepControlled(int direction, bool running, int timeoutMs, bool queue, bool waitForAck)`

**Risultato:** `int`.

**Condizioni:**

- `result != STEP_QUEUE_OVERFLOW || timeout <= 0 || Environment.TickCount64 >= deadline`
- `result == STEP_QUEUE_OVERFLOW`
- `!waitForAck || result < 0 || result == STEP_QUEUE_TURN_ONLY`
- `walker == null`

**Chiamate:**

- `Math.Max`
- [`QueueStep`](IT-Runtime-Helpers-E#helper-e59b2390859af562)
- [`Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ReferenceEquals`
- `walker.GetDenyGeneration`
- `walker.GetConfirmGeneration`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int StepControlled(int direction, bool running, int timeoutMs, bool queue, bool waitForAck)
        {
            int timeout = Math.Max(0, timeoutMs);
            long deadline = Environment.TickCount64 + timeout;
            int result;
            QueuedStep queued;
            do
            {
                queued = QueueStep(direction, running, !queue, allowFrozenProbe: waitForAck);
                result = queued.Result;
                if (result != STEP_QUEUE_OVERFLOW || timeout <= 0 || Environment.TickCount64 >= deadline)
                    break;
                Wait(queued.FrozenProbePending ? 50 : 5);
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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int targetKey, int serial, int targetType, int type, int x, int y, int z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:895`.

`public void Target(int targetKey, int serial, int targetType, int type, int x, int y, int z)`

**Risultato:** `void`.

**Condizioni:**

- `entity != null`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`
- `NetClient.Socket.Send_TargetObject`
- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:888`.

`public void TargetToObject(int id)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.TargetManager.TargetServerObject`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```


<a id="helper-aafcb33b7ea9e8f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int gumpId, string identifier, int key, string state`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3380`.

`public int TrySetGumpValue(int gumpId, string identifier, int key, string state)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `TrySetGumpValueUnsafe`
- [`ResolveGumpUnsafe`](IT-Runtime-Helpers-6#helper-6be4382124394f57)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)

            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```


<a id="helper-a8c1df64624a4cf0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3128`.

`public void Unignore(int id)`

**Risultato:** `void`.

**Chiamate:**

- `State.IgnoredSerials.Remove`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Unignore(int id) => State.IgnoredSerials.Remove(id);
```


<a id="helper-a69013b2bfee3b54"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int maxWaitMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:959`.

`public int WaitForClientTargetResponse(int maxWaitMs)`

**Risultato:** `int`.

Codice interno di implementazione; non è uno script autonomo.

[`WaitForTargetState`](IT-Runtime-Helpers-A#helper-ca16b06230a336f5)

```csharp INTERNALIMPLEMENTATION
public int WaitForClientTargetResponse(int maxWaitMs) => WaitForTargetState(maxWaitMs, clientResponse: true);
```


<a id="helper-ace2f0e0c4f1f2b4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int maxWaitMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:926`.

`public int WaitUntilTargeting(int maxWaitMs)`

**Risultato:** `int`.

Codice interno di implementazione; non è uno script autonomo.

[`WaitForTargetState`](IT-Runtime-Helpers-A#helper-ca16b06230a336f5)

```csharp INTERNALIMPLEMENTATION
public int WaitUntilTargeting(int maxWaitMs) => WaitForTargetState(maxWaitMs, clientResponse: false);
```


<a id="helper-aaf35b54c1fdea1d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:706`.

`public int WaitingMenu()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ServerMenus.Snapshot`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => Invoke(() => _world.ServerMenus.Snapshot().Length != 0 ? 1 : 0);
```


<a id="helper-a0f7bf33e39ae75c"></a>
## `ClassicUO.Game.Managers.JournalManager.AddBadNewbieIgnoredUser`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:67`.

`internal void AddBadNewbieIgnoredUser(string name)`

**Risultato:** `void`.

**Condizioni:**

- `!string.IsNullOrWhiteSpace(name)`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `_badnewbieIgnoredUsers.Add`
- `name.Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void AddBadNewbieIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name) && _badnewbieIgnoredUsers.Add(name.Trim()))
                DisplayFiltersChanged?.Invoke(this, EventArgs.Empty);
        }
```


<a id="helper-ada81dc119967e82"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.CancelVendorPrices`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3929`.

`internal void CancelVendorPrices()`

**Risultato:** `void`.

**Chiamate:**

- `.CancelPending`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void CancelVendorPrices() => _vendorPricer?.CancelPending();
```


<a id="helper-ab38093cb8f57230"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.ElementAt`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `T[] values, int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3293`.

`private static T ElementAt<T>(T[] values, int index)`

**Risultato:** `T`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static T ElementAt<T>(T[] values, int index) where T : class =>

            index >= 0 && index < values.Length ? values[index] : null;
```


<a id="helper-a449d3ddd037db37"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.GetScriptPath`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3192`.

`internal string GetScriptPath(int index)`

**Risultato:** `string`.

**Chiamate:**

- [`ElementAt`](IT-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](IT-Runtime-Helpers-5#helper-5a80738326fc1656)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal string GetScriptPath(int index) => ElementAt(RunningScripts(), index)?.FilePath ?? string.Empty;
```


<a id="helper-afccc9448a0390f7"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.ReadScriptContent`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string filePath`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieCompiledScripts.cs:15`.

`private static string ReadScriptContent(string filePath)`

**Risultato:** `string`.

**Chiamate:**

- `IsCompiledScriptFilePath`
- `File.ReadAllText`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string ReadScriptContent(string filePath) => IsCompiledScriptFilePath(filePath)
        ? "// Compiled C# artifact. Source remains unavailable until explicit Decrypt or Decompile."
        : File.ReadAllText(filePath);
```


<a id="helper-ac455260eed42009"></a>
## `InjectionScript.Runtime.InjectionApiUO.AlwaysRun`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3988`.

`public int AlwaysRun()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.AlwaysRun`](IT-Runtime-Helpers-4#helper-47521b8be5519992) ([2](IT-Runtime-Helpers-A#helper-a4c9a7424f4cc4c4))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => bridge.AlwaysRun();
```


<a id="helper-aead358980b7fa11"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildTileData`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int group, int tileId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2520`.

`private InjectionValue BuildTileData(int group, int tileId)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- [`bridge.GetTileFlags`](IT-Runtime-Helpers-E#helper-ee188dc314ab1eb5)
- [`bridge.GetTileDataName`](IT-Runtime-Helpers-3#helper-3b3a2e4bb1083701)
- `values.AddRange`
- `bridge.GetTileDataProperties(group, tileId).Select`
- [`bridge.GetTileDataProperties`](IT-Runtime-Helpers-D#helper-dd27d1460f41acd4)
- `values.ToArray`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5161`.

`private InjectionValue CompactGetMobiles(InjectionValue[] values)`

**Risultato:** `InjectionValue`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CompactGetMobiles(InjectionValue[] values) =>
            ReadWorldQuery(() => ReadMobiles(values));
```


<a id="helper-ab22aefe4ec5e8b7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertSkillName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string skillName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6838`.

`private int? ConvertSkillName(string skillName)`

**Risultato:** `int?`.

**Condizioni:**

- `skillNameToSkillId.TryGetValue(skillName, out var skillId)`

**Chiamate:**

- `skillNameToSkillId.TryGetValue`

Codice interno di implementazione; non è uno script autonomo.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `index`, `fallback`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1216`.

`int Arg(int index, int fallback = 0)`

**Risultato:** `int`.

**Risultato:** `fallback`; `serial`; `NumberConversions.ToInt(arguments[index])`.

**Chiamate:** `TryGetObject`, [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Condizioni:** `index >= arguments.Length`; `arguments[index].Kind == InjectionValueKind.String && TryGetObject(arguments[index], out int serial)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(arguments[index], out int serial)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[index])`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1368`.

**Risultato:** `new InjectionValue(bridge.Backpack)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): [`bridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<a id="helper-abdb35ebecf059ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1586`.

**Risultato:** `new InjectionValue(bridge.CharacterTitle)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](IT-Runtime-Helpers-A#helper-a99463f681371ae4): [`bridge.CharacterTitle`](IT-Runtime-Helpers-A#helper-a99463f681371ae4).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<a id="helper-a7ddadfc918f28b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1388`.

**Risultato:** `new InjectionValue(bridge.CurrentProfilePath)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e): [`bridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<a id="helper-aa5e997230af991e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1383`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](IT-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<a id="helper-ab2cb9723154b58e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1696`.

**Risultato:** `new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](IT-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<a id="helper-a1d9f645af88ef54"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1896`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**

- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextReplace(Text(0)); return InjectionValue.Unit;
```

<a id="helper-ad0df7733ac8908e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1471`.

**Risultato:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray())`.

**Condizioni:** `selection.Kind == InjectionValueKind.String`; `selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal`; `container < 0 || container == 0 && !ground && !explicitZero`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](IT-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](IT-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): [`bridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c).

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2111`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getglobal":
    return new InjectionValue(globals.GetGlobal(Text(0) + "\u001F" + Text(1)));
```

<a id="helper-af1b3c5f8d25a804"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1951`.

`new []`

**Risultato:** `[]`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](IT-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](IT-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](IT-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](IT-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(id)`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1964`.

**Risultato:** `new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](IT-Runtime-Helpers-B#helper-b43c0e81f545fcfc): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<a id="helper-a5a455f20bc891e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1967`.

**Risultato:** `new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](IT-Runtime-Helpers-D#helper-db7518b811eda830): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<a id="helper-ab4f4e8aec086a7e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1596`.

**Risultato:** `new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`](IT-Runtime-Helpers-9#helper-91a6521675ace3d8): `bridge.GetPauseScriptOnDisconnectStatus()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

<a id="helper-ab74fdfd527bab1a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1935`.

**Risultato:** `BuildTileData(1, Arg(0))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](IT-Runtime-Helpers-A#helper-aead358980b7fa11): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<a id="helper-a65e60c1ddd251d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1943`.

**Risultato:** `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](IT-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<a id="helper-a9168436bca9384f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1593`.

**Risultato:** `new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](IT-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<a id="helper-a422fc033dd56d44"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1595`.

**Risultato:** `new InjectionValue(bridge.GetTradeOpponentName(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](IT-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<a id="helper-a1c6fff6233af7f7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1640`.

**Risultato:** `new InjectionValue(bridge.GetX(Arg(0, bridge.Self)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a id="helper-ab8887dbb9e34da5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2003`.

**Risultato:** `StringArray(bridge.GlobalChatChannels())`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](IT-Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<a id="helper-a7652629a4d66010"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2035`.

**Risultato:** `new InjectionValue(httpBody)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HttpRequest`](IT-Runtime-Helpers-0#helper-0ff8fdf48bbec27a): `bridge.HttpRequest("POST", Text(0), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1515`.

**Risultato:** `new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0)`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](IT-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](IT-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1437`.

**Risultato:** `new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsDead`](IT-Runtime-Helpers-C#helper-cb32827cbd39bb26): `bridge.IsDead(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](IT-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "isdead": return new InjectionValue(arguments.Length > 0 ? bridge.IsDead(Arg(0)) : bridge.Dead());
```

<a id="helper-a658a6365e8b74ee"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1544`.

`new []`

**Risultato:** `[]`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](IT-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(6)`.

Codice interno di implementazione; non è uno script autonomo.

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

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1567`.

**Risultato:** `new InjectionValue(bridge.GetHP(bridge.Self))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](IT-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<a id="helper-a7a56a0cf5b45d41"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2131`.

**Risultato:** `new InjectionValue(selectedJournalEntry?.MessageType ?? 0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<a id="helper-a21f1e736cd3677b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2126`.

**Risultato:** `new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](IT-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

<a id="helper-a6a1e8c278b5c4b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1577`.

**Risultato:** `new InjectionValue(bridge.PoisonResistance)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](IT-Runtime-Helpers-C#helper-c53f0f7e6b12691c): [`bridge.PoisonResistance`](IT-Runtime-Helpers-C#helper-c53f0f7e6b12691c).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "poisonresist": return new InjectionValue(bridge.PoisonResistance);
```

<a id="helper-af6cc269e52fb6a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1634`.

**Risultato:** `new InjectionValue(bridge.ShardName)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](IT-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): [`bridge.ShardName`](IT-Runtime-Helpers-5#helper-5684d2f5dc1b72c2).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<a id="helper-a6d8fc3e1551d9d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1632`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](IT-Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<a id="helper-ac9022e71a13c767"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1369`.

**Risultato:** `new InjectionValue(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "self": return new InjectionValue(bridge.Self);
```

<a id="helper-ab5aff54196d1699"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1662`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetStatLockState`](IT-Runtime-Helpers-0#helper-0ef80484f0dfc9e0): `bridge.SetStatLockState(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setstatlockstate":

                case "setstatstate": bridge.SetStatLockState(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-a0626f26deffd451"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1424`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](IT-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](IT-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<a id="helper-a943393601a7ed0b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1584`.

**Risultato:** `new InjectionValue(bridge.Sex)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](IT-Runtime-Helpers-1#helper-1d76d6b205b0b213): [`bridge.Sex`](IT-Runtime-Helpers-1#helper-1d76d6b205b0b213).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "sex": return new InjectionValue(bridge.Sex);
```

<a id="helper-a6bbf283af267e7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1659`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](IT-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<a id="helper-a5d9c9fbd6ef904b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1727`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToObject`](IT-Runtime-Helpers-A#helper-a85a2a8befb4e862): `bridge.TargetToObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-a3af1f402d37b20e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1704`.

**Risultato:** `new InjectionValue(bridge.Equip(Arg(0), Arg(1)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](IT-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "wearitem": return new InjectionValue(bridge.Equip(Arg(0), Arg(1)));
```

<a id="helper-aed77d8ac966e6e8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3163`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a id="helper-a6261e0cd4f823c2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3042`.

**Risultato:** `new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")))`; `InjectionValue.False`.

**Condizioni:** `arguments.Length > 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](IT-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a id="helper-a6a019538844062c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3049`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](IT-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(2)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a id="helper-a8f7074a0b563cc9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3188`.

**Condizioni:** `!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`; `bridge != null`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](IT-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3877`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter)`

**Risultato:** `int`.

**Chiamate:**

- [`FindMobile`](IT-Runtime-Helpers-3#helper-37310f1df27789e1) ([2](IT-Runtime-Helpers-5#helper-54ae6763c6d5807d) · [3](IT-Runtime-Helpers-8#helper-82c664293d06153a) · [4](IT-Runtime-Helpers-A#helper-ab6c551967ac809e) · [5](IT-Runtime-Helpers-C#helper-c40cf04bc1df54c0) · [6](IT-Runtime-Helpers-D#helper-d9141fe30e2b7e6a))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```


<a id="helper-ae7ded435b32a801"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListPosValue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3510`.

`public InjectionValue GListPosValue(int index)`

**Risultato:** `InjectionValue`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```


<a id="helper-a117d7a67f05eab0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetColor`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3834`.

`public string GetColor()`

**Risultato:** `string`.

**Chiamate:**

- [`GetColor`](IT-Runtime-Helpers-4#helper-49b7f200a40f5edb) ([2](IT-Runtime-Helpers-A#helper-a117d7a67f05eab0))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```


<a id="helper-a277787ed3cf56a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3787`.

`public int GetDistance(string id)`

**Risultato:** `int`.

**Chiamate:**

- [`GetDistance`](IT-Runtime-Helpers-0#helper-04a2b27154ce40ba) ([2](IT-Runtime-Helpers-2#helper-2a64e54479f50ccb) · [3](IT-Runtime-Helpers-4#helper-46bac35298d35e8b) · [4](IT-Runtime-Helpers-8#helper-8ed60f2ac11541bb) · [5](IT-Runtime-Helpers-A#helper-a277787ed3cf56a0))
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(string id) => GetDistance(GetObject(id));
```


<a id="helper-a606847703f4d62d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGumpCount`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3451`.

`public int GetGumpCount()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetGumpCount`](IT-Runtime-Helpers-6#helper-64621b9650b3e924)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```


<a id="helper-aacb1df14a10e80c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue x, InjectionValue y, InjectionValue map`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6443`.

`public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetLandscapeTile`](IT-Runtime-Helpers-C#helper-cf7e778e683274b1)
- `Array.Empty<int>`
- [`BuildWorldTileRecord`](IT-Runtime-Helpers-3#helper-326cd9f5f9963fb3)
- `Array.Empty<InjectionValue>`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6529`.

`public InjectionValue GetUserStatics()`

**Risultato:** `InjectionValue`.

**Chiamate:**

- `state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray`
- `state.UserStatics.OrderBy(pair => pair.Key)

                .Select`
- `state.UserStatics.OrderBy`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```


<a id="helper-a8c34f17abe1edec"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6147`.

`public InjectionValue GetWeaponAbilities()`

**Risultato:** `InjectionValue`.

**Chiamate:**

- `(bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray`
- `(bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select`
- [`bridge.GetWeaponAbilities`](IT-Runtime-Helpers-F#helper-f5a53279216a0ff4)
- `Array.Empty<int>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```


<a id="helper-a959b48bda6cece1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetYellowBar`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3997`.

`public int GetYellowBar(InjectionValue id)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetYellowBar`](IT-Runtime-Helpers-4#helper-4df1b57a54e32332)
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```


<a id="helper-a02791b3a003926a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hex2Int`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4002`.

`public int Hex2Int(InjectionValue value)`

**Risultato:** `int`.

**Chiamate:**

- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```


<a id="helper-ad9dcd551330f98d"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue gump`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3419`.

`public string InfoGump(InjectionValue gump)`

**Risultato:** `string`.

**Chiamate:**

- `gump.String.Trim`
- `selector.Equals`
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `bridge.GetGumpInspectorText`
- [`bridge.ShowGumpInspector`](IT-Runtime-Helpers-B#helper-b1c7dda230ac9f72)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4011`.

`public int LastTargetX()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```


<a id="helper-a1e741a1e7ef9294"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4543`.

`public int LastTile(InjectionValue index)`

**Risultato:** `int`.

**Condizioni:**

- `i < 0 || i > 3`

**Chiamate:**

- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`NormalizeLastTile`](IT-Runtime-Helpers-9#helper-9d362ea67928a55f)
- `.LastTile`

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3985`.

`public int Poisoned()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.Poisoned`](IT-Runtime-Helpers-0#helper-09f03662cd669bce)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Poisoned() => bridge.Poisoned(bridge.Self);
```


<a id="helper-a21a08da92d099ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int key, int count, int delay`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5527`.

`public void Press(int key, int count, int delay)`

**Risultato:** `void`.

**Chiamate:**

- [`KeyPress`](IT-Runtime-Helpers-4#helper-40017d6d528c3ba6) ([2](IT-Runtime-Helpers-B#helper-bf13ca12b8aed727) · [3](IT-Runtime-Helpers-E#helper-e08ad21e0d20a63d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```


<a id="helper-a767e5ec40eb6013"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int max`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6192`.

`public int Random(int max)`

**Risultato:** `int`.

**Chiamate:**

- `random.Next`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Random(int max)

        {

            lock (randomSync) return random.Next(max);

        }
```


<a id="helper-a0aed13176f44d44"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4120`.

`private InjectionValue ReadGoldValue()`

**Risultato:** `InjectionValue`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue reply`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6592`.

`public void SendShopReply(InjectionValue reply)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.SendShopReply`](IT-Runtime-Helpers-F#helper-f2ddd7d7cdb30875)
- `reply.ToString`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```


<a id="helper-ae035b8db8f18f06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name, string valueStr`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3769`.

`public void Set(string name, string valueStr)`

**Risultato:** `void`.

**Chiamate:**

- [`NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`Set`](IT-Runtime-Helpers-4#helper-4024f7cce074d2cc) ([2](IT-Runtime-Helpers-A#helper-ae035b8db8f18f06))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```


<a id="helper-a3c6ad4e4efe6b33"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEasyUO`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue number, InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4007`.

`public void SetEasyUO(InjectionValue number, InjectionValue value)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.SetEasyUO`](IT-Runtime-Helpers-5#helper-52a91cc86def7a37)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `value.ToString`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```


<a id="helper-ac989b0985111711"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3465`.

`public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.SetGumpValue`](IT-Runtime-Helpers-E#helper-e73dfb2513a1160a)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `identifier.ToString`
- `stateValue.ToString`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```


<a id="helper-ae980b23d1c98929"></a>
## `InjectionScript.Runtime.InjectionApiUO.Time`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6185`.

`public int Time()`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Time()

        {

            var now = timeSource.Now;

            return now.Hour * 10000 + now.Minute * 100 + now.Second;

        }
```


<a id="helper-a38dd701b305e764"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue windowIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3516`.

`public string TradeName(InjectionValue windowIndex)`

**Risultato:** `string`.

**Chiamate:**

- [`bridge.TradeName`](IT-Runtime-Helpers-3#helper-30d163f0a3f82410)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```


<a id="helper-a8d69e725c1f48c7"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string field, out InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2906`.

`private static bool TryDeserializeRecordedValue(string field, out InjectionValue value)`

**Risultato:** `bool`.

**Condizioni:**

- `field == null || field.Length < 2 || field[1] != ':'`
- `!int.TryParse(payload, NumberStyles.Integer, CultureInfo.InvariantCulture, out int integer)`
- `!double.TryParse(payload, NumberStyles.Float, CultureInfo.InvariantCulture, out double number)`
- `decoded.Length == 0`

**Chiamate:**

- `field.Substring`
- `int.TryParse`
- `double.TryParse`
- [`DecodeRecordingText`](IT-Runtime-Helpers-F#helper-fe62b19e041044cb)
- `Array.Empty<InjectionValue>`
- `decoded.Split`
- [`TryDeserializeRecordedValue`](IT-Runtime-Helpers-A#helper-a8d69e725c1f48c7)

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5968`.

`public int Unequip(string layer)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.Unequip`](IT-Runtime-Helpers-F#helper-f94cf662ee168973)
- [`ConvertLayer`](IT-Runtime-Helpers-6#helper-690790caec713dac) ([2](IT-Runtime-Helpers-F#helper-f2f5e82fcd56a770))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```


<a id="helper-a3843a800423009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitForMoveConfirmation`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `id`, `originalQuantity`, `expectedMoved`, `targetContainer`, `hasCoordinates`, `x`, `y`, `z`, `timeoutMs`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4746`.

`private bool WaitForMoveConfirmation(int id, int originalQuantity, int expectedMoved,

            int targetContainer, bool hasCoordinates, int x, int y, int z, int timeoutMs)`

**Risultato:** `bool`.

**Risultato:** `true`; `false`.

**Chiamate:** `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, [`bridge.GetQuantity`](IT-Runtime-Helpers-0#helper-0d54b184a9e6f7a0), [`bridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6), [`bridge.ContainerOf`](IT-Runtime-Helpers-6#helper-63d13feedcdef39f), [`bridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217), [`bridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac), [`bridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2).

**Condizioni:** `known && !fullStack && currentQuantity <= Math.Max(0, originalQuantity - expectedMoved)`; `known && fullStack`; `containerMatches`; `!hasCoordinates || targetContainer != 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](IT-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](IT-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.

Codice interno di implementazione; non è uno script autonomo.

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

Attende il testo nel diario normale o di sistema. `startTime` indica da dove cercare. Il tempo limite si basa sul tempo trascorso. Gli aggiornamenti del diario risvegliano il client. Il controllo alternativo attende al massimo 25 ms e rispetta il tempo rimanente.

**Parametri**

`arguments` (`startTime`, `str`, `maxWaitTimeMS`), `systemOnly` (`bool`)

**Risultato**

Indicatore di corrispondenza. La riga trovata viene selezionata. Alla scadenza restituisce 0.

**Origine**

`Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2628`

**Chiamate**

- `GetJournalStartAge`
- `ObserveJournalChanges`
- `bridge.InJournalBetweenTimes / bridge.InJournalSystemBetweenTimes`
- `SelectJournalSearchResult`
- `WaitForJournalChanges / bridge.Wait`

Implementazione interna

```csharp INTERNALIMPLEMENTATION
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
{
    string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
    int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
    int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
    DateTime startedAt = timeSource.Now;
    TimeSpan waitStarted = timeSource.SinceStart;
    var journalWait = timeSource is RealTimeSource ? bridge as IApiJournalWait : null;

    do
    {
        var changed = journalWait?.ObserveJournalChanges();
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
        double remaining = timeout - (timeSource.SinceStart - waitStarted).TotalMilliseconds;
        if (timeout != 0 && remaining <= 0)
        {
            return InjectionValue.False;
        }
        int wait = timeout == 0 ? -1 : (int)Math.Min(int.MaxValue, Math.Ceiling(remaining));
        if (changed != null)
            journalWait.WaitForJournalChanges(changed, wait);
        else
            bridge.Wait(wait < 0 ? 25 : Math.Min(25, wait));
    }
    while (true);
}
```

<a id="helper-a9bda87af54bd258"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitTargetTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4421`.

`public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.WaitTargetTile`](IT-Runtime-Helpers-0#helper-0272bb374f8ce9dc)
- [`ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4) ([2](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)

        {

            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));

            ticksTarget = Timer();

        }
```


<a id="helper-a2530ebebb1f3490"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5675`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)`

**Risultato:** `void`.

**Condizioni:**

- `lineTime < 0 || lineTime < startTime`
- `matchId >= 0`
- `timeSource.Now >= deadline`

**Chiamate:**

- `Math.Max`
- `timeSource.Now.AddMilliseconds`
- [`SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4)
- [`TriggerWaitAction`](IT-Runtime-Helpers-4#helper-4b34b4cd7f79f627)
- [`bridge.JournalEntryCount`](IT-Runtime-Helpers-6#helper-6a5f444900d40366)
- [`ReadJournalSnapshot`](IT-Runtime-Helpers-F#helper-f57873b3e2886c31)
- [`JournalEntryTime`](IT-Runtime-Helpers-6#helper-6f9bab2b0df7c587) ([2](IT-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5))
- [`FindJournalPatternId`](IT-Runtime-Helpers-F#helper-f79bf12bbaa43b6e)
- [`bridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Codice interno di implementazione; non è uno script autonomo.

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

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1138`.

`serial`

**Risultato:** `serial`.

**Risultato:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Chiamate:** [`bridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6), `IsDeadState`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](IT-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

<a id="helper-ab10d4cba05146e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDex]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Risultato:** `bridge.Dexterity`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549): [`bridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-ab80724025fec0e7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1126`.

**Risultato:** `bridge.Luck`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](IT-Runtime-Helpers-E#helper-e85e223d751ec801): [`bridge.Luck`](IT-Runtime-Helpers-E#helper-e85e223d751ec801).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

<a id="helper-a64048af6a052cfa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4873`.

`values`

**Risultato:** `values`.

**Risultato:** `CompactGetWorldItems(values)`.

**Chiamate:** [`CompactGetWorldItems`](IT-Runtime-Helpers-7#helper-7b246506ce8aa342).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetWorldItems`](IT-Runtime-Helpers-7#helper-7b246506ce8aa342): `CompactGetWorldItems(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => CompactGetWorldItems(values)
```

<a id="helper-aecfe80af7fdacd9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [Grab]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:540`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactGrab(values))`.

**Chiamate:** [`CompactGrab`](IT-Runtime-Helpers-9#helper-9a437a5b5760ecd5).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](IT-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a id="helper-a91c321795602930"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.GetLocked(serial)`.

**Chiamate:** [`bridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-ae0a936722d56b88"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Paralyzed]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.GetLocked(serial)`.

**Chiamate:** [`bridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](IT-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-a062bbe7c25d344e"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-a38e6e48f17ea8cb"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-aa28816391286f39"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-a777730657afb62d"></a>
## `ClassicUO.Game.Managers.NativeMountController.Clear`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:18`.

`internal void Clear()`

**Risultato:** `void`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:114`.

`public Dictionary<string, string> Snapshot()`

**Risultato:** `Dictionary<string, string>`.

**Condizioni:**

- `filePath == null`

**Chiamate:**

- [`WithLock`](IT-Runtime-Helpers-B#helper-b9c7e63ea67407ee)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public Dictionary<string, string> Snapshot()

        {

            if (filePath == null) { lock (memoryLock) return new Dictionary<string, string>(memory, StringComparer.Ordinal); }

            return WithLock(Read);

        }
```

<a id="helper-ca16b06230a336f5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForTargetState`

Attende il cursore di selezione del bersaglio o una risposta alla selezione. Restituisce `1` quando la condizione scelta è soddisfatta oppure `0` alla scadenza.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:961`.

```csharp INTERNALIMPLEMENTATION
private int WaitForTargetState(int maxWaitMs, bool clientResponse)
        {
            bool IsReady() => clientResponse ? _clientTargetResponsePresent : IsTargeting() != 0;
            if (maxWaitMs <= 0)
                return IsReady() ? 1 : 0;

            long started = Stopwatch.GetTimestamp();
            while (true)
            {
                Task changed = clientResponse ? _targetResponseReady.Observe() : _world.TargetManager.ObserveTargetReady();
                if (IsReady())
                    return 1;

                double remaining = maxWaitMs - Stopwatch.GetElapsedTime(started).TotalMilliseconds;
                if (remaining <= 0)
                    return 0;

                changed.Wait((int)Math.Ceiling(remaining), _cancellationToken);
            }
        }
```
