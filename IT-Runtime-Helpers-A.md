[Українська](Runtime-Helpers-A) · [Русский](RU-Runtime-Helpers-A) · [English](EN-Runtime-Helpers-A) · [Deutsch](DE-Runtime-Helpers-A) · [Français](FR-Runtime-Helpers-A) · [Italiano](IT-Runtime-Helpers-A) · [Español](ES-Runtime-Helpers-A) · [繁體中文](ZH-TW-Runtime-Helpers-A) · [日本語](JA-Runtime-Helpers-A) · [한국어](KO-Runtime-Helpers-A)

# Funzioni ausiliarie A

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-ab1077c24570fa16"></a>
## `ClassicUO.CSharp.CSharpCallbacks.TryInvoke`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:408`.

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

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:62`.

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
            else value = Invoke(name, arguments);
```

<a id="helper-a32c929c0739fc21"></a>
## `ClassicUO.CSharp.CSharpScriptGlobals.ToNative`

Analizza o risolve l’argomento secondo le regole mostrate nel codice.

**Parametri:** `value`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptGlobals.cs:214`.

`internal static InjectionValue ToNative(object? value)`

**Risultato:** `InjectionValue`.

**Chiamate:** `letter.ToString`, `ToNative`, `Convert.ChangeType`, `Enum.GetUnderlyingType`, `enumeration.GetType`, `date.ToOADate`, `nativeObject.Unwrap`, `values.Cast<object?>().Select`.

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

**Parametri:** `world`, `serial`, `amount`, `bag`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:994`.

`public static void GrabItem(World world, uint serial, ushort amount, uint bag = 0)`

**Risultato:** `void`.

**Chiamate:** `world.Player.FindItemByLayer`, `world.Items.Contains`, `Print`, `PickUp`, `DropItem`.

**Condizioni:** `backpack == null`; `bag == 0`; `!world.Items.Contains(bag)`.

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

**Parametri:** `world`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:111`.

`public static void OpenJournal(World world)`

**Risultato:** `void`.

**Chiamate:** `UIManager.Add`, `UIManager.GetGump<JournalGump>`, `journalGump.SetInScreen`, `journalGump.BringOnTop`.

**Condizioni:** `ProfileManager.CurrentProfile.UseAlternateJournal`; `journalGump == null`; `journalGump.IsMinimized`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `world`, `serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:333`.

`public static void SingleClick(World world, uint serial)`

**Risultato:** `void`.

**Chiamate:** `world.BackNewbieHoverNames.NotifyRequest`, `Socket.Send_ClickRequest`, `world.Get`.

**Condizioni:** `entity != null`.

**Chiamate:**
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `world.Get(serial)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:590`.

`public int AlwaysRun()`

**Risultato:** `int`.

**Risultato:** `Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

<a id="helper-a99463f681371ae4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:177`.

`public string CharacterTitle`

**Risultato:** `string`.

**Risultato:** `Invoke(() => CurrentPlayer?.Title ?? string.Empty)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.Title ?? string.Empty)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.Title ?? string.Empty)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string CharacterTitle => Invoke(() => CurrentPlayer?.Title ?? string.Empty);
```

<a id="helper-a14fab4d3fe06135"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ControlTypeName`

Restituisce il valore dell’espressione seguente.

**Parametri:** `control`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4198`.

`private static string ControlTypeName(Control control)`

**Risultato:** `string`.

**Risultato:** `control is SessionGumpControl logical ? logical.TypeName : control.GetType().Name`.

**Chiamate:** `control.GetType`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string ControlTypeName(Control control) => control is SessionGumpControl logical ? logical.TypeName : control.GetType().Name;
```

<a id="helper-a39e54070f27000e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteSystemJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2150`.

