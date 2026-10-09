# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes the rules for automatic buying and selling of the active profile.

## Exact syntax

```text
UO.ClearShopList() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Clears BackNewbieAutoBuyRules and BackNewbieAutoSellRules, disables general AutoBuy/AutoSell, updates OptionsGump and saves the profile. The list of loot does not change; the absence of a profile gives an empty action.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes the rules for automatic buying and selling of the active profile. At this stage `ClearAutoShopRules` are called. Clears BackNewbieAutoBuyRules and BackNewbieAutoSellRules, disables general AutoBuy/AutoSell, updates OptionsGump and saves the profile. The list of loot does not change; the absence of a profile gives an empty action.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

The `ClearAutoShopRules` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearAutoShopRules`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Removes the rules for automatic buying and selling of the active profile.
#
# Unit - There is no return value.

SUB Main()
    # Removes the rules for automatic buying and selling of the active profile.

    # Removes the rules for automatic buying and selling of the active profile.
    UO.ClearShopList()
END SUB
```

**Parameter and execution notes:**

- Removes the rules for automatic buying and selling of the active profile.

### Clear after setup

```vb
# Clear after setup
#
# Removes the rules for automatic buying and selling of the active profile.
#
# Unit - There is no return value.

SUB Main()
    # Remove the rule for buying bandages along with the rest of the trading rules.

    # Remove the rule for buying bandages along with the rest of the trading rules.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**Parameter and execution notes:**

- Remove the rule for buying bandages along with the rest of the trading rules.

### Re-cleaning

```vb
# Re-cleaning
#
# Removes the rules for automatic buying and selling of the active profile.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
