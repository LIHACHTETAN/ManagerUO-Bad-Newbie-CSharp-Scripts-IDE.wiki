[Українська](Runtime-Helpers-6) · [Русский](RU-Runtime-Helpers-6) · [English](EN-Runtime-Helpers-6) · [Deutsch](DE-Runtime-Helpers-6) · [Français](FR-Runtime-Helpers-6) · [Italiano](IT-Runtime-Helpers-6) · [Español](ES-Runtime-Helpers-6) · [繁體中文](ZH-TW-Runtime-Helpers-6) · [日本語](JA-Runtime-Helpers-6) · [한국어](KO-Runtime-Helpers-6)

# 보조 함수 6

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

<a id="helper-6111a5a7de81740f"></a>
## `ClassicUO.CSharp.CSharpCallbacks.Remove`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `listener`

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:239`.

`private void Remove(Listener listener)`

**결과:** `void`.

**호출:** `listeners.Remove`, `listener.Source.Dispose`.

**조건:** `listener.Closed`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void Remove(Listener listener)
    {
        lock (sync) { if (listener.Closed) return; listener.Closed = true; listeners.Remove(listener); }
        listener.Source.Dispose();
    }
```

<a id="helper-63341463bcc61a9e"></a>
## `ClassicUO.CSharp.CSharpCallbacks.RemoveState`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `name`

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpCallbacks.cs:386`.

`private void RemoveState(string name)`

**결과:** `void`.

**호출:** `stateEvents.Remove`, `.Dispose`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void RemoveState(string name)
    {
        StateEvent? state;
        lock (sync) { stateEvents.Remove(name, out state); }
        state?.Subscription?.Dispose();
    }
```

<a id="helper-649858299f5d1016"></a>
## `ClassicUO.CSharp.CSharpExecutionScope.VerifyActive`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.CSharp/CSharpScriptEngine.cs:576`.

`internal static void VerifyActive()`

**결과:** `void`.

**호출:** `.Verify`.

**조건:** `CurrentFinalization.Value?.IsActive == true`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `value`

**소스:** `Project_Full/src/ClassicUO.Client/Configuration/ProfileManager.cs:311`.

`private static string EncodePathSegment(string value)`

**결과:** `string`.

**결과:** `"UnknownServer"`; `result`.

**호출:** `string.IsNullOrWhiteSpace`, `IsWindowsTrimmedSuffix`, `builder.Append('~').Append`, `builder.Append`, `((int)character).ToString`, `builder.ToString`, `result.Split`, `baseName.Equals`.

**조건:** `string.IsNullOrWhiteSpace(value)`; `windowsInvalid || windowsTrimmedAtEnd`; `baseName.Equals("CON", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("PRN", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("AUX", StringComparison.OrdinalIgnoreCase)

                || baseName.Equals("NUL", StringComparison.OrdinalIgnoreCase)

                || baseName.Length == 4

                && (baseName.StartsWith("COM", StringComparison.OrdinalIgnoreCase)

                    || baseName.StartsWith("LPT", StringComparison.OrdinalIgnoreCase))

                && baseName[3] is >= '1' and <= '9'`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1555`.

`public void ActivateHandle()`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequireGameView`](KO-Runtime-Helpers-3#helper-33453f381be53e7c): `RequireGameView("ActivateHandle")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

<a id="helper-6aed3108867cf0c8"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `name`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2165`.

`public void AddChatUserIgnore(string name)`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => JournalManager.AddYokoIgnoredUser(name))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => JournalManager.AddYokoIgnoredUser(name))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.JournalManager.AddYokoIgnoredUser`](KO-Runtime-Helpers-A#helper-a0f7bf33e39ae75c): `JournalManager.AddYokoIgnoredUser(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

<a id="helper-62800ff204dc86e1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `caption`, `item`, `persistent`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:698`.

`public void AddMenuHook(string caption, string item, bool persistent)`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _manager.AddMenuHook(caption, item, persistent))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _manager.AddMenuHook(caption, item, persistent))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.YokoInjectionManager.AddMenuHook`](KO-Runtime-Helpers-0#helper-0ce17ebbc2147ae8): `_manager.AddMenuHook(caption, item, persistent)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

<a id="helper-6b064fd7a70d83c1"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `uiWindowType`, `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3065`.

`public void CloseClientWindow(int uiWindowType, int id)`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (uiWindowType == 2) _world.CharacterPanels.Profile(unchecked((uint)id))?.Close(true); if (uiWindowType == 0) _world.NativePopups.Close(SessionPopupKind.Paperdoll, unchecked((uint)id)); if (uiWindowType == 3) _world.Containers.Close(unchecked((uint)id)); bool MatchesType(Gump gump) => uiWindowType switch { 0 => gump is PaperDollGump, 1 => gump is StatusGumpBase, 2 => gump is ProfileGump, 3 => gump is ContainerGump, _ => false }; foreach (Gump gump in UIManager.Gumps.Where(gump => !gump.IsDisposed && gump.LocalSerial == unchecked((uint)id) && MatchesType(gump)).ToArray()) gump.Dispose(); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (uiWindowType == 2) _world.CharacterPanels.Profile(unchecked((uint)id))?.Close(true); if (uiWindowType == 0) _world.NativePopups.Close(SessionPopupKind.Paperdoll, unchecked((uint)id)); if (uiWindowType == 3) _world.Containers.Close(unchecked((uint)id)); bool MatchesType(Gump gump) => uiWindowType switch { 0 => gump is PaperDollGump, 1 => gump is StatusGumpBase, 2 => gump is ProfileGump, 3 => gump is ContainerGump, _ => false }; foreach (Gump gump in UIManager.Gumps.Where(gump => !gump.IsDisposed && gump.LocalSerial == unchecked((uint)id) && MatchesType(gump)).ToArray()) gump.Dispose(); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow::MatchesType`](KO-Runtime-Helpers-4#helper-40ed9d7a0d4279ba): `MatchesType(gump)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

        });
```

<a id="helper-62e3ccc8649eaeef"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`

아래 식의 값을 반환합니다.

