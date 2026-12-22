[Українська](Runtime-Helpers-1) · [Русский](RU-Runtime-Helpers-1) · [English](EN-Runtime-Helpers-1) · [Deutsch](DE-Runtime-Helpers-1) · [Français](FR-Runtime-Helpers-1) · [Italiano](IT-Runtime-Helpers-1) · [Español](ES-Runtime-Helpers-1) · [繁體中文](ZH-TW-Runtime-Helpers-1) · [日本語](JA-Runtime-Helpers-1) · [한국어](KO-Runtime-Helpers-1)

# Funciones auxiliares 1

Código interno de implementación; no es un script independiente.

<a id="helper-10c404164737c275"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Verify`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:118`.

`internal void Verify()`

**Resultado:** `void`.

**Condiciones:**

- `IsDisposed`

**Llamadas:**

- `token.ThrowIfCancellationRequested`
- `Cancellation.ThrowIfCancellationRequested`
- [`CSharpExecutionScope.VerifyActive`](ES-Runtime-Helpers-6#helper-649858299f5d1016)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void Verify()
    {
        token.ThrowIfCancellationRequested();
        Cancellation.ThrowIfCancellationRequested();
        if (IsDisposed) throw new OperationCanceledException("The C# callback execution has ended.", token);
        CSharpExecutionScope.VerifyActive();
    }
```


<a id="helper-1cb203460cdf50e4"></a>
## `ClassicUO.Configuration.ProfileManager.ResetCurrentProfileToDefault`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:393`.

`internal static bool ResetCurrentProfileToDefault()`

**Resultado:** `bool`.

**Condiciones:**

- `CurrentProfile == null || string.IsNullOrWhiteSpace(ProfilePath)`

**Llamadas:**

- `string.IsNullOrWhiteSpace`
- [`NewFromDefault`](ES-Runtime-Helpers-9#helper-92e88ff505f4d230)
- [`ValidateFields`](ES-Runtime-Helpers-3#helper-349ecec66fbf14e9)
- [`SaveCurrentProfile`](ES-Runtime-Helpers-9#helper-9be8ea55ee371758)
- [`ClientFontManager.Invalidate`](ES-Runtime-Helpers-F#helper-f9404e7d91891691)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static bool ResetCurrentProfileToDefault()

        {

            if (CurrentProfile == null || string.IsNullOrWhiteSpace(ProfilePath))

                return false;



            string username = CurrentProfile.Username;

            string serverName = CurrentProfile.ServerName;

            string characterName = CurrentProfile.CharacterName;



            Profile reset = NewFromDefault();

            reset.Username = username;

            reset.ServerName = serverName;

            reset.CharacterName = characterName;

            ValidateFields(reset);



            CurrentProfile = reset;

            SaveCurrentProfile();

            ClientFontManager.Invalidate();

            return true;

        }
```


<a id="helper-1c1bad9e4453edef"></a>
## `ClassicUO.Game.Data.MovementSpeed.ConfigureBadNewbieMovementTimers`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `runMount`, `runUnmount`, `walkMount`, `walkUnmount`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Data/MovementSpeed.cs:40`.

`internal static void ConfigureBadNewbieMovementTimers(
            int runMount, int runUnmount, int walkMount, int walkUnmount)`

**Resultado:** `void`.

**Llamadas:** `Math.Clamp`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal static void ConfigureBadNewbieMovementTimers(
            int runMount, int runUnmount, int walkMount, int walkUnmount)
        {
            // Script settings may slow movement down, never exceed the client's
            // standard cadence. Apply the floor here as well as in the runtime
            // so old settings and direct bridge calls cannot bypass it.
            _mountRunDelay = Math.Clamp(runMount, STEP_DELAY_MOUNT_RUN, 2000);
            _runDelay = Math.Clamp(runUnmount, STEP_DELAY_RUN, 2000);
            _mountWalkDelay = Math.Clamp(walkMount, STEP_DELAY_MOUNT_WALK, 2000);
            _walkDelay = Math.Clamp(walkUnmount, STEP_DELAY_WALK, 2000);
        }
```

<a id="helper-1abf1140c6ee4ffe"></a>
## `ClassicUO.Game.Data.StaticFilters.IsTree`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `ushort g, out int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Data/StaticFilters.cs:240`.

`public static bool IsTree(ushort g, out int index)`

**Resultado:** `bool`.

**Condiciones:**

- `(flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP) != 0`
- `(flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP_HATCHED) != 0`

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsTree(ushort g, out int index)
        {
            STATIC_TILES_FILTER_FLAGS flag = _filteredTiles[g];

            if ((flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP) != 0)
            {
                if ((flag & STATIC_TILES_FILTER_FLAGS.STFF_STUMP_HATCHED) != 0)
                {
                    index = 0;
                }
                else
                {
                    index = 1;
                }

                return true;
            }

            index = 0;

            return false;
        }
```


<a id="helper-18f04ebe48a83b58"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string text`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2337`.

`public void AddJournalIgnore(string text)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void AddJournalIgnore(string text) => Invoke(() => _world.Journal.AddBadNewbieIgnoredText(text));
```


<a id="helper-144c9f8a441eb698"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelNextTarget`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1429`.

`public void CancelNextTarget()`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.CancelNextServerTarget`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```


<a id="helper-1fe5ea627519f4a1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearContextMenu`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:739`.

`public void ClearContextMenu()`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.CloseForBadNewbie());
```


<a id="helper-1c8085a541f4961e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:199`.

`public int FollowersMax`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int FollowersMax => Invoke(() => CurrentPlayer?.FollowersMax ?? 0);
```


<a id="helper-1ed7aa08d9d714bb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3151`.

`public int GetColor(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`WithEntity`](ES-Runtime-Helpers-0#helper-06e8b3836a504850)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```


<a id="helper-12bac4ff36dd5626"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDexterity`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:270`.

`public int GetDexterity(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetDexterity(int id) => Invoke(() => _world.Player is { IsDestroyed: false } player && player.Serial == unchecked((uint)id) ? player.Dexterity : 0);
```


<a id="helper-1ba1e391c6a41b97"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:231`.

`public int GetFindDistance()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetFindDistance() => State.FindDistance;
```


<a id="helper-194482a749b7eca4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int gumpId, string identifier, int key`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3346`.

`public string GetGumpValue(int gumpId, string identifier, int key)`

**Resultado:** `string`.

**Condiciones:**

- `gump == null`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ResolveGumpUnsafe`](ES-Runtime-Helpers-6#helper-6be4382124394f57)
- `Descendants(gump).ToList`
- [`Descendants`](ES-Runtime-Helpers-5#helper-5a0da395fbb9a763)
- `controls.Where(IsButtonControl).ToList`
- `controls.Where`
- `controls.Select(GetControlText).Where(text => text != null).ToList`
- `controls.Select(GetControlText).Where`
- `controls.Select`
- `(identifier ?? string.Empty).ToLowerInvariant`
- `ServerGumpsUnsafe().IndexOf(gump).ToString`
- `ServerGumpsUnsafe().IndexOf`
- [`ServerGumpsUnsafe`](ES-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `buttons.Count.ToString`
- `ControlButtonId(buttons[key]).ToString`
- [`ControlButtonId`](ES-Runtime-Helpers-F#helper-f62f9b3c10eabcd4)
- `texts.Count.ToString`
- `controls.Count.ToString`
- [`ControlTypeName`](ES-Runtime-Helpers-A#helper-a14fab4d3fe06135)
- [`DescribeControl`](ES-Runtime-Helpers-6#helper-6ddf430c0f72b0fb)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>

        {

            Gump gump = ResolveGumpUnsafe(gumpId);

            if (gump == null)

            {

                return string.Empty;

            }



            List<Control> controls = Descendants(gump).ToList();

            List<Control> buttons = controls.Where(IsButtonControl).ToList();

            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();

            switch ((identifier ?? string.Empty).ToLowerInvariant())

            {

                case "serial": return $"0x{gump.LocalSerial:X8}";

                case "gumpid": return $"0x{gump.ServerSerial:X8}";

                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);

                case "replyed": return "0";

                case "inclient": return gump.IsDisposed ? "0" : "1";

                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);

                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";

                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);

                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;

                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);

                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;

                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;

                default: return string.Empty;

            }

        });
```


<a id="helper-155ae2b4d7d0e9b1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMana`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:272`.

`public int GetMana(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetMana(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.Mana ?? 0);
```


<a id="helper-1d3bf3541ea9ea75"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1905`.

`public string GlobalChatActiveChannel()`

**Resultado:** `string`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GlobalChatActiveChannel() => Invoke(() => _world.ChatManager.CurrentChannelName ?? string.Empty);
```


<a id="helper-118ee599099eb245"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1906`.

`public string[] GlobalChatChannels()`

**Resultado:** `string[]`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray`
- `_world.ChatManager.Channels.Keys.OrderBy`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string[] GlobalChatChannels() => Invoke(() => _world.ChatManager.Channels.Keys.OrderBy(name => name).ToArray());
```


<a id="helper-111895a252780729"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.InJournalBetweenTimesEx`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string pattern, int startTime, int endTime, int limit, bool ignoreCase`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2301`.

`public int InJournalBetweenTimesEx(string pattern, int startTime, int endTime, int limit, bool ignoreCase)`

**Resultado:** `int`.

**Llamadas:**

- `now.AddMilliseconds`
- `Math.Max`
- `Math.Min`
- [`FindJournal`](ES-Runtime-Helpers-A#helper-abbe6621ced40f26)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int InJournalBetweenTimesEx(string pattern, int startTime, int endTime, int limit, bool ignoreCase)

        {

            DateTime now = DateTime.Now;

            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));

            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));

            return FindJournal(pattern, start, end, limit, false, ignoreCase);

        }
```


<a id="helper-1b2354c5dc859bf6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerialInt`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2345`.

`public int JournalSerialInt(int index)`

**Resultado:** `int`.

**Llamadas:**

- [`GetJournalEntry`](ES-Runtime-Helpers-0#helper-069b2f817f2b56ea)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int JournalSerialInt(int index) => GetJournalEntry(index) is JournalEntry entry ? unchecked((int)entry.Serial) : 0;
```


<a id="helper-11649e9542d02552"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:629`.

`public string LastMessage()`

**Resultado:** `string`.

**Llamadas:**

- [`GetJournalText`](ES-Runtime-Helpers-3#helper-335a7ffc7dec04ca)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => GetJournalText(0);
```


<a id="helper-16b67e3d709cd26b"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MakeStepByKey`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int key`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3609`.

`public void MakeStepByKey(int key)`

**Resultado:** `void`.

**Condiciones:**

- `!State.MoveEnabled`
- `direction.HasValue`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.StopFollowing`
- `.Walk`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MakeStepByKey(int key)

        {

            if (!State.MoveEnabled)

            {

                return;

            }



            Direction? direction = key switch

            {

                33 => (Direction)0,

                39 => (Direction)1,

                34 => (Direction)2,

                40 => (Direction)3,

                35 => (Direction)4,

                37 => (Direction)5,

                36 => (Direction)6,

                38 => (Direction)7,

                >= 0 and <= 7 => (Direction)key,

                _ => null

            };

            if (direction.HasValue)

            {

                Invoke(() =>

                {

                    _manager.StopFollowing();

                    _world.Player?.Walk(direction.Value, false);

                });

            }

        }
```


<a id="helper-10ed48eeedc92b9e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int delayMs, int quantity, int type, int destination, int x, int y, int z`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1589`.

`public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.MassMover.Configure`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)

            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```


<a id="helper-1cd0af3bc01b64c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int type`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2514`.

`public void Morph(int type)`

**Resultado:** `void`.

**Condiciones:**

- `_world.Player == null`
- `_originalGraphic == 0`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type) => Invoke(() =>

        {

            if (_world.Player == null)

            {

                return;

            }

            if (_originalGraphic == 0)

            {

                _originalGraphic = _world.Player.Graphic;

            }

            _world.Player.Graphic = type == 0 ? _originalGraphic : (ushort)type;

        });
```


<a id="helper-1914c007988b35a2"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MouseButton`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `uint down, uint up`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4653`.

`private static void MouseButton(uint down, uint up)`

**Resultado:** `void`.

**Llamadas:**

- `mouse_event`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static void MouseButton(uint down, uint up)

        {

            mouse_event(down, 0, 0, 0, UIntPtr.Zero);

            mouse_event(up, 0, 0, 0, UIntPtr.Zero);

        }
```


<a id="helper-1e5a8dcf2f65926e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id, int amount, int targetContainerId, int x, int y, int z`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1470`.

`public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)`

**Resultado:** `int`.

**Condiciones:**

- `moved && State.GrabDelay > 0`

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`TryMoveItemRequest`](ES-Runtime-Helpers-6#helper-6b38f21c5f61455d)
- [`Wait`](ES-Runtime-Helpers-1#helper-1cb3a0d87fe32793)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(int id, int amount, int targetContainerId, int x, int y, int z)

        {

            bool moved = Invoke(() => TryMoveItemRequest(id, amount, targetContainerId, x, y, z));

            if (moved && State.GrabDelay > 0)

            {

                Wait(State.GrabDelay);

            }

            return moved ? 1 : 0;

        }
```


<a id="helper-1f2ec060ab360d7d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartyCanLoot`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `bool enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1900`.

`public void PartyCanLoot(bool enabled)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.RequestPartyLootState`](ES-Runtime-Helpers-4#helper-4571d957b849e02a)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void PartyCanLoot(bool enabled) => Invoke(() =>

        {

            _world.Party.CanLoot = enabled;

            GameActions.RequestPartyLootState(enabled);

        });
```


<a id="helper-1e8f154c5b817182"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendGumpSelect`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int serial, int gumpId, int triggerId`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3190`.

`public int SendGumpSelect(int serial, int gumpId, int triggerId)`

**Resultado:** `int`.

**Llamadas:**

- [`SendGumpSelect`](ES-Runtime-Helpers-1#helper-1e8f154c5b817182) ([2](ES-Runtime-Helpers-7#helper-7f6262f238ee69ed) · [3](ES-Runtime-Helpers-8#helper-8489c61cbb8d66e4) · [4](ES-Runtime-Helpers-9#helper-9cd4f4dd5e0d5de4))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int SendGumpSelect(int serial, int gumpId, int triggerId)

            => SendGumpSelect(serial, gumpId, triggerId, 0);
```


<a id="helper-152c5cffc72a9404"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int light`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2073`.

`public void SetLight(int light)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Max`
- `Math.Min`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetLight(int light) => Invoke(() =>
        {
            byte value = (byte)Math.Max(0, Math.Min(30, light));
            _world.Light.Overall = _world.Light.RealOverall = value;
            _world.UoAssist.DetachedView?.ProjectRendererState(new(DetachedRendererAction.Light, value));
        });
```


<a id="helper-1c5a38d2cc7b62ef"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetScriptName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index, string name`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:355`.

`public void SetScriptName(int index, string name)`

**Resultado:** `void`.

**Llamadas:**

- `_manager.SetScriptName`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetScriptName(int index, string name) => _manager.SetScriptName(index, name);
```


<a id="helper-1a8ab3f50f01fd2c"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSeason`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int season`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2067`.

`public void SetSeason(int season)`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.ChangeSeason`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void SetSeason(int season) => Invoke(() =>
        {
            int value = Math.Clamp(season, 0, 4);
            _world.ChangeSeason((Season)value, -1);
            _world.UoAssist.DetachedView?.ProjectRendererState(new(DetachedRendererAction.Season, value));
        });
```


<a id="helper-1d76d6b205b0b213"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Sex`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:201`.

`public int Sex`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `Math.Max`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Sex => Invoke(() => CurrentPlayer is { } player

            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```


<a id="helper-126cfe9679ef7bc9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:182`.

`public int Strength`

**Resultado:** `int`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Strength => Invoke(() => _world.Player is { IsDestroyed: false } player ? player.Strength : 0);
```


<a id="helper-1a586c0558acf8ce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2148`.

`public void TextOpen()`

**Resultado:** `void`.

**Llamadas:**

- [`Invoke`](ES-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](ES-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ReportStatus`](ES-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => Invoke(() =>
        {
            _world.InfoTextWindow.Open(_world);
            ReportStatus("UO.TextOpen: text window is visible");
        });
```


<a id="helper-1cb3a0d87fe32793"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int ms`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:216`.

`public void Wait(int ms)`

**Resultado:** `void`.

**Condiciones:**

- `ms <= 0`
- `_cancellationToken.WaitHandle.WaitOne(ms)`

**Llamadas:**

- `_cancellationToken.ThrowIfCancellationRequested`
- `_cancellationToken.WaitHandle.WaitOne`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Wait(int ms)

        {

            if (ms <= 0)

            {

                _cancellationToken.ThrowIfCancellationRequested();

                return;

            }



            if (_cancellationToken.WaitHandle.WaitOne(ms))

            {

                _cancellationToken.ThrowIfCancellationRequested();

            }

        }
```


<a id="helper-142772e6d71400c7"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.SetContextMenuHook`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `uint serial, int entry`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:1180`.

`internal void SetContextMenuHook(uint serial, int entry)`

**Resultado:** `void`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void SetContextMenuHook(uint serial, int entry)

        {

            _contextMenuSerial = serial;

            _contextMenuEntry = entry;

        }
```


<a id="helper-17c871c6a619c00c"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.SetWeatherFilter`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `bool enabled`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:924`.

`internal void SetWeatherFilter(bool enabled)`

**Resultado:** `void`.

**Condiciones:**

- `enabled`

**Llamadas:**

- `_world.Weather.Reset`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void SetWeatherFilter(bool enabled)

        {

            _weatherFilterEnabled = enabled;

            if (enabled) _world.Weather.Reset();

        }
```


<a id="helper-1383297b29b6b892"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.StopAll`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3616`.

`public void StopAll()`

**Resultado:** `void`.

**Llamadas:**

- [`TerminateProcedures`](ES-Runtime-Helpers-2#helper-21fbe6e486bed445)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void StopAll()

        {

            TerminateProcedures("all");

        }
```


<a id="helper-1595c06522e71b22"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.StopFollowing`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:400`.

`internal void StopFollowing()`

**Resultado:** `void`.

**Llamadas:**

- `.Stop`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
internal void StopFollowing() => _follow?.Stop();
```


<a id="helper-114c01138961e82b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CancelTarget`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4525`.

`public void CancelTarget()`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.IsTargeting`](ES-Runtime-Helpers-A#helper-a46e9004df627c9d)
- [`bridge.CancelTarget`](ES-Runtime-Helpers-9#helper-9022a5fcc749b807)
- [`SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void CancelTarget()
        {
            if (bridge.HasPendingWaitTarget() || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```


<a id="helper-17cb9f44b932707e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertClientSearchContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6637`.

`private int ConvertClientSearchContainer(InjectionValue value)`

**Resultado:** `int`.

**Condiciones:**

- `value.Kind == InjectionValueKind.String`
- `name.Equals("ground", StringComparison.OrdinalIgnoreCase)`
- `name.Equals("my", StringComparison.OrdinalIgnoreCase)`
- `!NumberConversions.TryStr2Int(name, out container)`

**Llamadas:**

- `value.String.Trim`
- `name.Equals`
- [`NumberConversions.TryStr2Int`](ES-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`TryGetObject`](ES-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](ES-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int ConvertClientSearchContainer(InjectionValue value)

        {

            int container;

            if (value.Kind == InjectionValueKind.String)

            {

                string name = value.String.Trim();

                if (name.Equals("ground", StringComparison.OrdinalIgnoreCase)) return 1;

                if (name.Equals("my", StringComparison.OrdinalIgnoreCase)) return -1;

                if (!NumberConversions.TryStr2Int(name, out container))

                {

                    if (TryGetObject(name, out int serial)) return serial;

                    throw new NativeSubrutineException($"Unknown search container '{name}'. Use ground, backpack, an object name or a serial.");

                }

            }

            else container = NumberConversions.ToInt(value);

            // Ground() returns zero. Retain the historical Stealth -1 sentinel

            // as well, without changing compact APIs where -1 means inventory.

            return container == 0 || container == -1 ? 1 : container;

        }
```


<a id="helper-17fa6cdb215a19e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Drag`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int fromX, int fromY, int toX, int toY`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5522`.

`public void Drag(int fromX, int fromY, int toX, int toY)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.Drag`](ES-Runtime-Helpers-A#helper-ae6f7f3f0ae62883)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```


<a id="helper-13b8a975b4fcde7d"></a>
## `InjectionScript.Runtime.InjectionApiUO.EquipT`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue layer, InjectionValue type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5969`.

`public void EquipT(InjectionValue layer, InjectionValue type)`

**Resultado:** `void`.

**Condiciones:**

- `obj == 0`
- `layer.Kind == InjectionValueKind.String`

**Llamadas:**

- [`bridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`ResolveType`](ES-Runtime-Helpers-3#helper-315706dd791672f4) ([2](ES-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))
- [`SystemMessage`](ES-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`Equip`](ES-Runtime-Helpers-2#helper-22a9a43fecdb5dc9) ([2](ES-Runtime-Helpers-9#helper-9d5e9b97e85974f0) · [3](ES-Runtime-Helpers-F#helper-fc00d50d9cab870e))
- [`bridge.Equip`](ES-Runtime-Helpers-8#helper-8fc98d218995ad68)
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```


<a id="helper-1f0eda73e8f5ca13"></a>
## `InjectionScript.Runtime.InjectionApiUO.Equipt`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int layer, int type`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6157`.

`public int Equipt(int layer, int type)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.FindType`](ES-Runtime-Helpers-0#helper-045e1b40d9b8d484)
- [`bridge.Equip`](ES-Runtime-Helpers-8#helper-8fc98d218995ad68)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```


<a id="helper-199391bf84b8bf39"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`

Devuelve el valor de la expresión siguiente.

**Parámetros:** `x`, `y`, `z`, `accuracy`, `running`, `accuracyZ`, `optimized`, `stepCallback`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1304`.

`int MoveTo(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

                bool optimized = true, string stepCallback = null)`

**Resultado:** `int`.

**Resultado:** `MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback)`.

**Llamadas:** `MoveToCanonical`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveToCanonical`](ES-Runtime-Helpers-7#helper-7749288b170cd1b5): `MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
int MoveTo(int x, int y, int z, int accuracy, bool running, int accuracyZ = 255,

                bool optimized = true, string stepCallback = null)

                => MoveToCanonical(x, y, z, accuracy, running, accuracyZ, optimized, stepCallback);
```

<a id="helper-122de3509b6c7202"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1452`.

**Resultado:** `new InjectionValue(bridge.Armor)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d): [`bridge.Armor`](ES-Runtime-Helpers-0#helper-0594a655f2413d4d).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<a id="helper-1e19e43953f9ca87"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1879`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](ES-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<a id="helper-14ef9787c740ea3e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1900`.

**Resultado:** `InjectionValue.Unit`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<a id="helper-10fd624dfcfa2ea5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2119`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearJournalIgnore`](ES-Runtime-Helpers-5#helper-51362c06d1211035): `bridge.ClearJournalIgnore()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

<a id="helper-1a961101dc47b0c6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1622`.

**Resultado:** `InjectionValue.Unit`; `new InjectionValue(state.DressSpeed)`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](ES-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a id="helper-1e01ecd282c95acb"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1600`.

**Resultado:** `new InjectionValue(bridge.GetScriptName(Arg(0)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptName`](ES-Runtime-Helpers-9#helper-979764bb197ce411): `bridge.GetScriptName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getscriptname": return new InjectionValue(bridge.GetScriptName(Arg(0)));
```

<a id="helper-1cc8aa1bae70065b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1656`.

**Resultado:** `new InjectionValue(bridge.GetSkillValue(Text(0), true, false))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](ES-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<a id="helper-122342286e4d804c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1323`.

**Resultado:** `new InjectionValue(CompactGrab(arguments))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](ES-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a id="helper-1da3669ea6f4da62"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1566`.

**Resultado:** `new InjectionValue(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "ground": return new InjectionValue(0);
```

<a id="helper-17577a5a2b5bfda3"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2043`.

**Resultado:** `new InjectionValue(httpHeader)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "http_header": return new InjectionValue(httpHeader);
```

<a id="helper-1b6cddb396f31ce2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1582`.

**Resultado:** `new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)))`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsFemale`](ES-Runtime-Helpers-E#helper-e2579705171399fd): `bridge.IsFemale(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

<a id="helper-1cbb65a27becb975"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1677`.

**Resultado:** `new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`](ES-Runtime-Helpers-6#helper-64621b9650b3e924): `bridge.GetGumpCount()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

<a id="helper-14f65942d7eb6682"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1372`.

**Resultado:** `new InjectionValue(bridge.LastAttack)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastAttack`](ES-Runtime-Helpers-5#helper-51dabedd8620f36b): [`bridge.LastAttack`](ES-Runtime-Helpers-5#helper-51dabedd8620f36b).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "lastattack":

                case "wartargetid": return new InjectionValue(bridge.LastAttack);
```

<a id="helper-1d551c3e6f81d380"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1761`.

**Resultado:** `new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0))`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`](ES-Runtime-Helpers-1#helper-199391bf84b8bf39): `MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](ES-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movexy":

                    return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

<a id="helper-1e4971317e7327c9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1779`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PartySay`](ES-Runtime-Helpers-5#helper-5b4dd54cb4f3c7c1): `bridge.PartySay(Text(0), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](ES-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "partysay": bridge.PartySay(Text(0), 0); return InjectionValue.Unit;
```

<a id="helper-1da96ec3e607319a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1945`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](ES-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "readstaticsxy":
                    return new InjectionValue((bridge is IApiMapStaticsBridge mapStatics
                        ? mapStatics.ReadMapStaticsXY(Arg(0), Arg(1), Arg(2))
                        : bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))).Select(value => new InjectionValue(value)).ToArray());
```

<a id="helper-1f983c64867d67ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1902`.

**Resultado:** `InjectionValue.Unit`.

**Condiciones:** `x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setbadlocation":

                {

                    int x = Arg(0), y = Arg(1);

                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)

                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");

                    state.BadLocations.Add(x + "," + y);

                    return InjectionValue.Unit;

                }
```

<a id="helper-14d3025f2415c2b5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2076`.

**Resultado:** `InjectionValue.Unit`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.SetDress`](ES-Runtime-Helpers-C#helper-c9f216be81e799dd): `SetDress("__stealth_saved_set__")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setdress": SetDress("__stealth_saved_set__"); return InjectionValue.Unit;
```

<a id="helper-1432cb2754bd1f7b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2077`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](ES-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a id="helper-178059224763d02d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1410`.

**Resultado:** `new InjectionValue(state.MoveThroughCorner)`.

**Condiciones:** `arguments.Length > 0`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a id="helper-1114d0aca126fde8"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2992`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-17111d5c209122e5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2992`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](ES-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-1387a61308ce822c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3171`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RenameMobile`](ES-Runtime-Helpers-8#helper-86693446ce07994f): `bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "rename": bridge.RenameMobile(Arg(0, bridge.LastTarget), Text(1)); break;
```

<a id="helper-1d212f3bf5c64e7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3181`.

**Condiciones:** `arguments.Length > 1`.

**Llamadas:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](ES-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<a id="helper-1eba0520ab4ebf71"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3205`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](ES-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<a id="helper-1a75130fcbd459ed"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3228`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "shutdownwindows":

                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
```

<a id="helper-1cab56e6adce20d0"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3206`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](ES-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea): [`bridge.LastTarget`](ES-Runtime-Helpers-6#helper-66c382322d6c1cea).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a id="helper-19d7a64d56d60a30"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3226`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](ES-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<a id="helper-13f003c9fc271734"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Esta rama solo maneja el nombre de comando indicado.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3214`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGumpValue`](ES-Runtime-Helpers-E#helper-e73dfb2513a1160a): `bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](ES-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](ES-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(index + 1)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitgumpentry":

                    for (int index = 0; index + 1 < arguments.Length; index += 2)

                        bridge.SetGumpValue(-1, "textentry", Arg(index), Text(index + 1));

                    break;
```

<a id="helper-10f9deb95a1e9e5b"></a>
## `InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`

Comprueba las condiciones siguientes y devuelve el resultado indicado.

**Parámetros:** `type`, `notoriety`, `distance`, `nearest`, `maxZ`, `color`, `includeSelf`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5225`.

`private int FindFilteredMobileSerial(int type, InjectionValue notoriety, int distance, bool nearest,

            int maxZ, int color, bool includeSelf)`

**Resultado:** `int`.

**Resultado:** `mobiles.FirstOrDefault()`.

**Llamadas:** [`FilterMobiles`](ES-Runtime-Helpers-0#helper-072b21f0062ab0b3), `mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy`, `mobiles.OrderBy`, `mobiles.FirstOrDefault`.

**Condiciones:** `nearest`.

**Llamadas:**
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](ES-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](ES-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private int FindFilteredMobileSerial(int type, InjectionValue notoriety, int distance, bool nearest,

            int maxZ, int color, bool includeSelf)

        {

            IEnumerable<int> mobiles = FilterMobiles(distance, notoriety, new InjectionValue(type), maxZ, color, includeSelf);

            if (nearest)

                mobiles = mobiles.OrderBy(id => bridge.GetDistance(id)).ThenBy(id => id);

            return mobiles.FirstOrDefault();

        }
```

<a id="helper-149313f30e67ae7e"></a>
## `InjectionScript.Runtime.InjectionApiUO.GListPosName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3509`.

`public string GListPosName(int index)`

**Resultado:** `string`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```


<a id="helper-1ec5610288d63166"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetFoundedTextTimer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5744`.

`public int GetFoundedTextTimer()`

**Resultado:** `int`.

**Llamadas:**

- [`JournalEntryTime`](ES-Runtime-Helpers-6#helper-6f9bab2b0df7c587) ([2](ES-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```


<a id="helper-152c28cc9470f65f"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue x, InjectionValue y, InjectionValue index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6454`.

`public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)`

**Resultado:** `InjectionValue`.

**Llamadas:**

- [`GetStaticTileAt`](ES-Runtime-Helpers-1#helper-152c28cc9470f65f) ([2](ES-Runtime-Helpers-4#helper-46d993294172dfa2))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```


<a id="helper-1f5633265a73bcf9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Grab`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4584`.

`public int Grab()`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.RequestInteractiveGrabTarget`](ES-Runtime-Helpers-9#helper-94efdc1846dbdcf6)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```


<a id="helper-11ddd0f7e4a8abc0"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string idText`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3983`.

`public int Hidden(string idText)`

**Resultado:** `int`.

**Llamadas:**

- [`Hidden`](ES-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0) ([2](ES-Runtime-Helpers-6#helper-6c9510d369830259) · [3](ES-Runtime-Helpers-F#helper-fb1ebcc94971dab1))
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Hidden(string idText) => Hidden(GetObject(idText));
```


<a id="helper-1f4b2be49b03433e"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hide`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3331`.

`public void Hide()`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.RequestInteractiveHideTarget`](ES-Runtime-Helpers-B#helper-bfd98aef92996327)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```


<a id="helper-1e0b78a06ab57ff9"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hide`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue serial`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3338`.

`public void Hide(InjectionValue serial)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.ClientHide`](ES-Runtime-Helpers-2#helper-207c56325672a43e)
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(GetObject(serial));

        }
```


<a id="helper-19f8a4eace7437b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.Int2Hex`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4003`.

`public string Int2Hex(InjectionValue value)`

**Resultado:** `string`.

**Llamadas:**

- [`NumberConversions.ToHex`](ES-Runtime-Helpers-6#helper-622a4c7af2221548) ([2](ES-Runtime-Helpers-C#helper-ca6d04a4be1afbf0))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string Int2Hex(InjectionValue value) => NumberConversions.ToHex(NumberConversions.ToInt(value));
```


<a id="helper-1c54dea33128cbd9"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsNpc`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3859`.

`public int IsNpc(int id)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.IsNpc`](ES-Runtime-Helpers-0#helper-00a76c3e63d68c20)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```


<a id="helper-174e3f1711c255a3"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsWaterTile`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue x, InjectionValue y`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3532`.

`public int IsWaterTile(InjectionValue x, InjectionValue y)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.IsWaterTile`](ES-Runtime-Helpers-7#helper-7c40fe2ad071ff48)
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-14f838d465e5408e"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalSerial`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `int index`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5663`.

`public string JournalSerial(int index)`

**Resultado:** `string`.

**Llamadas:**

- [`bridge.JournalSerial`](ES-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```


<a id="helper-15518b60f8a79430"></a>
## `InjectionScript.Runtime.InjectionApiUO.LastTargetY`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4012`.

`public int LastTargetY()`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.GetY`](ES-Runtime-Helpers-F#helper-fdb81d8563a74fac)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```


<a id="helper-154b50b709d95991"></a>
## `InjectionScript.Runtime.InjectionApiUO.Move`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3745`.

`public int Move()`

**Resultado:** `int`.

**Condiciones:**

- `result != 0`

**Llamadas:**

- [`bridge.Move`](ES-Runtime-Helpers-5#helper-51e2f2df2f86bdb0)
- [`Timer`](ES-Runtime-Helpers-D#helper-da88028ce0608a94)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```


<a id="helper-16d312481b015d81"></a>
## `InjectionScript.Runtime.InjectionApiUO.OpenContainer`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4146`.

`public void OpenContainer(InjectionValue id)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.OpenContainer`](ES-Runtime-Helpers-8#helper-84a5017954c13902)
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void OpenContainer(InjectionValue id) => bridge.OpenContainer(GetObject(id), 0);
```


<a id="helper-13660913ea1708f6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ReceiveObjectName`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue id, InjectionValue timeout`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4145`.

`public void ReceiveObjectName(InjectionValue id, InjectionValue timeout)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.ReceiveObjectName`](ES-Runtime-Helpers-6#helper-6ede7c066513a832)
- [`GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](ES-Runtime-Helpers-9#helper-93966f714d89546d))
- [`NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(InjectionValue id, InjectionValue timeout) => bridge.ReceiveObjectName(GetObject(id), NumberConversions.ToInt(timeout));
```


<a id="helper-1127a889e367028d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`

Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.

**Parámetros:** `getter`, `names`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1060`.

`void AddInteger(Func<int> getter, params string[] names)`

**Resultado:** `void`.

**Llamadas:** `metadata.NativeSubrutineExists`, `metadata.Add`, `metadata.IntrinsicVariableExists`, `metadata.AddIntrinsicVariable`.

**Condiciones:** `!metadata.NativeSubrutineExists(name, 0)`; `!metadata.IntrinsicVariableExists(name)`.

**Llamadas:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](ES-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 0)`.
- [`InjectionScript.Runtime.Metadata.Add`](ES-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, getter))`.
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](ES-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(name)`.
- [`InjectionScript.Runtime.Metadata.AddIntrinsicVariable`](ES-Runtime-Helpers-9#helper-92036741a6b85707): `metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
void AddInteger(Func<int> getter, params string[] names)

            {

                foreach (string shortName in names)

                {

                    string name = "UO." + shortName;

                    if (!metadata.NativeSubrutineExists(name, 0))

                        metadata.Add(new NativeSubrutineDefinition(name, getter));

                    if (!metadata.IntrinsicVariableExists(name))

                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));

                }

            }
```

<a id="helper-1b7ec99ebaac6a6e"></a>
## `InjectionScript.Runtime.InjectionApiUO.TicksTarget`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `Sin parámetros.`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3604`.

`public int TicksTarget()`

**Resultado:** `int`.

**Llamadas:**

—

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```


<a id="helper-1fe1ff4b641f859e"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseAbility`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string abilityName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6138`.

`public int UseAbility(string abilityName)`

**Resultado:** `int`.

**Llamadas:**

- [`bridge.ResolveAbility`](ES-Runtime-Helpers-3#helper-3d375a1f8be97ca8)
- [`bridge.UseAbility`](ES-Runtime-Helpers-6#helper-64cbbf3b72112897)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```


<a id="helper-1dd638591e5553ef"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitMenu`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string prompt, string choice`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3484`.

`public void WaitMenu(string prompt, string choice)`

**Resultado:** `void`.

**Llamadas:**

- [`bridge.WaitMenu`](ES-Runtime-Helpers-4#helper-4f492f6405e8fa07)

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitMenu(string prompt, string choice)

            => bridge.WaitMenu(prompt, choice);
```


<a id="helper-1d8ff5e268bceb82"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue delay, InjectionValue menuCount`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3535`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount)`

**Resultado:** `int`.

**Llamadas:**

- [`WaitingForMenu`](ES-Runtime-Helpers-1#helper-1d8ff5e268bceb82) ([2](ES-Runtime-Helpers-1#helper-16bd62baa91c74d2) · [3](ES-Runtime-Helpers-4#helper-4e33d14c3de6e531) · [4](ES-Runtime-Helpers-6#helper-60bebe6b17e89fb4) · [5](ES-Runtime-Helpers-C#helper-c266c0e309441c25))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount) => WaitingForMenu(delay, menuCount, InjectionValue.Zero, new InjectionValue(string.Empty), InjectionValue.Zero);
```


<a id="helper-16bd62baa91c74d2"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3537`.

`public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName)`

**Resultado:** `int`.

**Llamadas:**

- [`WaitingForMenu`](ES-Runtime-Helpers-1#helper-1d8ff5e268bceb82) ([2](ES-Runtime-Helpers-1#helper-16bd62baa91c74d2) · [3](ES-Runtime-Helpers-4#helper-4e33d14c3de6e531) · [4](ES-Runtime-Helpers-6#helper-60bebe6b17e89fb4) · [5](ES-Runtime-Helpers-C#helper-c266c0e309441c25))

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delay, InjectionValue menuCount, InjectionValue blockMenu, InjectionValue menuName) => WaitingForMenu(delay, menuCount, blockMenu, menuName, InjectionValue.Zero);
```


<a id="helper-15de8bcbcf0cc470"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dexterity]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1032`.

**Resultado:** `bridge.Dexterity`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549): [`bridge.Dexterity`](ES-Runtime-Helpers-F#helper-f76f5f03e7989549).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Dexterity
```

<a id="helper-121f7cf3eb269d76"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetDead]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1058`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
IsDeadState
```

<a id="helper-12c2c25ce65e439f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetLife]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1103`.

**Resultado:** `bridge.GetHP(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](ES-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetHP(bridge.Self)
```

<a id="helper-1e33f9c4cfea6f7f"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStam]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Resultado:** `bridge.Stamina`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](ES-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-17490af25722c9a0"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1142`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.GetLocked(serial)`.

**Llamadas:** [`bridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3).

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](ES-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

<a id="helper-18776c6d5ec0923c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1141`.

`serial`

**Resultado:** `serial`.

**Resultado:** `bridge.Poisoned(serial)`.

**Llamadas:** [`bridge.Poisoned`](ES-Runtime-Helpers-0#helper-09f03662cd669bce).

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](ES-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

<a id="helper-1fb103c9689c01b3"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Devuelve el valor de la expresión siguiente.

**Parámetros:** Sin parámetros.

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1086`.

**Resultado:** `getter(bridge.Self)`.

**Llamadas:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): [`bridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

<a id="helper-13abd4598139e0b2"></a>
## `InjectionScript.Runtime.Metadata.TryGetNativeSubrutine`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/Metadata.cs:20`.

`public bool TryGetNativeSubrutine(string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition)`

**Resultado:** `bool`.

**Llamadas:**

- `nativeSubrutines.TryGet`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool TryGetNativeSubrutine(string name,IEnumerable<InjectionValue> arguments,out NativeSubrutineDefinition definition) => nativeSubrutines.TryGet(name,arguments,out definition);
```


<a id="helper-174f8bcec7d1d0b2"></a>
## `InjectionScript.Runtime.NativeSubrutineMetadata.Add`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `NativeSubrutineDefinition subrutineDef`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeSubrutineMetadata.cs:24`.

`public void Add(NativeSubrutineDefinition subrutineDef)`

**Resultado:** `void`.

**Condiciones:**

- `!byName.TryGetValue(subrutineDef.Name, out var arities)`
- `!arities.TryGetValue(subrutineDef.ArgumentCount, out var overloads)`

**Llamadas:**

- `subrutines.Add`
- `subrutineDef.GetSignature`
- `byName.TryGetValue`
- `byName.Add`
- `arities.TryGetValue`
- `arities.Add`
- `overloads.Add`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void Add(NativeSubrutineDefinition subrutineDef)
        {
            subrutines.Add(subrutineDef.GetSignature(), subrutineDef);
            if (!byName.TryGetValue(subrutineDef.Name, out var arities))
                byName.Add(subrutineDef.Name, arities = new Dictionary<int, List<NativeSubrutineDefinition>>());
            if (!arities.TryGetValue(subrutineDef.ArgumentCount, out var overloads))
                arities.Add(subrutineDef.ArgumentCount, overloads = new List<NativeSubrutineDefinition>());
            overloads.Add(subrutineDef);
        }
```


<a id="helper-13a639ed21dbbdd3"></a>
## `InjectionScript.Runtime.State.RuntimeDictionary.TryGet`

Ejecuta las llamadas y actualizaciones de estado indicadas.

**Parámetros:** `string name, out T value`

**Origen:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/RuntimeDictionary.cs:80`.

`public bool TryGet(string name, out T value)`

**Resultado:** `bool`.

**Llamadas:**

- `items.TryGetValue`

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public bool TryGet(string name, out T value)

        {

            lock (itemsLock)

            {

                return items.TryGetValue(name, out value);

            }

        }
```
