# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Prints the word Alarm to the local syslog ClassicUO. Use as a note about the occurrence of a condition in the script.

## Exact syntax

```text
UO.Alarm() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Execute on a separate line. This is not Boolean or confirmation that the user saw the message.

## Behavior

- Only the form UO.Alarm() without parameters is registered. For your own text, use UO.Print(text).
- The command does not play a sound, flash an icon, or activate a window. The message remains local: it is not sent to the game chat.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Selects alarm and calls SystemMessage("Alarm").

SystemMessage sends a string to the client bridge and returns Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Check the available registration syntax: the internal handler is able to read the argument, but the form Alarm(text) is not registered and cannot be called.


## Examples

### Mark it in the journal

```vb
# Mark it in the journal
#
# Prints the word Alarm to the local syslog ClassicUO. Use as a note about the occurrence of a
# condition in the script.
#
# Unit - no value. Execute on a separate line. This is not Boolean or confirmation that the user
# saw the message.

SUB Main()
    # There are no parameters; The word Alarm appears in the system log.

    # There are no parameters; The word Alarm appears in the system log.
    UO.Alarm()
END SUB
```

**Parameter and execution notes:**

- There are no parameters; The word Alarm appears in the system log.

### Warn when health is low

```vb
# Warn when health is low
#
# Prints the word Alarm to the local syslog ClassicUO. Use as a note about the occurrence of a
# condition in the script.
#
# Unit - no value. Execute on a separate line. This is not Boolean or confirmation that the user
# saw the message.

SUB Main()
    # Alarm does not have a text parameter. Life returns the number HP; Print adds a clear
    # description of the reason.

    # We compare the character's current health with the threshold 30 HP.
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**Parameter and execution notes:**

- Alarm does not have a text parameter. Life returns the number HP; Print adds a clear description of the reason.

### Mark search result

```vb
# Mark search result
#
# Prints the word Alarm to the local syslog ClassicUO. Use as a note about the occurrence of a
# condition in the script.
#
# Unit - no value. Execute on a separate line. This is not Boolean or confirmation that the user
# saw the message.

SUB Main()
    # 0x0EED - gold type, -1 - any color, backpack - backpack. Alarm is called only when serial is
    # found; Don't put such a call in a loop without delay.

    # 0x0EED - gold type, -1 - any color, backpack - backpack. Alarm is called only when serial is found; Don't put such a call in a loop without delay.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x0EED - gold type, -1 - any color, backpack - backpack. Alarm is called only when serial is found; Don't put such a call in a loop without delay.

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
