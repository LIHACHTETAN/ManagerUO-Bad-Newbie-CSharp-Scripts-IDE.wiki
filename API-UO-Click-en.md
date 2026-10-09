# UO.Click

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends a single click on an object via GameActions.SingleClick.

## Exact syntax

```text
UO.Click(name:Any) -> Unit
```

## Parameters

- `name` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.

## Returns

Unit - There is no return value.

## Behavior

- Click resolves the link through ObjectChecked. ClickOnObject first uses Arg for serial and calls Click(int). This is a request for the item's signature/information, not DoubleClick or use of the item. The server response comes asynchronously.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. Click

Sends a single click on an object via GameActions.SingleClick. Click resolves the link through ObjectChecked. ClickOnObject first uses Arg for serial and calls Click(int). This is a request for the item's signature/information, not DoubleClick or use of the item. The server response comes asynchronously.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Click`.

#### 2. Click

The `Click` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Click` are called.

```csharp
public void Click(int id) => bridge.Click(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Click`.

#### 3. Click

The `Click` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Click`.

Result of the external command: Unit - no return value.


## Examples

### Click on the character

```vb
# Click on the character
#
# Sends a single click on an object via GameActions.SingleClick.
#
# Unit - There is no return value.

SUB Main()
    # A single click is sent to self.

    # A single click is sent to self.
    UO.Click('self')
END SUB
```

**Parameter and execution notes:**

- A single click is sent to self.

### Click on the last target

```vb
# Click on the last target
#
# Sends a single click on an object via GameActions.SingleClick.
#
# Unit - There is no return value.

SUB Main()
    # Before sending, the local existence of the target is checked.

    # Before sending, the local existence of the target is checked.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.Click(target)
    END IF
END SUB
```

**Parameter and execution notes:**

- Before sending, the local existence of the target is checked.

### Click on the backpack

```vb
# Click on the backpack
#
# Sends a single click on an object via GameActions.SingleClick.
#
# Unit - There is no return value.

SUB Main()
    # Single clicking on a backpack does not open it like double clicking it.

    # Single clicking on a backpack does not open it like double clicking it.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.Click(bag)
    END IF
END SUB
```

**Parameter and execution notes:**

- Single clicking on a backpack does not open it like double clicking it.

---

[ru](API-UO-Click) · [en](API-UO-Click-en) · [uk](API-UO-Click-uk) · [de](API-UO-Click-de) · [fr](API-UO-Click-fr) · [it](API-UO-Click-it) · [es](API-UO-Click-es) · [zh-tw](API-UO-Click-zh-tw) · [ja](API-UO-Click-ja) · [ko](API-UO-Click-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
