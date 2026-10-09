# UO.GetPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the client's known Item.Price for the serial item.

## Exact syntax

```text
UO.GetPrice(ObjID:Any) -> Any
```

## Parameters

- `ObjID` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.

## Returns

Integer - unchecked conversion of uint Item.Price to int. Missing item gives 0; prices above 2147483647 are shown as negative int.

## Behavior

- The team does not request a vendor proposal. The value depends on the data previously received by the client. Zero can indicate an unknown/zero price or the absence of an item; to check the object use Exists.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the client's known Item.Price for the serial item. At this stage `GetPrice` are called. The team does not request a vendor proposal. The value depends on the data previously received by the client. Zero can indicate an unknown/zero price or the absence of an item; to check the object use Exists.

```csharp
case "getprice":
                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetPrice

The `GetPrice` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetPrice(int objectId) => Invoke(() => unchecked((int)(_world.Items.Get(unchecked((uint)objectId))?.Price ?? 0u)));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetPrice`.

Result of the external command: Integer - unchecked-conversion of uint Item.Price to int. Missing item gives 0; prices above 2147483647 are shown as negative int.


## Examples

### Price of the selected item

```vb
# Price of the selected item
#
# Reads the client's known Item.Price for the serial item.
#
# Integer - unchecked conversion of uint Item.Price to int. Missing item gives 0; prices above
# 2147483647 are shown as negative int.

SUB Main()
    # The result is cached Item.Price.

    # The result is cached Item.Price.
    VAR item = UO.LastTarget()
    IF UO.Exists(item) THEN
        VAR price = UO.GetPrice(item)
        UO.Print(STR(price))
    END IF
END SUB
```

**Parameter and execution notes:**

- The result is cached Item.Price.

### Zero serial

```vb
# Zero serial
#
# Reads the client's known Item.Price for the serial item.
#
# Integer - unchecked conversion of uint Item.Price to int. Missing item gives 0; prices above
# 2147483647 are shown as negative int.

SUB Main()
    # The missing item gives 0.

    # The missing item gives 0.
    VAR price = UO.GetPrice(0)
    UO.Print(STR(price))
END SUB
```

**Parameter and execution notes:**

- The missing item gives 0.

### Price snapshot

```vb
# Price snapshot
#
# Reads the client's known Item.Price for the serial item.
#
# Integer - unchecked conversion of uint Item.Price to int. Missing item gives 0; prices above
# 2147483647 are shown as negative int.

SUB Main()
    # Only a new call rereads the model; the pause itself does not ask for a price.

    # Only a new call rereads the model; the pause itself does not ask for a price.
    VAR item = UO.LastTarget()
    VAR before = UO.GetPrice(item)
    WAIT(500)
    VAR after = UO.GetPrice(item)
    UO.Print(STR(before)+' '+STR(after))
END SUB
```

**Parameter and execution notes:**

- Only a new call rereads the model; the pause itself does not ask for a price.

---

[ru](API-UO-GetPrice) · [en](API-UO-GetPrice-en) · [uk](API-UO-GetPrice-uk) · [de](API-UO-GetPrice-de) · [fr](API-UO-GetPrice-fr) · [it](API-UO-GetPrice-it) · [es](API-UO-GetPrice-es) · [zh-tw](API-UO-GetPrice-zh-tw) · [ja](API-UO-GetPrice-ja) · [ko](API-UO-GetPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
