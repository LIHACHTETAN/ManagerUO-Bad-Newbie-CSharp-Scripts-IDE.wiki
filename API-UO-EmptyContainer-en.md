# UO.EmptyContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Transfers all direct contents of a chest, bag, or corpse to the specified container. The first parameter is always the delay in milliseconds. If no source is specified, a local scope appears: select the source container. The default destination is the current character's backpack.

## Exact syntax

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```

## Parameters

- `delay` — First required parameter: delay between transfers, in milliseconds. For example 350 - 0,35 seconds. Integer values ​​are used; negative ones are reduced to 0. GrabDelay is not added separately to this delay. The last pause is saved so that the next line does not overtake the last request.
- `source` — Second optional parameter: serial of the source container, a numeric/hex string, or the saved object name. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my are supported. If the parameter is missing or equal to 0, a crosshair appears. Select a container item or a corpse; Esc cancels the action.
- `destination` — The third optional parameter is serial or the saved name of the destination container. backpack/self/my select the character's backpack. receiving/catchbag selects the installed SetCatchBag container (or backpack, if not installed). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid if they resolve to an accessible container. An unknown or unset alias gives an error. If the parameter is not specified, the backpack is used; setting receiving container does not replace this choice. The destination must exist and be different from source. Ground/0 is not a valid destination container here.

## Returns

Integer: 1 if the source was non-empty and a transfer request could be sent for each selected direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or partial/total send failure. This is the result of client requests, not a guarantee of server-confirmed emptying.

## Behavior

- Exact forms: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). In game chat with the standard prefix: ,emptycontainer 350; from the script: UO.EmptyContainer(350).
- When aiming, the command waits for selection, cancellation, or emergency stop. The client continues to update the image and network. Esc does not send any carries, does not use the old object, and returns 0. If another sight replaces this selection, the action is also canceled.
- If the content has not yet been downloaded, the client opens the source and waits until 3000 ms for the server to respond. Content that is hidden from the client cannot be transferred without obtaining the server data. An inaccessible/too far away chest or a server ban will result in failure rather than selecting another container.
- After receiving the data, a list of direct items is created. Each stack is migrated in its entirety, with one capture and reset request at a time. The enclosed bag is carried entirely; its contents are not searched separately. New items added later are not included in the current list.
- Before each request, it is re-checked that the item is still in the original container. You cannot nest a container within itself or its own child. If the cursor is occupied by another item, the command does not reset it on your behalf.
- A missing destination container is not replaced by a backpack. The result 1 does not mean that the server has accepted all actions: if necessary, check the contents after updating the server. An emergency stop interrupts the wait; Actions already sent are not rolled back.
- An unknown stored name or invalid argument format causes error API rather than returning 0. Distinguish this from a valid serial missing object: for this the operation returns 0.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Transfers all direct contents of a chest, bag, or corpse to the specified container. The first parameter is always the delay in milliseconds. If no source is specified, a local scope appears: select the source container. The default destination is the current character's backpack. Exact forms: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). In game chat with the standard prefix: ,emptycontainer 350; from the script: UO.EmptyContainer(350). When aiming, the command waits for selection, cancellation, or emergency stop. The client continues to update the image and network. Esc does not send transfers, does not use the old object, and returns 0. If another sight replaces this selection, the action is also canceled. If the content has not yet been downloaded, the client opens the source and waits for a response from the server until 3000 ms. Content that is hidden from the client cannot be transferred without obtaining server data. An inaccessible/too far away chest or a server ban will result in failure rather than selecting another container. After receiving the data, a list of direct items is created. Each stack is migrated in its entirety, with one capture and reset request at a time. The enclosed bag is carried entirely; its contents are not searched separately. New items added later are not included in the current list. Before each request, it is re-checked that the item is still in the original container. You cannot nest a container within itself or its own child. If the cursor is occupied by another item, the command does not reset it on your behalf. A missing destination container is not replaced by a backpack. The result 1 does not mean that the server has accepted all actions: if necessary, check the contents after updating the server. An emergency stop interrupts the wait; Actions already sent are not rolled back. An unknown stored name or invalid argument format causes error API rather than returning 0. Distinguish this from a valid serial missing object: for this the operation returns 0.

```csharp
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

Outcome of the external command: Integer: 1 if the source was non-empty and a transfer request could be sent for each selected direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or partial/total send failure. This is the result of client requests, not a guarantee of server-confirmed emptying.


## Examples

### Select a chest or corpse with your sight and transfer it to your backpack

```vb
# Select a chest or corpse with your sight and transfer it to your backpack
#
# Transfers all direct contents of a chest, bag, or corpse to the specified container. The first
# parameter is always the delay in milliseconds. If no source is specified, a local scope
# appears: select the source container. The default destination is the current character's
# backpack.
#
# Integer: 1 if the source was non-empty and a transfer request could be sent for each selected
# direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or
# partial/total send failure. This is the result of client requests, not a guarantee of
# server-confirmed emptying.

# The only parameter delay=350 sets the interval 350 ms. source is missing, so the crosshair
# appears.
# destination is also missing: the contents go into the character's backpack. Choose the
# container/corpse itself, not just one item inside it.
# sent receives 1 or 0. The meaning of 0 combines cancellation, emptiness and failure; See also
# the magazine for details.

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

**Parameter and execution notes:**

- The only parameter delay=350 sets the interval 350 ms. source is missing, so the crosshair appears.
- destination is also missing: the contents go into the character's backpack. Choose the container/corpse itself, not just one item inside it.
- sent receives 1 or 0. The meaning of 0 combines cancellation, emptiness and failure; See also the magazine for details.

### From a famous chest to a backpack without a scope

```vb
# From a famous chest to a backpack without a scope
#
# Transfers all direct contents of a chest, bag, or corpse to the specified container. The first
# parameter is always the delay in milliseconds. If no source is specified, a local scope
# appears: select the source container. The default destination is the current character's
# backpack.
#
# Integer: 1 if the source was non-empty and a transfer request could be sent for each selected
# direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or
# partial/total send failure. This is the result of client requests, not a guarantee of
# server-confirmed emptying.

