# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Places the character as wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server.

## Exact syntax

```text
UO.BandageSelf() -> Unit
```

## Parameters

No parameters.

## Returns

`Unit`. The method does not return the treatment status and does not wait for bandaging to complete.

## Behavior

- Runtime sets the target to `Self`, then searches the backpack for the closest matching item of type `0x0E21` with any hue and uses it. If the bandage is not found, the search reports this to the system log; the search result is not returned to the calling script. The possibility and result of treatment depend on the server state of the character.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. BandageSelf

Places the character as wait-target and uses a bandage of type `0x0E21` selected from the backpack. The operation is sent by the client and executed asynchronously by the server. Runtime sets the target to `Self`, then searches the backpack for the closest matching item of type `0x0E21` with any hue and uses it. If the bandage is not found, the search reports this to the system log; the search result is not returned to the calling script. The possibility and result of treatment depend on the server state of the character.

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `BandageSelf`.

External command result: `Unit`. The method does not return the treatment status and does not wait for bandaging to complete.


## Examples

### Use the bandage found in the backpack on yourself once.

```vb
# Use the bandage found in the backpack on yourself once.
#
# Places the character as wait-target and uses a bandage of type `0x0E21` selected from the
# backpack. The operation is sent by the client and executed asynchronously by the server.
#
# `Unit`. The method does not return the treatment status and does not wait for bandaging to
# complete.

SUB Main()
    # Use the bandage found in the backpack on yourself once.

    # Use the bandage found in the backpack on yourself once.
    UO.BandageSelf()
END SUB
```

**Parameter and execution notes:**

- Use the bandage found in the backpack on yourself once.

### First check the connection, then dispatch the action; the call does not wait for the end of treatment.

```vb
# First check the connection, then dispatch the action; the call does not wait for the end of
# treatment.
#
# Places the character as wait-target and uses a bandage of type `0x0E21` selected from the
# backpack. The operation is sent by the client and executed asynchronously by the server.
#
# `Unit`. The method does not return the treatment status and does not wait for bandaging to
# complete.

SUB Main()
    # First check the connection, then dispatch the action; the call does not wait for the end of
    # treatment.

    # First check the connection, then dispatch the action; the call does not wait for the end of treatment.
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**Parameter and execution notes:**

- First check the connection, then dispatch the action; the call does not wait for the end of treatment.

### The procedure only reports the use of the bandage and does not report the success of the treatment.

```vb
# The procedure only reports the use of the bandage and does not report the success of the
# treatment.
#
# Places the character as wait-target and uses a bandage of type `0x0E21` selected from the
# backpack. The operation is sent by the client and executed asynchronously by the server.
#
# `Unit`. The method does not return the treatment status and does not wait for bandaging to
# complete.

SUB ApplyBandage()
    # The procedure only reports the use of the bandage and does not report the success of the treatment.
    UO.BandageSelf()
END SUB

SUB Main()
    # The procedure only reports the use of the bandage and does not report the success of the
    # treatment.

    ApplyBandage()
END SUB
```

**Parameter and execution notes:**

- The procedure only reports the use of the bandage and does not report the success of the treatment.

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
