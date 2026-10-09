# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sets hue of subsequent local UO.UOAMessage of this script. Does not change the character's speech color, regular UO.Print, InfoFindList, or IDE's theme.

## Exact syntax

```text
UO.FontColor(color:Any) -> Unit
```

## Parameters

- `color` — Mandatory numeric index hue 0..65535, for example 0x0044. This is not RGB. Integer is stored inside, and when output is converted to ushort; -1 does NOT mean reset and becomes 65535. The starting value of the new runtime is 0x03B2. There is no form without an argument.

## Returns

Unit: no result, old color or success sign. To revert your setting later, store the selected hue in a script variable.

## Behavior

- Modifies only state.FontColor, does not print a message or send a network packet.
- Valid until the next FontColor in the same runtime. Another independent script has its own state. UO.Print(text,color) sets the color directly and does not read FontColor.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

FontColor stores the numeric value in state.FontColor; UOAMessage reads it and passes the text to bridge.Print.

The setting belongs to the current runtime; the result of both commands Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

The overload Print(color,msg) brings the color to 16-bit hue.

This is the client's local output, not the character's server speech.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Transmits the text to the standard bottom line/log and duplicates the message to the IDE output.

The presence of an entry in IDE does not in itself verify the actual rendering color.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

For one message without changing state, you can use UO.Print(text,color).


## Examples

### Highlight stock alert

```vb
SUB Main()
    # Hue is used by the following UOAMessage only in this script.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0021 — index hue; the final shade depends on the client's hues files. The message is visible locally; it is not spoken by the character.

### General color notification procedure

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - color index, text - local message, not speech on the server.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Parameter and execution notes:**

- Full Notice accepts text and hue. The last installed hue remains for the next UOAMessage of this runtime. There is no built-in FontColor() for reading here.

### Return to a known base color

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # This is a given base setting, not a reading of the previous color.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Parameter and execution notes:**

- 0x03B2 is the initial value of FontColor of the new runtime. Finally returns exactly the selected base on normal completion/error handled; it does not restore the unknown previous value.

---

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