`public void DeleteSystemJournal()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { for (int i = JournalManager.Entries.Count - 1; i >= 0; --i) { if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase)) { JournalManager.Entries.RemoveAt(i); } } _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count); _journalMatchCount = 0; _lastJournalMatch = null; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { for (int i = JournalManager.Entries.Count - 1; i >= 0; --i) { if (string.Equals(JournalManager.Entries[i].Name, "System", StringComparison.OrdinalIgnoreCase)) { JournalManager.Entries.RemoveAt(i); } } _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count); _journalMatchCount = 0; _lastJournalMatch = null; })`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `fromX`, `fromY`, `toX`, `toY`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1548`.

`public void Drag(int fromX, int fromY, int toX, int toY)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { WarpMouse(fromX, fromY); mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero); try { WarpMouse(toX, toY); } finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); } })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { WarpMouse(fromX, fromY); mouse_event(0x0002, 0, 0, 0, UIntPtr.Zero); try { WarpMouse(toX, toY); } finally { mouse_event(0x0004, 0, 0, 0, UIntPtr.Zero); } })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](IT-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(fromX, fromY)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WarpMouse`](IT-Runtime-Helpers-0#helper-0e0bf4a306794619): `WarpMouse(toX, toY)`.

Codice interno di implementazione; non è uno script autonomo.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`, `amount`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1370`.

`public int DragItem(int id, int amount)`

**Risultato:** `int`.

**Risultato:** `picked ? 1 : 0`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Item item = _world.Items.Get((uint)id); if (item == null) return false; ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount); return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Item item = _world.Items.Get((uint)id); if (item == null) return false; ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount); return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount); })`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int DragItem(int id, int amount)

        {

            bool picked = Invoke(() =>

            {

                Item item = _world.Items.Get((uint)id);

                if (item == null) return false;

                ushort moveAmount = amount <= 0 ? item.Amount : (ushort)Math.Min(item.Amount, amount);

                return GameActions.PickUp(_world, item.Serial, 0, 0, moveAmount);

            });

            _draggedItem = picked ? id : 0;

            return picked ? 1 : 0;

        }
```

<a id="helper-abbe6621ced40f26"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3918`.

`private int FindJournal(string pattern, DateTime? start, DateTime? end, int limit, bool systemOnly, bool ignoreCase, int serial = -1, int color = -1, bool newestOnly = false)`

**Risultato:** `int`.

**Condizioni:**

- `start.HasValue && entry.Time < start.Value || end.HasValue && entry.Time > end.Value`
- `limit >= 0 && examined++ >= limit`
- `systemOnly && !string.Equals(entry.Name, "System", StringComparison.OrdinalIgnoreCase)`
- `serial != -1 && entry.Serial != unchecked((uint)serial)`

**Chiamate:**

- `SplitPatterns`
- `Invoke`
- `Math.Clamp`
- `string.Equals`
- `Matches`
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
// …
                    if (start.HasValue && entry.Time < start.Value || end.HasValue && entry.Time > end.Value)
// …
                    if (limit >= 0 && examined++ >= limit)
// …
                    if (systemOnly && !string.Equals(entry.Name, "System", StringComparison.OrdinalIgnoreCase))
// …
                    if (serial != -1 && entry.Serial != unchecked((uint)serial))
// …
                    if (color >= 0 && color != 0xFFFF && entry.Hue != (ushort)color)
// …
                    if (Matches(entry.Text, patterns, ignoreCase))
// …
                        if (firstMatch == 0)
// …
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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `name`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4221`.

`private Skill FindSkillUnsafe(string name)`

**Risultato:** `Skill`.

**Risultato:** `null`; `index >= 0 && index < _world.Player.Skills.Length ? _world.Player.Skills[index] : null`; `_world.Player.Skills.FirstOrDefault(skill => skill != null && skill.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase))`.

**Chiamate:** `int.TryParse`, `(name ?? string.Empty).Replace("_", " ").Trim`, `(name ?? string.Empty).Replace`, `_world.Player.Skills.FirstOrDefault`.

**Condizioni:** `_world.Player?.Skills == null`; `int.TryParse(name, NumberStyles.Integer, CultureInfo.InvariantCulture, out int index)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2934`.

`public int GetLayer(int id)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

<a id="helper-a10a815b62b6f713"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:603`.

`public int GetRun(int id)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get(unchecked((uint)id))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetRun(int id) => Invoke(() => _world.Get(unchecked((uint)id)) is Mobile m && (m.Direction & Direction.Running) != 0 ? 1 : 0);
```

<a id="helper-ad680e5140d33730"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptState`

Restituisce il valore dell’espressione seguente.

**Parametri:** `index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:321`.

`public int GetScriptState(int index)`

**Risultato:** `int`.

**Risultato:** `_manager.GetScriptState(index)`.

**Chiamate:** `_manager.GetScriptState`.

**Chiamate:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptState`](IT-Runtime-Helpers-4#helper-43cc0afe706581d3): `_manager.GetScriptState(index)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetScriptState(int index) => _manager.GetScriptState(index);
```

<a id="helper-ab39ba7d19f5ec47"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileInfoText`

Restituisce il valore dell’espressione seguente.

**Parametri:** `x`, `y`, `map`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1042`.

`public string GetTileInfoText(int x, int y, int map)`

**Risultato:** `string`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}."; for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land) { string result = FormatTileInfo(tile, map); OpenInteractiveInfoGump("C# Tile Information", result); return result; } } return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}."; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Map == null || map != _world.MapIndex) return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}."; for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext) { if (tile is Land) { string result = FormatTileInfo(tile, map); OpenInteractiveInfoGump("C# Tile Information", result); return result; } } return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}."; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FormatTileInfo`](IT-Runtime-Helpers-2#helper-218ac297b5b5a7be): `FormatTileInfo(tile, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenInteractiveInfoGump`](IT-Runtime-Helpers-2#helper-263734bf178089ea): `OpenInteractiveInfoGump("C# Tile Information", result)`.

Codice interno di implementazione; non è uno script autonomo.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `objectId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2586`.

`public string GetTooltip(int objectId)`

**Risultato:** `string`.

**Risultato:** `string.Empty`; `tooltip`.

**Chiamate:** `ReadTooltip`, `Invoke`, `_cancellationToken.WaitHandle.WaitOne`.

**Condizioni:** `serial == 0`; `tooltip != null`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data)) return null; if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty; if (string.IsNullOrWhiteSpace(data)) return name; return name + Environment.NewLine + data; })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip::ReadTooltip`](IT-Runtime-Helpers-F#helper-f260834213ea44e9): `ReadTooltip()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.OPL.Contains(serial))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.OPL.Contains(serial))`. Candidati di overload: l’origine non conferma il candidato selezionato.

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

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1730`.

`public void GlobalChatLeave()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => NetClient.Socket.Send_ChatLeaveChannelCommand())`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => NetClient.Socket.Send_ChatLeaveChannelCommand())`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void GlobalChatLeave() => Invoke(() => NetClient.Socket.Send_ChatLeaveChannelCommand());
```

