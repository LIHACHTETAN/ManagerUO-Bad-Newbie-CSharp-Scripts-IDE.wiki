[Українська](Runtime-Helpers-6) · [Русский](RU-Runtime-Helpers-6) · [English](EN-Runtime-Helpers-6) · [Deutsch](DE-Runtime-Helpers-6) · [Français](FR-Runtime-Helpers-6) · [Italiano](IT-Runtime-Helpers-6) · [Español](ES-Runtime-Helpers-6) · [繁體中文](ZH-TW-Runtime-Helpers-6) · [日本語](JA-Runtime-Helpers-6) · [한국어](KO-Runtime-Helpers-6)

# Hilfsfunktionen 6

Interner Implementierungscode; kein eigenständiges Skript.

<a id="helper-6111a5a7de81740f"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Remove`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Listener listener`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:289`.

`private void Remove(Listener listener)`

**Ergebnis:** `void`.

**Bedingungen:**

- `listener.Closed`

**Aufrufe:**

- `listeners.Remove`
- `listener.Source.Dispose`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void Remove(Listener listener)
    {
        lock (sync) { if (listener.Closed) return; listener.Closed = true; listeners.Remove(listener); Volatile.Write(ref listenerSnapshot, listeners.ToArray()); }
        listener.Source.Dispose();
    }
```


<a id="helper-63341463bcc61a9e"></a>
## `ClassicUO.CSharp.CSharpCallbacks.RemoveState`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:438`.

`private void RemoveState(string name)`

**Ergebnis:** `void`.

**Aufrufe:**

- `stateEvents.Remove`
- `.Dispose`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptEngine.cs:211`.

`internal static void VerifyActive()`

**Ergebnis:** `void`.

**Bedingungen:**

- `CurrentFinalization.Value?.IsActive == true`

**Aufrufe:**

- `.Verify`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string value`

**Quelle:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:332`.

`private static string EncodePathSegment(string value)`

**Ergebnis:** `string`.

**Bedingungen:**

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

**Aufrufe:**

- `string.IsNullOrWhiteSpace`
- `IsWindowsTrimmedSuffix`
- `builder.Append('~').Append`
- `builder.Append`
- `((int)character).ToString`
- `builder.ToString`
- `result.Split`
- `baseName.Equals`
- `baseName.StartsWith`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1706`.

`public void ActivateHandle()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `SDL3.SDL.SDL_RaiseWindow`
- [`RequireGameView`](DE-Runtime-Helpers-3#helper-33453f381be53e7c)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2339`.

`public void AddChatUserIgnore(string name)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddChatUserIgnore(string name) => Invoke(() => _world.Journal.AddBadNewbieIgnoredUser(name));
```


<a id="helper-62800ff204dc86e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string caption, string item, bool persistent`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:726`.

`public void AddMenuHook(string caption, string item, bool persistent)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_manager.AddMenuHook`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddMenuHook(string caption, string item, bool persistent)
        {
            var owner = CaptureMenuHookOwner();
            Invoke(() => _manager.AddMenuHook(caption, item, persistent, owner));
        }
```


<a id="helper-6b064fd7a70d83c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int uiWindowType, int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3284`.

`public void CloseClientWindow(int uiWindowType, int id)`

**Ergebnis:** `void`.

**Bedingungen:**

- `uiWindowType == 2`
- `uiWindowType == 0`
- `uiWindowType == 3`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.CharacterPanels.Profile`
- `.Close`
- `_world.NativePopups.Close`
- `_world.Containers.Close`
- `UIManager.Gumps.Where(gump => !gump.IsDisposed

                         && gump.LocalSerial == unchecked((uint)id) && MatchesType(gump)).ToArray`
- `UIManager.Gumps.Where`
- `MatchesType`
- `gump.Dispose`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int tradeNumber`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:318`.

`public int ConfirmTrade(int tradeNumber)`

**Ergebnis:** `int`.

**Bedingungen:**

- `gump == null`
- `!gump.ImAccepting`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`FindNumberedTrade`](DE-Runtime-Helpers-5#helper-5bafb347c49475d6)
- [`GameActions.AcceptTrade`](DE-Runtime-Helpers-5#helper-5679cb0a82d26ca2)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3153`.

`public int ContainerOf(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Items.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```


<a id="helper-6ddf430c0f72b0fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Control control`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4575`.

`private static string DescribeControl(Control control)`

**Ergebnis:** `string`.

**Bedingungen:**

- `control is SessionGumpControl logical`
- `control is Button button`
- `control is Checkbox checkbox`

**Aufrufe:**

