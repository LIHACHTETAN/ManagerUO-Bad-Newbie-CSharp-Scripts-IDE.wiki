# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the item's immediate parent.

## Exact syntax

```text
UO.ContainerOf(name:Any) -> String
```

## Parameters

- `name` — Serial/ID of a specific object: Integer, decimal/hex string or established alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type.

## Returns

String of the form "0x40001234" - serial of the container/character owner. For an item on the ground it is "0x00000000" or "0xFFFFFFFF". For unknown name/object or Mobile - "0x00000000". This is not graphic of the container, not ID of the item itself, and not the root owner of the nested bag.

## Behavior

- The field Container of a local item is read, without recursive traversal and access to the server. Check Exists before interpreting a null result. Ground uses two valid representations.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ContainerOf

Reads the item's immediate parent. At this stage `ContainerOf` are called. The field Container of a local item is read, without recursive traversal and access to the server. Check Exists before interpreting a null result. Ground uses two valid representations.

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ContainerOf`.

#### 2. ContainerOf

The `ContainerOf` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ContainerOf`.

Result of the external command: String of the form "0x40001234" - serial of the container/owner character. For an item on the ground it is "0x00000000" or "0xFFFFFFFF". For unknown name/object or Mobile - "0x00000000". This is not graphic of the container, not ID of the item itself, and not the root owner of the nested bag.


## Examples

### Find out the item's container

```vb
# Find out the item's container
#
# Reads the item's immediate parent.
#
# String of the form "0x40001234" - serial of the container/character owner. For an item on the
# ground it is "0x00000000" or "0xFFFFFFFF". For unknown name/object or Mobile - "0x00000000".
# This is not graphic of the container, not ID of the item itself, and not the root owner of the
# nested bag.

SUB Main()
    # item - serial of the found stack. type=0x0EED is transmitted only by FindType.
    # parent denotes the backpack itself, not the character that contains the backpack.

    # item - serial of the found stack. type=0x0EED is transmitted only by FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Parameter and execution notes:**

- item - serial of the found stack. type=0x0EED is transmitted only by FindType.
- parent denotes the backpack itself, not the character that contains the backpack.

### Find out the owner of the backpack

```vb
# Find out the owner of the backpack
#
# Reads the item's immediate parent.
#
# String of the form "0x40001234" - serial of the container/character owner. For an item on the
# ground it is "0x00000000" or "0xFFFFFFFF". For unknown name/object or Mobile - "0x00000000".
# This is not graphic of the container, not ID of the item itself, and not the root owner of the
# nested bag.

SUB Main()
    # The argument is the backpack itself.
    # The parent of the equipped backpack will be the serial character.

    # The argument is the backpack itself.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**Parameter and execution notes:**

- The argument is the backpack itself.
- The parent of the equipped backpack will be the serial character.

### Check the item on the ground

```vb
# Check the item on the ground
#
# Reads the item's immediate parent.
#
# String of the form "0x40001234" - serial of the container/character owner. For an item on the
# ground it is "0x00000000" or "0xFFFFFFFF". For unknown name/object or Mobile - "0x00000000".
# This is not graphic of the container, not ID of the item itself, and not the root owner of the
# nested bag.

SUB Main()
    # GetContent("ground") gives ID items outside containers.
    # Both representations of land are valid. One null parent without Exists is not enough to infer
    # the position of an object.

    # GetContent("ground") gives ID items outside containers.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**Parameter and execution notes:**

- GetContent("ground") gives ID items outside containers.
- Both representations of land are valid. One null parent without Exists is not enough to infer the position of an object.

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