<a id="helper-afe81d0015a0c741"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:246`.

`public int IsMovable(int id)`

**Risultato:** `int`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get(unchecked((uint)id)) is Item item && !item.IsDestroyed && !item.IsMulti && (!item.OnGround || !item.IsLocked) ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get(unchecked((uint)id)) is Item item && !item.IsDestroyed && !item.IsMulti && (!item.OnGround || !item.IsLocked) ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsMovable(int id) => Invoke(() =>

            _world.Items.Get(unchecked((uint)id)) is Item item

            && !item.IsDestroyed && !item.IsMulti

            && (!item.OnGround || !item.IsLocked) ? 1 : 0);
```

<a id="helper-a46e9004df627c9d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:890`.

`public int IsTargeting()`

**Risultato:** `int`.

**Risultato:** `Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

<a id="helper-a680f3457fe26ed6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Launch`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `fileName`, `arguments`, `workingDirectory`, `hidden`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1914`.

`public int Launch(string fileName, string arguments, string workingDirectory, bool hidden)`

**Risultato:** `int`.

**Risultato:** `process != null ? 1 : 0`; `0`.

**Chiamate:** `string.IsNullOrWhiteSpace`, `Path.IsPathRooted`, `Path.Combine`, `File.Exists`, `Process.Start`, `Error`.

**Condizioni:** `hidden && !Path.IsPathRooted(executable)`; `File.Exists(candidate)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Error`](IT-Runtime-Helpers-7#helper-7643275ba2824145): `Error($"UO.Launch: {exception.Message}")`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:164`.

`public int MaxStamina`

**Risultato:** `int`.

**Risultato:** `Invoke(() => CurrentPlayer?.StaminaMax ?? 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => CurrentPlayer?.StaminaMax ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => CurrentPlayer?.StaminaMax ?? 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int MaxStamina => Invoke(() => CurrentPlayer?.StaminaMax ?? 0);
```

<a id="helper-a3ba5525b22895dd"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:639`.

`public int Picking()`

**Risultato:** `int`.

**Risultato:** `Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

<a id="helper-abbca7b8e344f051"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PlaySound`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `sound`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1880`.

`public void PlaySound(int sound)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => RequireGameView("PlaySound").Audio.PlaySound(sound))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => RequireGameView("PlaySound").Audio.PlaySound(sound))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](IT-Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("PlaySound")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void PlaySound(int sound) => Invoke(() => RequireGameView("PlaySound").Audio.PlaySound(sound));
```

<a id="helper-afe83dff6caaf76f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:179`.

`public string ProfileName`

**Risultato:** `string`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ProfileManager.CurrentCharacterSerial == 0 ? string.Empty : $"0x{ProfileManager.CurrentCharacterSerial:X8}")`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ProfileManager.CurrentCharacterSerial == 0 ? string.Empty : $"0x{ProfileManager.CurrentCharacterSerial:X8}")`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string ProfileName => Invoke(() => ProfileManager.CurrentCharacterSerial == 0

            ? string.Empty

            : $"0x{ProfileManager.CurrentCharacterSerial:X8}");
```

<a id="helper-aa4f8d1550616c58"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveFindRange`

Analizza o risolve l’argomento secondo le regole mostrate nel codice.

**Parametri:** `range`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4007`.

`private int ResolveFindRange(int range)`

**Risultato:** `int`.

**Risultato:** `range < 0 ? State.FindDistance : Math.Max(0, range)`.

**Chiamate:** `Math.Max`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ResolveFindRange(int range) => range < 0 ? State.FindDistance : Math.Max(0, range);
```

<a id="helper-a0531e710e3c33a8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:185`.

`public string RuntimeProductName`

**Risultato:** `string`.

**Risultato:** `"ClassicUO / BadNewbie / C# Scripts IDE"`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string RuntimeProductName => "ClassicUO / BadNewbie / C# Scripts IDE";
```

<a id="helper-a3639fbb024ad35f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3910`.

`public void SaveHotkeys()`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(_world.Macros.Save)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(_world.Macros.Save)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SaveHotkeys() => Invoke(_world.Macros.Save);
```

<a id="helper-a57b7cbc80e78733"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4171`.

`private List<Gump> ServerGumpsUnsafe()`

**Risultato:** `List<Gump>`.

**Risultato:** `_world.ServerGumps.Snapshot()`.

**Chiamate:** `_world.ServerGumps.Snapshot`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private List<Gump> ServerGumpsUnsafe() => _world.ServerGumps.Snapshot();
```

<a id="helper-a346bde8beea23df"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `message`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2028`.

`public void ServerPrint(string message)`

**Risultato:** `void`.

**Chiamate:** `PrintClientMessage`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintClientMessage`](IT-Runtime-Helpers-9#helper-96ad213a51cad3f5): `PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, message)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => PrintClientMessage(DEFAULT_SCRIPT_PRINT_HUE, message);
```

<a id="helper-accff4580fc00941"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `value`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:209`.

`public void SetDropDelay(int value)`

**Risultato:** `void`.

**Chiamate:** `Math.Clamp`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

<a id="helper-a52b827070bd7eea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StepControlled`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `direction`, `running`, `timeoutMs`, `queue`, `waitForAck`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3448`.

`public int StepControlled(int direction, bool running, int timeoutMs, bool queue, bool waitForAck)`

**Risultato:** `int`.

**Risultato:** `STEP_QUEUE_GENERAL_ERROR`; `result`; `5`; `7`; `4`.

**Chiamate:** `Math.Max`, `QueueStep`, `Wait`, `Invoke`, `walker.GetDenyGeneration`, `walker.GetConfirmGeneration`.