- `logical.Describe`
- `control.GetType`
- [`GetControlText`](DE-Runtime-Helpers-2#helper-2b37a5768fb80c90)
- `string.IsNullOrWhiteSpace`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string subrutineName`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3138`.

`public void Exec(string subrutineName)`

**Ergebnis:** `void`.

**Aufrufe:**

- `_manager.RunNamedProcedureFromScript`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Exec(string subrutineName)

        {

            _manager.RunNamedProcedureFromScript(subrutineName, _csharpGlobals?.Cancellation ?? _cancellationToken);

        }
```


<a id="helper-6cb9ba66923a2017"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:235`.

`public int GetDropDelay()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDropDelay() => State.GrabDelay;
```


<a id="helper-6bd5b8fe6baef9ce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:651`.

`public int GetFlags(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `_world.Get`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```


<a id="helper-64621b9650b3e924"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3227`.

`public int GetGumpCount()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`ServerGumpsUnsafe`](DE-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```


<a id="helper-6fdb3556f671bdc9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3237`.

`public int GetGumpSerial(int index)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `ServerGumpsUnsafe().ElementAtOrDefault`
- [`ServerGumpsUnsafe`](DE-Runtime-Helpers-A#helper-a57b7cbc80e78733)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```


<a id="helper-6f6c1fa4aa5de610"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:353`.

`public string GetScriptPath(int index)`

**Ergebnis:** `string`.

**Aufrufe:**

- `_manager.GetScriptPath`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetScriptPath(int index) => _manager.GetScriptPath(index);
```


<a id="helper-616d12b4b218ed3e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write16`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `buffer`, `offset`, `value`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3914`.

`static void Write16(byte[] buffer, int offset, int value)`

**Ergebnis:** `void`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
static void Write16(byte[] buffer, int offset, int value)

            {

                buffer[offset] = (byte)value;

                buffer[offset + 1] = (byte)(value >> 8);

            }
```

<a id="helper-645bfb722a27829f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1436`.

`public int[] GetWaitTargetQueue()`

**Ergebnis:** `int[]`.

**Aufrufe:**

- `_manager.GetPendingTargetSerials`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```


<a id="helper-6a5f444900d40366"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2341`.

`public int JournalEntryCount()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```


<a id="helper-65c6654762b535b4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2342`.

`public int JournalMatchCount()`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int JournalMatchCount() => _journalMatchCount;
```


<a id="helper-66c382322d6c1cea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:178`.

`public int LastTarget`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastTarget => Invoke(() => (int)_world.TargetManager.LastTargetInfo.Serial);
```


<a id="helper-6b1024548571bd2e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1438`.

`public int[] LastTile()`

**Ergebnis:** `int[]`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int[] LastTile() => Invoke(() =>

        {

            LastTargetInfo info = _world.TargetManager.LastTargetInfo;

            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };

        });
```


<a id="helper-6305c09aff24a0c3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `x`, `y`, `z`, `accuracy`, `running`, `staminaThreshold`, `openDoor`, `throughCorner`, `throughNpcs`, `heuristicMultiplier`, `turnCost`, `exitOnDisconnect`, `accuracyZ`, `optimized`, `betweenTwoCorners`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1798`.

`public int MoveTo(int x, int y, int z, int accuracy, bool running, int staminaThreshold,

            bool openDoor, bool throughCorner, bool throughNpcs, int heuristicMultiplier,

            int turnCost, bool exitOnDisconnect, int accuracyZ = 255, bool optimized = true,

            bool betweenTwoCorners = false)`

**Ergebnis:** `int`.

**Aufrufe:** [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49)).

Interner Implementierungscode; kein eigenständiges Skript.

