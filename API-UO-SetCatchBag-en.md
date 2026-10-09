# UO.SetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Designates a destination container for subsequent transfers through Grab when no other container is specified in the transfer itself. This is the setting of the current Basic runtime. The team does not pick up anything itself and does not sign up for the automatic transfer of any item received.

## Exact syntax

```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

## Parameters

- `container` — Serial container, its saved name, "backpack" or "my". 0 cancels the assignment. Without arguments, lastobject is used - the last applied object, not reset. If the name is not resolved to positive serial, the assignment is removed. The installation itself does not check the server availability and suitability of the object for migration.

## Returns

Unit: No return value. You cannot use VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) or expect the number 1 as confirmation. The actual movement is performed by a separate command, for example Grab.

## Behavior

- UO.SetCatchBag() and UO.SetReceivingContainer() have different form values without arguments: the first takes lastobject, the second resets the container.
- Explicit reset: UO.UnsetCatchBag(), UO.UnsetReceivingContainer() or UO.SetCatchBag(0). After the reset, Grab uses his backpack without a separate purpose.
- Having serial installed does not mean that the server will allow the item to be placed there. Distance, existence and availability are checked during the actual transfer.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Designates a destination container for subsequent transfers through Grab when no other container is specified in the transfer itself. This is the setting of the current Basic runtime. The team does not pick up anything itself and does not sign up for the automatic transfer of any item received.

Registered forms:
```text
UO.SetCatchBag() -> Unit
UO.SetCatchBag(container:Any) -> Unit
```

UO.SetCatchBag() and UO.SetReceivingContainer() have different form values without arguments: the first takes lastobject, the second resets the container.

Tested fragment C#:
```csharp
case "setcatchbag":
                    SetReceivingContainer(arguments.Length > 0 ? arguments[0].ToString() : "lastobject");
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

Unit: No return value. You cannot use VAR result = UO.SetCatchBag(...), IF UO.SetCatchBag(...) or expect the number 1 as confirmation. The actual movement is performed by a separate command, for example Grab.


## Examples

### Explicitly assign your backpack

```vb
# Explicitly assign your backpack
#
# Assigns a destination container for subsequent transfers via Grab when there is no transfer in the transfer itself
# another container is specified. This is the setting of the current Basic runtime. The team itself does not raise anything
# and does not subscribe to automatic transfer of any item received.
#
# Unit: No return value. You cannot use VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) or wait for the number 1 as confirmation. Real movement
# executed by a separate command, for example Grab.

SUB Main()
    # The single parameter container receives the string "backpack". Runtime resolves it in serial
    # your backpack.
    # The call is written on a separate line without VAR result because it returns Unit. Message Print
    # describes the setting rather than confirming the transfer of the item.

    VAR destination = 'backpack'
    UO.SetCatchBag(destination)
    UO.Print('Receiving container: own backpack')
    # Then you can call Grab for the necessary items.
    # This setting itself does not move items.
END SUB
```

**Parameter and execution notes:**

- The single parameter container receives the string "backpack". Runtime allows it in serial of his backpack.
- The call is written on a separate line without VAR result because it returns Unit. Message Print describes the setting and does not confirm the transfer of the item.

### Select last used container

```vb
# Select last used container
#
# Assigns a destination container for subsequent transfers via Grab when there is no transfer in the transfer itself
# another container is specified. This is the setting of the current Basic runtime. The team itself does not raise anything
# and does not subscribe to automatic transfer of any item received.
#
# Unit: No return value. You cannot use VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) or wait for the number 1 as confirmation. Real movement
# executed by a separate command, for example Grab.

SUB Main()
    # This overload has no parameters: internally the name is lastobject.
    # Empty parentheses do not mean reset. Pre-select a suitable container with a regular double
    # click Bag availability for actual carry depends on the current state of the game.

    # Before starting, double-click the desired bag in the game.
    # The last object used should be this bag.
    UO.SetCatchBag()
    UO.Print('Destination taken from lastobject')
    # Subsequent Grabs use this assignment.
END SUB
```

**Parameter and execution notes:**

- This overload has no parameters: internally the name is lastobject.
- Empty parentheses do not mean reset. Pre-select the appropriate container by simply double-clicking. Bag availability for actual carry depends on the current state of the game.

### Set specific serial and then return standard assignment

```vb
# Set specific serial and then return standard assignment
#
# Assigns a destination container for subsequent transfers via Grab when there is no transfer in the transfer itself
# another container is specified. This is the setting of the current Basic runtime. The team itself does not raise anything
# and does not subscribe to automatic transfer of any item received.
#
# Unit: No return value. You cannot use VAR result = UO.SetCatchBag(...), IF
# UO.SetCatchBag(...) or wait for the number 1 as confirmation. Real movement
# executed by a separate command, for example Grab.

SUB Main()
    # In the first call, container=bag contains the hex string serial. 0x40001234 - example, it is required
    # replace with your own value.
    # In the second call, container=0 unassigns. The following Grab without an explicit container
    # use a backpack.
    # The reset is located after the intended carry block. Installation and reset does not return
    # result and do not move objects on their own.

    # Replace the approximate serial with serial of your available bag.
    VAR bag = '0x40001234'
    UO.SetCatchBag(bag)
    UO.Print('Configured destination: ' + bag)
    # This is where your transfer commands go.
    UO.SetCatchBag(0)
    UO.Print('Destination reset to the normal backpack fallback')
END SUB
```

**Parameter and execution notes:**

- In the first call, container=bag contains the hex string serial. 0x40001234 is an example; you need to replace it with your own value.
- In the second call, container=0 unassigns. The following Grab without an explicit container use a backpack.
- The reset is located after the intended carry block. Set and reset do not return a result and do not move items on their own.

---

[ru](API-UO-SetCatchBag) · [en](API-UO-SetCatchBag-en) · [uk](API-UO-SetCatchBag-uk) · [de](API-UO-SetCatchBag-de) · [fr](API-UO-SetCatchBag-fr) · [it](API-UO-SetCatchBag-it) · [es](API-UO-SetCatchBag-es) · [zh-tw](API-UO-SetCatchBag-zh-tw) · [ja](API-UO-SetCatchBag-ja) · [ko](API-UO-SetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