**Condizioni:** `result != STEP_QUEUE_OVERFLOW || timeout <= 0 || Environment.TickCount64 >= deadline`; `result == STEP_QUEUE_OVERFLOW`; `!waitForAck || result < 0 || result == STEP_QUEUE_TURN_ONLY`; `walker == null`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QueueStep`](IT-Runtime-Helpers-E#helper-e59b2390859af562): `QueueStep(direction, running, !queue)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ReferenceEquals(_world.Player?.Walker, walker))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ReferenceEquals(_world.Player?.Walker, walker))`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `targetKey`, `serial`, `targetType`, `type`, `x`, `y`, `z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:860`.

`public void Target(int targetKey, int serial, int targetType, int type, int x, int y, int z)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { Entity entity = serial > 0 ? _world.Get((uint)serial) : null; ushort graphic = (ushort)type; ushort targetX = (ushort)x; ushort targetY = (ushort)y; sbyte targetZ = (sbyte)z; if (entity != null) { graphic = entity.Graphic; targetX = entity.X; targetY = entity.Y; targetZ = entity.Z; } NetClient.Socket.Send_TargetObject ( (uint)Math.Max(0, serial), graphic, targetX, targetY, targetZ, (uint)targetKey, (byte)targetType ); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { Entity entity = serial > 0 ? _world.Get((uint)serial) : null; ushort graphic = (ushort)type; ushort targetX = (ushort)x; ushort targetY = (ushort)y; sbyte targetZ = (sbyte)z; if (entity != null) { graphic = entity.Graphic; targetX = entity.X; targetY = entity.Y; targetZ = entity.Z; } NetClient.Socket.Send_TargetObject ( (uint)Math.Max(0, serial), graphic, targetX, targetY, targetZ, (uint)targetKey, (byte)targetType ); })`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.World.Get`](IT-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)serial)`.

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

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:853`.

`public void TargetToObject(int id)`

**Risultato:** `void`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)))`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

<a id="helper-aafcb33b7ea9e8f8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TrySetGumpValue`

Restituisce il valore dell’espressione seguente.

**Parametri:** `gumpId`, `identifier`, `key`, `state`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3155`.

`public int TrySetGumpValue(int gumpId, string identifier, int key, string state)`

**Risultato:** `int`.

**Risultato:** `Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true))`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true))`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`](IT-Runtime-Helpers-6#helper-6be4382124394f57): `ResolveGumpUnsafe(gumpId)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)

            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

<a id="helper-a8c1df64624a4cf0"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unignore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2910`.

`public void Unignore(int id)`

**Risultato:** `void`.

**Chiamate:** `State.IgnoredSerials.Remove`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Unignore(int id) => State.IgnoredSerials.Remove(id);
```

<a id="helper-a69013b2bfee3b54"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitForClientTargetResponse`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `maxWaitMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:932`.

`public int WaitForClientTargetResponse(int maxWaitMs)`

**Risultato:** `int`.

**Risultato:** `1`; `0`.

**Chiamate:** `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `Wait`, `Math.Min`.

**Condizioni:** `_clientTargetResponsePresent`; `DateTime.UtcNow >= deadline`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(Math.Min(25, Math.Max(1, maxWaitMs)))`.

Codice interno di implementazione; non è uno script autonomo.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `maxWaitMs`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:891`.

`public int WaitUntilTargeting(int maxWaitMs)`

**Risultato:** `int`.

**Risultato:** `1`; `0`.

**Chiamate:** `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `IsTargeting`, `Wait`, `Math.Min`.

**Condizioni:** `IsTargeting() != 0`; `DateTime.UtcNow >= deadline`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](IT-Runtime-Helpers-A#helper-a46e9004df627c9d): `IsTargeting()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait(Math.Min(25, Math.Max(1, maxWaitMs)))`.

Codice interno di implementazione; non è uno script autonomo.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:679`.

`public int WaitingMenu()`

**Risultato:** `int`.

**Risultato:** `Invoke(() => _world.ServerMenus.Snapshot().Length != 0 ? 1 : 0)`.

**Chiamate:** `Invoke`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.ServerMenus.Snapshot().Length != 0 ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.ServerMenus.Snapshot().Length != 0 ? 1 : 0)`. Candidati di overload: l’origine non conferma il candidato selezionato.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => Invoke(() => _world.ServerMenus.Snapshot().Length != 0 ? 1 : 0);
```

<a id="helper-a0f7bf33e39ae75c"></a>
## `ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredUser`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/JournalManager.cs:26`.

`internal static void AddYokoIgnoredUser(string name)`

**Risultato:** `void`.

**Chiamate:** `string.IsNullOrWhiteSpace`, `_yokoIgnoredUsers.Add`, `name.Trim`.

**Condizioni:** `!string.IsNullOrWhiteSpace(name)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

<a id="helper-ada81dc119967e82"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.CancelVendorPrices`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3433`.

`internal void CancelVendorPrices()`

**Risultato:** `void`.

**Chiamate:** `.CancelPending`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void CancelVendorPrices() => _vendorPricer?.CancelPending();
```

<a id="helper-ab38093cb8f57230"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`

Restituisce il valore dell’espressione seguente.

**Parametri:** `values`, `index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2915`.

`private static T ElementAt<T>(T[] values, int index)`

**Risultato:** `T`.

**Risultato:** `index >= 0 && index < values.Length ? values[index] : null`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static T ElementAt<T>(T[] values, int index) where T : class =>
            index >= 0 && index < values.Length ? values[index] : null;
```

