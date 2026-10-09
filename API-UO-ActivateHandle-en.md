# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends Windows/SDL a request to bring the current client's window to the front. There are no arguments or results. This is a window command, not an item, skill, or target application; actual focus depends on the window system.

## Exact syntax

```text
UO.ActivateHandle() -> Unit
```

## Parameters

No parameters.

## Returns

`Unit`. The call only requests activation of the window; it doesn't acknowledge that the windowing system brought it to the foreground.

## Behavior

- The client raises the game view window via SDL. The command does not send a game packet or perform an action in the world. A minimized window or limitations of the window system may prevent actual focus.
- RequireGameView requires Client.Game. If the ClassicUO graphics window is not open, bridge throws out InvalidOperationException. SDL_RaiseWindow requests raising of an existing window; The decision about focus is left to the window system.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ActivateHandle

Sends Windows/SDL a request to bring the current client's window to the front. There are no arguments or results. This is a window command, not an item, skill, or target application; actual focus depends on the window system. At this stage `ActivateHandle` are called. The client raises the game view window via SDL. The command does not send a game packet or perform an action in the world. A minimized window or limitations of the window system may prevent actual focus.

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ActivateHandle`.

#### 2. ActivateHandle

The `ActivateHandle` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ActivateHandle`.

#### 3. RequireGameView

RequireGameView requires Client.Game. If the ClassicUO graphics window is not open, bridge throws out InvalidOperationException. SDL_RaiseWindow requests raising of an existing window; The decision about focus is left to the window system.

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequireGameView`.

External command result: `Unit`. The call only requests activation of the window; it doesn't acknowledge that the windowing system brought it to the foreground.


## Examples

### Request that the client window be brought to the foreground.

```vb
# Request that the client window be brought to the foreground.
#
# Sends Windows/SDL a request to bring the current client's window to the front. There are no
# arguments or results. This is a window command, not an item, skill, or target application;
# actual focus depends on the window system.
#
# `Unit`. The call only requests activation of the window; it doesn't acknowledge that the
# windowing system brought it to the foreground.

SUB Main()
    # Request that the client window be brought to the foreground.

    # Request that the client window be brought to the foreground.
    UO.ActivateHandle()
END SUB
```

**Parameter and execution notes:**

- Request that the client window be brought to the foreground.

### Do not request window focus before connecting to the game.

```vb
# Do not request window focus before connecting to the game.
#
# Sends Windows/SDL a request to bring the current client's window to the front. There are no
# arguments or results. This is a window command, not an item, skill, or target application;
# actual focus depends on the window system.
#
# `Unit`. The call only requests activation of the window; it doesn't acknowledge that the
# windowing system brought it to the foreground.

SUB Main()
    # Do not request window focus before connecting to the game.

    # Do not request window focus before connecting to the game.
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**Parameter and execution notes:**

- Do not request window focus before connecting to the game.

### Wrap the window action into a reusable procedure.

```vb
# Wrap the window action into a reusable procedure.
#
# Sends Windows/SDL a request to bring the current client's window to the front. There are no
# arguments or results. This is a window command, not an item, skill, or target application;
# actual focus depends on the window system.
#
# `Unit`. The call only requests activation of the window; it doesn't acknowledge that the
# windowing system brought it to the foreground.

SUB RunAction()
    # Wrap the window action into a reusable procedure.
    UO.ActivateHandle()
END SUB

SUB Main()
    # Wrap the window action into a reusable procedure.
    # Execute the request through an auxiliary procedure.

    # Execute the request through an auxiliary procedure.
    RunAction()
END SUB
```

**Parameter and execution notes:**

- Wrap the window action into a reusable procedure.
- Execute the request through an auxiliary procedure.

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