**매개변수:** `tradeNumber`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:285`.

`public int ConfirmTrade(int tradeNumber)`

**결과:** `int`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; if (!gump.ImAccepting) { gump.ImAccepting = true; GameActions.AcceptTrade(gump.ID1, true); } return 1; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { ISessionTrade gump = FindNumberedTrade(tradeNumber); if (gump == null) return 0; if (!gump.ImAccepting) { gump.ImAccepting = true; GameActions.AcceptTrade(gump.ID1, true); } return 1; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindNumberedTrade`](KO-Runtime-Helpers-5#helper-5bafb347c49475d6): `FindNumberedTrade(tradeNumber)`.
- [`ClassicUO.Game.GameActions.AcceptTrade`](KO-Runtime-Helpers-5#helper-5679cb0a82d26ca2): `GameActions.AcceptTrade(gump.ID1, true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2935`.

`public int ContainerOf(int id)`

**결과:** `int`.

**결과:** `Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

<a id="helper-6ddf430c0f72b0fb"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DescribeControl`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `control`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4199`.

`private static string DescribeControl(Control control)`

**결과:** `string`.

**결과:** `logical.Describe()`; `string.IsNullOrWhiteSpace(text) ? common : common + $" text={text}"`.

**호출:** `logical.Describe`, `control.GetType`, `GetControlText`, `string.IsNullOrWhiteSpace`.

**조건:** `control is SessionGumpControl logical`; `control is Button button`; `control is Checkbox checkbox`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetControlText`](KO-Runtime-Helpers-2#helper-2b37a5768fb80c90): `GetControlText(control)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `subrutineName`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2920`.

`public void Exec(string subrutineName)`

**결과:** `void`.

**호출:** `_manager.RunNamedProcedureFromScript`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Exec(string subrutineName)

        {

            _manager.RunNamedProcedureFromScript(subrutineName, _csharpGlobals?.Cancellation ?? _cancellationToken);

        }
```

<a id="helper-6cb9ba66923a2017"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:208`.

`public int GetDropDelay()`

**결과:** `int`.

**결과:** `State.GrabDelay`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetDropDelay() => State.GrabDelay;
```

<a id="helper-6bd5b8fe6baef9ce"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:624`.

`public int GetFlags(int id)`

**결과:** `int`.

**결과:** `Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.World.Get`](KO-Runtime-Helpers-2#helper-2db077d0d3fe1cb0): `_world.Get((uint)id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

<a id="helper-64621b9650b3e924"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpCount`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3009`.

`public int GetGumpCount()`

**결과:** `int`.

**결과:** `Invoke(() => ServerGumpsUnsafe().Count)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => ServerGumpsUnsafe().Count)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => ServerGumpsUnsafe().Count)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](KO-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

<a id="helper-6fdb3556f671bdc9"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpSerial`

아래 식의 값을 반환합니다.

**매개변수:** `index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3019`.

`public int GetGumpSerial(int index)`

**결과:** `int`.

**결과:** `Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0))`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0))`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](KO-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

<a id="helper-6f6c1fa4aa5de610"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetScriptPath`

아래 식의 값을 반환합니다.

**매개변수:** `index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:320`.

`public string GetScriptPath(int index)`

**결과:** `string`.

**결과:** `_manager.GetScriptPath(index)`.

**호출:** `_manager.GetScriptPath`.

**호출:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetScriptPath`](KO-Runtime-Helpers-A#helper-a449d3ddd037db37): `_manager.GetScriptPath(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetScriptPath(int index) => _manager.GetScriptPath(index);
```

<a id="helper-616d12b4b218ed3e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt::Write16`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `buffer`, `offset`, `value`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:3346`.

`static void Write16(byte[] buffer, int offset, int value)`

**결과:** `void`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
static void Write16(byte[] buffer, int offset, int value)

            {

                buffer[offset] = (byte)value;

                buffer[offset + 1] = (byte)(value >> 8);

            }
```

<a id="helper-645bfb722a27829f"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWaitTargetQueue`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1293`.

`public int[] GetWaitTargetQueue()`

**결과:** `int[]`.

**결과:** `_manager.GetPendingTargetSerials()`.

**호출:** `_manager.GetPendingTargetSerials`.

**호출:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.GetPendingTargetSerials`](KO-Runtime-Helpers-7#helper-7540976776b4b53b): `_manager.GetPendingTargetSerials()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

<a id="helper-6a5f444900d40366"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2167`.

`public int JournalEntryCount()`

**결과:** `int`.

**결과:** `Invoke(() => JournalManager.Entries.Count)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => JournalManager.Entries.Count)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => JournalManager.Entries.Count)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

<a id="helper-65c6654762b535b4"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2168`.

`public int JournalMatchCount()`

**결과:** `int`.

**결과:** `_journalMatchCount`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int JournalMatchCount() => _journalMatchCount;
```

<a id="helper-66c382322d6c1cea"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:151`.

`public int LastTarget`

**결과:** `int`.

**결과:** `Invoke(() => (int)_world.TargetManager.LastTargetInfo.Serial)`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => (int)_world.TargetManager.LastTargetInfo.Serial)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => (int)_world.TargetManager.LastTargetInfo.Serial)`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastTarget => Invoke(() => (int)_world.TargetManager.LastTargetInfo.Serial);
```

<a id="helper-6b1024548571bd2e"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1294`.

`public int[] LastTile()`

**결과:** `int[]`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { LastTargetInfo info = _world.TargetManager.LastTargetInfo; return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z }; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { LastTargetInfo info = _world.TargetManager.LastTargetInfo; return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z }; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int[] LastTile() => Invoke(() =>

        {

            LastTargetInfo info = _world.TargetManager.LastTargetInfo;

            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };

        });
```

<a id="helper-6305c09aff24a0c3"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveTo`

아래 식의 값을 반환합니다.

**매개변수:** `x`, `y`, `z`, `accuracy`, `running`, `staminaThreshold`, `openDoor`, `throughCorner`, `throughNpcs`, `heuristicMultiplier`, `turnCost`, `exitOnDisconnect`, `accuracyZ`, `optimized`, `betweenTwoCorners`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1463`.

`public int MoveTo(int x, int y, int z, int accuracy, bool running, int staminaThreshold,

            bool openDoor, bool throughCorner, bool throughNpcs, int heuristicMultiplier,

            int turnCost, bool exitOnDisconnect, int accuracyZ = 255, bool optimized = true,

            bool betweenTwoCorners = false)`

**결과:** `int`.

**호출:** `Invoke`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

                ScriptPathObstacles.Create(_csharpState, this), incremental: true);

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `id`, `delay`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1484`.

`public void ReceiveObjectName(int id, int delay)`

**결과:** `void`.

**호출:** `Click`, `Stopwatch.StartNew`, `Math.Max`, `string.IsNullOrEmpty`, `GetName`, `Wait`, `Math.Min`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Click`](KO-Runtime-Helpers-C#helper-c79de219abf1a936): `Click(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](KO-Runtime-Helpers-8#helper-85a5bc26826c730b): `GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `Wait((int)Math.Min(25, Math.Max(1L, delay - elapsed.ElapsedMilliseconds)))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:297`.

`public void RequestVirtuesGump()`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player != null) GameActions.ReplyGump(_world.Player, 0x000001CD, 0x00000001, new[] { _world.Player.Serial }, Array.Empty<Tuple<ushort, string>>()); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player != null) GameActions.ReplyGump(_world.Player, 0x000001CD, 0x00000001, new[] { _world.Player.Serial }, Array.Empty<Tuple<ushort, string>>()); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.GameActions.ReplyGump`](KO-Runtime-Helpers-5#helper-5c6fbbe504e8a953): `GameActions.ReplyGump(_world.Player, 0x000001CD, 0x00000001, new[] { _world.Player.Serial }, Array.Empty<Tuple<ushort, string>>())`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void RequestVirtuesGump() => Invoke(() =>

        {

            if (_world.Player != null)

                GameActions.ReplyGump(_world.Player, 0x000001CD, 0x00000001, new[] { _world.Player.Serial }, Array.Empty<Tuple<ushort, string>>());

        });
```

