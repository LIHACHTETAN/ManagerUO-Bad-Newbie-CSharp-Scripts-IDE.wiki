# UO.ColorPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Shows a local progress message or stop condition. You see it; other players do not.

## Exact syntax

```text
UO.ColorPrint(color:Any, msg:Any) -> Unit
```

## Parameters

- `msg` — Message text. Join numbers explicitly with CStr; names and coordinates are not substituted automatically. Quotes delimit the string and are not sent as part of it.
- `color` — UO hue, not RGB. A number or hexadecimal string; the bridge uses its low 16 bits. It is not a graphic/type. The examples choose hue 0x0044. Without a color the hue is 0x03B2. UO.Print(text, color) takes text first; UO.ColorPrint(color, text) takes color first.

## Returns

Unit: no return value. Call on its own line; do not test its result as True/False, a serial or a count. Returning from the call does not confirm a server response.

## Behavior

- The line appears at the lower left of the game view and in the local journal. A copy is available in IDE output. Enable script messages (script) in the manager unified journal, also available without a game window. The server system messages filter (system) does not select these entries. No speech packet is sent. Use UO.CharPrint for overhead text.
- Printing itself appends to the journal. Save a search result or the last line before printing diagnostics. Avoid printing on every fast-loop iteration; report changes instead.
- Without a color the hue is 0x03B2. UO.Print(text, color) takes text first; UO.ColorPrint(color, text) takes color first.
- [UO.Print](API-UO-Print-en) · [UO.CharPrint](API-UO-CharPrint-en) · [UO.Say](API-UO-Say-en) · [UO.ConColor](API-UO-ConColor-en)

### Internal functions: from call to result

The line appears at the lower left of the game view and in the local journal. A copy is available in IDE output. Enable script messages (script) in the manager unified journal, also available without a game window. The server system messages filter (system) does not select these entries. No speech packet is sent. Use UO.CharPrint for overhead text.

#### 1. ColorPrint

Message text. Join numbers explicitly with CStr; names and coordinates are not substituted automatically. Quotes delimit the string and are not sent as part of it.

Without a color the hue is 0x03B2. UO.Print(text, color) takes text first; UO.ColorPrint(color, text) takes color first.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ColorPrint`.

#### 2. PrintClientMessage

Shows a local progress message or stop condition. You see it; other players do not.

The line appears at the lower left of the game view and in the local journal. A copy is available in IDE output. Enable script messages (script) in the manager unified journal, also available without a game window. The server system messages filter (system) does not select these entries. No speech packet is sent. Use UO.CharPrint for overhead text.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PrintClientMessage`.

#### 3. Print

Printing itself appends to the journal. Save a search result or the last line before printing diagnostics. Avoid printing on every fast-loop iteration; report changes instead.

Unit: no return value. Call on its own line; do not test its result as True/False, a serial or a count. Returning from the call does not confirm a server response.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `Print`.




## Examples

### Progress summary

```vb
# Progress summary
#
# Shows a local progress message or stop condition. You see it; other players do not.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # processed=12 is a demonstration count of already processed items. CStr converts it to text.
    # The example only reports this count; it does not move items.

    VAR processed = 12
    UO.ColorPrint(0x0044, "Processed item entries: " + CStr(processed))
END SUB
```

**Parameter and execution notes:**

- processed=12 is a demonstration count of already processed items. CStr converts it to text. The example only reports this count; it does not move items.

### Overweight warning

```vb
# Overweight warning
#
# Shows a local progress message or stop condition. You see it; other players do not.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # Reads character weight and maximum weight. A zero or unknown maximum does not count as
    # overweight. When weight >= maximum, one line is printed and Main returns; nothing is dropped.

    VAR weight = UO.Weight()
    VAR maximum = UO.MaxWeight()
    IF maximum > 0 AND weight >= maximum THEN
        UO.ColorPrint(0x0044, "Too heavy: " + CStr(weight) + "/" + CStr(maximum))
        RETURN
    END IF
END SUB
```

**Parameter and execution notes:**

- Reads character weight and maximum weight. A zero or unknown maximum does not count as overweight. When weight >= maximum, one line is printed and Main returns; nothing is dropped.

### Report only a weight change

```vb
# Report only a weight change
#
# Shows a local progress message or stop condition. You see it; other players do not.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # Main saves the weight, waits 1000 milliseconds and calls the fully declared ReportWeight
    # helper. The helper prints only when weight changed, then returns the new weight for the next
    # check. It does not create an endless loop.

    VAR previous = UO.Weight()
    UO.Wait(1000)
    previous = ReportWeight(previous, UO.Weight())
END SUB

SUB ReportWeight(previous, current)
    IF previous <> current THEN
        UO.ColorPrint(0x0044, "Weight changed: " + CStr(current))
    END IF
    RETURN current
END SUB
```

**Parameter and execution notes:**

- Main saves the weight, waits 1000 milliseconds and calls the fully declared ReportWeight helper. The helper prints only when weight changed, then returns the new weight for the next check. It does not create an endless loop.

---

[ru](API-UO-ColorPrint) · [en](API-UO-ColorPrint-en) · [uk](API-UO-ColorPrint-uk) · [de](API-UO-ColorPrint-de) · [fr](API-UO-ColorPrint-fr) · [it](API-UO-ColorPrint-it) · [es](API-UO-ColorPrint-es) · [zh-tw](API-UO-ColorPrint-zh-tw) · [ja](API-UO-ColorPrint-ja) · [ko](API-UO-ColorPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
