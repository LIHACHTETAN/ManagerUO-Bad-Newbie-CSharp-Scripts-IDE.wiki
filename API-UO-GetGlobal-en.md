# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads a named script setting such as a delay or operating mode. This API store is separate from BASIC variables.

## Exact syntax

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Parameters

- `name` — Name in the short form. Case matters: "Loot" and "loot" are different keys. This is not a file path.
- `GlobalRegion` — GlobalRegion is a user-defined region label; VarName is its key. Both become strings and both are case-insensitive in this form. Labels 0 and 1 are accepted but do NOT enable cross-profile sharing or server storage. Do not put the U+001F separator in these names.
- `VarName` — GlobalRegion is a user-defined region label; VarName is its key. Both become strings and both are case-insensitive in this form. Labels 0 and 1 are accepted but do NOT enable cross-profile sharing or server storage. Do not put the U+001F separator in these names.

## Returns

Always String: GetGlobal(name) returns the stored text or "N/A" when missing. GetGlobal(GlobalRegion, VarName) actually returns text or "" when missing, despite its Any registration. This is not Boolean or an automatically restored number.

## Behavior

- The short and regional forms use independent stores in the current runtime state. SetGlobal("x", value) does not write to GetGlobal(0, "x"). State snapshots include both stores, but this call does not save a file: profile persistence writes the state to disk. Other profiles do not receive values automatically. Global VAR/Dim variables and GList are separate mechanisms.
- Stored "N/A" (short form) and "" (regional form) cannot be distinguished from missing keys with GetGlobal alone. Choose values outside the missing-value marker or keep a separate presence key. Check text before converting numbers.
- Value to store. The short form accepts String, Integer or Decimal but stores text. Its numeric overloads use the current .NET culture; pass CStr(number) for portable numeric text. The regional VarValue is also converted to text.
- [UO.GetGlobal](API-UO-GetGlobal-en) · [UO.SetGlobal](API-UO-SetGlobal-en) · [UO.GListGet](API-UO-GListGet-en)

### Internal functions: from call to result

Reads a named script setting such as a delay or operating mode. This API store is separate from BASIC variables.

#### 1. GetGlobal

name

Globals locks its dictionary. SetGlobal converts numbers to text and writes the exact key; GetGlobal looks up the exact key and returns "N/A" when absent.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; function `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility converts arguments through Text and joins region and name with U+001F. GlobalVariables compares keys case-insensitively; writing replaces the value and a missing read returns an empty string.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copies both dictionaries into a snapshot. Restore calls Globals.Replace for short names and replaces GlobalVariables for regions. Distinct short-name casing survives; this code does not itself write a file.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; function `Capture`.

Stored "N/A" (short form) and "" (regional form) cannot be distinguished from missing keys with GetGlobal alone. Choose values outside the missing-value marker or keep a separate presence key. Check text before converting numbers.


## Examples

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Reads a named script setting such as a delay or operating mode. This API store is separate
# from BASIC variables.
#
# Always String: GetGlobal(name) returns the stored text or "N/A" when missing.
# GetGlobal(GlobalRegion, VarName) actually returns text or "" when missing, despite its Any
# registration. This is not Boolean or an automatically restored number.

SUB Main()
    # Delay: manual.delay is the name; 350/600 are milliseconds. GetGlobal reads text and IsNumeric
    # checks it before Val. WAIT pauses this script only; the example does not change network speed.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**Parameter and execution notes:**

- Delay: manual.delay is the name; 350/600 are milliseconds. GetGlobal reads text and IsNumeric checks it before Val. WAIT pauses this script only; the example does not change network speed.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Reads a named script setting such as a delay or operating mode. This API store is separate
# from BASIC variables.
#
# Always String: GetGlobal(name) returns the stored text or "N/A" when missing.
# GetGlobal(GlobalRegion, VarName) actually returns text or "" when missing, despite its Any
# registration. This is not Boolean or an automatically restored number.

SUB Main()
    # Mode: manual and gather are separate regions; mode is the key. Reading MANUAL/MODE finds
    # manual/mode. Only hide mode requests the Hiding skill; SetGlobal itself performs no game
    # action.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Parameter and execution notes:**

- Mode: manual and gather are separate regions; mode is the key. Reading MANUAL/MODE finds manual/mode. Only hide mode requests the Hiding skill; SetGlobal itself performs no game action.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Reads a named script setting such as a delay or operating mode. This API store is separate
# from BASIC variables.
#
# Always String: GetGlobal(name) returns the stored text or "N/A" when missing.
# GetGlobal(GlobalRegion, VarName) actually returns text or "" when missing, despite its Any
# registration. This is not Boolean or an automatically restored number.

SUB Main()
    # ReadDelay(name, fallback) is included in full: it returns the 350 ms fallback for missing,
    # nonnumeric or out-of-range values outside 50–5000. The loop performs three waits, not an
    # endless retry.

    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**Parameter and execution notes:**

- ReadDelay(name, fallback) is included in full: it returns the 350 ms fallback for missing, nonnumeric or out-of-range values outside 50–5000. The loop performs three waits, not an endless retry.

---

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