<a id="helper-6be4382124394f57"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveGumpUnsafe`

코드에 표시된 규칙에 따라 인수를 분석하거나 값을 찾습니다.

**매개변수:** `gumpId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:4161`.

`private Gump ResolveGumpUnsafe(int gumpId)`

**결과:** `Gump`.

**결과:** `_selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault()`.

**호출:** `ServerGumpsUnsafe`, `gumps.LastOrDefault`, `gumps.FirstOrDefault`.

**조건:** `gumpId == -1`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerGumpsUnsafe`](KO-Runtime-Helpers-A#helper-a57b7cbc80e78733): `ServerGumpsUnsafe()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:743`.

`public int SelectContainer()`

**결과:** `int`.

**결과:** `SelectObject() is Item item ? (int)item.Serial : 0`.

**호출:** `SelectObject`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SelectObject`](KO-Runtime-Helpers-D#helper-d44a4e220647ecf6): `SelectObject()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int SelectContainer() => SelectObject() is Item item ? (int)item.Serial : 0;
```

<a id="helper-602536a93282a34d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendServerSpeech`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `command`, `message`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1571`.

`private void SendServerSpeech(string command, string message)`

**결과:** `void`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { GameActions.Say(message ?? string.Empty, allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND); ReportStatus($"{command} delivered through ClassicUO server speech"); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { GameActions.Say(message ?? string.Empty, allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND); ReportStatus($"{command} delivered through ClassicUO server speech"); })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReportStatus`](KO-Runtime-Helpers-4#helper-4ae64a5b7df51418): `ReportStatus($"{command} delivered through ClassicUO server speech")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void SendServerSpeech(string command, string message) => Invoke(() =>

        {

            GameActions.Say(message ?? string.Empty, allowYokoCommand: SCRIPT_SAY_ALLOW_YOKO_COMMAND);

            ReportStatus($"{command} delivered through ClassicUO server speech");

        });
```

<a id="helper-6daa5764082c0242"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StartScript`

아래 식의 값을 반환합니다.