[`Pathfinder.WalkTo`](DE-Runtime-Rev3-MoveXY#walk-to)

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id, int delay`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1634`.

`public void ReceiveObjectName(int id, int delay)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Click`](DE-Runtime-Helpers-C#helper-c79de219abf1a936)
- `Stopwatch.StartNew`
- `Math.Max`
- `string.IsNullOrEmpty`
- [`GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b)
- [`Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:330`.

`public void RequestVirtuesGump()`

**Ergebnis:** `void`.

**Bedingungen:**

- `_world.Player != null`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.ReplyGump`](DE-Runtime-Helpers-5#helper-5c6fbbe504e8a953)
- `Array.Empty<Tuple<ushort, string>>`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void RequestVirtuesGump() => Invoke(() =>

        {

            if (_world.Player != null)

                GameActions.ReplyGump(_world.Player, 0x000001CD, 0x00000001, new[] { _world.Player.Serial }, Array.Empty<Tuple<ushort, string>>());

        });
```


<a id="helper-6be4382124394f57"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int gumpId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4528`.

`private Gump ResolveGumpUnsafe(int gumpId)`

**Ergebnis:** `Gump`.

**Bedingungen:**

- `gumpId == -1`

**Aufrufe:**

- [`ServerGumpsUnsafe`](DE-Runtime-Helpers-A#helper-a57b7cbc80e78733)
- `gumps.LastOrDefault`
- `gumps.FirstOrDefault`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:775`.

`public int SelectContainer()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`SelectObject`](DE-Runtime-Helpers-D#helper-d44a4e220647ecf6)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SelectContainer() => SelectObject() is Item item ? (int)item.Serial : 0;
```


<a id="helper-602536a93282a34d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendServerSpeech`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string command, string message`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1734`.

`private void SendServerSpeech(string command, string message)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- `GameActions.Say`
- [`ReportStatus`](DE-Runtime-Helpers-4#helper-4ae64a5b7df51418)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private void SendServerSpeech(string command, string message) => Invoke(() =>

        {

            GameActions.Say(message ?? string.Empty, allowBadNewbieCommand: SCRIPT_SAY_ALLOW_BADNEWBIE_COMMAND);

            ReportStatus($"{command} delivered through ClassicUO server speech");

        });
```


<a id="helper-6daa5764082c0242"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string path`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:356`.

`public int StartScript(string path)`

**Ergebnis:** `int`.

**Aufrufe:**

- `_manager.StartScript`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int StartScript(string path) => _manager.StartScript(path);
```


<a id="helper-6396faf76b8c66a5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToClassicUOCastIndex`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int spellId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2572`.

`internal static int ToClassicUOCastIndex(int spellId)`

**Ergebnis:** `int`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
internal static int ToClassicUOCastIndex(int spellId) => spellId;
```


<a id="helper-6b38f21c5f61455d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id, int amount, int destination, int x, int y, int z`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1482`.

`private bool TryMoveItemRequest(int id, int amount, int destination, int x, int y, int z)`

**Ergebnis:** `bool`.

**Aufrufe:**

- [`TryMoveItemRequest`](DE-Runtime-Helpers-6#helper-6b38f21c5f61455d)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private bool TryMoveItemRequest(int id, int amount, int destination, int x, int y, int z)
            => TryMoveItemRequest(_world, id, amount, destination, x, y, z, ignoreDistanceCheck: State.IgnoreDistanceCheck);
```


<a id="helper-64cbbf3b72112897"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int abilityId`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2605`.

`public int UseAbility(int abilityId)`

**Ergebnis:** `int`.

**Bedingungen:**

- `_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length`
- `abilityId == primary`
- `abilityId == secondary`

**Aufrufe:**

- [`Invoke`](DE-Runtime-Helpers-C#helper-c5cd94bf01b57ed6) ([2](DE-Runtime-Helpers-F#helper-f9c8d34ef23eef49))
- [`GameActions.UsePrimaryAbility`](DE-Runtime-Helpers-2#helper-22a8303679c3cd2e)
- [`GameActions.UseSecondaryAbility`](DE-Runtime-Helpers-B#helper-b9fcdf6fcf0df505)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `scriptKey`, `text`, `alreadyInJournal`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieIdeToolBuffers.cs:224`.

`internal void AppendOutput(string scriptKey, string text, bool alreadyInJournal = false)`

**Ergebnis:** `void`.

**Aufrufe:**

- `_output.Add`
- `_clock`
- `NormalizeKey`
- `NormalizeText`
- `TrimOldest`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Action callback, CancellationToken cancellationToken`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3993`.

`internal void InvokeOnGameThread(Action callback, CancellationToken cancellationToken)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`InvokeOnGameThread`](DE-Runtime-Helpers-6#helper-6d69523cc2d50ec1) ([2](DE-Runtime-Helpers-7#helper-72227f05419d5088))
- `callback`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:3221`.

`internal void PauseResumeScript(int index)`

**Ergebnis:** `void`.

**Bedingungen:**

- `script == null`

**Aufrufe:**

- [`ElementAt`](DE-Runtime-Helpers-A#helper-ab38093cb8f57230)
- [`RunningScripts`](DE-Runtime-Helpers-5#helper-5a80738326fc1656)
- `script.ToggleManualPause`
- [`MarkRuntimeStateChanged`](DE-Runtime-Helpers-7#helper-7beb168b26946777)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string text, string scriptKey = null`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/BadNewbieInjectionManager.cs:4268`.

`internal void SetStatus(string text, string scriptKey = null)`

**Ergebnis:** `void`.

**Bedingungen:**

- `!IsScriptPublicationCurrent(scriptKey)`

**Aufrufe:**

- `IsScriptPublicationCurrent`
- `Volatile.Write`
- `PublishStatus`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `uint serial`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:16`.

`public static bool IsMobile(uint serial)`

**Ergebnis:** `bool`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsMobile(uint serial)
        {
            return serial > 0 && serial < 0x40000000;
        }
```


<a id="helper-6083e6b415a34ec0"></a>
## `ClassicUO.Game.World.ChangeSeason`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Season season, int music`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/World.cs:432`.

`public void ChangeSeason(Season season, int music)`

**Ergebnis:** `void`.

**Bedingungen:**

- `audio != null && (currentMusic == null || currentMusic.Index == audio.LoginMusicIndex)`

**Aufrufe:**

- [`Map.GetUsedChunks`](DE-Runtime-Helpers-8#helper-805ba208dabe069d)
- `.GetHeadObject`
- `obj.UpdateGraphicBySeason`
- `.GetCurrentMusic`
- `audio.PlayMusic`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string value,int wordIndex`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:41`.

`private static string GetWord(string value,int wordIndex)`

**Ergebnis:** `string`.

**Aufrufe:**

- [`GetWord`](DE-Runtime-Helpers-4#helper-43a601d890170d61) ([2](DE-Runtime-Helpers-6#helper-62767f59c1ed5eff))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```


<a id="helper-64929a41121b2aea"></a>
## `InjectionScript.Runtime.InjectionApi.SplitWords`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string value,string delimiter`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:36`.

`private static string[] SplitWords(string value,string delimiter)`

**Ergebnis:** `string[]`.

**Aufrufe:**

- `string.IsNullOrEmpty`
- `value.Split`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitWords(string value,string delimiter)
        {
            value=value??string.Empty;
            return string.IsNullOrEmpty(delimiter)||delimiter==" "?value.Split((char[])null,StringSplitOptions.RemoveEmptyEntries):value.Split(new[]{delimiter},StringSplitOptions.RemoveEmptyEntries);
        }
```


<a id="helper-6ae8d30e9c9f4c69"></a>
## `InjectionScript.Runtime.InjectionApiUO.CalculateDirection`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int fromX, int fromY, int toX, int toY`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2951`.

`private static int CalculateDirection(int fromX, int fromY, int toX, int toY)`

**Ergebnis:** `int`.

**Bedingungen:**

- `dx == 0 && dy == 0`
- `dx == 0`
- `dy == 0`
- `dx > 0`

**Aufrufe:**

- `Math.Sign`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5201`.

`private int CompactAttackNearest(InjectionValue[] values)`

**Ergebnis:** `int`.

**Bedingungen:**

- `!TryResolveClassRules(classMask, out EquipmentClassRule[] rules)`
- `serial != 0`

**Aufrufe:**

- [`ResolveCompactDistance`](DE-Runtime-Helpers-6#helper-6cd9bbd8eee52d89)
- [`bridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- [`ResolveCompactMaxZ`](DE-Runtime-Helpers-7#helper-7bea7bf982fd78fc)
- [`bridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276)
- [`ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`TryResolveClassRules`](DE-Runtime-Helpers-D#helper-da19ac93a6652c26)
- [`FilterMobiles`](DE-Runtime-Helpers-0#helper-072b21f0062ab0b3)
- [`SelectClassCandidate`](DE-Runtime-Helpers-E#helper-e9ff9bad10c36020)
- [`bridge.Attack`](DE-Runtime-Helpers-5#helper-518f157dcd908488)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue[] values`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3290`.

`private int CompactWaitGump(InjectionValue[] values)`

**Ergebnis:** `int`.

**Bedingungen:**

- `values == null || values.Length == 0`
- `bridge is IApiGumpAutomation automation`
- `value.Kind == InjectionValueKind.Array`
- `CompactWaitGump(value.Array) == 0`

**Aufrufe:**

- [`CollectGumpButtons`](DE-Runtime-Helpers-4#helper-4dcd733ce7a28781)
- `automation.QueueGumpButtons`
- `buttons.ToArray`
- [`CompactWaitGump`](DE-Runtime-Helpers-6#helper-6f273751a0c1e46f)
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

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string layer`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6657`.

`private int ConvertLayer(string layer)`

**Ergebnis:** `int`.

**Bedingungen:**

- `layerNameToNumber.TryGetValue((layer ?? string.Empty).Trim(), out int value)`

**Aufrufe:**

- `layerNameToNumber.TryGetValue`
- `(layer ?? string.Empty).Trim`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue containerId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6613`.

`private int ConvertMoveDestination(InjectionValue containerId)`

**Ergebnis:** `int`.

**Bedingungen:**

- `containerId.Kind != InjectionValueKind.String && containerId.Kind != InjectionValueKind.Integer`

**Aufrufe:**

- [`NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- `.Trim`
- [`ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5460`.

`public int Count(InjectionValue type)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Count`](DE-Runtime-Helpers-3#helper-3a9452d01780895a) ([2](DE-Runtime-Helpers-6#helper-65026387df1d63d1) · [3](DE-Runtime-Helpers-7#helper-73a4608ab82c8f8d) · [4](DE-Runtime-Helpers-8#helper-86286c7d9d442e61))
- [`ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4) ([2](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```


<a id="helper-64562784cdf6cc56"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteJournal`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string text`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5653`.

`public void DeleteJournal(string text)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.DeleteJournal`](DE-Runtime-Helpers-0#helper-000a66f823614c20) ([2](DE-Runtime-Helpers-F#helper-fda6a446931d9cc3))
- [`SelectJournalEntry`](DE-Runtime-Helpers-F#helper-f235666fb4823fd4)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(string text)

        {

            bridge.DeleteJournal(text);

            SelectJournalEntry(null);

        }
```


<a id="helper-685209be526cb232"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4025`.

`public void DeleteObject(string name)`

**Ergebnis:** `void`.

**Bedingungen:**

- `objects.TryGet(name, out int value)`

**Aufrufe:**

- `objects.TryGet`
- `objects.Remove`
- [`SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Interner Implementierungscode; kein eigenständiges Skript.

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

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** `index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1223`.

`string Text(int index)`

**Ergebnis:** `string`.

**Ergebnis:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**Aufrufe:** `arguments[index].ToString`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-6a597fd08c5390b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1310`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-66e07c7a9ac06227"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1362`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](DE-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "autobuyex":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<a id="helper-6adf0f3d34b02c99"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1628`.

**Ergebnis:** `new InjectionValue(bridge.CancelTrade(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](DE-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<a id="helper-683a7c75997f0e48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1382`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](DE-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<a id="helper-65b6dee44d64cb21"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1643`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<a id="helper-6abed0424b1dcdf9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1705`.

**Ergebnis:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](DE-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<a id="helper-6a2694280753a353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2092`.

`new []`

**Ergebnis:** `[]`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): [`bridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e): [`bridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](DE-Runtime-Helpers-0#helper-0b4808ae21b970c2): [`bridge.GameServerAddress`](DE-Runtime-Helpers-0#helper-0b4808ae21b970c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](DE-Runtime-Helpers-7#helper-7e99ac1c31c5224d): [`bridge.GameServerPort`](DE-Runtime-Helpers-7#helper-7e99ac1c31c5224d).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<a id="helper-69f8cd050831ea82"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1552`.

**Ergebnis:** `new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](DE-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](DE-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<a id="helper-6813cf6c5db7e5e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1665`.

**Ergebnis:** `new InjectionValue(bridge.GetActiveAbility())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](DE-Runtime-Helpers-5#helper-5f723db2a74adbab): `bridge.GetActiveAbility()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<a id="helper-6d2cfed2c462cfe9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1668`.

**Ergebnis:** `StringArray(bridge.GetMenuItems(Text(0), false))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](DE-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](DE-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<a id="helper-6a1f49a0b42e2c49"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2006`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](DE-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<a id="helper-63120908418238ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1349`.

**Ergebnis:** `new InjectionValue(InJournal(Text(0)))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](DE-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a id="helper-6d0780633fdeb8be"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2132`.

**Ergebnis:** `new InjectionValue(selectedJournalEntry?.Color ?? 0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<a id="helper-66a58ac13d344457"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1612`.

**Ergebnis:** `new InjectionValue(ReadPredictedCoordinate(1))`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](DE-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<a id="helper-64030c7faa9d8334"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1672`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](DE-Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-647432a633a9e16d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1433`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<a id="helper-6ecae46e8bf2dcf7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1733`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](DE-Runtime-Helpers-5#helper-5d3d2d95f9f743bd): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-6111d2cfd43a168b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1371`.

**Ergebnis:** `new InjectionValue(bridge.GetTargetCursorId())`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](DE-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<a id="helper-6bae7e7fb796a47e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1326`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-6861951d616d7bd1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1759`.

**Ergebnis:** `InjectionValue.Unit`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](DE-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<a id="helper-65df593943a129e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1720`.

**Ergebnis:** `new InjectionValue(bridge.WaitUntilTargeting(Arg(0)))`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](DE-Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<a id="helper-6e37075a9fed271e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1445`.

**Ergebnis:** `new InjectionValue(bridge.Weight)`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](DE-Runtime-Helpers-B#helper-ba8d744b2c98ef05): [`bridge.Weight`](DE-Runtime-Helpers-B#helper-ba8d744b2c98ef05).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "weight": return new InjectionValue(bridge.Weight);
```

<a id="helper-685bbe2236caf830"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2992`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3024`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](DE-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<a id="helper-6a92903e09756c67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3006`.

**Bedingungen:** `arguments.Length == 0`.

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a id="helper-634d90973f26a75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3036`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](DE-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<a id="helper-68756486f54a4026"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3143`.

**Bedingungen:** `arguments.Length == 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(NumberConversions.ToInt(arguments[0]), arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0, arguments.Length > 2 ? ResolveType(arguments[2]) : 0, arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1, arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3153`.

**Bedingungen:** `arguments.Length == 0`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]), NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]), NumberConversions.ToInt(arguments[3]), arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1, arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[7])`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Dieser Zweig behandelt nur den angegebenen Befehlsnamen.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3172`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](DE-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<a id="helper-6fc26f41fe0801c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Exists`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3956`.

`public int Exists(int id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```


<a id="helper-64a8627a832abeb4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue x, InjectionValue y`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6440`.

`public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)`

**Ergebnis:** `InjectionValue`.

**Aufrufe:**

- [`GetLandTileAt`](DE-Runtime-Helpers-6#helper-64a8627a832abeb4) ([2](DE-Runtime-Helpers-A#helper-aacb1df14a10e80c))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```


<a id="helper-6f285ee84aba557a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4104`.

`public int GetObject(string name)`

**Ergebnis:** `int`.

**Bedingungen:**

- `!TryGetObject(name, out int id)`

**Aufrufe:**

- [`TryGetObject`](DE-Runtime-Helpers-D#helper-d0dfc6c856a680b7) ([2](DE-Runtime-Helpers-F#helper-f5c47458d1e7c6ae))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue group, InjectionValue tileId`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6509`.

`public string GetTileName(InjectionValue group, InjectionValue tileId)`

**Ergebnis:** `string`.

**Aufrufe:**

- [`bridge.GetTileDataName`](DE-Runtime-Helpers-3#helper-3b3a2e4bb1083701)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```


<a id="helper-6ca2648abc52b697"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserStatic`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6526`.

`public string GetUserStatic(InjectionValue id)`

**Ergebnis:** `string`.

**Aufrufe:**

- `state.UserStatics.TryGetValue`
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```


<a id="helper-69f7ecfa59f9715b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3780`.

`public int GetY(string id)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`GetY`](DE-Runtime-Helpers-2#helper-20df63e0a5a77e91) ([2](DE-Runtime-Helpers-6#helper-69f7ecfa59f9715b) · [3](DE-Runtime-Helpers-E#helper-ec5432aa9ed31e8a))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```


<a id="helper-6c9510d369830259"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3982`.

`public int Hidden()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`Hidden`](DE-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0) ([2](DE-Runtime-Helpers-6#helper-6c9510d369830259) · [3](DE-Runtime-Helpers-F#helper-fb1ebcc94971dab1))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```


<a id="helper-648ab5d0b9c490ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5474`.

`public void Ignore(int id)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Ignore`](DE-Runtime-Helpers-5#helper-5126554ba770d524)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```


<a id="helper-68c36f19cb529c1a"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournal`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string pattern, int maxLinesOrIgnoreCase`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5597`.

`public int InJournal(string pattern, int maxLinesOrIgnoreCase)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`InJournalCore`](DE-Runtime-Helpers-B#helper-be348883783d5ef9)
- `Math.Max`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```


<a id="helper-6f695e00ebdfe0ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsHumanBody`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int graphic`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3947`.

`private static bool IsHumanBody(int graphic)`

**Ergebnis:** `bool`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static bool IsHumanBody(int graphic) => graphic == 0x0190 || graphic == 0x0191

            || graphic == 0x0192 || graphic == 0x0193 || graphic == 0x025D || graphic == 0x025E

            || graphic == 0x025F || graphic == 0x0260 || graphic == 0x029A || graphic == 0x029B

            || graphic == 0x02B6 || graphic == 0x02B7;
```


<a id="helper-6dcd41d0b81b99cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsTreeTile`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue x, InjectionValue y`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3531`.

`public int IsTreeTile(InjectionValue x, InjectionValue y)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.IsTreeTile`](DE-Runtime-Helpers-8#helper-8578db0117182c4c)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```


<a id="helper-6f9bab2b0df7c587"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5764`.

`private int JournalEntryTime(int index)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`JournalEntryTime`](DE-Runtime-Helpers-6#helper-6f9bab2b0df7c587) ([2](DE-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5))
- [`bridge.JournalTimestamp`](DE-Runtime-Helpers-5#helper-5dfb6d70b2500a05)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int JournalEntryTime(int index)

            => JournalEntryTime(bridge.JournalTimestamp(index));
```


<a id="helper-602327d3972ac4dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Morph`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int type`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6151`.

`public void Morph(int type)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Morph`](DE-Runtime-Helpers-1#helper-1cd0af3bc01b64c1)
- [`Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```


<a id="helper-657b552e86f9f9cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int id, int amount, int targetContainer, int x, int y, int z`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4781`.

`private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)`

**Ergebnis:** `bool`.

**Bedingungen:**

- `id == 0`
- `targetContainer == 0 && state.DropCheckCoord != 0`
- `Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2`

**Aufrufe:**

- [`bridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217)
- [`bridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac)
- `Math.Max`
- `Math.Abs`
- [`SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97)
- [`bridge.MoveItem`](DE-Runtime-Helpers-1#helper-1e5a8dcf2f65926e) ([2](DE-Runtime-Helpers-4#helper-4f578f760acfda3b))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5455`.

`private static string NormalizeApiName(string name)`

**Ergebnis:** `string`.

**Aufrufe:**

- `(name ?? string.Empty).Trim`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeApiName(string name)

        {

            return (name ?? string.Empty).Trim();

        }
```


<a id="helper-6a68a1150730bca4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RDblClick`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int x, int y`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5494`.

`public void RDblClick(int x, int y)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.RDblClick`](DE-Runtime-Helpers-E#helper-e9d0cde1421da7f8)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```


<a id="helper-69230d5b0add3341"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`

Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.

**Parameter:** `getter`, `names`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1072`.

`void AddText(Func<string> getter, params string[] names)`

**Ergebnis:** `void`.

**Aufrufe:** `metadata.NativeSubrutineExists`, `metadata.Add`, `metadata.IntrinsicVariableExists`, `metadata.AddIntrinsicVariable`.

**Bedingungen:** `!metadata.NativeSubrutineExists(name, 0)`; `!metadata.IntrinsicVariableExists(name)`.

**Aufrufe:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](DE-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 0)`.
- [`InjectionScript.Runtime.Metadata.Add`](DE-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, getter))`.
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](DE-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(name)`.
- [`InjectionScript.Runtime.Metadata.AddIntrinsicVariable`](DE-Runtime-Helpers-9#helper-92036741a6b85707): `metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter))`.

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue value`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5345`.

`private int ResolveCompactDistance(InjectionValue value)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`bridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97)
- `Math.Max`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactDistance(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindDistance() : Math.Max(0, parsed);

        }
```


<a id="helper-6bf1c344a711cfab"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetArm`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5839`.

`public void SetArm(string name)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`SetEquip`](DE-Runtime-Helpers-3#helper-3f3fc06f0774abbf)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetArm(string name)

            => SetEquip(name, armSets, weaponLayers, "Arm set.");
```


<a id="helper-6e981e93342a160d"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6256`.

`public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)`

**Ergebnis:** `void`.

**Bedingungen:**

- `!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _)`

**Aufrufe:**

- `repeatOrHandler.ToString`
- `string.IsNullOrWhiteSpace`
- [`NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91)
- [`SetEvent`](DE-Runtime-Helpers-6#helper-6e981e93342a160d) ([2](DE-Runtime-Helpers-B#helper-bdda263848663aa6) · [3](DE-Runtime-Helpers-F#helper-f1e1a34fe9b9b2fe))

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int index`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5666`.

`public void SetJournalLine(int index)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.SetJournalLine`](DE-Runtime-Helpers-5#helper-58d3c68d5de2b9af) ([2](DE-Runtime-Helpers-8#helper-8b45c5b28accf6aa))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```


<a id="helper-66fb45b9e4b6fdd2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Terminate`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6164`.

`public void Terminate()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Terminate`](DE-Runtime-Helpers-9#helper-95d64ec97c642bfc)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```


<a id="helper-6205bb5821527188"></a>
## `InjectionScript.Runtime.InjectionApiUO.Terminate`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string subrutineName`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6163`.

`public void Terminate(string subrutineName)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.Terminate`](DE-Runtime-Helpers-9#helper-95d64ec97c642bfc)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```


<a id="helper-68926b02930238ec"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextOpen`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5567`.

`public void TextOpen()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.TextOpen`](DE-Runtime-Helpers-1#helper-1a586c0558acf8ce)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```


<a id="helper-6cbc3862ce739a06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue flag`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6241`.

`public void Track(InjectionValue flag)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`Track`](DE-Runtime-Helpers-5#helper-51a1670bee6192d4) ([2](DE-Runtime-Helpers-6#helper-6cbc3862ce739a06) · [3](DE-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8) · [4](DE-Runtime-Helpers-C#helper-cfd336780e1cc50d))
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- [`GetX`](DE-Runtime-Helpers-2#helper-27cc446e7a443f4f) ([2](DE-Runtime-Helpers-3#helper-387ce7e60dc28bc5) · [3](DE-Runtime-Helpers-D#helper-d2824ca78fc824ed))
- [`GetY`](DE-Runtime-Helpers-2#helper-20df63e0a5a77e91) ([2](DE-Runtime-Helpers-6#helper-69f7ecfa59f9715b) · [3](DE-Runtime-Helpers-E#helper-ec5432aa9ed31e8a))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```


<a id="helper-66b335b0beda9251"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3519`.

`public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.TradeCheck`](DE-Runtime-Helpers-F#helper-fb1485e00b69450c)
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```


<a id="helper-656f4979bb61a402"></a>
## `InjectionScript.Runtime.InjectionApiUO.Unequip`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int[] supportedLayers, string successMessage`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5951`.

`private int Unequip(int[] supportedLayers, string successMessage)`

**Ergebnis:** `int`.

**Bedingungen:**

- `bridge.ObjAtLayer(layer) != 0`
- `state.DressSpeed > 0`

**Aufrufe:**

- [`bridge.ObjAtLayer`](DE-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd)
- [`bridge.Unequip`](DE-Runtime-Helpers-F#helper-f94cf662ee168973)
- `injectionApi.Wait`
- [`SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4583`.

`public void UnsetReceivingContainer()`

**Ergebnis:** `void`.

**Aufrufe:**

- [`bridge.UnsetReceivingContainer`](DE-Runtime-Helpers-7#helper-77f7bed12f84aed1)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```


<a id="helper-61f77dc98822ac2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseObject`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4134`.

`public void UseObject(string id)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`UseObject`](DE-Runtime-Helpers-6#helper-61f77dc98822ac2d) ([2](DE-Runtime-Helpers-9#helper-90cb4c05306cf655))
- [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```


<a id="helper-6a4068436c7d1372"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int type, int color`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4191`.

`public int UseType(int type, int color)`

**Ergebnis:** `int`.

**Aufrufe:**

- [`CompactUseType`](DE-Runtime-Helpers-F#helper-fe13ff5d3dc984d4)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```


<a id="helper-60c509d6f676290f"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `int startTime, int maxDelay, string text`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5669`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text)`

**Ergebnis:** `void`.

**Aufrufe:**

- [`WaitingForJournalText`](DE-Runtime-Helpers-6#helper-60c509d6f676290f) ([2](DE-Runtime-Helpers-7#helper-7079f0ee6b874760) · [3](DE-Runtime-Helpers-A#helper-a2530ebebb1f3490) · [4](DE-Runtime-Helpers-C#helper-ce2381fc2620aeb5))

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```


<a id="helper-60bebe6b17e89fb4"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3538`.

`public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)`

**Ergebnis:** `int`.

**Bedingungen:**

- `identity.Length == 0`
- `!identity.Equals(previousIdentity, StringComparison.Ordinal)`
- `observedMenuCount >= requiredMenuCount && nameMatches`
- `blockMenu`

**Aufrufe:**

- `Math.Max`
- [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5))
- `menuNameValue.ToString`
- `timeSource.Now.AddMilliseconds`
- [`TriggerWaitAction`](DE-Runtime-Helpers-4#helper-4b34b4cd7f79f627)
- [`bridge.GetLastMenuIdentity`](DE-Runtime-Helpers-B#helper-b1dc7714eb69ca02)
- `identity.Equals`
- [`bridge.GetLastMenuCaption`](DE-Runtime-Helpers-D#helper-de73435894a0a88c)
- `caption.Equals`
- [`bridge.CloseMenu`](DE-Runtime-Helpers-7#helper-75da68b15225de74)
- [`bridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793)
- `Math.Min`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3533`.

`public int WaitingMenu()`

**Ergebnis:** `int`.

**Aufrufe:**

- [`bridge.WaitingMenu`](DE-Runtime-Helpers-A#helper-aaf35b54c1fdea1d)

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```


<a id="helper-63f844a063d41b62"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4882`.

`values`

**Ergebnis:** `values`.

**Ergebnis:** `new InjectionValue(CompactFindMan(values))`.

**Aufrufe:** [`CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](DE-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a id="helper-65f249dc3519389d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1128`.

**Ergebnis:** `bridge.FollowersMax`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](DE-Runtime-Helpers-1#helper-1c8085a541f4961e): [`bridge.FollowersMax`](DE-Runtime-Helpers-1#helper-1c8085a541f4961e).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

<a id="helper-6b9b014aeeb20658"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**Ergebnis:** `bridge.Intelligence`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](DE-Runtime-Helpers-0#helper-0a24187e0c144474): [`bridge.Intelligence`](DE-Runtime-Helpers-0#helper-0a24187e0c144474).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-6620a19ea778dc7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStamina]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Ergebnis:** `bridge.Stamina`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](DE-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](DE-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-6aed10a9d1f6aee8"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:698`.

`values`

**Ergebnis:** `values`.

**Ergebnis:** `new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))`.

**Aufrufe:** [`SkillVal`](DE-Runtime-Helpers-C#helper-cd2c5ac597adcd0a) ([2](DE-Runtime-Helpers-F#helper-ffca0e5f05af8228)), `values[0].ToString`, [`NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4) ([2](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5)).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](DE-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<a id="helper-6e3f4347ce17cca1"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Stamina]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**Ergebnis:** `bridge.Stamina`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](DE-Runtime-Helpers-E#helper-eb1c328eaa78d880): [`bridge.Stamina`](DE-Runtime-Helpers-E#helper-eb1c328eaa78d880).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-6d2d251fa027ae36"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**Ergebnis:** `bridge.Strength`.

**Aufrufe:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): [`bridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-6b3c18c5dc157f6b"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d)).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-6b134ee3752c3ee2"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`

Liefert den Wert des folgenden Ausdrucks.

**Parameter:** Keine Parameter.

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1092`.

`value`

**Ergebnis:** `value`.

**Ergebnis:** `getter(GetObject(value))`.

**Aufrufe:** `getter`, [`GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a) ([2](DE-Runtime-Helpers-9#helper-93966f714d89546d)).

**Aufrufe:**
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

<a id="helper-6deb2edd03db077c"></a>
## `InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `name`, `args`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:424`.

`private InjectionValue CallNativeSubrutine(string name, params InjectionValue[] args)`

**Ergebnis:** `void`.

**Bedingungen:**

- `!Metadata.TryGetNativeSubrutine("UO." + name, args, out var nativeSubrutine)`
- `result.Kind != InjectionValueKind.Unit && name.IndexOf("Info", StringComparison.OrdinalIgnoreCase) < 0`

**Aufrufe:**

- [`Checkpoint`](DE-Runtime-Helpers-D#helper-d102ef4abc7e6e44)
- [`Metadata.TryGetNativeSubrutine`](DE-Runtime-Helpers-1#helper-13abd4598139e0b2)
- `nativeSubrutine.Call`
- `name.IndexOf`
- [`bridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e) ([2](DE-Runtime-Helpers-C#helper-c717484eee38f833))
- `result.ToString`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string parameters`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:10`.

`public void Exec(string parameters)`

**Ergebnis:** `void`.

**Bedingungen:**

- `parts.Length == 0`
- `command.StartsWith("UO.", StringComparison.OrdinalIgnoreCase)`

**Aufrufe:**

- `Tokenize(parameters).ToArray`
- [`Tokenize`](DE-Runtime-Helpers-5#helper-54572e913ee302db)
- `command.StartsWith`
- `command.Substring`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `Keine Parameter.`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:405`.

`public override string ToString()`

**Ergebnis:** `string`.

**Aufrufe:**

- `Integer.ToString`
- `Decimal.ToString`
- [`FormatArray`](DE-Runtime-Helpers-5#helper-55e4aca2d2d92c7f)

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `short id`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:80`.

`public static string ToHex(short id)`

**Ergebnis:** `string`.

**Aufrufe:**

—

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public static string ToHex(short id) => $"0x{id:X4}";
```


<a id="helper-6c6377ba1abc9714"></a>
## `InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `byte[] bytes`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs:26`.

`internal void ReplaceBytes(byte[] bytes)`

**Ergebnis:** `void`.

**Bedingungen:**

- `bytes == null`

**Aufrufe:**

- `stream.SetLength`
- `Array.Empty<byte>`
- `stream.Write`

Interner Implementierungscode; kein eigenständiges Skript.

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

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:45`.

`public string GetGlobal(string name)`

**Ergebnis:** `string`.

**Aufrufe:**

- `GetGlobalShared`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name) => GetGlobalShared(name);
```


<a id="helper-67350b39123cd76a"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.RequireName`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `string name`

**Quelle:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:115`.

`private static string RequireName(string name)`

**Ergebnis:** `string`.

**Bedingungen:**

- `string.IsNullOrWhiteSpace(name)`

**Aufrufe:**

- `string.IsNullOrWhiteSpace`
- `nameof`
- `name.Trim`

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string RequireName(string name)
        {
            if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Ignore list name must not be empty.", nameof(name));
            return name.Trim();
        }
```


<a id="helper-6a5d54414c86f385"></a>
## `ClassicUO.Game.Managers.NativeMountController.Request`

Führt die gezeigten Aufrufe und Zustandsänderungen aus.

**Parameter:** `World world, uint target, bool mount, Action<uint> sendUse, long now`

**Quelle:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:25`.

`internal bool Request(World world, uint target, bool mount, Action<uint> sendUse, long now)`

**Ergebnis:** `bool`.

**Bedingungen:**

- `player == null || player.IsDestroyed || player.IsDead || !world.InGame`
- `_pendingPlayer != null`
- `!ReferenceEquals(_pendingPlayer, player) || layerSerial != _pendingLayer
                    || now >= _pendingUntil`
- `mount`

**Aufrufe:**

- [`Clear`](DE-Runtime-Helpers-A#helper-a777730657afb62d)
- `player.FindItemByLayer`
- `ReferenceEquals`
- `world.Get`
- `Math.Max`
- `Math.Abs`
- [`IsCarriedBy`](DE-Runtime-Helpers-9#helper-9b0f3f76b8b75029)
- `sendUse`

Der vollständige Code steht in der Quelldatei; es folgen genaue Auszüge.

Interner Implementierungscode; kein eigenständiges Skript.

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
