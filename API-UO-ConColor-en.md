# UO.ConColor

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sets the UO hue of subsequent system messages in this script runtime.

## Exact syntax

```text
UO.ConColor(color:Any) -> Unit
```

## Parameters

- `color` — UO hue, not RGB. A number or hexadecimal string; the bridge uses its low 16 bits. It is not a graphic/type. The examples choose hue 0x0044.

## Returns

Unit: no return value. Call on its own line; do not test its result as True/False, a serial or a count. Returning from the call does not confirm a server response.

## Behavior

- Affects later UO.ClientPrint, UO.AddToJournal and UO.AddToSystemJournal. Does not recolor old lines, change profile SpeechHue or change UO.Print without a color argument. There is no old-color getter here: keep your chosen normal hue in a variable.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Internal functions: from call to result

Sets the UO hue of subsequent system messages in this script runtime.

#### 1. ConColor

UO hue, not RGB. A number or hexadecimal string; the bridge uses its low 16 bits. It is not a graphic/type. The examples choose hue 0x0044.

Affects later UO.ClientPrint, UO.AddToJournal and UO.AddToSystemJournal. Does not recolor old lines, change profile SpeechHue or change UO.Print without a color argument. There is no old-color getter here: keep your chosen normal hue in a variable.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ConColor`.

#### 2. SystemMessage

Affects later UO.ClientPrint, UO.AddToJournal and UO.AddToSystemJournal. Does not recolor old lines, change profile SpeechHue or change UO.Print without a color argument. There is no old-color getter here: keep your chosen normal hue in a variable.

Uses this script runtime’s system-message color: initially 0x0440, changed by UO.ConColor. It is a local entry; the command name does not imply a server send.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SystemMessage`.




## Examples

### UO.ConColor — 1

```vb
# UO.ConColor — 1
#
# Sets the UO hue of subsequent system messages in this script runtime.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # 0x0044 becomes the hue of the next system line. ConColor itself prints nothing.

    UO.ConColor(0x0044)
    UO.AddToSystemJournal("Notice")
END SUB
```

**Parameter and execution notes:**

- 0x0044 becomes the hue of the next system line. ConColor itself prints nothing.

### UO.ConColor — 2

```vb
# UO.ConColor — 2
#
# Sets the UO hue of subsequent system messages in this script runtime.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # Plain Print keeps its hue 0x03B2 while AddToJournal uses 0x0044. Both messages are local.

    UO.ConColor(0x0044)
    UO.Print("Normal Print color")
    UO.AddToJournal("System color")
END SUB
```

**Parameter and execution notes:**

- Plain Print keeps its hue 0x03B2 while AddToJournal uses 0x0044. Both messages are local.

### UO.ConColor — 3

```vb
# UO.ConColor — 3
#
# Sets the UO hue of subsequent system messages in this script runtime.
#
# Unit: no return value. Call on its own line; do not test its result as True/False, a serial or
# a count. Returning from the call does not confirm a server response.

SUB Main()
    # usualHue=0x0440 is an explicitly chosen normal color, not a previously read value. TRY uses
    # temporary 0x0035; FINALLY restores usualHue, then the next line uses the normal hue again.

    VAR usualHue = 0x0440
    UO.ConColor(usualHue)
    TRY
        UO.ConColor(0x0035)
        UO.AddToSystemJournal("Temporary warning")
    FINALLY
        UO.ConColor(usualHue)
    END TRY
    UO.AddToSystemJournal("Normal messages again")
END SUB
```

**Parameter and execution notes:**

- usualHue=0x0440 is an explicitly chosen normal color, not a previously read value. TRY uses temporary 0x0035; FINALLY restores usualHue, then the next line uses the normal hue again.

[Русский](API-UO-ConColor) · [English](API-UO-ConColor-en) · [Українська](API-UO-ConColor-uk) · [Deutsch](API-UO-ConColor-de) · [Français](API-UO-ConColor-fr) · [Italiano](API-UO-ConColor-it) · [Español](API-UO-ConColor-es) · [繁體中文](API-UO-ConColor-zh-tw) · [日本語](API-UO-ConColor-ja) · [한국어](API-UO-ConColor-ko)
