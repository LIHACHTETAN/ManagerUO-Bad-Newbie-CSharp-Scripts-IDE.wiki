# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests re-equipment of the last saved right and left hand items.

## Exact syntax

```text
UO.EquipLastWeapon() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Bridge stores _lastRightHand and _lastLeftHand. A non-zero right serial is transmitted to Equip(OneHanded), a non-zero left one is transmitted to Equip(TwoHanded). Empty entries are skipped. These are two possible requests, not an atomic confirmed recovery by the server.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Requests re-equipment of the last saved right and left hand items. At this stage `EquipLastWeapon` are called. Bridge stores _lastRightHand and _lastLeftHand. A non-zero right serial is transmitted to Equip(OneHanded), a non-zero left one is transmitted to Equip(TwoHanded). Empty entries are skipped. These are two possible requests, not an atomic confirmed recovery by the server.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

The `EquipLastWeapon` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `EquipLastWeapon`.

Result of the external command: Unit - no return value.


## Examples

### Restore weapon

```vb
# Restore weapon
#
# Requests re-equipment of the last saved right and left hand items.
#
# Unit - There is no return value.

SUB Main()
    # Only saved bridge serial hands are used.

    # Only saved bridge serial hands are used.
    UO.EquipLastWeapon()
END SUB
```

**Parameter and execution notes:**

- Only saved bridge serial hands are used.

### If there is a connection

```vb
# If there is a connection
#
# Requests re-equipment of the last saved right and left hand items.
#
# Unit - There is no return value.

SUB Main()
    # Connection testing is performed before requests are sent.

    # Connection testing is performed before requests are sent.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Parameter and execution notes:**

- Connection testing is performed before requests are sent.

### Recovery procedure

```vb
# Recovery procedure
#
# Requests re-equipment of the last saved right and left hand items.
#
# Unit - There is no return value.

SUB RestoreWeapons()
    # Does not return equip confirmation.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # A fully declared helper causes one set of hands to be restored.

    RestoreWeapons()
END SUB
```

**Parameter and execution notes:**

- A fully declared helper causes one set of hands to be restored.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
