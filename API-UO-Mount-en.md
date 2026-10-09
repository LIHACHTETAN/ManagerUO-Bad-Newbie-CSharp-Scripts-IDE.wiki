# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests to mount the selected mount/item.

## Exact syntax

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## Parameters

- `mount` — Optional serial targets. Without an argument, LastTarget is taken. This is ID, not graphic/type. A live mobile must be loaded and located no further than one cell; the item must be in the character's inventory (for example, ethereal mount). An arbitrary item in the inventory does not become mountable: the server decides.

## Returns

Unit - There is no return value. Call as a separate line, do not compare the result with 1/TRUE. Check the 25 layer after the server responds.

## Behavior

- The command sends a request to use the UO (0x06) protocol object, without mouse emulation. It bypasses the common interface handler double-click: in war mode the request is not replaced by an attack.
- The state of the mount is read from layer 25. It changes after the server data; returning from the command does not confirm the completion of the landing/dismounting.
- Repeated mount/dismount requests are temporarily merged: until the layer changes, the character changes, or 5 seconds expire, a new request is not sent. This protects against duplication between scripts.
- If the character is absent, out of game or for a dead character, the request is not sent. The final rules for ownership, availability, and seating are determined by the server.
- If the character is already mounted, the target is 0/self, destroyed, dead, or unavailable under the specified conditions, the request is not sent. The object on the ground is rejected.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

Branch Mount calls the dedicated method bridge.Mount.

The common UseObject/GameActions.DoubleClick is not used.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

Transfers a request for a game stream to the general BasicMountController.

The controller checks for the player, layer, target, and pending previous request.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

For a valid request, remembers the character/current layer and time.

Passes serial to Send_DoubleClick - the name of the 0x06 package function. The layer itself does not change.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

The wait example below is time-limited and tests an observable state; the server may fail.


## Examples

### Landing on lasttarget without parameters

```vb
# Landing on lasttarget without parameters
#
# Requests to mount the selected mount/item.
#
# Unit - There is no return value. Call on a separate line, do not compare the result with
# 1/TRUE. Check the 25 layer after the server responds.

SUB Main()
    # No arguments: LastTarget is used. Print does not confirm the server's consent.

    # First, select your mount as the game target.
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**Parameter and execution notes:**

- No arguments: LastTarget is used. Print does not confirm the server's consent.

### Pass explicit ID and check layer

```vb
# Pass explicit ID and check layer
#
# Requests to mount the selected mount/item.
#
# Unit - There is no return value. Call on a separate line, do not compare the result with
# 1/TRUE. Check the 25 layer after the server responds.

SUB Main()
    # mount=target, the number 25 refers to the own character layer. If already riding, new request
    # not required.

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**Parameter and execution notes:**

- mount=target, the number 25 refers to the own character layer. If already riding, a new request is not required.

### Full function with limited wait

```vb
# Full function with limited wait
#
# Requests to mount the selected mount/item.
#
# Unit - There is no return value. Call on a separate line, do not compare the result with
# 1/TRUE. Check the 25 layer after the server responds.

SUB Main()
    # target - ID targets. One request, then wait until 20 for 50 ms. TRUE/FALSE returns our
    # helper, UO.Mount itself returns Unit.
    # FALSE means that the layer did not appear within this period; a late server response is still possible.

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Parameter and execution notes:**

- target - ID targets. One request, then wait until 20 for 50 ms. TRUE/FALSE returns our helper, UO.Mount itself returns Unit.
- FALSE means that the layer did not appear within this period; a late server response is still possible.

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
