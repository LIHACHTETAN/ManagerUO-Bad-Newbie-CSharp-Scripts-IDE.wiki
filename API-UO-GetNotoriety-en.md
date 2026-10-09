# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's reputation from the client model.

## Exact syntax

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## Parameters

- `id` — Optional object only in the specified single-parameter forms: serial number/hex string, "self", "lasttarget", or name AddObject. This is not graphic/type. Without argument, one's own character is read. Check UO.Exists before reading another object; an unknown name does not open the scope.
- `ObjID` — Optional object only in the specified single-parameter forms: serial number/hex string, "self", "lasttarget", or name AddObject. This is not graphic/type. Without argument, one's own character is read. Check UO.Exists before reading another object; an unknown name does not open the scope.

## Returns

Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. This is a status code, not hue, karma or fame. Unknown mobile gives 0.

## Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. RegisterCharacterGetterAliases

Reads the character's reputation from the client model. Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls. These are read functions: assigning the result to a variable saves the snapshot. It does not change the character's characteristics. Names are case insensitive; use exactly the form shown with the required number of arguments.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

The `GetNotoriety` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetNotoriety`.

#### 3. GetNotoriety

The `GetNotoriety` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetNotoriety` are called.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

The `ExecuteClientApiCompatibility` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `GetNotoriety` are called.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

The `GetNotoriety` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `Get` are called.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetNotoriety`.

Result of the external command: Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. This is a status code, not hue, karma or fame. Unknown mobile gives 0.


## Examples

### Display your character's current value

```vb
# Display your character's current value
#
# Reads the character's reputation from the client model.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. This is a status code, not hue, karma or fame. Unknown mobile gives 0.

SUB Main()
    # The call without arguments refers to self. The character's reputation is saved in value.
    # STR converts the number for output and does not change the meaning of the result.

    # The call without arguments refers to self. The character's reputation is saved in value.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**Parameter and execution notes:**

- The call without arguments refers to self. The character's reputation is saved in value.
- STR converts the number for output and does not change the meaning of the result.

### Use value in application validation

```vb
# Use value in application validation
#
# Reads the character's reputation from the client model.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. This is a status code, not hue, karma or fame. Unknown mobile gives 0.

SUB Main()
    # The value is read once without any arguments. The character's reputation is used in the
    # calculation or condition shown.
    # Numeric thresholds are examples of script conditions and not new client limits. The field
    # stores the server units and restrictions described above.

    # The value is read once without any arguments. The character's reputation is used in the calculation or condition shown.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**Parameter and execution notes:**

- The value is read once without any arguments. The character's reputation is used in the calculation or condition shown.
- Numeric thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

### Read property of selected object

```vb
# Read property of selected object
#
# Reads the character's reputation from the client model.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. This is a status code, not hue, karma or fame. Unknown mobile gives 0.

SUB Main()
    # The single argument selects the object lasttarget; its serial must be known to the client.
    # Graphic/type is not transmitted here.
    # The data of another object may be unknown even if Exists is positive. For the coordinates of
    # an item in a bag, the position of the container is obtained, not the world point.

    # The single argument selects the object lasttarget; its serial must be known to the client. Graphic/type is not transmitted here.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Parameter and execution notes:**

- The single argument selects the object lasttarget; its serial must be known to the client. Graphic/type is not transmitted here.
- The data of another object may be unknown even if Exists is positive. For the coordinates of an item in a bag, the position of the container is obtained, not the world point.

---

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
