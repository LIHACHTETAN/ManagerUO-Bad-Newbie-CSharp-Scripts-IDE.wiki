# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints a local message to ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.

## Exact syntax

```text
UO.UOAMessage(text:Any) -> Unit
```

## Parameters

- `text` — Mandatory text; Any is converted to a string. For a compound message, use the lines and CStr(number). There are no destination or network channel options; an empty line does not indicate the success of the operation.

## Returns

Unit: Does not return text, log index, or TRUE/FALSE. The call performs local output; There is no display confirmation returned.

## Behavior

- Uses state.FontColor of the current runtime, originally 0x03B2. The recording goes through the lower message area and the client log, as well as the IDE output.
- Does not send speech to the server, does not cause a pop-up window, does not send a message to another player. The regular UO.Print has its own color.
- For the color of one message without changing state.FontColor, you can use UO.Print(text,color).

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

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