**매개변수:** `path`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:323`.

`public int StartScript(string path)`

**결과:** `int`.

**결과:** `_manager.StartScript(path)`.

**호출:** `_manager.StartScript`.

**호출:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.StartScript`](KO-Runtime-Helpers-B#helper-b93a6abc5227fa4f): `_manager.StartScript(path)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int StartScript(string path) => _manager.StartScript(path);
```

<a id="helper-6396faf76b8c66a5"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToClassicUOCastIndex`

아래 식의 값을 반환합니다.

**매개변수:** `spellId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2398`.

`internal static int ToClassicUOCastIndex(int spellId)`

**결과:** `int`.

**결과:** `spellId`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal static int ToClassicUOCastIndex(int spellId) => spellId;
```

<a id="helper-6b38f21c5f61455d"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TryMoveItemRequest`

아래 식의 값을 반환합니다.

**매개변수:** `id`, `amount`, `destination`, `x`, `y`, `z`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:1338`.

`private bool TryMoveItemRequest(int id, int amount, int destination, int x, int y, int z)`

**결과:** `bool`.

**결과:** `TryMoveItemRequest(_world, id, amount, destination, x, y, z)`.

**호출:** `TryMoveItemRequest`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private bool TryMoveItemRequest(int id, int amount, int destination, int x, int y, int z)

            => TryMoveItemRequest(_world, id, amount, destination, x, y, z);
```

<a id="helper-64cbbf3b72112897"></a>
## `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`

아래 식의 값을 반환합니다.

**매개변수:** `abilityId`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs:2431`.

`public int UseAbility(int abilityId)`

**결과:** `int`.

**호출:** `Invoke`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-F#helper-f9c8d34ef23eef49): `Invoke(() => { if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length) return 0; int primary = (byte)_world.Player.Abilities[0] & 0x7F; int secondary = (byte)_world.Player.Abilities[1] & 0x7F; if (abilityId == primary) { GameActions.UsePrimaryAbility(_world); return 1; } if (abilityId == secondary) { GameActions.UseSecondaryAbility(_world); return 1; } return 0; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Invoke`](KO-Runtime-Helpers-C#helper-c5cd94bf01b57ed6): `Invoke(() => { if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length) return 0; int primary = (byte)_world.Player.Abilities[0] & 0x7F; int secondary = (byte)_world.Player.Abilities[1] & 0x7F; if (abilityId == primary) { GameActions.UsePrimaryAbility(_world); return 1; } if (abilityId == secondary) { GameActions.UseSecondaryAbility(_world); return 1; } return 0; })`. 오버로드 후보입니다. 소스는 선택되는 후보를 확정하지 않습니다.
- [`ClassicUO.Game.GameActions.UsePrimaryAbility`](KO-Runtime-Helpers-2#helper-22a8303679c3cd2e): `GameActions.UsePrimaryAbility(_world)`.
- [`ClassicUO.Game.GameActions.UseSecondaryAbility`](KO-Runtime-Helpers-B#helper-b9fcdf6fcf0df505): `GameActions.UseSecondaryAbility(_world)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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
## `ClassicUO.Game.Managers.YokoIdeToolBuffers.AppendOutput`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `scriptKey`, `text`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoIdeToolBuffers.cs:124`.

`internal void AppendOutput(string scriptKey, string text)`

**결과:** `void`.

**호출:** `_output.Add`, `_clock`, `NormalizeKey`, `NormalizeText`, `TrimOldest`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal void AppendOutput(string scriptKey, string text)
        {
            lock (_sync)
            {
                _output.Add(new YokoOutputEntry
                {
                    Sequence = ++_sequence,
                    Timestamp = _clock(),
                    ScriptKey = NormalizeKey(scriptKey),
                    Text = NormalizeText(text)
                });
                TrimOldest(_output);
                _revision++;
            }
        }
```

<a id="helper-6d69523cc2d50ec1"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.InvokeOnGameThread`

작업을 게임 스레드로 전달하고 취소를 처리합니다.

**매개변수:** `callback`, `cancellationToken`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3488`.

`internal void InvokeOnGameThread(Action callback, CancellationToken cancellationToken)`

**결과:** `void`.

**호출:** `InvokeOnGameThread`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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
## `ClassicUO.Game.Managers.YokoInjectionManager.PauseResumeScript`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `index`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:2841`.

`internal void PauseResumeScript(int index)`

**결과:** `void`.

**호출:** `ElementAt`, `RunningScripts`, `script.ToggleManualPause`, `MarkRuntimeStateChanged`.

**조건:** `script == null`.

**호출:**
- [`ClassicUO.Game.Managers.YokoInjectionManager.ElementAt`](KO-Runtime-Helpers-A#helper-ab38093cb8f57230): `ElementAt(RunningScripts(), index)`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.RunningScripts`](KO-Runtime-Helpers-5#helper-5a80738326fc1656): `RunningScripts()`.
- [`ClassicUO.Game.Managers.YokoInjectionManager.MarkRuntimeStateChanged`](KO-Runtime-Helpers-7#helper-7beb168b26946777): `MarkRuntimeStateChanged()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal void PauseResumeScript(int index)
        {
            YokoRunningScript script = ElementAt(RunningScripts(), index);
            if (script == null)
                return;

            script.ToggleManualPause();
            MarkRuntimeStateChanged();
        }
```

<a id="helper-6b9eab740c7de9ea"></a>
## `ClassicUO.Game.Managers.YokoInjectionManager.SetStatus`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `text`, `scriptKey`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs:3749`.

`internal void SetStatus(string text, string scriptKey = null)`

**결과:** `void`.

**호출:** `IsScriptPublicationCurrent`, `Volatile.Write`, `PublishStatus`.

**조건:** `!IsScriptPublicationCurrent(scriptKey)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
internal void SetStatus(string text, string scriptKey = null)
        {
            if (!IsScriptPublicationCurrent(scriptKey))
                return;
            Volatile.Write(ref _statusPriority, 1);
            PublishStatus(text, scriptKey);
        }
```

<a id="helper-63ed1fa127b36fd3"></a>
## `ClassicUO.Game.SerialHelper.IsMobile`

아래 식의 값을 반환합니다.

**매개변수:** `serial`

**소스:** `Project_Full/src/ClassicUO.Client/Game/SerialHelper.cs:16`.

`public static bool IsMobile(uint serial)`

**결과:** `bool`.

**결과:** `serial > 0 && serial < 0x40000000`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
[MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static bool IsMobile(uint serial)
        {
            return serial > 0 && serial < 0x40000000;
        }
```

<a id="helper-6083e6b415a34ec0"></a>
## `ClassicUO.Game.World.ChangeSeason`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `season`, `music`

**소스:** `Project_Full/src/ClassicUO.Client/Game/World.cs:321`.

`public void ChangeSeason(Season season, int music)`

**결과:** `void`.

**호출:** `Map.GetUsedChunks`, `.GetHeadObject`, `obj.UpdateGraphicBySeason`, `.GetCurrentMusic`, `audio.PlayMusic`.

**조건:** `audio != null && (currentMusic == null || currentMusic.Index == audio.LoginMusicIndex)`.

**호출:**
- [`ClassicUO.Game.Map.Map.GetUsedChunks`](KO-Runtime-Helpers-8#helper-805ba208dabe069d): `Map.GetUsedChunks()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `value`, `wordIndex`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:41`.

`private static string GetWord(string value,int wordIndex)`

**결과:** `string`.

**결과:** `GetWord(value,wordIndex," ")`.

**호출:** `GetWord`.

**호출:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](KO-Runtime-Helpers-4#helper-43a601d890170d61): `GetWord(value,wordIndex," ")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```

<a id="helper-64929a41121b2aea"></a>
## `InjectionScript.Runtime.InjectionApi.SplitWords`

아래 식의 값을 반환합니다.

**매개변수:** `value`, `delimiter`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs:36`.

`private static string[] SplitWords(string value,string delimiter)`

**결과:** `string[]`.

**결과:** `string.IsNullOrEmpty(delimiter)||delimiter==" "?value.Split((char[])null,StringSplitOptions.RemoveEmptyEntries):value.Split(new[]{delimiter},StringSplitOptions.RemoveEmptyEntries)`.

**호출:** `string.IsNullOrEmpty`, `value.Split`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string[] SplitWords(string value,string delimiter)
        {
            value=value??string.Empty;
            return string.IsNullOrEmpty(delimiter)||delimiter==" "?value.Split((char[])null,StringSplitOptions.RemoveEmptyEntries):value.Split(new[]{delimiter},StringSplitOptions.RemoveEmptyEntries);
        }
```

<a id="helper-6ae8d30e9c9f4c69"></a>
## `InjectionScript.Runtime.InjectionApiUO.CalculateDirection`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `fromX`, `fromY`, `toX`, `toY`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2829`.

`private static int CalculateDirection(int fromX, int fromY, int toX, int toY)`

**결과:** `int`.

**결과:** `100`; `dy < 0 ? 0 : 4`; `dx > 0 ? 2 : 6`; `dy < 0 ? 1 : 3`; `dy > 0 ? 5 : 7`.

**호출:** `Math.Sign`.

**조건:** `dx == 0 && dy == 0`; `dx == 0`; `dy == 0`; `dx > 0`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5050`.

`private int CompactAttackNearest(InjectionValue[] values)`

**결과:** `int`.

**결과:** `0`; `serial`.

**호출:** `ResolveCompactDistance`, `bridge.GetFindDistance`, `ResolveCompactMaxZ`, `bridge.GetFindVertical`, `ToBoolean`, `NumberConversions.ToInt`, `TryResolveClassRules`, `FilterMobiles`.

**조건:** `!TryResolveClassRules(classMask, out EquipmentClassRule[] rules)`; `serial != 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactDistance`](KO-Runtime-Helpers-6#helper-6cd9bbd8eee52d89): `ResolveCompactDistance(values[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](KO-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveCompactMaxZ`](KO-Runtime-Helpers-7#helper-7bea7bf982fd78fc): `ResolveCompactMaxZ(values[3])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](KO-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[5])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[7])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[8])`.
- [`InjectionScript.Runtime.InjectionApiUO.TryResolveClassRules`](KO-Runtime-Helpers-D#helper-da19ac93a6652c26): `TryResolveClassRules(classMask, out EquipmentClassRule[] rules)`.
- [`InjectionScript.Runtime.InjectionApiUO.FilterMobiles`](KO-Runtime-Helpers-0#helper-072b21f0062ab0b3): `FilterMobiles(distance, notoriety, body, maxZ, color, false, false, aliveOnly, visibleOnly)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectClassCandidate`](KO-Runtime-Helpers-E#helper-e9ff9bad10c36020): `SelectClassCandidate(mobiles, rules, nearest)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](KO-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(serial)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `values`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3169`.

`private int CompactWaitGump(InjectionValue[] values)`

**결과:** `int`.

**결과:** `1`; `0`.

**호출:** `CollectGumpButtons`, `automation.QueueGumpButtons`, `buttons.ToArray`, `CompactWaitGump`, `(value.String ?? string.Empty).Contains`, `(value.String ?? string.Empty)

                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select(part => new InjectionValue(part.Trim())).ToArray`, `(value.String ?? string.Empty)

                        .Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                        .Select`, `(value.String ?? string.Empty)

                        .Split`.

**조건:** `values == null || values.Length == 0`; `bridge is IApiGumpAutomation automation`; `value.Kind == InjectionValueKind.Array`; `CompactWaitGump(value.Array) == 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CollectGumpButtons`](KO-Runtime-Helpers-4#helper-4dcd733ce7a28781): `CollectGumpButtons(values, buttons)`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(value.Array)`.
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](KO-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(nested)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](KO-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `layer`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6505`.

`private int ConvertLayer(string layer)`

**결과:** `int`.

**결과:** `value`.

**호출:** `layerNameToNumber.TryGetValue`, `(layer ?? string.Empty).Trim`.

**조건:** `layerNameToNumber.TryGetValue((layer ?? string.Empty).Trim(), out int value)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `containerId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6461`.

`private int ConvertMoveDestination(InjectionValue containerId)`

**결과:** `int`.

**결과:** `ResolveTransferDestination(backpack ? new InjectionValue("backpack") : containerId, allowGround: true)`.

**호출:** `NumberConversions.TryStr2Int`, `.Trim`, `ResolveTransferDestination`.

**조건:** `containerId.Kind != InjectionValueKind.String && containerId.Kind != InjectionValueKind.Integer`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(containerId.String?.Trim() ?? string.Empty, out int literal)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(backpack ? new InjectionValue("backpack") : containerId, allowGround: true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `type`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5308`.

`public int Count(InjectionValue type)`

**결과:** `int`.

**결과:** `Count(ResolveType(type), -1, -1)`.

**호출:** `Count`, `ResolveType`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](KO-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a id="helper-64562784cdf6cc56"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteJournal`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `text`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5501`.

`public void DeleteJournal(string text)`

**결과:** `void`.

**호출:** `bridge.DeleteJournal`, `SelectJournalEntry`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DeleteJournal`](KO-Runtime-Helpers-0#helper-000a66f823614c20): `bridge.DeleteJournal(text)`.
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](KO-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(null)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void DeleteJournal(string text)

        {

            bridge.DeleteJournal(text);

            SelectJournalEntry(null);

        }
```

<a id="helper-685209be526cb232"></a>
## `InjectionScript.Runtime.InjectionApiUO.DeleteObject`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3909`.

`public void DeleteObject(string name)`

**결과:** `void`.

**호출:** `objects.TryGet`, `objects.Remove`, `SystemMessage`.

**조건:** `objects.TryGet(name, out int value)`.

**호출:**
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](KO-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](KO-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} not found")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1144`.

`string Text(int index)`

**결과:** `string`.

**결과:** `index < arguments.Length ? arguments[index].ToString() : string.Empty`.

**호출:** `arguments[index].ToString`.

**호출:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[index].ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
string Text(int index) => index < arguments.Length ? arguments[index].ToString() : string.Empty;
```

<a id="helper-6a597fd08c5390b6"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1231`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<a id="helper-66e07c7a9ac06227"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1286`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "autobuyex":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<a id="helper-6adf0f3d34b02c99"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1550`.

**결과:** `new InjectionValue(bridge.CancelTrade(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](KO-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<a id="helper-683a7c75997f0e48"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1306`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](KO-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<a id="helper-65b6dee44d64cb21"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1565`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](KO-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](KO-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<a id="helper-6abed0424b1dcdf9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1627`.

**결과:** `new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](KO-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](KO-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<a id="helper-6a2694280753a353"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2005`.

`new []`

**결과:** `[]`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](KO-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](KO-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](KO-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](KO-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<a id="helper-69f8cd050831ea82"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1476`.

**결과:** `new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](KO-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<a id="helper-6813cf6c5db7e5e1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1587`.

**결과:** `new InjectionValue(bridge.GetActiveAbility())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetActiveAbility`](KO-Runtime-Helpers-5#helper-5f723db2a74adbab): `bridge.GetActiveAbility()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

<a id="helper-6d2cfed2c462cfe9"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1590`.

**결과:** `StringArray(bridge.GetMenuItems(Text(0), false))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](KO-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetMenuItems(Text(0), false))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMenuItems`](KO-Runtime-Helpers-0#helper-007451697e3063b0): `bridge.GetMenuItems(Text(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getmenuitems": return StringArray(bridge.GetMenuItems(Text(0), false));
```

<a id="helper-6a1f49a0b42e2c49"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1919`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](KO-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<a id="helper-63120908418238ad"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1273`.

**결과:** `new InjectionValue(InJournal(Text(0)))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournal`](KO-Runtime-Helpers-0#helper-09adaceb2be61ed2): `InJournal(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

<a id="helper-6d0780633fdeb8be"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2043`.

**결과:** `new InjectionValue(selectedJournalEntry?.Color ?? 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<a id="helper-66a58ac13d344457"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1534`.

**결과:** `new InjectionValue(ReadPredictedCoordinate(1))`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](KO-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<a id="helper-64030c7faa9d8334"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1594`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestContextMenu`](KO-Runtime-Helpers-D#helper-d8aa8bddee0bd98d): `bridge.RequestContextMenu(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "requestcontextmenu": bridge.RequestContextMenu(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-647432a633a9e16d"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1357`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<a id="helper-6ecae46e8bf2dcf7"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1655`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](KO-Runtime-Helpers-5#helper-5d3d2d95f9f743bd): `WarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwarmode": WarMode(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-6111d2cfd43a168b"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1295`.

**결과:** `new InjectionValue(bridge.GetTargetCursorId())`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](KO-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<a id="helper-6bae7e7fb796a47e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1250`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a id="helper-6861951d616d7bd1"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1681`.

**결과:** `InjectionValue.Unit`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](KO-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<a id="helper-65df593943a129e2"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1642`.

**결과:** `new InjectionValue(bridge.WaitUntilTargeting(Arg(0)))`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitUntilTargeting`](KO-Runtime-Helpers-A#helper-ace2f0e0c4f1f2b4): `bridge.WaitUntilTargeting(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

<a id="helper-6e37075a9fed271e"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1369`.

**결과:** `new InjectionValue(bridge.Weight)`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](KO-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "weight": return new InjectionValue(bridge.Weight);
```

<a id="helper-685bbe2236caf830"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2844`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2876`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMenuHooks`](KO-Runtime-Helpers-4#helper-4093f957f4a9f620): `bridge.ClearMenuHooks()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "cancelmenu": bridge.ClearMenuHooks(); break;
```

<a id="helper-6a92903e09756c67"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2858`.

**조건:** `arguments.Length == 0`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](KO-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a id="helper-634d90973f26a75a"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2888`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](KO-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<a id="helper-68756486f54a4026"></a>
## `InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:2991`.

**조건:** `arguments.Length == 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](KO-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](KO-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(NumberConversions.ToInt(arguments[0]), arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0, arguments.Length > 2 ? ResolveType(arguments[2]) : 0, arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1, arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[4])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3001`.

**조건:** `arguments.Length == 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](KO-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](KO-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]), NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]), NumberConversions.ToInt(arguments[3]), arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1, arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1, arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1, arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[5])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[6])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[7])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

이 분기는 지정된 명령 이름만 처리합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3020`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](KO-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<a id="helper-6fc26f41fe0801c4"></a>
## `InjectionScript.Runtime.InjectionApiUO.Exists`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3840`.

`public int Exists(int id)`

**결과:** `int`.

**결과:** `bridge.Exists(id)`.

**호출:** `bridge.Exists`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](KO-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a id="helper-64a8627a832abeb4"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`

아래 식의 값을 반환합니다.

**매개변수:** `x`, `y`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6288`.

`public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)`

**결과:** `InjectionValue`.

**결과:** `GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber))`.

**호출:** `GetLandTileAt`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](KO-Runtime-Helpers-A#helper-aacb1df14a10e80c): `GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](KO-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

<a id="helper-6f285ee84aba557a"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetObject`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3988`.

`public int GetObject(string name)`

**결과:** `int`.

**결과:** `0`; `id`.

**호출:** `TryGetObject`.

**조건:** `!TryGetObject(name, out int id)`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](KO-Runtime-Helpers-D#helper-d0dfc6c856a680b7): `TryGetObject(name, out int id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `group`, `tileId`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6357`.

`public string GetTileName(InjectionValue group, InjectionValue tileId)`

**결과:** `string`.

**결과:** `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.

**호출:** `bridge.GetTileDataName`, `NumberConversions.ToInt`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](KO-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(tileId)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<a id="helper-6ca2648abc52b697"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetUserStatic`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6374`.

`public string GetUserStatic(InjectionValue id)`

**결과:** `string`.

**결과:** `state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty`.

**호출:** `state.UserStatics.TryGetValue`, `NumberConversions.ToInt`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<a id="helper-69f7ecfa59f9715b"></a>
## `InjectionScript.Runtime.InjectionApiUO.GetY`

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3664`.

`public int GetY(string id)`

**결과:** `int`.

**결과:** `GetY(GetObject(id))`.

**호출:** `GetY`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-E#helper-ec5432aa9ed31e8a): `GetY(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```

<a id="helper-6c9510d369830259"></a>
## `InjectionScript.Runtime.InjectionApiUO.Hidden`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3866`.

`public int Hidden()`

**결과:** `int`.

**결과:** `Hidden("self")`.

**호출:** `Hidden`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.Hidden`](KO-Runtime-Helpers-1#helper-11ddd0f7e4a8abc0): `Hidden("self")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Hidden() => Hidden("self");
```

<a id="helper-648ab5d0b9c490ae"></a>
## `InjectionScript.Runtime.InjectionApiUO.Ignore`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5322`.

`public void Ignore(int id)`

**결과:** `void`.

**호출:** `bridge.Ignore`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Ignore`](KO-Runtime-Helpers-5#helper-5126554ba770d524): `bridge.Ignore(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Ignore(int id) => bridge.Ignore(id);
```

<a id="helper-68c36f19cb529c1a"></a>
## `InjectionScript.Runtime.InjectionApiUO.InJournal`

아래 식의 값을 반환합니다.

**매개변수:** `pattern`, `maxLinesOrIgnoreCase`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5445`.

`public int InJournal(string pattern, int maxLinesOrIgnoreCase)`

**결과:** `int`.

**호출:** `InJournalCore`, `Math.Max`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.InJournalCore`](KO-Runtime-Helpers-B#helper-be348883783d5ef9): `InJournalCore(pattern, maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase), ignoreCase: maxLinesOrIgnoreCase == -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int InJournal(string pattern, int maxLinesOrIgnoreCase)

            => InJournalCore(pattern,

                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),

                ignoreCase: maxLinesOrIgnoreCase == -1);
```

<a id="helper-6f695e00ebdfe0ea"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsHumanBody`

아래 식의 값을 반환합니다.

**매개변수:** `graphic`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3831`.

`private static bool IsHumanBody(int graphic)`

**결과:** `bool`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static bool IsHumanBody(int graphic) => graphic == 0x0190 || graphic == 0x0191

            || graphic == 0x0192 || graphic == 0x0193 || graphic == 0x025D || graphic == 0x025E

            || graphic == 0x025F || graphic == 0x0260 || graphic == 0x029A || graphic == 0x029B

            || graphic == 0x02B6 || graphic == 0x02B7;
```

<a id="helper-6dcd41d0b81b99cc"></a>
## `InjectionScript.Runtime.InjectionApiUO.IsTreeTile`

아래 식의 값을 반환합니다.

**매개변수:** `x`, `y`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3406`.

`public int IsTreeTile(InjectionValue x, InjectionValue y)`

**결과:** `int`.

**결과:** `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.

**호출:** `bridge.IsTreeTile`, `NumberConversions.ToInt`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](KO-Runtime-Helpers-8#helper-8578db0117182c4c): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(y)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<a id="helper-6f9bab2b0df7c587"></a>
## `InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`

아래 식의 값을 반환합니다.

**매개변수:** `index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5612`.

`private int JournalEntryTime(int index)`

**결과:** `int`.

**결과:** `JournalEntryTime(bridge.JournalTimestamp(index))`.

**호출:** `JournalEntryTime`, `bridge.JournalTimestamp`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](KO-Runtime-Helpers-D#helper-dc5c2005cb4a8ac5): `JournalEntryTime(bridge.JournalTimestamp(index))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalTimestamp`](KO-Runtime-Helpers-5#helper-5dfb6d70b2500a05): `bridge.JournalTimestamp(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int JournalEntryTime(int index)

            => JournalEntryTime(bridge.JournalTimestamp(index));
```

<a id="helper-602327d3972ac4dc"></a>
## `InjectionScript.Runtime.InjectionApiUO.Morph`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `type`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5999`.

`public void Morph(int type)`

**결과:** `void`.

**호출:** `bridge.Morph`, `Timer`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](KO-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a id="helper-657b552e86f9f9cf"></a>
## `InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `id`, `amount`, `targetContainer`, `x`, `y`, `z`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4666`.

`private bool MoveItemChecked(int id, int amount, int targetContainer, int x, int y, int z)`

**결과:** `bool`.

**결과:** `false`; `bridge.MoveItem(id, amount, targetContainer, x, y, z) != 0`.

**호출:** `bridge.GetX`, `bridge.GetY`, `Math.Max`, `Math.Abs`, `SystemMessage`, `bridge.MoveItem`.

**조건:** `id == 0`; `targetContainer == 0 && state.DropCheckCoord != 0`; `Math.Max(Math.Abs(x - playerX), Math.Abs(y - playerY)) > 2`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Drop cancelled: destination is more than 2 tiles away (DropCheckCoord is enabled).")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItem`](KO-Runtime-Helpers-1#helper-1e5a8dcf2f65926e): `bridge.MoveItem(id, amount, targetContainer, x, y, z)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5303`.

`private static string NormalizeApiName(string name)`

**결과:** `string`.

**결과:** `(name ?? string.Empty).Trim()`.

**호출:** `(name ?? string.Empty).Trim`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string NormalizeApiName(string name)

        {

            return (name ?? string.Empty).Trim();

        }
```

<a id="helper-6a68a1150730bca4"></a>
## `InjectionScript.Runtime.InjectionApiUO.RDblClick`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `x`, `y`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5342`.

`public void RDblClick(int x, int y)`

**결과:** `void`.

**호출:** `bridge.RDblClick`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`](KO-Runtime-Helpers-E#helper-e9d0cde1421da7f8): `bridge.RDblClick(x, y)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```

<a id="helper-69230d5b0add3341"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`

이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.

**매개변수:** `getter`, `names`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:993`.

`void AddText(Func<string> getter, params string[] names)`

**결과:** `void`.

**호출:** `metadata.NativeSubrutineExists`, `metadata.Add`, `metadata.IntrinsicVariableExists`, `metadata.AddIntrinsicVariable`.

**조건:** `!metadata.NativeSubrutineExists(name, 0)`; `!metadata.IntrinsicVariableExists(name)`.

**호출:**
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](KO-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(name, 0)`.
- [`InjectionScript.Runtime.Metadata.Add`](KO-Runtime-Helpers-9#helper-9e27344c28b77f5b): `metadata.Add(new NativeSubrutineDefinition(name, getter))`.
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](KO-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(name)`.
- [`InjectionScript.Runtime.Metadata.AddIntrinsicVariable`](KO-Runtime-Helpers-9#helper-92036741a6b85707): `metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

코드에 표시된 규칙에 따라 인수를 분석하거나 값을 찾습니다.

**매개변수:** `value`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5193`.

`private int ResolveCompactDistance(InjectionValue value)`

**결과:** `int`.

**결과:** `parsed < 0 ? bridge.GetFindDistance() : Math.Max(0, parsed)`.

**호출:** `NumberConversions.ToInt`, `bridge.GetFindDistance`, `Math.Max`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](KO-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private int ResolveCompactDistance(InjectionValue value)

        {

            int parsed = NumberConversions.ToInt(value);

            return parsed < 0 ? bridge.GetFindDistance() : Math.Max(0, parsed);

        }
```

<a id="helper-6bf1c344a711cfab"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetArm`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5687`.

`public void SetArm(string name)`

**결과:** `void`.

**호출:** `SetEquip`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEquip`](KO-Runtime-Helpers-3#helper-3f3fc06f0774abbf): `SetEquip(name, armSets, weaponLayers, "Arm set.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetArm(string name)

            => SetEquip(name, armSets, weaponLayers, "Arm set.");
```

<a id="helper-6e981e93342a160d"></a>
## `InjectionScript.Runtime.InjectionApiUO.SetEvent`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `name`, `stateValue`, `repeatOrHandler`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6104`.

`public void SetEvent(InjectionValue name, InjectionValue stateValue, InjectionValue repeatOrHandler)`

**결과:** `void`.

**호출:** `repeatOrHandler.ToString`, `string.IsNullOrWhiteSpace`, `NumberConversions.TryStr2Int`, `SetEvent`.

**조건:** `!string.IsNullOrWhiteSpace(raw) && !NumberConversions.TryStr2Int(raw, out _)`.

**호출:**
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `repeatOrHandler.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](KO-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(raw, out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, InjectionValue.True, repeatOrHandler)`.
- [`InjectionScript.Runtime.InjectionApiUO.SetEvent`](KO-Runtime-Helpers-B#helper-bdda263848663aa6): `SetEvent(name, stateValue, repeatOrHandler, new InjectionValue(string.Empty))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `index`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5514`.

`public void SetJournalLine(int index)`

**결과:** `void`.

**호출:** `bridge.SetJournalLine`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetJournalLine`](KO-Runtime-Helpers-5#helper-58d3c68d5de2b9af): `bridge.SetJournalLine(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

<a id="helper-66fb45b9e4b6fdd2"></a>
## `InjectionScript.Runtime.InjectionApiUO.Terminate`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6012`.

`public void Terminate()`

**결과:** `void`.

**호출:** `bridge.Terminate`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](KO-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(string.Empty)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```

<a id="helper-6205bb5821527188"></a>
## `InjectionScript.Runtime.InjectionApiUO.Terminate`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `subrutineName`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6011`.

`public void Terminate(string subrutineName)`

**결과:** `void`.

**호출:** `bridge.Terminate`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](KO-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(subrutineName)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

<a id="helper-68926b02930238ec"></a>
## `InjectionScript.Runtime.InjectionApiUO.TextOpen`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5415`.

`public void TextOpen()`

**결과:** `void`.

**호출:** `bridge.TextOpen`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](KO-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<a id="helper-6cbc3862ce739a06"></a>
## `InjectionScript.Runtime.InjectionApiUO.Track`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `flag`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:6089`.

`public void Track(InjectionValue flag)`

**결과:** `void`.

**호출:** `Track`, `NumberConversions.ToInt`, `GetX`, `GetY`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](KO-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](KO-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a id="helper-66b335b0beda9251"></a>
## `InjectionScript.Runtime.InjectionApiUO.TradeCheck`

아래 식의 값을 반환합니다.

**매개변수:** `windowIndex`, `checkbox`, `stateValue`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3394`.

`public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)`

**결과:** `int`.

**결과:** `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.

**호출:** `bridge.TradeCheck`, `NumberConversions.ToInt`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](KO-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(checkbox)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```

<a id="helper-656f4979bb61a402"></a>
## `InjectionScript.Runtime.InjectionApiUO.Unequip`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `supportedLayers`, `successMessage`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5799`.

`private int Unequip(int[] supportedLayers, string successMessage)`

**결과:** `int`.

**결과:** `success ? 1 : 0`.

**호출:** `bridge.ObjAtLayer`, `bridge.Unequip`, `injectionApi.Wait`, `SystemMessage`.

**조건:** `bridge.ObjAtLayer(layer) != 0`; `state.DressSpeed > 0`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ObjAtLayer`](KO-Runtime-Helpers-D#helper-dc85d6b7f60a5bbd): `bridge.ObjAtLayer(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](KO-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(layer)`.
- [`InjectionScript.Runtime.InjectionApi.Wait`](KO-Runtime-Helpers-D#helper-de2029192bb5e4e4): `injectionApi.Wait(state.DressSpeed)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(success ? successMessage : "Some equipment could not be removed.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4468`.

`public void UnsetReceivingContainer()`

**결과:** `void`.

**호출:** `bridge.UnsetReceivingContainer`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](KO-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<a id="helper-61f77dc98822ac2d"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseObject`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4018`.

`public void UseObject(string id)`

**결과:** `void`.

**호출:** `UseObject`, `GetObject`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](KO-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<a id="helper-6a4068436c7d1372"></a>
## `InjectionScript.Runtime.InjectionApiUO.UseType`

아래 식의 값을 반환합니다.

**매개변수:** `type`, `color`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4075`.

`public int UseType(int type, int color)`

**결과:** `int`.

**호출:** `CompactUseType`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](KO-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a id="helper-60c509d6f676290f"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `startTime`, `maxDelay`, `text`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:5517`.

`public void WaitingForJournalText(int startTime, int maxDelay, string text)`

**결과:** `void`.

**호출:** `WaitingForJournalText`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitingForJournalText`](KO-Runtime-Helpers-A#helper-a2530ebebb1f3490): `WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void WaitingForJournalText(int startTime, int maxDelay, string text)

            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

<a id="helper-60bebe6b17e89fb4"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingForMenu`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `delayValue`, `menuCountValue`, `blockMenuValue`, `menuNameValue`, `skillOrSerial`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3413`.

`public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)`

**결과:** `int`.

**결과:** `1`; `0`.

**호출:** `Math.Max`, `NumberConversions.ToInt`, `menuNameValue.ToString`, `timeSource.Now.AddMilliseconds`, `TriggerWaitAction`, `bridge.GetLastMenuIdentity`, `identity.Equals`, `bridge.GetLastMenuCaption`.

**조건:** `identity.Length == 0`; `!identity.Equals(previousIdentity, StringComparison.Ordinal)`; `observedMenuCount >= requiredMenuCount && nameMatches`; `blockMenu`.

**호출:**
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(delayValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(menuCountValue)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(blockMenuValue)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `menuNameValue.ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.TriggerWaitAction`](KO-Runtime-Helpers-4#helper-4b34b4cd7f79f627): `TriggerWaitAction(skillOrSerial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuIdentity`](KO-Runtime-Helpers-B#helper-b1dc7714eb69ca02): `bridge.GetLastMenuIdentity()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastMenuCaption`](KO-Runtime-Helpers-D#helper-de73435894a0a88c): `bridge.GetLastMenuCaption()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](KO-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(Math.Min(25, Math.Max(1, delay)))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WaitingForMenu(InjectionValue delayValue, InjectionValue menuCountValue, InjectionValue blockMenuValue, InjectionValue menuNameValue, InjectionValue skillOrSerial)

        {

            int delay = Math.Max(0, NumberConversions.ToInt(delayValue));

            int requiredMenuCount = Math.Max(1, NumberConversions.ToInt(menuCountValue));

            bool blockMenu = NumberConversions.ToInt(blockMenuValue) != 0;

            string expectedName = menuNameValue.ToString() ?? string.Empty;

            DateTime deadline = timeSource.Now.AddMilliseconds(delay);

            string previousIdentity = string.Empty;

            int observedMenuCount = 0;



            TriggerWaitAction(skillOrSerial);



            do

            {

                string identity = bridge.GetLastMenuIdentity() ?? string.Empty;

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

                    string caption = bridge.GetLastMenuCaption() ?? string.Empty;

                    bool nameMatches = expectedName.Length == 0

                        || caption.Equals(expectedName, StringComparison.Ordinal);

                    if (observedMenuCount >= requiredMenuCount && nameMatches)

                    {

                        if (blockMenu)

                            bridge.CloseMenu();

                        return 1;

                    }

                }



                if (timeSource.Now >= deadline)

                    break;

                bridge.Wait(Math.Min(25, Math.Max(1, delay)));

            }

            while (true);



            return 0;

        }
```

<a id="helper-65f2988ae4ec998c"></a>
## `InjectionScript.Runtime.InjectionApiUO.WaitingMenu`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:3408`.

`public int WaitingMenu()`

**결과:** `int`.

**결과:** `bridge.WaitingMenu()`.

**호출:** `bridge.WaitingMenu`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitingMenu`](KO-Runtime-Helpers-A#helper-aaf35b54c1fdea1d): `bridge.WaitingMenu()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int WaitingMenu() => bridge.WaitingMenu();
```

<a id="helper-63f844a063d41b62"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:4667`.

`values`

**결과:** `values`.

**결과:** `new InjectionValue(CompactFindMan(values))`.

**호출:** `CompactFindMan`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a id="helper-65f249dc3519389d"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetFollowersMax]`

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

<a id="helper-6b9b014aeeb20658"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetIntelligence]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1031`.

**결과:** `bridge.Intelligence`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Intelligence`](KO-Runtime-Helpers-0#helper-0a24187e0c144474): `bridge.Intelligence`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Intelligence
```

<a id="helper-6620a19ea778dc7c"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStamina]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**결과:** `bridge.Stamina`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](KO-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-6aed10a9d1f6aee8"></a>
## `InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:693`.

`values`

**결과:** `values`.

**결과:** `new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))`.

**호출:** `SkillVal`, `values[0].ToString`, `NumberConversions.ToInt`.

**호출:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](KO-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<a id="helper-6e3f4347ce17cca1"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Stamina]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1028`.

**결과:** `bridge.Stamina`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](KO-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Stamina
```

<a id="helper-6d2d251fa027ae36"></a>
## `InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs:1030`.

**결과:** `bridge.Strength`.

**호출:**
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](KO-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

<a id="helper-6b3c18c5dc157f6b"></a>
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

<a id="helper-6b134ee3752c3ee2"></a>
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

<a id="helper-6deb2edd03db077c"></a>
## `InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name, params InjectionValue[] args`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:358`.

`private void CallNativeSubrutine(string name, params InjectionValue[] args)`

**결과:** `void`.

**호출:**

- `Checkpoint`
- `Metadata.TryGetNativeSubrutine`
- `nativeSubrutine.Call`
- `name.IndexOf`
- `bridge.Print`
- `result.ToString`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private void CallNativeSubrutine(string name, params InjectionValue[] args)

        {

            Checkpoint();

            if (!Metadata.TryGetNativeSubrutine("UO." + name, args, out var nativeSubrutine))

                throw new NativeSubrutineException($"Native UO command '{name}' with {args.Length} argument(s) was not found.");

            InjectionValue result = nativeSubrutine.Call(args);

            if (result.Kind != InjectionValueKind.Unit && name.IndexOf("Info", StringComparison.OrdinalIgnoreCase) < 0)

                bridge.Print(result.ToString());

            Checkpoint();

        }
```


<a id="helper-6751cde95d7a6bca"></a>
## `InjectionScript.Runtime.InjectionRuntime.Exec`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string parameters`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NativeConsoleDispatch.cs:10`.

`public void Exec(string parameters)`

**결과:** `void`.

**호출:**

- `Tokenize(parameters).ToArray`
- `Tokenize`
- `command.StartsWith`
- `command.Substring`
- `command.Equals`
- `string.IsNullOrWhiteSpace`
- `bridge.Exec`
- `parts.Skip(1).ToArray`
- `parts.Skip`
- `NormalizeCompoundConsoleAlias`
- `arguments.Select(token => token.Text).ToArray`
- `arguments.Select`
- `TryHandleLegacyConsoleCommand`
- `NormalizeConsoleAlias`
- `IsRemainderTextCommand`
- `string.Join`
- `rawArguments.Skip`
- `arguments.Select(token => token.Quoted

                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray`
- `ToConsoleValue`
- `CallNativeSubrutine`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)

        {

            ConsoleToken[] parts = Tokenize(parameters).ToArray();

            if (parts.Length == 0)

                return;



            string command = parts[0].Text;

            if (command.StartsWith("UO.", StringComparison.OrdinalIgnoreCase)) command = command.Substring(3);

            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))

            {

                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))

                    throw new NativeSubrutineException("Usage: exec script_function");

                bridge.Exec(parts[1].Text);

                return;

            }



            ConsoleToken[] arguments = parts.Skip(1).ToArray();

            (command, arguments) = NormalizeCompoundConsoleAlias(command, arguments);

            string[] rawArguments = arguments.Select(token => token.Text).ToArray();

            if (TryHandleLegacyConsoleCommand(command, rawArguments))

                return;



            command = NormalizeConsoleAlias(command);

            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)

                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };

            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)

                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };

            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)

                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            else if (command.Equals("SetGlobal", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)

                // Chat parameters are space-separated.  Preserve a human-readable

                // global value after its key without forcing the player to quote it.

                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };



            InjectionValue[] args = arguments.Select(token => token.Quoted

                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();

            CallNativeSubrutine(command, args);

        }
```


<a id="helper-62aab63838058ca3"></a>
## `InjectionScript.Runtime.InjectionValue.ToString`

아래 식의 값을 반환합니다.

**매개변수:** 매개변수가 없습니다.

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/InjectionValue.cs:405`.

`public override string ToString()`

**결과:** `string`.

**결과:** `"<unit>"`; `Integer.ToString(System.Globalization.CultureInfo.InvariantCulture)`; `String`; `Decimal.ToString(System.Globalization.CultureInfo.InvariantCulture)`; `FormatArray(Array, new HashSet<InjectionValue[]>(), 0)`; `Object?.Name ?? string.Empty`.

**호출:** `Integer.ToString`, `Decimal.ToString`, `FormatArray`.

**호출:**
- [`InjectionScript.Runtime.InjectionValue.FormatArray`](KO-Runtime-Helpers-5#helper-55e4aca2d2d92c7f): `FormatArray(Array, new HashSet<InjectionValue[]>(), 0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

아래 식의 값을 반환합니다.

**매개변수:** `id`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs:80`.

`public static string ToHex(short id)`

**결과:** `string`.

**결과:** `$"0x{id:X4}"`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public static string ToHex(short id) => $"0x{id:X4}";
```

<a id="helper-6c6377ba1abc9714"></a>
## `InjectionScript.Runtime.ObjectTypes.MemoryStreamObject.ReplaceBytes`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `bytes`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/MemoryStreamObject.cs:26`.

`internal void ReplaceBytes(byte[] bytes)`

**결과:** `void`.

**호출:** `stream.SetLength`, `Array.Empty<byte>`, `stream.Write`.

**조건:** `bytes == null`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `string name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs:45`.

`public string GetGlobal(string name)`

**결과:** `string`.

**호출:**

- `GetGlobalShared`

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetGlobal(string name) => GetGlobalShared(name);
```


<a id="helper-67350b39123cd76a"></a>
## `InjectionScript.Runtime.State.NamedIgnoreLists.RequireName`

아래 조건을 확인하고 표시된 결과를 반환합니다.

**매개변수:** `name`

**소스:** `Project_Full/external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs:115`.

`private static string RequireName(string name)`

**결과:** `string`.

**결과:** `name.Trim()`.

**호출:** `string.IsNullOrWhiteSpace`, `nameof`, `name.Trim`.

**조건:** `string.IsNullOrWhiteSpace(name)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
private static string RequireName(string name)
        {
            if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Ignore list name must not be empty.", nameof(name));
            return name.Trim();
        }
```

<a id="helper-6a5d54414c86f385"></a>
## `ClassicUO.Game.Managers.NativeMountController.Request`

표시된 호출 및 상태 변경을 수행합니다.

**매개변수:** `World world, uint target, bool mount, Action<uint> sendUse, long now`

**소스:** `Project_Full/src/ClassicUO.Client/Game/Managers/NativeMountController.cs:25`.

`internal bool Request(World world, uint target, bool mount, Action<uint> sendUse, long now)`

**결과:** `bool`.

**조건:**

- `player == null || player.IsDestroyed || player.IsDead || !world.InGame`
- `_pendingPlayer != null`
- `!ReferenceEquals(_pendingPlayer, player) || layerSerial != _pendingLayer
                    || now >= _pendingUntil`
- `mount`

**호출:**

- `Clear`
- `player.FindItemByLayer`
- `ReferenceEquals`
- `world.Get`
- `Math.Max`
- `Math.Abs`
- `IsCarriedBy`
- `sendUse`

전체 코드는 소스 파일에 있으며 아래는 정확한 발췌입니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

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
