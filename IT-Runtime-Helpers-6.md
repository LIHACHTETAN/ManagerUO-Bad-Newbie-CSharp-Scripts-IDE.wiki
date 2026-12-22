[Українська](Runtime-Helpers-6) · [Русский](RU-Runtime-Helpers-6) · [English](EN-Runtime-Helpers-6) · [Deutsch](DE-Runtime-Helpers-6) · [Français](FR-Runtime-Helpers-6) · [Italiano](IT-Runtime-Helpers-6) · [Español](ES-Runtime-Helpers-6) · [繁體中文](ZH-TW-Runtime-Helpers-6) · [日本語](JA-Runtime-Helpers-6) · [한국어](KO-Runtime-Helpers-6)

# Funzioni ausiliarie 6

Codice interno di implementazione; non è uno script autonomo.

<a id="helper-6111a5a7de81740f"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Remove`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Listener listener`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:289`.

`private void Remove(Listener listener)`

**Risultato:** `void`.

**Condizioni:**

- `listener.Closed`

**Chiamate:**

- `listeners.Remove`
- `listener.Source.Dispose`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void Remove(Listener listener)
    {
        lock (sync) { if (listener.Closed) return; listener.Closed = true; listeners.Remove(listener); Volatile.Write(ref listenerSnapshot, listeners.ToArray()); }
        listener.Source.Dispose();
    }
```


<a id="helper-63341463bcc61a9e"></a>
## `ClassicUO.CSharp.CSharpCallbacks.RemoveState`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:438`.

`private void RemoveState(string name)`

**Risultato:** `void`.

**Chiamate:**

- `stateEvents.Remove`
- `.Dispose`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void RemoveState(string name)
    {
        StateEvent? state;
        lock (sync)
        {
            if (stateEvents.Remove(name, out state) && state.Subscription is null)
                PublishPolledStates();
        }
        state?.Subscription?.Dispose();
    }
```


<a id="helper-649858299f5d1016"></a>
## `ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptEngine.cs:211`.

`internal static void VerifyActive()`

**Risultato:** `void`.

**Condizioni:**

- `CurrentFinalization.Value?.IsActive == true`

**Chiamate:**

- `.Verify`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static void VerifyActive()
    {
        Current.Value?.Verify();
        if (CurrentFinalization.Value?.IsActive == true)
            throw new InvalidOperationException("Game API calls are unavailable from a CLR finalizer.");
    }
```


<a id="helper-6490cb9fa0e2ade4"></a>
## `ClassicUO.Configuration.ProfileManager.EncodePathSegment`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string value`

