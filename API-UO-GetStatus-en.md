# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends a server status request to the specified mobile.

## Exact syntax

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Parameters

- `id` — Serial object or supported name self/backpack/lasttarget/saved object; numeric strings and 0x strings are allowed by runtime.

## Returns

Unit - There is no return value.

## Behavior

- String-form resolves the name through GetObject; The Integer form transfers serial directly. Bridge calls GameActions.RequestMobileStatus(world,serial,true). The command does not return data and does not wait for a response. Read GetHP/GetMaxHP and other getters separately after the world update.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. GetStatus

Sends a server status request to the specified mobile. String-form resolves the name through GetObject; The Integer form transfers serial directly. Bridge calls GameActions.RequestMobileStatus(world,serial,true). The command does not return data and does not wait for a response. Read GetHP/GetMaxHP and other getters separately after the world update.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetStatus`.

#### 2. GetStatus

The `GetStatus` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetStatus` are called.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetStatus`.

#### 3. GetStatus

The `GetStatus` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetStatus`.

Result of the external command: Unit - no return value.


## Examples

### Request your status

```vb
# Request your status
#
# Sends a server status request to the specified mobile.
#
# Unit - There is no return value.

SUB Main()
    # A status request is sent without waiting for a response.

    # A status request is sent without waiting for a response.
    UO.GetStatus('self')
END SUB
```

**Parameter and execution notes:**

- A status request is sent without waiting for a response.

### Request for serial

```vb
# Request for serial
#
# Sends a server status request to the specified mobile.
#
# Unit - There is no return value.

SUB Main()
    # The Integer form sends the same request.

    # The Integer form sends the same request.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Parameter and execution notes:**

- The Integer form sends the same request.

### Reading after a break

```vb
# Reading after a break
#
# Sends a server status request to the specified mobile.
#
# Unit - There is no return value.

SUB Main()
    # A pause does not guarantee a new answer; getters returns the current local model.

    # A pause does not guarantee a new answer; getters returns the current local model.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Parameter and execution notes:**

- A pause does not guarantee a new answer; getters returns the current local model.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
