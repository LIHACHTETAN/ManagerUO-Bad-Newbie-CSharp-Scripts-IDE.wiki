# UO.AddToSystemJournalEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints a local viewport and journal line with an approximation of the requested formatting. Useful for distinctive script diagnostics.

## Exact syntax

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```

## Parameters

- `Text` — Message text. Join numbers explicitly with CStr; names and coordinates are not substituted automatically. Quotes delimit the string and are not sent as part of it.
- `TextColor` — Text RGB in 0xRRGGBB format, not a UO hue. Alpha is ignored. 0xFF8800 is orange; the engine picks the nearest UO palette color.
- `BGColor` — Negative means the default background; otherwise RGB 0xRRGGBB. The requested background is recorded in IDE output, but no separate colored rectangle is painted behind the game-window line.
- `FontSize` — Requested point size: <= 0 becomes 10, then the range 4..72 applies. The game font index is integer (size + 1) / 3, not an exact desktop point size.
- `FontName` — Font name recorded in IDE formatting details. Surrounding whitespace is trimmed; blank means Consolas. This command does not load an arbitrary Windows font into the game window.

## Returns

Unit: no return value. Call on its own line; do not test its result as True/False, a serial or a count. Returning from the call does not confirm a server response.

## Behavior

- All five arguments are required: Text, TextColor, BGColor, FontSize, FontName. The text is local and the IDE additionally records requested formatting. Background and font name are formatting metadata, not guarantees of exact visual reproduction. ConColor does not override explicit RGB.
- The line appears at the lower left of the game view and in the local journal. A copy is available in IDE output. Enable script messages (script) in the manager unified journal, also available without a game window. The server system messages filter (system) does not select these entries. No speech packet is sent. Use UO.CharPrint for overhead text.
- [UO.Print](API-UO-Print-en) · [UO.CharPrint](API-UO-CharPrint-en) · [UO.ClientPrintEx](API-UO-ClientPrintEx-en) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-en)

### Internal functions: from call to result

Prints a local viewport and journal line with an approximation of the requested formatting. Useful for distinctive script diagnostics.

#### 1. ExecuteClientApiCompatibility

All five arguments are required: Text, TextColor, BGColor, FontSize, FontName. The text is local and the IDE additionally records requested formatting. Background and font name are formatting metadata, not guarantees of exact visual reproduction. ConColor does not override explicit RGB.

Unit: no return value. Call on its own line; do not test its result as True/False, a serial or a count. Returning from the call does not confirm a server response.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PrintFormattedJournal

Text RGB in 0xRRGGBB format, not a UO hue. Alpha is ignored. 0xFF8800 is orange; the engine picks the nearest UO palette color. Negative means the default background; otherwise RGB 0xRRGGBB. The requested background is recorded in IDE output, but no separate colored rectangle is painted behind the game-window line. Requested point size: <= 0 becomes 10, then the range 4..72 applies. The game font index is integer (size + 1) / 3, not an exact desktop point size. Font name recorded in IDE formatting details. Surrounding whitespace is trimmed; blank means Consolas. This command does not load an arbitrary Windows font into the game window.

All five arguments are required: Text, TextColor, BGColor, FontSize, FontName. The text is local and the IDE additionally records requested formatting. Background and font name are formatting metadata, not guarantees of exact visual reproduction. ConColor does not override explicit RGB.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PrintFormattedJournal`.

#### 3. Print

Message text. Join numbers explicitly with CStr; names and coordinates are not substituted automatically. Quotes delimit the string and are not sent as part of it.

Prints a local viewport and journal line with an approximation of the requested formatting. Useful for distinctive script diagnostics.

Project source: `src/ClassicUO.Client/Game/GameActions.cs`; function `Print`.




## Examples

### UO.AddToSystemJournalEx — 1

```vb
# UO.AddToSystemJournalEx — 1
#
# Prints a local viewport and journal line with an approximation of the requested formatting.
# Useful for distinctive script diagnostics.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # Orange text, default background -1, size 12: the mapped UO font is 4. Consolas is recorded in
    # IDE details. The game palette can make the color differ from exact RGB.

    UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas")
END SUB
```

**Parameter and execution notes:**

- Orange text, default background -1, size 12: the mapped UO font is 4. Consolas is recorded in IDE details. The game palette can make the color differ from exact RGB.

### UO.AddToSystemJournalEx — 2

```vb
# UO.AddToSystemJournalEx — 2
#
# Prints a local viewport and journal line with an approximation of the requested formatting.
# Useful for distinctive script diagnostics.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # Positive BGColor 0x112233 records a background request in the IDE. FontSize=0 uses 10 and
    # blank FontName becomes Consolas. This parameter does not paint the game-window background.

    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "")
END SUB
```

**Parameter and execution notes:**

- Positive BGColor 0x112233 records a background request in the IDE. FontSize=0 uses 10 and blank FontName becomes Consolas. This parameter does not paint the game-window background.

### UO.AddToSystemJournalEx — 3

```vb
# UO.AddToSystemJournalEx — 3
#
# Prints a local viewport and journal line with an approximation of the requested formatting.
# Useful for distinctive script diagnostics.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # ReportCount is fully declared. It reports only a count change, using green RGB for increases
    # and red for decreases. It returns the new count for the next comparison; that result belongs
    # to ReportCount, not AddToSystemJournalEx.

    VAR previous = 10
    previous = ReportCount(previous, 12)
END SUB

SUB ReportCount(previous, current)
    IF previous <> current THEN
        VAR textColor = 0xCC3333
        IF current > previous THEN
            textColor = 0x33AA66
        END IF
        UO.AddToSystemJournalEx("Count: " + CStr(current), textColor, -1, 10, "Consolas")
    END IF
    RETURN current
END SUB
```

**Parameter and execution notes:**

- ReportCount is fully declared. It reports only a count change, using green RGB for increases and red for decreases. It returns the new count for the next comparison; that result belongs to ReportCount, not AddToSystemJournalEx.

---

[ru](API-UO-AddToSystemJournalEx) · [en](API-UO-AddToSystemJournalEx-en) · [uk](API-UO-AddToSystemJournalEx-uk) · [de](API-UO-AddToSystemJournalEx-de) · [fr](API-UO-AddToSystemJournalEx-fr) · [it](API-UO-AddToSystemJournalEx-it) · [es](API-UO-AddToSystemJournalEx-es) · [zh-tw](API-UO-AddToSystemJournalEx-zh-tw) · [ja](API-UO-AddToSystemJournalEx-ja) · [ko](API-UO-AddToSystemJournalEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
