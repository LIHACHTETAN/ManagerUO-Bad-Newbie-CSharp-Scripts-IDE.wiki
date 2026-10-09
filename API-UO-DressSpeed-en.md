# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or sets this runtime’s delay between dressing operations, to space requests according to server rules.

## Exact syntax

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## Parameters

- `value` — Optional milliseconds. Omitted: read. Supplied: clamp to 10..10000. A fresh runtime may report 0 before a delay has been configured; this command cannot write 0.

## Returns

No argument: Integer milliseconds. With an argument: Unit, no result; read UO.DressSpeed() separately afterwards. Not a Boolean.

## Behavior

- EquipItems/UnequipItems apply DressSpeed after an accepted request before the next entry; Disarm/Undress after each occupied slot. Accepted removal also observes DropDelay. Other runtimes are unchanged; lower delays do not bypass server restrictions.
- [UO.EquipItems](API-UO-EquipItems-en) · [UO.UnequipItems](API-UO-UnequipItems-en) · [UO.DressSpeed](API-UO-DressSpeed-en) · [UO.DropDelay](API-UO-DropDelay-en) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-en)

### Internal functions: from call to result

EquipItems/UnequipItems apply DressSpeed after an accepted request before the next entry; Disarm/Undress after each occupied slot. Accepted removal also observes DropDelay. Other runtimes are unchanged; lower delays do not bypass server restrictions.

#### 1. SetDressSpeed

Optional milliseconds. Omitted: read. Supplied: clamp to 10..10000. A fresh runtime may report 0 before a delay has been configured; this command cannot write 0.

C# void: no return value.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetDressSpeed`.




## Examples

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# Reads or sets this runtime’s delay between dressing operations, to space requests according to
# server rules.
#
# No argument: Integer milliseconds. With an argument: Unit, no result; read UO.DressSpeed()
# separately afterwards. Not a Boolean.

SUB Main()
    # Read the current delay and choose a minimum for the next set; 0 means no delay has yet been
    # configured.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**Parameter and execution notes:**

- Read the current delay and choose a minimum for the next set; 0 means no delay has yet been configured.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# Reads or sets this runtime’s delay between dressing operations, to space requests according to
# server rules.
#
# No argument: Integer milliseconds. With an argument: Unit, no result; read UO.DressSpeed()
# separately afterwards. Not a Boolean.

SUB Main()
    # Set 350 ms and separately read it back. Do not assign the setter result: it returns Unit.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**Parameter and execution notes:**

- Set 350 ms and separately read it back. Do not assign the setter result: it returns Unit.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# Reads or sets this runtime’s delay between dressing operations, to space requests according to
# server rules.
#
# No argument: Integer milliseconds. With an argument: Unit, no result; read UO.DressSpeed()
# separately afterwards. Not a Boolean.

SUB Main()
    # ConfigureDressDelay takes a script setting. 15000 is clamped to 10000 ms; the helper returns
    # the value actually stored.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**Parameter and execution notes:**

- ConfigureDressDelay takes a script setting. 15000 is clamped to 10000 ms; the helper returns the value actually stored.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
