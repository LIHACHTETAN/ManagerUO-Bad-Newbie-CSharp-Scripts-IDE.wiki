# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Synthesizes one or more pressings virtual-key.

## Exact syntax

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Parameters

- `key` — Integer virtual-key Windows, reduced to byte. This is not a character string, nor is it ID target.
- `count` — Optional number of repetitions, default 1. 0/negative - no pressing or waiting.
- `delay` — An optional millisecond pause after each press, including the last one; default 105. Transmitted by bridge.Wait without further restriction by this function.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Press forwards all forms to KeyPress. KeyPress executes the cycle count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.
- Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. KeyPress

Synthesizes one or more pressings virtual-key.

Press forwards all forms to KeyPress. KeyPress executes the cycle count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `KeyPress`.

#### 2. KeyPress

Press forwards all forms to KeyPress. KeyPress executes the cycle count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `KeyPress`.

#### 3. KeyPress

Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `KeyPress`.

#### 4. RequireGameInput

Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `RequireGameInput`.

Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.


## Examples

### Direct call

```vb
# Direct call
#
# Synthesizes one or more pressings virtual-key.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Synthesizes one or more pressings virtual-key.

    # Synthesizes one or more pressings virtual-key.
    UO.KeyPress(0x70)
End Sub
```

**Parameter and execution notes:**

- Synthesizes one or more pressings virtual-key.

### Explicit option

```vb
# Explicit option
#
# Synthesizes one or more pressings virtual-key.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Press forwards all forms to KeyPress. KeyPress executes the cycle count>0: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

    # Press forwards all forms to KeyPress. KeyPress executes the cycle count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.
    UO.KeyPress(0x70, 2, 250)
End Sub
```

**Parameter and execution notes:**

- Press forwards all forms to KeyPress. KeyPress executes the cycle count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

### Complete helper function

```vb
# Complete helper function
#
# Synthesizes one or more pressings virtual-key.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws
    # error. The click processes the current interface/macro, the result of the server command does not
    # returns.

    # Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Parameter and execution notes:**

- Requires open graphic ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
