# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Writes a named script setting for UO.GetGlobal. Writing the same key again replaces its value.

## Exact syntax

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Parameters

- `name` — Name in the short form. Case matters: "Loot" and "loot" are different keys. This is not a file path.
- `GlobalRegion` — GlobalRegion is a user-defined region label; VarName is its key. Both become strings and both are case-insensitive in this form. Labels 0 and 1 are accepted but do NOT enable cross-profile sharing or server storage. Do not put the U+001F separator in these names.
- `VarName` — GlobalRegion is a user-defined region label; VarName is its key. Both become strings and both are case-insensitive in this form. Labels 0 and 1 are accepted but do NOT enable cross-profile sharing or server storage. Do not put the U+001F separator in these names.
- `value` — Value to store. The short form accepts String, Integer or Decimal but stores text. Its numeric overloads use the current .NET culture; pass CStr(number) for portable numeric text. The regional VarValue is also converted to text.
- `VarValue` — Value to store. The short form accepts String, Integer or Decimal but stores text. Its numeric overloads use the current .NET culture; pass CStr(number) for portable numeric text. The regional VarValue is also converted to text.

## Returns

Unit — no return value. Call as a statement; do not assign its result or compare it with TRUE.

## Behavior

- The short and regional forms use independent stores in the current runtime state. SetGlobal("x", value) does not write to GetGlobal(0, "x"). State snapshots include both stores, but this call does not save a file: profile persistence writes the state to disk. Other profiles do not receive values automatically. Global VAR/Dim variables and GList are separate mechanisms.
- Stored "N/A" (short form) and "" (regional form) cannot be distinguished from missing keys with GetGlobal alone. Choose values outside the missing-value marker or keep a separate presence key. Check text before converting numbers.
- Value to store. The short form accepts String, Integer or Decimal but stores text. Its numeric overloads use the current .NET culture; pass CStr(number) for portable numeric text. The regional VarValue is also converted to text.
- [UO.GetGlobal](API-UO-GetGlobal-en) · [UO.SetGlobal](API-UO-SetGlobal-en) · [UO.GListGet](API-UO-GListGet-en)
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

Writes a named script setting for UO.GetGlobal. Writing the same key again replaces its value.

#### 1. SetGlobal

name, value

Globals locks its dictionary. SetGlobal converts numbers to text and writes the exact key; GetGlobal looks up the exact key and returns "N/A" when absent.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; function `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility converts arguments through Text and joins region and name with U+001F. GlobalVariables compares keys case-insensitively; writing replaces the value and a missing read returns an empty string.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copies both dictionaries into a snapshot. Restore calls Globals.Replace for short names and replaces GlobalVariables for regions. Distinct short-name casing survives; this code does not itself write a file.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; function `Capture`.

Stored "N/A" (short form) and "" (regional form) cannot be distinguished from missing keys with GetGlobal alone. Choose values outside the missing-value marker or keep a separate presence key. Check text before converting numbers.


## Examples

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Writes a named script setting for UO.GetGlobal. Writing the same key again replaces its value.
#
# Unit — no return value. Call as a statement; do not assign its result or compare it with TRUE.

SUB Main()
    # Delay: manual.delay is the name; 350/600 are milliseconds. GetGlobal reads text and IsNumeric
    # checks it before Val. WAIT pauses this script only; the example does not change network speed.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Parameter and execution notes:**

- Delay: manual.delay is the name; 350/600 are milliseconds. GetGlobal reads text and IsNumeric checks it before Val. WAIT pauses this script only; the example does not change network speed.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Writes a named script setting for UO.GetGlobal. Writing the same key again replaces its value.
#
# Unit — no return value. Call as a statement; do not assign its result or compare it with TRUE.

SUB Main()
    # Mode: manual and gather are separate regions; mode is the key. Reading MANUAL/MODE finds
    # manual/mode. Only hide mode requests the Hiding skill; SetGlobal itself performs no game
    # action.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Parameter and execution notes:**

- Mode: manual and gather are separate regions; mode is the key. Reading MANUAL/MODE finds manual/mode. Only hide mode requests the Hiding skill; SetGlobal itself performs no game action.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Writes a named script setting for UO.GetGlobal. Writing the same key again replaces its value.
#
# Unit — no return value. Call as a statement; do not assign its result or compare it with TRUE.

SUB Main()
    # ReadDelay(name, fallback) is included in full: it returns the 350 ms fallback for missing,
    # nonnumeric or out-of-range values outside 50–5000. The loop performs three waits, not an
    # endless retry.

    UO.SetGlobal("manual.delay", "invalid")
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

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