<a id="helper-a449d3ddd037db37"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.GetScriptPath`

Restituisce il valore dell’espressione seguente.

**Parametri:** `index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2812`.

`internal string GetScriptPath(int index)`

**Risultato:** `string`.

**Risultato:** `ElementAt(RunningScripts(), index)?.FilePath ?? string.Empty`.

**Chiamate:** `ElementAt`, `RunningScripts`.

**Chiamate:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](IT-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](IT-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal string GetScriptPath(int index) => ElementAt(RunningScripts(), index)?.FilePath ?? string.Empty;
```

<a id="helper-afccc9448a0390f7"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.ReadScriptContent`

Restituisce il valore dell’espressione seguente.

**Parametri:** `filePath`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoCompiledScripts.cs:15`.

`private static string ReadScriptContent(string filePath)`

**Risultato:** `string`.

**Chiamate:** `IsCompiledScriptFilePath`, `File.ReadAllText`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string ReadScriptContent(string filePath) => IsCompiledScriptFilePath(filePath)
        ? "// Compiled C# artifact. Source remains unavailable until explicit Decrypt or Decompile."
        : File.ReadAllText(filePath);
```

<a id="helper-ac455260eed42009"></a>
## `InjectionScript.Runtime.InjectionApiUO.AlwaysRun`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3872`.

`public int AlwaysRun()`

**Risultato:** `int`.

**Risultato:** `bridge.AlwaysRun()`.

**Chiamate:** `bridge.AlwaysRun`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AlwaysRun`](IT-Runtime-Helpers-A#helper-a4c9a7424f4cc4c4): `bridge.AlwaysRun()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int AlwaysRun() => bridge.AlwaysRun();
```

<a id="helper-aead358980b7fa11"></a>
## `InjectionScript.Runtime.InjectionApiUO.BuildTileData`

Restituisce il valore dell’espressione seguente.

**Parametri:** `group`, `tileId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2402`.

`private InjectionValue BuildTileData(int group, int tileId)`

**Risultato:** `InjectionValue`.

**Risultato:** `new InjectionValue(values.ToArray())`.

**Chiamate:** `bridge.GetTileFlags`, `bridge.GetTileDataName`, `values.AddRange`, `bridge.GetTileDataProperties(group, tileId).Select`, `bridge.GetTileDataProperties`, `values.ToArray`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](IT-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(group, tileId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](IT-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(group, tileId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](IT-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(group, tileId)`.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5016`.

`private InjectionValue CompactGetMobiles(InjectionValue[] values)`

**Risultato:** `InjectionValue`.

**Risultato:** `new InjectionValue(mobiles.Select(id => new InjectionValue(id)).ToArray())`.

**Chiamate:** `ResolveCompactDistance`, `ResolveCompactMaxZ`, `ToBoolean`, `FilterMobiles`, `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`, `mobiles.OrderBy`, `mobiles.Select(id => new InjectionValue(id)).ToArray`, `mobiles.Select`.

**Condizioni:** `nearest`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](IT-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](IT-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[6])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[7])`.
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](IT-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, body, maxZ, -1, includeSelf, false, aliveOnly, visibleOnly)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Codice interno di implementazione; non è uno script autonomo.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2244`.

`private int CompactNewMoveXY(InjectionValue[] values)`

**Risultato:** `int`.

**Chiamate:** `NumberConversions.ToInt`, `Math.Max`, `ToBoolean`, `MoveToCanonical`, `bridge.GetZ`.

**Condizioni:** `values == null || values.Length < 5 || values.Length > 13`; `values.Length > 5`; `values[5].Kind == InjectionValueKind.String`; `NumberConversions.ToInt(values[5]) != 0`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[6])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[7])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[8])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[9])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[10])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[11])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[12])`.
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`](IT-Runtime-Helpers-7#helper-7749288b170cd1b5): `MoveToCanonical(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), bridge.GetZ(bridge.Self), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), accuracyZ, ToBoolean(values[2]), callback, timeout, maxSteps, maxDistance, avoidMobiles, openDoors, stopOnStuck)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `skillName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6686`.

`private int? ConvertSkillName(string skillName)`

**Risultato:** `int?`.

**Risultato:** `skillId`; `null`.

**Chiamate:** `skillNameToSkillId.TryGetValue`.

**Condizioni:** `skillNameToSkillId.TryGetValue(skillName, out var skillId)`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1137`.

`int Arg(int index, int fallback = 0)`

**Risultato:** `int`.

**Risultato:** `fallback`; `serial`; `NumberConversions.ToInt(arguments[index])`.

**Chiamate:** `TryGetObject`, `NumberConversions.ToInt`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1292`.

**Risultato:** `new InjectionValue(bridge.Backpack)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<a id="helper-abdb35ebecf059ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1508`.