# delay=350; source is the real serial of the chest, replace the approximate ID with yours. The
# sight does not appear.
# The third parameter is not specified, so destination=backpack. All types of direct items and
# full stacks are included in the carryover.
# Print displays the client's submission result, not the number of items or the server's
# confirmation.

SUB EmptyKnownChest()
    VAR source = '0x40001234'
    VAR sent = UO.EmptyContainer(350, source)
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Parameter and execution notes:**

- delay=350; source is the real serial of the chest, replace the approximate ID with yours. The sight does not appear.
- The third parameter is not specified, so destination=backpack. All types of direct items and full stacks are included in the carryover.
- Print displays the client's submission result, not the number of items or the server's confirmation.

### Between two selected containers

```vb
# Between two selected containers
#
# Transfers all direct contents of a chest, bag, or corpse to the specified container. The first
# parameter is always the delay in milliseconds. If no source is specified, a local scope
# appears: select the source container. The default destination is the current character's
# backpack.
#
# Integer: 1 if the source was non-empty and a transfer request could be sent for each selected
# direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or
# partial/total send failure. This is the result of client requests, not a guarantee of
# server-confirmed emptying.

# AddObject with one parameter prompts you to select an object and saves its name. The two
# selections are made sequentially.
# At EmptyContainer delay=350; source=source_bag; destination=destination_bag. The third
# parameter specifies a specific bag instead of a backpack.
# The names must refer to different containers. The canceled AddObject removes the previous
# meaning of its name, so the old bag is not accidentally used.

SUB MoveBetweenBags()
    UO.Print('Select source')
    UO.AddObject('source_bag')
    UO.Print('Select destination')
    UO.AddObject('destination_bag')
    VAR sent = UO.EmptyContainer(350, 'source_bag', 'destination_bag')
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Parameter and execution notes:**

- AddObject with one parameter prompts you to select an object and saves its name. The two selections are made sequentially.
- At EmptyContainer delay=350; source=source_bag; destination=destination_bag. The third parameter specifies a specific bag instead of a backpack.
- The names must refer to different containers. The canceled AddObject removes the previous meaning of its name, so the old bag is not accidentally used.

### From the last opened container to a given chest

```vb
# From the last opened container to a given chest
#
# Transfers all direct contents of a chest, bag, or corpse to the specified container. The first
# parameter is always the delay in milliseconds. If no source is specified, a local scope
# appears: select the source container. The default destination is the current character's
# backpack.
#
# Integer: 1 if the source was non-empty and a transfer request could be sent for each selected
# direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or
# partial/total send failure. This is the result of client requests, not a guarantee of
# server-confirmed emptying.

# delay=500 - half a second interval. source=lastcontainer is the last container opened by the
# server in this client.
# destination - explicit ID of your chest; replace example. lastcontainer and lastobject have
# different meanings: the last opened container and the last used object.
# Before starting, make sure that the last source you opened was the one you need. The carry
# does not open its nested bags recursively.

SUB EmptyLastOpened()
    VAR destination = '0x40005678'
    UO.EmptyContainer(500, 'lastcontainer', destination)
END SUB
```

**Parameter and execution notes:**

- delay=500 - half a second interval. source=lastcontainer is the last container opened by the server in this client.
- destination - explicit ID of your chest; replace example. lastcontainer and lastobject have different meanings: the last opened container and the last used object.
- Before starting, make sure that the last source you opened was the one you need. The carry does not open its nested bags recursively.

### Select the source with intent, specify the destination in advance

```vb
# Select the source with intent, specify the destination in advance
#
# Transfers all direct contents of a chest, bag, or corpse to the specified container. The first
# parameter is always the delay in milliseconds. If no source is specified, a local scope
# appears: select the source container. The default destination is the current character's
# backpack.
#
# Integer: 1 if the source was non-empty and a transfer request could be sent for each selected
# direct item; 0 on empty source, scope cancel, invalid destination, load timeout, or
# partial/total send failure. This is the result of client requests, not a guarantee of
# server-confirmed emptying.

# delay=350; source=0 specifically calls the sight, while retaining the ability to pass a third
# parameter.
# destination=storage points to a previously saved chest. Once you select a source, the content
# is transferred there.
# Esc returns sent=0 without carry. If storage is unknown or does not exist, another container
# is not automatically selected.

SUB SelectSourceOnly()
    UO.AddObject('storage', '0x40005678')
    VAR sent = UO.EmptyContainer(350, 0, 'storage')
END SUB
```

**Parameter and execution notes:**

- delay=350; source=0 specifically calls the sight, while retaining the ability to pass a third parameter.
- destination=storage points to a previously saved chest. Once you select a source, the content is transferred there.
- Esc returns sent=0 without carry. If storage is unknown or does not exist, another container is not automatically selected.

---

[ru](API-UO-EmptyContainer) · [en](API-UO-EmptyContainer-en) · [uk](API-UO-EmptyContainer-uk) · [de](API-UO-EmptyContainer-de) · [fr](API-UO-EmptyContainer-fr) · [it](API-UO-EmptyContainer-it) · [es](API-UO-EmptyContainer-es) · [zh-tw](API-UO-EmptyContainer-zh-tw) · [ja](API-UO-EmptyContainer-ja) · [ko](API-UO-EmptyContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