**Origine:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:332`.

`private static string EncodePathSegment(string value)`

**Risultato:** `string`.

**Condizioni:**

- `string.IsNullOrWhiteSpace(value)`
- `windowsInvalid || windowsTrimmedAtEnd`
- `baseName.Equals("CON", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("PRN", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("AUX", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("NUL", StringComparison.OrdinalIgnoreCase)

                || baseName.Length == 4

                && (baseName.StartsWith("COM", StringComparison.OrdinalIgnoreCase)

                    || baseName.StartsWith("LPT", StringComparison.OrdinalIgnoreCase))

                && baseName[3] is >= '1' and <= '9'`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `IsWindowsTrimmedSuffix`
- `builder.Append('~').Append`
- `builder.Append`
- `((int)character).ToString`
- `builder.ToString`
- `result.Split`
- `baseName.Equals`
- `baseName.StartsWith`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string EncodePathSegment(string value)

        {

            if (string.IsNullOrWhiteSpace(value))

                return "UnknownServer";



            var builder = new StringBuilder(value.Length);



            for (int index = 0; index < value.Length; index++)

            {

                char character = value[index];

                bool windowsInvalid = character < 32

                                      || character is '<' or '>' or ':' or '"' or '/' or '\\' or '|' or '?' or '*' or '~';

                bool windowsTrimmedAtEnd = (character == '.' || character == ' ')

                                           && IsWindowsTrimmedSuffix(value, index);



                if (windowsInvalid || windowsTrimmedAtEnd)

                    builder.Append('~').Append(((int)character).ToString("X4"));

                else

                    builder.Append(character);

            }



            string result = builder.Length == 0 ? "UnknownServer" : builder.ToString();

            string baseName = result.Split('.')[0];



            if (baseName.Equals("CON", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("PRN", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("AUX", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("NUL", StringComparison.OrdinalIgnoreCase)

                || baseName.Length == 4

                && (baseName.StartsWith("COM", StringComparison.OrdinalIgnoreCase)

                    || baseName.StartsWith("LPT", StringComparison.OrdinalIgnoreCase))

                && baseName[3] is >= '1' and <= '9')

            {

                result = "~005F" + result;

            }



            return result;

        }
```


<a id="helper-6051ff22f14bcce9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1706`.

`public void ActivateHandle()`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `SDL3.SDL.SDL_RaiseWindow`
- [`RequireGameView`](IT-Runtime-Helpers-3#helper-33453f381be53e7c)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => Invoke(() =>
        {
            if (_world.SessionControl == null)
                SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle);
            else if (_world.UoAssist.DetachedView?.TryRaise() != true)
                throw new InvalidOperationException("ActivateHandle requires an open graphical ClassicUO window. Open it in Manager.");
        });
```


<a id="helper-6aed3108867cf0c8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2339`.

`public void AddChatUserIgnore(string name)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void AddChatUserIgnore(string name) => Invoke(() => _world.Journal.AddBadNewbieIgnoredUser(name));
```


<a id="helper-62800ff204dc86e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string caption, string item, bool persistent`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:726`.

`public void AddMenuHook(string caption, string item, bool persistent)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.AddMenuHook`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void AddMenuHook(string caption, string item, bool persistent)
        {
            var owner = CaptureMenuHookOwner();
            Invoke(() => _manager.AddMenuHook(caption, item, persistent, owner));
        }
```


<a id="helper-6b064fd7a70d83c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int uiWindowType, int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3284`.

`public void CloseClientWindow(int uiWindowType, int id)`

**Risultato:** `void`.

**Condizioni:**

- `uiWindowType == 2`
- `uiWindowType == 0`
- `uiWindowType == 3`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.CharacterPanels.Profile`
- `.Close`
- `_world.NativePopups.Close`
- `_world.Containers.Close`
- `UIManager.Gumps.Where(gump => !gump.IsDisposed

                         && gump.LocalSerial == unchecked((uint)id) && MatchesType(gump)).ToArray`
- `UIManager.Gumps.Where`
- `MatchesType`
- `gump.Dispose`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void CloseClientWindow(int uiWindowType, int id) => Invoke(() =>
        {
            if (uiWindowType == 2) _world.CharacterPanels.Profile(unchecked((uint)id))?.Close(true);
            if (uiWindowType == 0) _world.NativePopups.Close(SessionPopupKind.Paperdoll, unchecked((uint)id));
            if (uiWindowType == 3) _world.Containers.Close(unchecked((uint)id));
            bool MatchesType(Gump gump) => uiWindowType switch
            {
                0 => gump is PaperDollGump,
                1 => gump is StatusGumpBase,
                2 => gump is ProfileGump,
                3 => gump is ContainerGump,
                _ => false
            };

            foreach (Gump gump in UIManager.Gumps.Where(gump => !gump.IsDisposed
                         && gump.LocalSerial == unchecked((uint)id) && MatchesType(gump)).ToArray())
                gump.Dispose();
            if ((uint)uiWindowType <= 3)
                _world.NotifyDetachedUiClose(new(DetachedUiKind.Window, unchecked((uint)id), (uint)uiWindowType));
        });
```


<a id="helper-62e3ccc8649eaeef"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int tradeNumber`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:318`.

`public int ConfirmTrade(int tradeNumber)`

**Risultato:** `int`.

**Condizioni:**

- `gump == null`
- `!gump.ImAccepting`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](IT-Runtime-Helpers-5#helper-5bafb347c49475d6)
- [`GameActions.AcceptTrade`](IT-Runtime-Helpers-5#helper-5679cb0a82d26ca2)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ConfirmTrade(int tradeNumber) => Invoke(() =>

        {

            ISessionTrade gump = FindNumberedTrade(tradeNumber);

            if (gump == null) return 0;

            if (!gump.ImAccepting)

            {

                gump.ImAccepting = true;

                GameActions.AcceptTrade(gump.ID1, true);

            }

            return 1;

        });
```


<a id="helper-63d13feedcdef39f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3153`.

`public int ContainerOf(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```


<a id="helper-6ddf430c0f72b0fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Control control`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4575`.

`private static string DescribeControl(Control control)`

**Risultato:** `string`.

**Condizioni:**

- `control is SessionGumpControl logical`
- `control is Button button`
- `control is Checkbox checkbox`

**Chiamate:**

- `logical.Describe`
- `control.GetType`
- [`GetControlText`](IT-Runtime-Helpers-2#helper-2b37a5768fb80c90)
- `string.IsNullOrWhiteSpace`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string DescribeControl(Control control)

        {

            if (control is SessionGumpControl logical) return logical.Describe();

            string common = $"{control.GetType().Name} page={control.Page} id=0x{control.LocalSerial:X8} "

                + $"x={control.X} y={control.Y} width={control.Width} height={control.Height}";



            if (control is Button button)

            {

                return common + $" ButtonID={button.ButtonID} action={button.ButtonAction} toPage={button.ToPage} "

                    + $"normal=0x{button.ButtonGraphicNormal:X4} pressed=0x{button.ButtonGraphicPressed:X4} over=0x{button.ButtonGraphicOver:X4}";

            }



            if (control is Checkbox checkbox)

            {

                string kind = checkbox is RadioButton ? "RadioButton" : "Checkbox";

                return $"{kind} page={control.Page} ID={control.LocalSerial} x={control.X} y={control.Y} "

                    + $"checked={checkbox.IsChecked} inactive=0x{checkbox.InactiveGraphic:X4} active=0x{checkbox.ActiveGraphic:X4}";

            }



            string text = GetControlText(control);

            return string.IsNullOrWhiteSpace(text) ? common : common + $" text={text}";

        }
```


<a id="helper-69fd37d20bf83ac7"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string subrutineName`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3138`.

`public void Exec(string subrutineName)`

**Risultato:** `void`.

**Chiamate:**

- `_manager.RunNamedProcedureFromScript`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Exec(string subrutineName)

        {

            _manager.RunNamedProcedureFromScript(subrutineName, _csharpGlobals?.Cancellation ?? _cancellationToken);

        }
```


<a id="helper-6cb9ba66923a2017"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:235`.

`public int GetDropDelay()`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetDropDelay() => State.GrabDelay;
```


<a id="helper-6bd5b8fe6baef9ce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:651`.

`public int GetFlags(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```


<a id="helper-64621b9650b3e924"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3227`.

`public int GetGumpCount()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```


<a id="helper-6fdb3556f671bdc9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3237`.

`public int GetGumpSerial(int index)`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```


<a id="helper-6f6c1fa4aa5de610"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:353`.

`public string GetScriptPath(int index)`

**Risultato:** `string`.

**Chiamate:**

- `_manager.GetScriptPath`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetScriptPath(int index) => _manager.GetScriptPath(index);
```


<a id="helper-616d12b4b218ed3e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write16`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `buffer`, `offset`, `value`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3914`.

`static void Write16(byte[] buffer, int offset, int value)`

**Risultato:** `void`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
static void Write16(byte[] buffer, int offset, int value)

            {

                buffer[offset] = (byte)value;

                buffer[offset + 1] = (byte)(value >> 8);

            }
```

<a id="helper-645bfb722a27829f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1436`.

`public int[] GetWaitTargetQueue()`

**Risultato:** `int[]`.

**Chiamate:**

- `_manager.GetPendingTargetSerials`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```


<a id="helper-6a5f444900d40366"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2341`.

`public int JournalEntryCount()`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```


<a id="helper-65c6654762b535b4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2342`.

`public int JournalMatchCount()`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int JournalMatchCount() => _journalMatchCount;
```


<a id="helper-66c382322d6c1cea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:178`.

`public int LastTarget`

**Risultato:** `int`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int LastTarget => Invoke(() => (int)_world.TargetManager.LastTargetInfo.Serial);
```


<a id="helper-6b1024548571bd2e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1438`.

`public int[] LastTile()`

**Risultato:** `int[]`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int[] LastTile() => Invoke(() =>

        {

            LastTargetInfo info = _world.TargetManager.LastTargetInfo;

            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };

        });
```


<a id="helper-6305c09aff24a0c3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`

Restituisce il valore dell’espressione seguente.

**Parametri:** `x`, `y`, `z`, `accuracy`, `running`, `staminaThreshold`, `openDoor`, `throughCorner`, `throughNpcs`, `heuristicMultiplier`, `turnCost`, `exitOnDisconnect`, `accuracyZ`, `optimized`, `betweenTwoCorners`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1798`.

`public int MoveTo(int x, int y, int z, int accuracy, bool running, int staminaThreshold,

            bool openDoor, bool throughCorner, bool throughNpcs, int heuristicMultiplier,

            int turnCost, bool exitOnDisconnect, int accuracyZ = 255, bool optimized = true,

            bool betweenTwoCorners = false)`

**Risultato:** `int`.

**Chiamate:** [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49)).

Codice interno di implementazione; non è uno script autonomo.

[`Pathfinder.WalkTo`](IT-Runtime-Rev3-MoveXY#walk-to)

```csharp INTERNALIMPLEMENTATION
public int MoveTo(int x, int y, int z, int accuracy, bool running, int staminaThreshold,
            bool openDoor, bool throughCorner, bool throughNpcs, int heuristicMultiplier,
            int turnCost, bool exitOnDisconnect, int accuracyZ = 255, bool optimized = true,
            bool betweenTwoCorners = false) => Invoke(() =>
        {
            if (_world.Player == null) return 0;
            _manager.StopFollowing();
            Pathfinder pathfinder = _world.Player.Pathfinder;
            bool started = pathfinder.WalkTo(
                x,
                y,
                z,
                Math.Clamp(accuracy, 0, 20),
                running,
                Math.Max(0, staminaThreshold),
                openDoor,
                throughCorner,
                throughNpcs,
                Math.Max(1, heuristicMultiplier),
                Math.Max(0, turnCost),
                exitOnDisconnect,
                Math.Clamp(accuracyZ, 0, 255),
                optimized,
                betweenTwoCorners,
                ScriptPathObstacles.Create(_csharpState, this), incremental: true, moveLimit: MovementDistanceLimit,
                scriptState: _csharpState, retryBlocked: true);
            if (started)
            {
                _lastMovementPathfinder = pathfinder;
                _lastMovementPlayer = _world.Player;
                _lastMovementMap = _world.Map;
                _lastMovementMapIndex = _world.MapIndex;
                Interlocked.Exchange(ref _lastMovementRequestId, pathfinder.AutoWalkRequestGeneration);
                _pathCancellation.Unregister();
                long generation = pathfinder.AutoWalkGeneration;
                if (pathfinder.AutoWalking)
                    _pathCancellation = _cancellationToken.Register(() => _manager.ReleaseScriptMovement(pathfinder, generation));
            }
            return started ? 1 : 0;
        });
```

<a id="helper-6ede7c066513a832"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReceiveObjectName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id, int delay`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1634`.

`public void ReceiveObjectName(int id, int delay)`

**Risultato:** `void`.

**Chiamate:**

- [`Click`](IT-Runtime-Helpers-C#helper-c79de219abf1a936)
- `Stopwatch.StartNew`
- `Math.Max`
- `string.IsNullOrEmpty`
- [`GetName`](IT-Runtime-Helpers-8#helper-85a5bc26826c730b)
- [`Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ReceiveObjectName(int id, int delay)

        {

            Click(id);

            var elapsed = Stopwatch.StartNew();

            while (elapsed.ElapsedMilliseconds < Math.Max(0, delay) && string.IsNullOrEmpty(GetName(id)))

                Wait((int)Math.Min(25, Math.Max(1L, delay - elapsed.ElapsedMilliseconds)));

        }
```


<a id="helper-6289b0b09ce205e6"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:330`.

`public void RequestVirtuesGump()`

**Risultato:** `void`.

**Condizioni:**

- `_world.Player != null`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.ReplyGump`](IT-Runtime-Helpers-5#helper-5c6fbbe504e8a953)
- `Array.Empty<Tuple<ushort, string>>`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RequestVirtuesGump() => Invoke(() =>

        {

            if (_world.Player != null)

                GameActions.ReplyGump(_world.Player, 0x000001CD, 0x00000001, new[] { _world.Player.Serial }, Array.Empty<Tuple<ushort, string>>());

        });
```


<a id="helper-6be4382124394f57"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int gumpId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4528`.

`private Gump ResolveGumpUnsafe(int gumpId)`

**Risultato:** `Gump`.

**Condizioni:**

- `gumpId == -1`

**Chiamate:**

- [`ServerGumpsUnsafe`](IT-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `gumps.LastOrDefault`
- `gumps.FirstOrDefault`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private Gump ResolveGumpUnsafe(int gumpId)

        {

            List<Gump> gumps = ServerGumpsUnsafe();

            if (gumpId == -1)

            {

                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();

            }

            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)

                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);

        }
```


<a id="helper-634885cbcef1df94"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:775`.

`public int SelectContainer()`

**Risultato:** `int`.

**Chiamate:**

- [`SelectObject`](IT-Runtime-Helpers-D#helper-d44a4e220647ecf6)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SelectContainer() => SelectObject() is Item item ? (int)item.Serial : 0;
```


<a id="helper-602536a93282a34d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendServerSpeech`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string command, string message`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1734`.

`private void SendServerSpeech(string command, string message)`

**Risultato:** `void`.

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `GameActions.Say`
- [`ReportStatus`](IT-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private void SendServerSpeech(string command, string message) => Invoke(() =>

        {

            GameActions.Say(message ?? string.Empty, allowBadNewbieCommand: SCRIPT_SAY_ALLOW_BADNEWBIE_COMMAND);

            ReportStatus($"{command} delivered through ClassicUO server speech");

        });
```


<a id="helper-6daa5764082c0242"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string path`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:356`.

`public int StartScript(string path)`

**Risultato:** `int`.

**Chiamate:**

- `_manager.StartScript`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int StartScript(string path) => _manager.StartScript(path);
```


<a id="helper-6396faf76b8c66a5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToClassicUOCastIndex`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int spellId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2572`.

`internal static int ToClassicUOCastIndex(int spellId)`

**Risultato:** `int`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal static int ToClassicUOCastIndex(int spellId) => spellId;
```


<a id="helper-6b38f21c5f61455d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id, int amount, int destination, int x, int y, int z`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1482`.

`private bool TryMoveItemRequest(int id, int amount, int destination, int x, int y, int z)`

**Risultato:** `bool`.

**Chiamate:**

- [`TryMoveItemRequest`](IT-Runtime-Helpers-6#helper-6b38f21c5f61455d)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private bool TryMoveItemRequest(int id, int amount, int destination, int x, int y, int z)
            => TryMoveItemRequest(_world, id, amount, destination, x, y, z, ignoreDistanceCheck: State.IgnoreDistanceCheck);
```


<a id="helper-64cbbf3b72112897"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int abilityId`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2605`.

`public int UseAbility(int abilityId)`

**Risultato:** `int`.

**Condizioni:**

- `_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length`
- `abilityId == primary`
- `abilityId == secondary`

**Chiamate:**

- [`Invoke`](IT-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](IT-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UsePrimaryAbility`](IT-Runtime-Helpers-2#helper-22a8303679c3cd2e)
- [`GameActions.UseSecondaryAbility`](IT-Runtime-Helpers-B#helper-b9fcdf6fcf0df505)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => Invoke(() =>

        {

            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)

                return 0;



            int primary = (byte)_world.Player.Abilities[0] & 0x7F;

            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;

            if (abilityId == primary)

            {

                GameActions.UsePrimaryAbility(_world);

                return 1;

            }

            if (abilityId == secondary)

            {

                GameActions.UseSecondaryAbility(_world);

                return 1;

            }

            return 0;

        });
```


<a id="helper-6910f60fa9266472"></a>
## `ClassicUO.Game.Managers.BadNewbieIdeToolBuffers.AppendOutput`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `scriptKey`, `text`, `alreadyInJournal`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieIdeToolBuffers.cs:224`.

`internal void AppendOutput(string scriptKey, string text, bool alreadyInJournal = false)`

**Risultato:** `void`.

**Chiamate:**

- `_output.Add`
- `_clock`
- `NormalizeKey`
- `NormalizeText`
- `TrimOldest`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void AppendOutput(string scriptKey, string text, bool alreadyInJournal = false)
        {
            lock (_sync)
            {
                _output.Add(new BadNewbieOutputEntry
                {
                    Sequence = ++_sequence,
                    Timestamp = _clock(),
                    ScriptKey = NormalizeKey(scriptKey),
                    Text = NormalizeText(text),
                    AlreadyInJournal = alreadyInJournal
                });
                TrimOldest(_output);
                _cachedOutputTail = null;
                var entry = _output[^1];
                if (!alreadyInJournal)
                    AppendJournalLocked(entry.Sequence, entry.Timestamp, entry.ScriptKey,
                        entry.ScriptKey, "info", entry.Text);
                _revision++;
            }
        }
```


<a id="helper-6d69523cc2d50ec1"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.InvokeOnGameThread`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Action callback, CancellationToken cancellationToken`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3993`.

`internal void InvokeOnGameThread(Action callback, CancellationToken cancellationToken)`

**Risultato:** `void`.

**Chiamate:**

- [`InvokeOnGameThread`](IT-Runtime-Helpers-6#helper-6d69523cc2d50ec1) ([2](IT-Runtime-Helpers-7#helper-72227f05419d5088))
- `callback`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void InvokeOnGameThread(Action callback, CancellationToken cancellationToken)

        {

            InvokeOnGameThread(() =>

            {

                callback();

                return true;

            }, cancellationToken);

        }
```


<a id="helper-65f88d035ec49dae"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.PauseResumeScript`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3221`.

`internal void PauseResumeScript(int index)`

**Risultato:** `void`.

**Condizioni:**

- `script == null`

**Chiamate:**

- [`ElementAt`](IT-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](IT-Runtime-Helpers-5#helper-5a80738326fc1656)
- `script.ToggleManualPause`
- [`MarkRuntimeStateChanged`](IT-Runtime-Helpers-7#helper-7beb168b26946777)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void PauseResumeScript(int index)

        {

            BadNewbieRunningScript script = ElementAt(RunningScripts(), index);

            if (script == null)

                return;



            script.ToggleManualPause();

            MarkRuntimeStateChanged();

        }
```


<a id="helper-6b9eab740c7de9ea"></a>
## `ClassicUO.Game.Managers.BadNewbieInjectionManager.SetStatus`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string text, string scriptKey = null`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4268`.

`internal void SetStatus(string text, string scriptKey = null)`

**Risultato:** `void`.

**Condizioni:**

- `!IsScriptPublicationCurrent(scriptKey)`

**Chiamate:**

- `IsScriptPublicationCurrent`
- `Volatile.Write`
- `PublishStatus`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void SetStatus(string text, string scriptKey = null, bool alreadyInJournal = false)
        {
            if (!IsScriptPublicationCurrent(scriptKey))
                return;
            Volatile.Write(ref _statusPriority, 1);
            PublishStatus(text, scriptKey, alreadyInJournal);
        }
```


<a id="helper-63ed1fa127b36fd3"></a>
## `ClassicUO.Game.SerialHelper.IsMobile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `uint serial`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:16`.

`public static bool IsMobile(uint serial)`

**Risultato:** `bool`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsMobile(uint serial)
        {
            return serial > 0 && serial < 0x40000000;
        }
```


<a id="helper-6083e6b415a34ec0"></a>
## `ClassicUO.Game.World.ChangeSeason`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Season season, int music`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/World.cs:432`.

`public void ChangeSeason(Season season, int music)`

**Risultato:** `void`.

**Condizioni:**

- `audio != null && (currentMusic == null || currentMusic.Index == audio.LoginMusicIndex)`

**Chiamate:**

- [`Map.GetUsedChunks`](IT-Runtime-Helpers-8#helper-805ba208dabe069d)
- `.GetHeadObject`
- `obj.UpdateGraphicBySeason`
- `.GetCurrentMusic`
- `audio.PlayMusic`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ChangeSeason(Season season, int music)

        {

            Season = season;



            foreach (Chunk chunk in Map.GetUsedChunks())

            {

                for (int x = 0; x < 8; x++)

                {

                    for (int y = 0; y < 8; y++)

                    {

                        for (GameObject obj = chunk?.GetHeadObject(x, y); obj != null; obj = obj.TNext)

                        {

                            obj.UpdateGraphicBySeason();

                        }

                    }

                }

            }



            //TODO(deccer): refactor this out into _audioPlayer.PlayMusic(...)

            var audio = Client.Game?.Audio;

            UOMusic currentMusic = audio?.GetCurrentMusic();

            if (audio != null && (currentMusic == null || currentMusic.Index == audio.LoginMusicIndex))

            {

                audio.PlayMusic(music, false);

            }

        }
```


<a id="helper-62767f59c1ed5eff"></a>
## `InjectionScript.Runtime.InjectionApi.GetWord`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string value,int wordIndex`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:41`.

`private static string GetWord(string value,int wordIndex)`

**Risultato:** `string`.

**Chiamate:**

- [`GetWord`](IT-Runtime-Helpers-4#helper-43a601d890170d61) ([2](IT-Runtime-Helpers-6#helper-62767f59c1ed5eff))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```


<a id="helper-64929a41121b2aea"></a>
## `InjectionScript.Runtime.InjectionApi.SplitWords`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string value,string delimiter`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:36`.

`private static string[] SplitWords(string value,string delimiter)`

**Risultato:** `string[]`.

**Chiamate:**

- `string.IsNullOrEmpty`
- `value.Split`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitWords(string value,string delimiter)
        {
            value=value??string.Empty;
            return string.IsNullOrEmpty(delimiter)||delimiter==" "?value.Split((char[])null,StringSplitOptions.RemoveEmptyEntries):value.Split(new[]{delimiter},StringSplitOptions.RemoveEmptyEntries);
        }
```


<a id="helper-6ae8d30e9c9f4c69"></a>
## `InjectionScript.Runtime.InjectionApiUO.CalculateDirection`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int fromX, int fromY, int toX, int toY`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2951`.

`private static int CalculateDirection(int fromX, int fromY, int toX, int toY)`

**Risultato:** `int`.

**Condizioni:**

- `dx == 0 && dy == 0`
- `dx == 0`
- `dy == 0`
- `dx > 0`

**Chiamate:**

- `Math.Sign`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static int CalculateDirection(int fromX, int fromY, int toX, int toY)

        {

            int dx = Math.Sign(toX - fromX);

            int dy = Math.Sign(toY - fromY);

            if (dx == 0 && dy == 0) return 100;

            if (dx == 0) return dy < 0 ? 0 : 4;

            if (dy == 0) return dx > 0 ? 2 : 6;

            if (dx > 0) return dy < 0 ? 1 : 3;

            return dy > 0 ? 5 : 7;

        }
```


<a id="helper-6a29afe700d3139b"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5201`.

`private int CompactAttackNearest(InjectionValue[] values)`

**Risultato:** `int`.

**Condizioni:**

- `!TryResolveClassRules(classMask, out EquipmentClassRule[] rules)`
- `serial != 0`

**Chiamate:**

- [`ResolveCompactDistance`](IT-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`bridge.GetFindDistance`](IT-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- [`ResolveCompactMaxZ`](IT-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`bridge.GetFindVertical`](IT-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- [`ToBoolean`](IT-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`TryResolveClassRules`](IT-Runtime-Helpers-D#helper-da19ac93a6652c26)
- [`FilterMobiles`](IT-Runtime-Helpers-0#helper-072b21f0062ab0b3)
- [`SelectClassCandidate`](IT-Runtime-Helpers-E#helper-e9ff9bad10c36020)
- [`bridge.Attack`](IT-Runtime-Helpers-5#helper-518f157dcd908488)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int CompactAttackNearest(InjectionValue[] values)

        {

            InjectionValue notoriety = values[0];

            int distance = values.Length > 1 ? ResolveCompactDistance(values[1]) : bridge.GetFindDistance();

            InjectionValue body = values.Length > 2 ? values[2] : InjectionValue.MinusOne;

            int maxZ = values.Length > 3 ? ResolveCompactMaxZ(values[3]) : bridge.GetFindVertical();

            bool nearest = values.Length <= 4 || ToBoolean(values[4]);

            int color = values.Length > 5 ? NumberConversions.ToInt(values[5]) : -1;

            InjectionValue classMask = values.Length > 6 ? values[6] : default(InjectionValue);

            bool aliveOnly = values.Length > 7 && ToBoolean(values[7]);

            bool visibleOnly = values.Length > 8 && ToBoolean(values[8]);



            // Resolve once, before any attack. A misspelled/undefined class must

            // never degrade into an unrestricted search or a name substring match.

            if (!TryResolveClassRules(classMask, out EquipmentClassRule[] rules))

                return 0;

            IEnumerable<int> mobiles = FilterMobiles(distance, notoriety, body, maxZ, color, false,

                false, aliveOnly, visibleOnly);

            int serial = SelectClassCandidate(mobiles, rules, nearest);

            if (serial != 0)

                bridge.Attack(serial);

            return serial;

        }
```


<a id="helper-6f273751a0c1e46f"></a>
## `InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue[] values`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3290`.

`private int CompactWaitGump(InjectionValue[] values)`

**Risultato:** `int`.

**Condizioni:**

- `values == null || values.Length == 0`
- `bridge is IApiGumpAutomation automation`
- `value.Kind == InjectionValueKind.Array`
- `CompactWaitGump(value.Array) == 0`

**Chiamate:**

- [`CollectGumpButtons`](IT-Runtime-Helpers-4#helper-4dcd733ce7a28781)
- `automation.QueueGumpButtons`
- `buttons.ToArray`
- [`CompactWaitGump`](IT-Runtime-Helpers-6#helper-6f273751a0c1e46f)
- `(value.String ?? string.Empty).Contains`
- `(value.String ?? string.Empty)

                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`
- `(value.String ?? string.Empty)

                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`
- `(value.String ?? string.Empty)

                        .Split`
- `part.Trim`
- `NumberConversions.ToInt`
- `bridge.WaitGumpSelect`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int CompactWaitGump(InjectionValue[] values)

        {

            if (values == null || values.Length == 0)

                throw new NativeSubrutineException("UO.WaitGump requires at least one trigger/button id.");



            if (bridge is IApiGumpAutomation automation)

            {

                var buttons = new List<int>();

                CollectGumpButtons(values, buttons);

                automation.QueueGumpButtons(buttons.ToArray());

                return 1;

            }



            foreach (InjectionValue value in values)

            {

                if (value.Kind == InjectionValueKind.Array)

                {

                    if (CompactWaitGump(value.Array) == 0)

                        return 0;

                    continue;

                }



                if (value.Kind == InjectionValueKind.String

                    && ((value.String ?? string.Empty).Contains('|') || (value.String ?? string.Empty).Contains(',')))

                {

                    InjectionValue[] nested = (value.String ?? string.Empty)

                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray();

                    if (CompactWaitGump(nested) == 0)

                        return 0;

                    continue;

                }



                int triggerId = NumberConversions.ToInt(value);

                if (bridge.WaitGumpSelect(triggerId, 30_000) == 0)

                    return 0;

            }

            return 1;

        }
```


<a id="helper-690790caec713dac"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertLayer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string layer`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6657`.

`private int ConvertLayer(string layer)`

**Risultato:** `int`.

**Condizioni:**

- `layerNameToNumber.TryGetValue((layer ?? string.Empty).Trim(), out int value)`

**Chiamate:**

- `layerNameToNumber.TryGetValue`
- `(layer ?? string.Empty).Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ConvertLayer(string layer)

        {

            if (layerNameToNumber.TryGetValue((layer ?? string.Empty).Trim(), out int value))

                return value;

            throw new NativeSubrutineException($"Unknown equipment layer '{layer}'. Use a documented layer such as Rhand, Lhand, Helmet, Necklace, Backpack, Robe, Legs, or Mount.");

        }
```


<a id="helper-6ce6cdfa7c2b072f"></a>
## `InjectionScript.Runtime.InjectionApiUO.ConvertMoveDestination`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue containerId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6613`.

`private int ConvertMoveDestination(InjectionValue containerId)`

**Risultato:** `int`.

**Condizioni:**

- `containerId.Kind != InjectionValueKind.String && containerId.Kind != InjectionValueKind.Integer`

**Chiamate:**

- [`NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `.Trim`
- [`ResolveTransferDestination`](IT-Runtime-Helpers-2#helper-2fdb8b9792e2fa57)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ConvertMoveDestination(InjectionValue containerId)

        {

            if (containerId.Kind != InjectionValueKind.String && containerId.Kind != InjectionValueKind.Integer)

                throw new NativeSubrutineException("A move destination must be an object name or serial ID.");

            // Preserve the legacy -1 backpack selector. Resolve names before

            // lifting: a misspelled or unset container must never become ground.

            bool backpack = containerId.Kind == InjectionValueKind.Integer

                ? containerId.Integer == -1

                : NumberConversions.TryStr2Int(containerId.String?.Trim() ?? string.Empty, out int literal) && literal == -1;

            return ResolveTransferDestination(backpack ? new InjectionValue("backpack") : containerId, allowGround: true);

        }
```


<a id="helper-65026387df1d63d1"></a>
## `InjectionScript.Runtime.InjectionApiUO.Count`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5460`.

`public int Count(InjectionValue type)`

**Risultato:** `int`.

**Chiamate:**

- [`Count`](IT-Runtime-Helpers-3#helper-3a9452d01780895a) ([2](IT-Runtime-Helpers-6#helper-65026387df1d63d1) · [3](IT-Runtime-Helpers-7#helper-73a4608ab82c8f8d) · [4](IT-Runtime-Helpers-8#helper-86286c7d9d442e61))
- [`ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4) ([2](IT-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```


<a id="helper-64562784cdf6cc56"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string text`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5653`.

`public void DeleteJournal(string text)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.DeleteJournal`](IT-Runtime-Helpers-0#helper-000a66f823614c20) ([2](IT-Runtime-Helpers-F#helper-fda6a446931d9cc3))
- [`SelectJournalEntry`](IT-Runtime-Helpers-F#helper-f235666fb4823fd4)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(string text)

        {

            bridge.DeleteJournal(text);

            SelectJournalEntry(null);

        }
```


<a id="helper-685209be526cb232"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteObject`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4025`.

`public void DeleteObject(string name)`

**Risultato:** `void`.

**Condizioni:**

- `objects.TryGet(name, out int value)`

**Chiamate:**

- `objects.TryGet`
- `objects.Remove`
- [`SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```


<a id="helper-6661e4bc264dabb5"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`

Restituisce il valore dell’espressione seguente.

**Parametri:** `index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1223`.

`string Text(int index)`

**Risultato:** `string`.

**Risultato:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**Chiamate:** `arguments[index].ToString`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-6a597fd08c5390b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1310`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-66e07c7a9ac06227"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1362`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](IT-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "autobuyex":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<a id="helper-6adf0f3d34b02c99"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1628`.

**Risultato:** `new InjectionValue(bridge.CancelTrade(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](IT-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<a id="helper-683a7c75997f0e48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1382`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](IT-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<a id="helper-65b6dee44d64cb21"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1643`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](IT-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](IT-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<a id="helper-6abed0424b1dcdf9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1705`.

**Risultato:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](IT-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](IT-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<a id="helper-6a2694280753a353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2092`.

`new []`

**Risultato:** `[]`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](IT-Runtime-Helpers-3#helper-3422af6b90270cdd): [`bridge.ClientPath`](IT-Runtime-Helpers-3#helper-3422af6b90270cdd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e): [`bridge.CurrentProfilePath`](IT-Runtime-Helpers-0#helper-03791d9cd245078e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](IT-Runtime-Helpers-0#helper-0b4808ae21b970c2): [`bridge.GameServerAddress`](IT-Runtime-Helpers-0#helper-0b4808ae21b970c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](IT-Runtime-Helpers-7#helper-7e99ac1c31c5224d): [`bridge.GameServerPort`](IT-Runtime-Helpers-7#helper-7e99ac1c31c5224d).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<a id="helper-69f8cd050831ea82"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1552`.

**Risultato:** `new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](IT-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<a id="helper-6813cf6c5db7e5e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1665`.

**Risultato:** `new InjectionValue(bridge.GetActiveAbility())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](IT-Runtime-Helpers-5#helper-5f723db2a74adbab): `bridge.GetActiveAbility()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<a id="helper-6d2cfed2c462cfe9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1668`.

**Risultato:** `StringArray(bridge.GetMenuItems(Text(0), false))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](IT-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](IT-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<a id="helper-6a1f49a0b42e2c49"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2006`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](IT-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<a id="helper-63120908418238ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1349`.

**Risultato:** `new InjectionValue(InJournal(Text(0)))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](IT-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a id="helper-6d0780633fdeb8be"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2132`.

**Risultato:** `new InjectionValue(selectedJournalEntry?.Color ?? 0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<a id="helper-66a58ac13d344457"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1612`.

**Risultato:** `new InjectionValue(ReadPredictedCoordinate(1))`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](IT-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<a id="helper-64030c7faa9d8334"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1672`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](IT-Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-647432a633a9e16d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1433`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<a id="helper-6ecae46e8bf2dcf7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1733`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](IT-Runtime-Helpers-5#helper-5d3d2d95f9f743bd): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-6111d2cfd43a168b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1371`.

**Risultato:** `new InjectionValue(bridge.GetTargetCursorId())`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](IT-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<a id="helper-6bae7e7fb796a47e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1326`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-6861951d616d7bd1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1759`.

**Risultato:** `InjectionValue.Unit`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](IT-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<a id="helper-65df593943a129e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1720`.

**Risultato:** `new InjectionValue(bridge.WaitUntilTargeting(Arg(0)))`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](IT-Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<a id="helper-6e37075a9fed271e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1445`.

**Risultato:** `new InjectionValue(bridge.Weight)`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](IT-Runtime-Helpers-B#helper-ba8d744b2c98ef05): [`bridge.Weight`](IT-Runtime-Helpers-B#helper-ba8d744b2c98ef05).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "weight": return new InjectionValue(bridge.Weight);
```

<a id="helper-685bbe2236caf830"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2992`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a id="helper-6b8a413e6e01e9de"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3024`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](IT-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<a id="helper-6a92903e09756c67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3006`.

**Condizioni:** `arguments.Length == 0`.

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a id="helper-634d90973f26a75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3036`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](IT-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<a id="helper-68756486f54a4026"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3143`.

**Condizioni:** `arguments.Length == 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](IT-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](IT-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(NumberConversions.ToInt(arguments[0]), arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0, arguments.Length > 2 ? ResolveType(arguments[2]) : 0, arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1, arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a id="helper-67208c850e822939"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3153`.

**Condizioni:** `arguments.Length == 0`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]), NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]), NumberConversions.ToInt(arguments[3]), arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1, arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[7])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a id="helper-6643cc21b6afb88c"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Questo ramo gestisce soltanto il nome del comando indicato.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3172`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](IT-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<a id="helper-6fc26f41fe0801c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Exists`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3956`.

`public int Exists(int id)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```


<a id="helper-64a8627a832abeb4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue x, InjectionValue y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6440`.

`public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)`

**Risultato:** `InjectionValue`.

**Chiamate:**

- [`GetLandTileAt`](IT-Runtime-Helpers-6#helper-64a8627a832abeb4) ([2](IT-Runtime-Helpers-A#helper-aacb1df14a10e80c))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```


<a id="helper-6f285ee84aba557a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetObject`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4104`.

`public int GetObject(string name)`

**Risultato:** `int`.

**Condizioni:**

- `!TryGetObject(name, out int id)`

**Chiamate:**

- [`TryGetObject`](IT-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetObject(string name)

        {

            if (!TryGetObject(name, out int id))

                return 0;



            return id;

        }
```


<a id="helper-63c78b4a32419299"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetTileName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue group, InjectionValue tileId`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6509`.

`public string GetTileName(InjectionValue group, InjectionValue tileId)`

**Risultato:** `string`.

**Chiamate:**

- [`bridge.GetTileDataName`](IT-Runtime-Helpers-3#helper-3b3a2e4bb1083701)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```


<a id="helper-6ca2648abc52b697"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserStatic`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6526`.

`public string GetUserStatic(InjectionValue id)`

**Risultato:** `string`.

**Chiamate:**

- `state.UserStatics.TryGetValue`
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```


<a id="helper-69f7ecfa59f9715b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3780`.

`public int GetY(string id)`

**Risultato:** `int`.

**Chiamate:**

- [`GetY`](IT-Runtime-Helpers-2#helper-20df63e0a5a77e91) ([2](IT-Runtime-Helpers-6#helper-69f7ecfa59f9715b) · [3](IT-Runtime-Helpers-E#helper-ec5432aa9ed31e8a))
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```


<a id="helper-6c9510d369830259"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3982`.

`public int Hidden()`

**Risultato:** `int`.

**Chiamate:**

- [`Hidden`](IT-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0) ([2](IT-Runtime-Helpers-6#helper-6c9510d369830259) · [3](IT-Runtime-Helpers-F#helper-fb1ebcc94971dab1))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```


<a id="helper-648ab5d0b9c490ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5474`.

`public void Ignore(int id)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.Ignore`](IT-Runtime-Helpers-5#helper-5126554ba770d524)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```


<a id="helper-68c36f19cb529c1a"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string pattern, int maxLinesOrIgnoreCase`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5597`.

`public int InJournal(string pattern, int maxLinesOrIgnoreCase)`

**Risultato:** `int`.

**Chiamate:**

- [`InJournalCore`](IT-Runtime-Helpers-B#helper-be348883783d5ef9)
- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```


<a id="helper-6f695e00ebdfe0ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsHumanBody`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int graphic`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3947`.

`private static bool IsHumanBody(int graphic)`

**Risultato:** `bool`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static bool IsHumanBody(int graphic) => graphic == 0x0190 || graphic == 0x0191

            || graphic == 0x0192 || graphic == 0x0193 || graphic == 0x025D || graphic == 0x025E

            || graphic == 0x025F || graphic == 0x0260 || graphic == 0x029A || graphic == 0x029B

            || graphic == 0x02B6 || graphic == 0x02B7;
```


<a id="helper-6dcd41d0b81b99cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsTreeTile`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue x, InjectionValue y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3531`.

`public int IsTreeTile(InjectionValue x, InjectionValue y)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.IsTreeTile`](IT-Runtime-Helpers-8#helper-8578db0117182c4c)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-6f9bab2b0df7c587"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5764`.

`private int JournalEntryTime(int index)`

**Risultato:** `int`.

**Chiamate:**

- [`JournalEntryTime`](IT-Runtime-Helpers-6#helper-6f9bab2b0df7c587) ([2](IT-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5))
- [`bridge.JournalTimestamp`](IT-Runtime-Helpers-5#helper-5dfb6d70b2500a05)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int JournalEntryTime(int index)

            => JournalEntryTime(bridge.JournalTimestamp(index));
```


<a id="helper-602327d3972ac4dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Morph`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int type`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6151`.

`public void Morph(int type)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.Morph`](IT-Runtime-Helpers-1#helper-1cd0af3bc01b64c1)
- [`Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```


<a id="helper-657b552e86f9f9cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int id, int amount, int targetContainer, int x, int y, int z`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4781`.

`private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)`

**Risultato:** `bool`.

**Condizioni:**

- `id == 0`
- `targetContainer == 0 && state.DropCheckCoord != 0`
- `Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2`

**Chiamate:**

- [`bridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- `Math.Max`
- `Math.Abs`
- [`SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.MoveItem`](IT-Runtime-Helpers-1#helper-1e5a8dcf2f65926e) ([2](IT-Runtime-Helpers-4#helper-4f578f760acfda3b))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)

        {

            if (id == 0)

                return false;

            if (targetContainer == 0 && state.DropCheckCoord != 0)

            {

                int playerX = bridge.GetX(bridge.Self);

                int playerY = bridge.GetY(bridge.Self);

                if (Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2)

                {

                    SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).");

                    return false;

                }

            }



            return bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0;

        }
```


<a id="helper-64f147eab42c6214"></a>
## `InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5455`.

`private static string NormalizeApiName(string name)`

**Risultato:** `string`.

**Chiamate:**

- `(name ?? string.Empty).Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeApiName(string name)

        {

            return (name ?? string.Empty).Trim();

        }
```


<a id="helper-6a68a1150730bca4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RDblClick`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int x, int y`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5494`.

`public void RDblClick(int x, int y)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.RDblClick`](IT-Runtime-Helpers-E#helper-e9d0cde1421da7f8)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```


<a id="helper-69230d5b0add3341"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`

Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.

**Parametri:** `getter`, `names`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1072`.

`void AddText(Func<string> getter, params string[] names)`

**Risultato:** `void`.

**Chiamate:** `metadata.NativeSubrutineExists`, `metadata.Add`, `metadata.IntrinsicVariableExists`, `metadata.AddIntrinsicVariable`.

**Condizioni:** `!metadata.NativeSubrutineExists(name, 0)`; `!metadata.IntrinsicVariableExists(name)`.

**Chiamate:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](IT-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 0)`.
- [`InjectionScript.Runtime.Metadata.Add`](IT-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, getter))`.
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](IT-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(name)`.
- [`InjectionScript.Runtime.Metadata.AddIntrinsicVariable`](IT-Runtime-Helpers-9#helper-92036741a6b85707): `metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter))`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
void AddText(Func<string> getter, params string[] names)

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

<a id="helper-6cd9bbd8eee52d89"></a>
## `InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue value`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5345`.

`private int ResolveCompactDistance(InjectionValue value)`

**Risultato:** `int`.

**Chiamate:**

- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetFindDistance`](IT-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- `Math.Max`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactDistance(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindDistance() : Math.Max(0, parsed);

        }
```


<a id="helper-6bf1c344a711cfab"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetArm`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5839`.

`public void SetArm(string name)`

**Risultato:** `void`.

**Chiamate:**

- [`SetEquip`](IT-Runtime-Helpers-3#helper-3f3fc06f0774abbf)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetArm(string name)

            => SetEquip(name, armSets, weaponLayers, "Arm set.");
```


<a id="helper-6e981e93342a160d"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6256`.

`public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)`

**Risultato:** `void`.

**Condizioni:**

- `!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _)`

**Chiamate:**

- `repeatOrHandler.ToString`
- `string.IsNullOrWhiteSpace`
- [`NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`SetEvent`](IT-Runtime-Helpers-6#helper-6e981e93342a160d) ([2](IT-Runtime-Helpers-B#helper-bdda263848663aa6) · [3](IT-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)

        {

            string raw = repeatOrHandler.ToString() ?? string.Empty;

            if (!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _))

                SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler);

            else

                SetEvent(name, stateValue, repeatOrHandler, new InjectionValue(string.Empty));

        }
```


<a id="helper-6699aaed56b144e0"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetJournalLine`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int index`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5666`.

`public void SetJournalLine(int index)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.SetJournalLine`](IT-Runtime-Helpers-5#helper-58d3c68d5de2b9af) ([2](IT-Runtime-Helpers-8#helper-8b45c5b28accf6aa))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```


<a id="helper-66fb45b9e4b6fdd2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Terminate`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6164`.

`public void Terminate()`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.Terminate`](IT-Runtime-Helpers-9#helper-95d64ec97c642bfc)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```


<a id="helper-6205bb5821527188"></a>
## `InjectionScript.Runtime.InjectionApiUO.Terminate`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string subrutineName`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6163`.

`public void Terminate(string subrutineName)`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.Terminate`](IT-Runtime-Helpers-9#helper-95d64ec97c642bfc)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```


<a id="helper-68926b02930238ec"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextOpen`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5567`.

`public void TextOpen()`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.TextOpen`](IT-Runtime-Helpers-1#helper-1a586c0558acf8ce)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```


<a id="helper-6cbc3862ce739a06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue flag`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6241`.

`public void Track(InjectionValue flag)`

**Risultato:** `void`.

**Chiamate:**

- [`Track`](IT-Runtime-Helpers-5#helper-51a1670bee6192d4) ([2](IT-Runtime-Helpers-6#helper-6cbc3862ce739a06) · [3](IT-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8) · [4](IT-Runtime-Helpers-C#helper-cfd336780e1cc50d))
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`GetX`](IT-Runtime-Helpers-2#helper-27cc446e7a443f4f) ([2](IT-Runtime-Helpers-3#helper-387ce7e60dc28bc5) · [3](IT-Runtime-Helpers-D#helper-d2824ca78fc824ed))
- [`GetY`](IT-Runtime-Helpers-2#helper-20df63e0a5a77e91) ([2](IT-Runtime-Helpers-6#helper-69f7ecfa59f9715b) · [3](IT-Runtime-Helpers-E#helper-ec5432aa9ed31e8a))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```


<a id="helper-66b335b0beda9251"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3519`.

`public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.TradeCheck`](IT-Runtime-Helpers-F#helper-fb1485e00b69450c)
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```


<a id="helper-656f4979bb61a402"></a>
## `InjectionScript.Runtime.InjectionApiUO.Unequip`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int[] supportedLayers, string successMessage`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5951`.

`private int Unequip(int[] supportedLayers, string successMessage)`

**Risultato:** `int`.

**Condizioni:**

- `bridge.ObjAtLayer(layer) != 0`
- `state.DressSpeed > 0`

**Chiamate:**

- [`bridge.ObjAtLayer`](IT-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd)
- [`bridge.Unequip`](IT-Runtime-Helpers-F#helper-f94cf662ee168973)
- `injectionApi.Wait`
- [`SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private int Unequip(int[] supportedLayers, string successMessage)

        {

            bool success = true;

            foreach (var layer in supportedLayers)

            {

                if (bridge.ObjAtLayer(layer) != 0)

                {

                    success &= bridge.Unequip(layer) != 0;

                    if (state.DressSpeed > 0)

                        injectionApi.Wait(state.DressSpeed);

                }

            }



            SystemMessage(success ? successMessage : "Some equipment could not be removed.");

            return success ? 1 : 0;

        }
```


<a id="helper-6e1579df57826268"></a>
## `InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4583`.

`public void UnsetReceivingContainer()`

**Risultato:** `void`.

**Chiamate:**

- [`bridge.UnsetReceivingContainer`](IT-Runtime-Helpers-7#helper-77f7bed12f84aed1)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```


<a id="helper-61f77dc98822ac2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseObject`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4134`.

`public void UseObject(string id)`

**Risultato:** `void`.

**Chiamate:**

- [`UseObject`](IT-Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](IT-Runtime-Helpers-9#helper-90cb4c05306cf655))
- [`GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](IT-Runtime-Helpers-9#helper-93966f714d89546d))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```


<a id="helper-6a4068436c7d1372"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int type, int color`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4191`.

`public int UseType(int type, int color)`

**Risultato:** `int`.

**Chiamate:**

- [`CompactUseType`](IT-Runtime-Helpers-F#helper-fe13ff5d3dc984d4)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```


<a id="helper-60c509d6f676290f"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `int startTime, int maxDelay, string text`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5669`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text)`

**Risultato:** `void`.

**Chiamate:**

- [`WaitingForJournalText`](IT-Runtime-Helpers-6#helper-60c509d6f676290f) ([2](IT-Runtime-Helpers-7#helper-7079f0ee6b874760) · [3](IT-Runtime-Helpers-A#helper-a2530ebebb1f3490) · [4](IT-Runtime-Helpers-C#helper-ce2381fc2620aeb5))

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```


<a id="helper-60bebe6b17e89fb4"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3538`.

`public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)`

**Risultato:** `int`.

**Condizioni:**

- `identity.Length == 0`
- `!identity.Equals(previousIdentity, StringComparison.Ordinal)`
- `observedMenuCount >= requiredMenuCount && nameMatches`
- `blockMenu`

**Chiamate:**

- `Math.Max`
- [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `menuNameValue.ToString`
- `timeSource.Now.AddMilliseconds`
- [`TriggerWaitAction`](IT-Runtime-Helpers-4#helper-4b34b4cd7f79f627)
- [`bridge.GetLastMenuIdentity`](IT-Runtime-Helpers-B#helper-b1dc7714eb69ca02)
- `identity.Equals`
- [`bridge.GetLastMenuCaption`](IT-Runtime-Helpers-D#helper-de73435894a0a88c)
- `caption.Equals`
- [`bridge.CloseMenu`](IT-Runtime-Helpers-7#helper-75da68b15225de74)
- [`bridge.Wait`](IT-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)
        {
            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));
            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));
            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;
            string expectedName = menuNameValue.ToString() ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(delay);
            TimeSpan started = timeSource.SinceStart;
            var menuWait = delay > 0 && timeSource is RealTimeSource ? bridge as IApiMenuWait : null;
            string previousIdentity = string.Empty;
            int observedMenuCount = 0;

            TriggerWaitAction(skillOrSerial);

            do
            {
                var observed = menuWait?.ObserveMenu();
                string identity = observed?.Identity ?? bridge.GetLastMenuIdentity() ?? string.Empty;
                if (identity.Length == 0)
                {
                    // Reset between server menus so an identical menu opened again
                    // still counts as a new appearance.
                    previousIdentity = string.Empty;
                }
                else if (!identity.Equals(previousIdentity, StringComparison.Ordinal))
                {
                    previousIdentity = identity;
                    observedMenuCount++;
                    string caption = observed?.Caption ?? bridge.GetLastMenuCaption() ?? string.Empty;
                    bool nameMatches = expectedName.Length == 0
                        || caption.Equals(expectedName, StringComparison.Ordinal);
                    if (observedMenuCount >= requiredMenuCount && nameMatches)
                    {
                        if (blockMenu)
                            bridge.CloseMenu();
                        return 1;
                    }
                }

                if (observed is { } menu)
                {
                    double remaining = delay - (timeSource.SinceStart - started).TotalMilliseconds;
                    if (remaining <= 0)
                        break;
                    menuWait.WaitForMenuChanges(menu.Change, (int)Math.Ceiling(remaining));
                }
                else
                {
                    if (timeSource.Now >= deadline)
                        break;
                    bridge.Wait(Math.Min(25, Math.Max(1, delay)));
                }
            }
            while (true);

            return 0;
        }
```


<a id="helper-65f2988ae4ec998c"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingMenu`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3533`.

`public int WaitingMenu()`

**Risultato:** `int`.

**Chiamate:**

- [`bridge.WaitingMenu`](IT-Runtime-Helpers-A#helper-aaf35b54c1fdea1d)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```


<a id="helper-63f844a063d41b62"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4882`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(CompactFindMan(values))`.

**Chiamate:** [`CompactFindMan`](IT-Runtime-Helpers-5#helper-5b5a72940cbed222).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](IT-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a id="helper-65f249dc3519389d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1128`.

**Risultato:** `bridge.FollowersMax`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e): [`bridge.FollowersMax`](IT-Runtime-Helpers-1#helper-1c8085a541f4961e).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-6b9b014aeeb20658"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Risultato:** `bridge.Intelligence`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](IT-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](IT-Runtime-Helpers-0#helper-0a24187e0c144474).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-6620a19ea778dc7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStamina]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Risultato:** `bridge.Stamina`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-6aed10a9d1f6aee8"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:698`.

`values`

**Risultato:** `values`.

**Risultato:** `new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))`.

**Chiamate:** [`SkillVal`](IT-Runtime-Helpers-C#helper-cd2c5ac597adcd0a) ([2](IT-Runtime-Helpers-F#helper-ffca0e5f05af8228)), `values[0].ToString`, [`NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](IT-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Chiamate:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](IT-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<a id="helper-6e3f4347ce17cca1"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Stamina]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Risultato:** `bridge.Stamina`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](IT-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-6d2d251fa027ae36"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

**Parametri:** Nessun parametro.

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Risultato:** `bridge.Strength`.

**Chiamate:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](IT-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](IT-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-6b3c18c5dc157f6b"></a>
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

<a id="helper-6b134ee3752c3ee2"></a>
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

<a id="helper-6deb2edd03db077c"></a>
## `InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `name`, `args`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:424`.

`private InjectionValue CallNativeSubrutine(string name, params InjectionValue[] args)`

**Risultato:** `void`.

**Condizioni:**

- `!Metadata.TryGetNativeSubrutine("UO." + name, args, out var nativeSubrutine)`
- `result.Kind != InjectionValueKind.Unit && name.IndexOf("Info", StringComparison.OrdinalIgnoreCase) < 0`

**Chiamate:**

- [`Checkpoint`](IT-Runtime-Helpers-D#helper-d102ef4abc7e6e44)
- [`Metadata.TryGetNativeSubrutine`](IT-Runtime-Helpers-1#helper-13abd4598139e0b2)
- `nativeSubrutine.Call`
- `name.IndexOf`
- [`bridge.Print`](IT-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](IT-Runtime-Helpers-C#helper-c717484eee38f833))
- `result.ToString`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private InjectionValue CallNativeSubrutine(string name, params InjectionValue[] args)
        {
            Checkpoint();
            if (!Metadata.TryGetNativeSubrutine("UO." + name, args, out var nativeSubrutine))
                throw new NativeSubrutineException($"Native UO command '{name}' with {args.Length} argument(s) was not found.")
                { Data = { ["ClassicUO.ScriptErrorNumber"] = 1050 } };
            InjectionValue result = nativeSubrutine.Call(args);
            if (result.Kind != InjectionValueKind.Unit && name.IndexOf("Info", StringComparison.OrdinalIgnoreCase) < 0)
                bridge.Print(result.ToString());
            Checkpoint();
            return result;
        }
```


<a id="helper-6751cde95d7a6bca"></a>
## `InjectionScript.Runtime.InjectionRuntime.Exec`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string parameters`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:10`.

`public void Exec(string parameters)`

**Risultato:** `void`.

**Condizioni:**

- `parts.Length == 0`
- `command.StartsWith("UO.", StringComparison.OrdinalIgnoreCase)`

**Chiamate:**

- `Tokenize(parameters).ToArray`
- [`Tokenize`](IT-Runtime-Helpers-5#helper-54572e913ee302db)
- `command.StartsWith`
- `command.Substring`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.StartsWith("UO.", StringComparison.OrdinalIgnoreCase)) command = command.Substring(3);
            object[] observedArguments = null;
            if (bridge is not IApiDetailedExecutionJournal { DetailedExecutionJournalEnabled: true } trace)
            {
                DispatchConsole(parts, ref command, false, ref observedArguments);
                return;
            }

            try
            {
                InjectionValue result = DispatchConsole(parts, ref command, true, ref observedArguments);
                trace.TryRecord("command", "UO." + command, observedArguments, result);
            }
            catch (Exception error)
            {
                trace.TryRecord("command", "UO." + command, observedArguments, error: error);
                throw;
            }
        }
```


<a id="helper-62aab63838058ca3"></a>
## `InjectionScript.Runtime.InjectionValue.ToString`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `Nessun parametro.`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:405`.

`public override string ToString()`

**Risultato:** `string`.

**Chiamate:**

- `Integer.ToString`
- `Decimal.ToString`
- [`FormatArray`](IT-Runtime-Helpers-5#helper-55e4aca2d2d92c7f)

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public override string ToString()

        {

            switch (Kind)

            {

                case InjectionValueKind.Unit:

                    return "<unit>";

                case InjectionValueKind.Integer:

                    return Integer.ToString(System.Globalization.CultureInfo.InvariantCulture);

                case InjectionValueKind.String:

                    return String;

                case InjectionValueKind.Decimal:

                    return Decimal.ToString(System.Globalization.CultureInfo.InvariantCulture);

                case InjectionValueKind.Array:

                    return FormatArray(Array, new HashSet<InjectionValue[]>(), 0);

                case InjectionValueKind.Object:

                    return Object?.Name ?? string.Empty;

                default:

                    throw new InvalidOperationException($"Unknown InjectionValue kind {Kind}.");

            }

        }
```


<a id="helper-622a4c7af2221548"></a>
## `InjectionScript.Runtime.NumberConversions.ToHex`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `short id`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:80`.

`public static string ToHex(short id)`

**Risultato:** `string`.

**Chiamate:**

—

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public static string ToHex(short id) => $"0x{id:X4}";
```


<a id="helper-6c6377ba1abc9714"></a>
## `InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `byte[] bytes`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs:26`.

`internal void ReplaceBytes(byte[] bytes)`

**Risultato:** `void`.

**Condizioni:**

- `bytes == null`

**Chiamate:**

- `stream.SetLength`
- `Array.Empty<byte>`
- `stream.Write`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal void ReplaceBytes(byte[] bytes)
        {
            stream.SetLength(0);
            stream.Position = 0;
            if (bytes == null)
                bytes = Array.Empty<byte>();
            stream.Write(bytes, 0, bytes.Length);
            stream.Position = 0;
        }
```


<a id="helper-61d113cb989c02d8"></a>
## `InjectionScript.Runtime.State.Globals.GetGlobal`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:45`.

`public string GetGlobal(string name)`

**Risultato:** `string`.

**Chiamate:**

- `GetGlobalShared`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name) => GetGlobalShared(name);
```


<a id="helper-67350b39123cd76a"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.RequireName`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `string name`

**Origine:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:115`.

`private static string RequireName(string name)`

**Risultato:** `string`.

**Condizioni:**

- `string.IsNullOrWhiteSpace(name)`

**Chiamate:**

- `string.IsNullOrWhiteSpace`
- `nameof`
- `name.Trim`

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
private static string RequireName(string name)
        {
            if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Ignore list name must not be empty.", nameof(name));
            return name.Trim();
        }
```


<a id="helper-6a5d54414c86f385"></a>
## `ClassicUO.Game.Managers.NativeMountController.Request`

Esegue le chiamate e le modifiche di stato mostrate.

**Parametri:** `World world, uint target, bool mount, Action<uint> sendUse, long now`

**Origine:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:25`.

`internal bool Request(World world, uint target, bool mount, Action<uint> sendUse, long now)`

**Risultato:** `bool`.

**Condizioni:**

- `player == null || player.IsDestroyed || player.IsDead || !world.InGame`
- `_pendingPlayer != null`
- `!ReferenceEquals(_pendingPlayer, player) || layerSerial != _pendingLayer
                    || now >= _pendingUntil`
- `mount`

**Chiamate:**

- [`Clear`](IT-Runtime-Helpers-A#helper-a777730657afb62d)
- `player.FindItemByLayer`
- `ReferenceEquals`
- `world.Get`
- `Math.Max`
- `Math.Abs`
- [`IsCarriedBy`](IT-Runtime-Helpers-9#helper-9b0f3f76b8b75029)
- `sendUse`

Il file di origine contiene il codice completo; seguono estratti esatti.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
internal bool Request(World world, uint target, bool mount, Action<uint> sendUse, long now)
        {
            PlayerMobile player = world?.Player;
            if (player == null || player.IsDestroyed || player.IsDead || !world.InGame)
            {
                Clear();
                return false;
            }
// …
            if (_pendingPlayer != null)
// …
                if (!ReferenceEquals(_pendingPlayer, player) || layerSerial != _pendingLayer
// …
                    return false;
// …
            if (mount)
// …
                if (layerSerial != 0 || target == 0 || target == player.Serial)
                    return false;
// …
                if (entity == null || entity.IsDestroyed)
                    return false;
                if (entity is Mobile mobile)
// …
                    if (mobile.IsDead || Math.Max(Math.Abs((int)mobile.X - player.X),
// …
                        return false;
// …
                else if (entity is Item item)
// …
                    if (!IsCarriedBy(world, item, player.Serial))
                        return false;
// …
                    return false;
// …
                if (layerSerial == 0 || layer.Graphic == 0x3E96)
                    return false;
// …
            }

            sendUse(target);
            _pendingPlayer = player;
            _pendingLayer = layerSerial;
            _pendingUntil = now + ConfirmationTimeoutMilliseconds;
            return true;
        }
```