**Risultato:** `new InjectionValue(bridge.CharacterTitle)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharacterTitle`](IT-Runtime-Helpers-A#helper-a99463f681371ae4): `bridge.CharacterTitle`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "chartitle": return new InjectionValue(bridge.CharacterTitle);
```

<a id="helper-a7ddadfc918f28b2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1312`.

**Risultato:** `new InjectionValue(bridge.CurrentProfilePath)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<a id="helper-aa5e997230af991e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1307`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1618`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1815`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](IT-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](IT-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](IT-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<a id="helper-ad0df7733ac8908e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1395`.

**Risultato:** `new InjectionValue(Array.Empty<InjectionValue>())`; `new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray())`.

**Condizioni:** `selection.Kind == InjectionValueKind.String`; `selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal`; `container < 0 || container == 0 && !ground && !explicitZero`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(text, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEquipment`](IT-Runtime-Helpers-9#helper-9b12cbe8922ba590): `bridge.GetEquipment(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetContent`](IT-Runtime-Helpers-2#helper-27a18aa011b7f9f7): `bridge.GetContent(container)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](IT-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2021`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1864`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1877`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1880`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1518`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1850`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1858`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1515`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1517`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1562`.

**Risultato:** `new InjectionValue(bridge.GetX(Arg(0, bridge.Self)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a id="helper-ab8887dbb9e34da5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1916`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1948`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1439`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1361`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1468`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1489`.

**Risultato:** `new InjectionValue(bridge.GetHP(bridge.Self))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](IT-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<a id="helper-a7a56a0cf5b45d41"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2042`.

**Risultato:** `new InjectionValue(selectedJournalEntry?.MessageType ?? 0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<a id="helper-a21f1e736cd3677b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2037`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1499`.

**Risultato:** `new InjectionValue(bridge.PoisonResistance)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](IT-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "poisonresist": return new InjectionValue(bridge.PoisonResistance);
```

<a id="helper-af6cc269e52fb6a8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1556`.

**Risultato:** `new InjectionValue(bridge.ShardName)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](IT-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<a id="helper-a6d8fc3e1551d9d6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1554`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1293`.

**Risultato:** `new InjectionValue(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "self": return new InjectionValue(bridge.Self);
```

<a id="helper-ab5aff54196d1699"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1584`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1348`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1506`.

**Risultato:** `new InjectionValue(bridge.Sex)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`](IT-Runtime-Helpers-1#helper-1d76d6b205b0b213): `bridge.Sex`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "sex": return new InjectionValue(bridge.Sex);
```

<a id="helper-a6bbf283af267e7a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1581`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1649`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1626`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3011`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2894`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2901`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3036`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `stateFilter`, `rangeFilter`, `verticalFilter`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3761`.

`public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter)`

**Risultato:** `int`.

**Risultato:** `FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"))`.

**Chiamate:** `FindMobile`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](IT-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```

<a id="helper-ae7ded435b32a801"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListPosValue`

Restituisce il valore dell’espressione seguente.

**Parametri:** `index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3385`.

`public InjectionValue GListPosValue(int index)`

**Risultato:** `InjectionValue`.

**Risultato:** `index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<a id="helper-a117d7a67f05eab0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetColor`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3718`.

`public string GetColor()`

**Risultato:** `string`.

**Risultato:** `GetColor(new InjectionValue(bridge.Self))`.

**Chiamate:** `GetColor`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](IT-Runtime-Helpers-4#helper-49b7f200a40f5edb): `GetColor(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

<a id="helper-a277787ed3cf56a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetDistance`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3671`.

`public int GetDistance(string id)`

**Risultato:** `int`.

**Risultato:** `GetDistance(GetObject(id))`.

**Chiamate:** `GetDistance`, `GetObject`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-2#helper-2a64e54479f50ccb): `GetDistance(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(string id) => GetDistance(GetObject(id));
```

<a id="helper-a606847703f4d62d"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetGumpCount`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3326`.

`public int GetGumpCount()`

**Risultato:** `int`.

**Risultato:** `bridge.GetGumpCount()`.

**Chiamate:** `bridge.GetGumpCount`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](IT-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => bridge.GetGumpCount();
```

<a id="helper-aacb1df14a10e80c"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`

Restituisce il valore dell’espressione seguente.

**Parametri:** `x`, `y`, `map`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6291`.

`public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)`

**Risultato:** `InjectionValue`.

**Chiamate:** `NumberConversions.ToInt`, `bridge.GetLandscapeTile`, `Array.Empty<int>`, `BuildWorldTileRecord`, `Array.Empty<InjectionValue>`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](IT-Runtime-Helpers-C#helper-cf7e778e683274b1): `bridge.GetLandscapeTile(cellX, cellY, world)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](IT-Runtime-Helpers-3#helper-326cd9f5f9963fb3): `BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6377`.

`public InjectionValue GetUserStatics()`

**Risultato:** `InjectionValue`.

**Chiamate:** `state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray`, `state.UserStatics.OrderBy(pair => pair.Key)

                .Select`, `state.UserStatics.OrderBy`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<a id="helper-a8c34f17abe1edec"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5995`.

`public InjectionValue GetWeaponAbilities()`

**Risultato:** `InjectionValue`.

**Chiamate:** `(bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray`, `(bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select`, `bridge.GetWeaponAbilities`, `Array.Empty<int>`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](IT-Runtime-Helpers-F#helper-f5a53279216a0ff4): `bridge.GetWeaponAbilities()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-a959b48bda6cece1"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetYellowBar`

Restituisce il valore dell’espressione seguente.

**Parametri:** `id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3881`.

`public int GetYellowBar(InjectionValue id)`

**Risultato:** `int`.

**Risultato:** `bridge.GetYellowBar(GetObject(id))`.

**Chiamate:** `bridge.GetYellowBar`, `GetObject`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](IT-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```

<a id="helper-a02791b3a003926a"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hex2Int`

Restituisce il valore dell’espressione seguente.

**Parametri:** `value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3886`.

`public int Hex2Int(InjectionValue value)`

**Risultato:** `int`.

**Risultato:** `NumberConversions.ToInt(value)`.

**Chiamate:** `NumberConversions.ToInt`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Hex2Int(InjectionValue value) => NumberConversions.ToInt(value);
```

<a id="helper-ad9dcd551330f98d"></a>
## `InjectionScript.Runtime.InjectionApiUO.InfoGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue gump`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3297`.

`public string InfoGump(InjectionValue gump)`

**Risultato:** `string`.

**Chiamate:**

- `NumberConversions.ToInt`
- `bridge.GetGumpInspectorText`
- `document.StartsWith`
- `bridge.ShowGumpInspector`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string InfoGump(InjectionValue gump)

        {

            int id = NumberConversions.ToInt(gump);

            string document = bridge.GetGumpInspectorText(id);

            if (!document.StartsWith("UO.InfoGump:", StringComparison.Ordinal))

                bridge.ShowGumpInspector(id);

            return document;

        }
```


<a id="helper-a7aa0244cda16d72"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTargetX`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3895`.

`public int LastTargetX()`

**Risultato:** `int`.

**Risultato:** `bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget)`.

**Chiamate:** `bridge.GetX`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](IT-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<a id="helper-a1e741a1e7ef9294"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTile`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4428`.

`public int LastTile(InjectionValue index)`

**Risultato:** `int`.

**Risultato:** `0`; `NormalizeLastTile(bridge?.LastTile())[i]`.

**Chiamate:** `NumberConversions.ToInt`, `NormalizeLastTile`, `.LastTile`.

**Condizioni:** `i < 0 || i > 3`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](IT-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3869`.

`public int Poisoned()`

**Risultato:** `int`.

**Risultato:** `bridge.Poisoned(bridge.Self)`.

**Chiamate:** `bridge.Poisoned`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](IT-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Poisoned() => bridge.Poisoned(bridge.Self);
```

<a id="helper-a21a08da92d099ca"></a>
## `InjectionScript.Runtime.InjectionApiUO.Press`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `key`, `count`, `delay`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5375`.

`public void Press(int key, int count, int delay)`

**Risultato:** `void`.

**Chiamate:** `KeyPress`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](IT-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, delay)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```

<a id="helper-a767e5ec40eb6013"></a>
## `InjectionScript.Runtime.InjectionApiUO.Random`

Restituisce il valore dell’espressione seguente.

**Parametri:** `max`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6040`.

`public int Random(int max)`

**Risultato:** `int`.

**Risultato:** `random.Next(max)`.

**Chiamate:** `random.Next`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Random(int max)

        {

            lock (randomSync) return random.Next(max);

        }
```

<a id="helper-a0aed13176f44d44"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReadGoldValue`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4004`.

`private InjectionValue ReadGoldValue()`

**Risultato:** `InjectionValue`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Gold`](IT-Runtime-Helpers-B#helper-bf63232c3c816c67): `bridge.Gold`.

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

**Parametri:** `reply`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6440`.

`public void SendShopReply(InjectionValue reply)`

**Risultato:** `void`.

**Chiamate:** `bridge.SendShopReply`, `reply.ToString`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](IT-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<a id="helper-ae035b8db8f18f06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Set`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`, `valueStr`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3653`.

`public void Set(string name, string valueStr)`

**Risultato:** `void`.

**Chiamate:** `NumberConversions.TryStr2Int`, `Set`.

**Chiamate:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](IT-Runtime-Helpers-4#helper-4024f7cce074d2cc): `Set(name, valueInt)`.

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

**Parametri:** `number`, `value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3891`.

`public void SetEasyUO(InjectionValue number, InjectionValue value)`

**Risultato:** `void`.

**Chiamate:** `bridge.SetEasyUO`, `NumberConversions.ToInt`, `value.ToString`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](IT-Runtime-Helpers-5#helper-52a91cc86def7a37): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<a id="helper-ac989b0985111711"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `gumpId`, `identifier`, `key`, `stateValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3340`.

`public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)`

**Risultato:** `void`.

**Chiamate:** `bridge.SetGumpValue`, `NumberConversions.ToInt`, `identifier.ToString`, `stateValue.ToString`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](IT-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(gumpId)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `identifier.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(key)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `stateValue.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetGump(InjectionValue gumpId, InjectionValue identifier, InjectionValue key, InjectionValue stateValue)

            => bridge.SetGumpValue(NumberConversions.ToInt(gumpId), identifier.ToString(), NumberConversions.ToInt(key), stateValue.ToString());
```

<a id="helper-ae980b23d1c98929"></a>
## `InjectionScript.Runtime.InjectionApiUO.Time`

Restituisce il valore dell’espressione seguente.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6033`.

`public int Time()`

**Risultato:** `int`.

**Risultato:** `now.Hour * 10000 + now.Minute * 100 + now.Second`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `windowIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3391`.

`public string TradeName(InjectionValue windowIndex)`

**Risultato:** `string`.

**Risultato:** `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.

**Chiamate:** `bridge.TradeName`, `NumberConversions.ToInt`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](IT-Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<a id="helper-a8d69e725c1f48c7"></a>
## `InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `field`, `value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2784`.

`private static bool TryDeserializeRecordedValue(string field, out InjectionValue value)`

**Risultato:** `bool`.

**Risultato:** `false`; `true`.

**Chiamate:** `field.Substring`, `int.TryParse`, `double.TryParse`, `DecodeRecordingText`, `Array.Empty<InjectionValue>`, `decoded.Split`, `TryDeserializeRecordedValue`.

**Condizioni:** `field == null || field.Length < 2 || field[1] != ':'`; `!int.TryParse(payload, NumberStyles.Integer, CultureInfo.InvariantCulture, out int integer)`; `!double.TryParse(payload, NumberStyles.Float, CultureInfo.InvariantCulture, out double number)`; `decoded.Length == 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.DecodeRecordingText`](IT-Runtime-Helpers-F#helper-fe62b19e041044cb): `DecodeRecordingText(payload)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedValue`](IT-Runtime-Helpers-A#helper-a8d69e725c1f48c7): `TryDeserializeRecordedValue(nestedFields[index], out nested[index])`.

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

Restituisce il valore dell’espressione seguente.

**Parametri:** `layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5816`.

`public int Unequip(string layer)`

**Risultato:** `int`.

**Risultato:** `bridge.Unequip(ConvertLayer(layer))`.

**Chiamate:** `bridge.Unequip`, `ConvertLayer`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](IT-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](IT-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```

<a id="helper-a3843a800423009d"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitForMoveConfirmation`

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `id`, `originalQuantity`, `expectedMoved`, `targetContainer`, `hasCoordinates`, `x`, `y`, `z`, `timeoutMs`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4531`.

`private bool WaitForMoveConfirmation(int id, int originalQuantity, int expectedMoved,

            int targetContainer, bool hasCoordinates, int x, int y, int z, int timeoutMs)`

**Risultato:** `bool`.

**Risultato:** `true`; `false`.

**Chiamate:** `DateTime.UtcNow.AddMilliseconds`, `Math.Max`, `bridge.GetQuantity`, `bridge.Exists`, `bridge.ContainerOf`, `bridge.GetX`, `bridge.GetY`, `bridge.GetZ`.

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

Verifica le condizioni seguenti e restituisce il risultato mostrato.

**Parametri:** `arguments`, `systemOnly`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2510`.

`private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)`

**Risultato:** `InjectionValue`.

**Risultato:** `InjectionValue.True`; `InjectionValue.False`.

**Chiamate:** `arguments[1].ToString`, `Math.Max`, `NumberConversions.ToInt`, `GetJournalStartAge`, `timeSource.Now.AddMilliseconds`, `Math.Min`, `bridge.InJournalSystemBetweenTimes`, `bridge.InJournalBetweenTimes`.

**Condizioni:** `result > 0`; `timeout > 0 && timeSource.Now >= deadline`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[1].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalStartAge`](IT-Runtime-Helpers-9#helper-99c559e6b5698989): `GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalSystemBetweenTimes`](IT-Runtime-Helpers-7#helper-70412d60af616687): `bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimes`](IT-Runtime-Helpers-7#helper-7213a8dbb9051512): `bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalSearchResult`](IT-Runtime-Helpers-3#helper-38b2c70842d3db41): `SelectJournalSearchResult(result, pattern, ignoreCase: true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(25)`.

Codice interno di implementazione; non è uno script autonomo.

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

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `type`, `x`, `y`, `z`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4305`.

`public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)`

**Risultato:** `void`.

**Chiamate:** `bridge.WaitTargetTile`, `ResolveType`, `NumberConversions.ToInt`, `Timer`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetTile`](IT-Runtime-Helpers-0#helper-0272bb374f8ce9dc): `bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(z)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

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

**Parametri:** `startTime`, `maxDelay`, `text`, `equals`, `ignoreCase`, `skillNameOrObjectId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5523`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)`

**Risultato:** `void`.

**Chiamate:** `Math.Max`, `timeSource.Now.AddMilliseconds`, `SelectJournalEntry`, `TriggerWaitAction`, `bridge.JournalEntryCount`, `ReadJournalSnapshot`, `JournalEntryTime`, `FindJournalPatternId`.

**Condizioni:** `lineTime < 0 || lineTime < startTime`; `matchId >= 0`; `timeSource.Now >= deadline`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](IT-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillNameOrObjectId)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](IT-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](IT-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](IT-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(entry.Timestamp)`.
- [`InjectionScript.Runtime.InjectionApiUO.FindJournalPatternId`](IT-Runtime-Helpers-F#helper-f79bf12bbaa43b6e): `FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(entry)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, timeout)))`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1059`.

`serial`

**Risultato:** `serial`.

**Risultato:** `serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0`.

**Chiamate:** `bridge.Exists`, `IsDeadState`.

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
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](IT-Runtime-Helpers-F#helper-f76f5f03e7989549): `bridge.Dexterity`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-ab80724025fec0e7"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLuck]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1047`.

**Risultato:** `bridge.Luck`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](IT-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Luck
```

<a id="helper-a64048af6a052cfa"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [GetWorldItems]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4658`.

`values`

**Risultato:** `values`.

**Risultato:** `CompactGetWorldItems(values)`.

**Chiamate:** `CompactGetWorldItems`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:535`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactGrab(values))`.

**Chiamate:** `CompactGrab`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.GetLocked(serial)`.

**Chiamate:** `bridge.GetLocked`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1063`.

`serial`

**Risultato:** `serial`.

**Risultato:** `bridge.GetLocked(serial)`.

**Chiamate:** `bridge.GetLocked`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, `GetObject`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1013`.

`value`

**Risultato:** `value`.

**Risultato:** `getter(GetObject(value))`.

**Chiamate:** `getter`, `GetObject`.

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

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1007`.

**Risultato:** `getter(bridge.Self)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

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

**Chiamate:**

- `WithLock`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public Dictionary<string, string> Snapshot()

        {

            if (filePath == null) { lock (memoryLock) return new Dictionary<string, string>(memory, StringComparer.Ordinal); }

            return WithLock(Read);

        }
```
