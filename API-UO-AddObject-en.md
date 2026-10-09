# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Saves a named serial object for later use by scripts. The two-argument form specifies the object immediately; one-argument triggers the selection of an object by the cursor.

## Exact syntax

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Parameters

- `name` — non-empty name by which the object will be available in runtime.
- `objectRawId` — serial or an already saved object name. The one-argument overload does not accept this parameter, but instead requests the selection of an object.

## Returns

`Unit`. Check the saved binding by reading the object by name; the call does not return serial.

## Behavior

- Given two arguments, runtime resolves `objectRawId` and stores serial under `name`. With one argument, the client requests an object selection: the item or mobile is selected, but not the map cell. Before selecting, the previous binding with the same name is deleted; canceling/losing the cursor does not restore it.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. AddObject

Saves a named serial object for later use by scripts. The two-argument form specifies the object immediately; one-argument triggers the selection of an object by the cursor. Given two arguments, runtime resolves `objectRawId` and stores serial under `name`. With one argument, the client requests an object selection: the item or mobile is selected, but not the map cell. Before selecting, the previous binding with the same name is deleted; canceling/losing the cursor does not restore it.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `AddObject`.

#### 2. AddObject

The `AddObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Set` are called.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `AddObject`.

#### 3. AddObject

The `AddObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `AddObject` are called.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `AddObject`.

#### 4. AddObject

The `AddObject` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `Objects` is read or changed.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AddObject`.

External command result: `Unit`. Check the saved binding by reading the object by name; the call does not return serial.


## Examples

### Save serial of a known item under a convenient name.

```vb
# Save serial of a known item under a convenient name.
#
# Saves a named serial object for later use by scripts. The two-argument form specifies the
# object immediately; one-argument triggers the selection of an object by the cursor.
#
# `Unit`. Check the saved binding by reading the object by name; the call does not return
# serial.

SUB Main()
    # Save serial of a known item under a convenient name.

    # Save serial of a known item under a convenient name.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Parameter and execution notes:**

- Save serial of a known item under a convenient name.

### Request the selection of an item or mobile with the cursor and name it target.

```vb
# Request the selection of an item or mobile with the cursor and name it target.
#
# Saves a named serial object for later use by scripts. The two-argument form specifies the
# object immediately; one-argument triggers the selection of an object by the cursor.
#
# `Unit`. Check the saved binding by reading the object by name; the call does not return
# serial.

SUB Main()
    # Request the selection of an item or mobile with the cursor and name it target.

    # Request the selection of an item or mobile with the cursor and name it target.
    UO.AddObject('target')
END SUB
```

**Parameter and execution notes:**

- Request the selection of an item or mobile with the cursor and name it target.

### Saving the name again replaces the binding with a new serial.

```vb
# Saving the name again replaces the binding with a new serial.
#
# Saves a named serial object for later use by scripts. The two-argument form specifies the
# object immediately; one-argument triggers the selection of an object by the cursor.
#
# `Unit`. Check the saved binding by reading the object by name; the call does not return
# serial.

SUB Main()
    # Saving the name again replaces the binding with a new serial.

    # Saving the name again replaces the binding with a new serial.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Parameter and execution notes:**

- Saving the name again replaces the binding with a new serial.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
