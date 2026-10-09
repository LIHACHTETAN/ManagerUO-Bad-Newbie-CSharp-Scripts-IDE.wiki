# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Synthesizes a single mouse click: right button.

## Exact syntax

```text
UO.RClick(x:Integer, y:Integer) -> Unit
```

## Parameters

- `x` — Integer X in window pixels ClassicUO, not a world coordinate.
- `y` — Integer Y in window pixels ClassicUO, not a world coordinate.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.
- Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. RClick

Synthesizes a single mouse click: right button.

Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RClick`.

#### 2. RClick

Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.

Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RClick`.

#### 3. WarpMouse

Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `WarpMouse`.

#### 4. RequireGameInput

Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequireGameInput`.

Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.


## Examples

### Direct call

```vb
# Direct call
#
# Synthesizes a single mouse click: right button.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Synthesizes a single mouse click: right button.

    # Synthesizes a single mouse click: right button.
    UO.RClick(100, 100)
End Sub
```

**Parameter and execution notes:**

- Synthesizes a single mouse click: right button.

### Explicit option

```vb
# Explicit option
#
# Synthesizes a single mouse click: right button.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then one
    # times MouseButton down/up. There is no pause between double clicks.

    # Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**Parameter and execution notes:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.

### Complete helper function

```vb
# Complete helper function
#
# Synthesizes a single mouse click: right button.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws
    # InvalidOperationException. user32 mouse_event is available on Windows. Button/object under dot
    # depends on the current interface.

    # Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - window pixels, set a suitable point
    UO.RClick(x, y)
End Sub
```

**Parameter and execution notes:**

- Requires an open graphics window ClassicUO with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
