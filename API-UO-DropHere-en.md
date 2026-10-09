# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Transfers the entire specified item/stack to the ground at the character's current point.

## Exact syntax

```text
UO.DropHere(object:Any) -> Integer
```

## Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus, or saved name AddObject. This is not type. The object must be loaded; Please check Exists before proceeding.

## Returns

Integer 1 — the transfer request was accepted by the client; 0 - not completed. This is not serial or a server confirmation.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- A form has been registered with exactly one argument. For part of the stack, use Drop(item,count) or MoveItem.
- X/Y/Z are taken from the character during the call. No prior DragItem required.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Transfers the entire specified item/stack to the ground at the character's current point. A form has been registered with exactly one argument. For part of the stack, use Drop(item,count) or MoveItem. X/Y/Z are taken from the character during the call. No prior DragItem required.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

Result of the external command: Integer 1 - the transfer request was accepted by the client; 0 - not completed. This is not serial or a server confirmation.


## Examples

### Throw a known item

```vb
# Throw a known item
#
# Transfers the entire specified item/stack to the ground at the character's current point.
#
# Integer 1 — the transfer request was accepted by the client; 0 - not completed. This is not
# serial or a server confirmation.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # object - serial, replace with real.
    # The entire stack is transferred to the character.

    # object - serial, replace with real.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Parameter and execution notes:**

- object - serial, replace with real.
- The entire stack is transferred to the character.

### Use saved name

```vb
# Use saved name
#
# Transfers the entire specified item/stack to the ground at the character's current point.
#
# Integer 1 — the transfer request was accepted by the client; 0 - not completed. This is not
# serial or a server confirmation.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # loot is specified via AddObject.
    # Exists checks availability, not server permission to migrate.

    # loot is specified via AddObject.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Parameter and execution notes:**

- loot is specified via AddObject.
- Exists checks availability, not server permission to migrate.

### Handle client refusal

```vb
# Handle client refusal
#
# Transfers the entire specified item/stack to the ground at the character's current point.
#
# Integer 1 — the transfer request was accepted by the client; 0 - not completed. This is not
# serial or a server confirmation.
#
# This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result
# = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result
# = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the
# action or read changed state.

SUB Main()
    # ok — Integer 1/0.
    # To confirm the server result, check the position and container of the item separately.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Parameter and execution notes:**

- ok — Integer 1/0.
- To confirm the server result, check the position and container of the item separately.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
