# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the legacy skill value or its mode/increase.

## Exact syntax

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Parameters

- `variant` — Optional Integer: 0 - effective value (default), 1 - base value, 2 - increase in base value from the first reading of this skill in runtime, 3 - blocking mode.
- `skillName` — Skill name from the runtime skillNameToSkillId dictionary, for example "Mining". Lookup ignores case but does not trim whitespace or replace underscores. Numeric text is not an index in this legacy function; unknown names produce a message and 0.
- `skill` — Skill name from the runtime skillNameToSkillId dictionary, for example "Mining". Lookup ignores case but does not trim whitespace or replace underscores. Numeric text is not an index in this legacy function; unknown names produce a message and 0.

## Returns

Integer: variants 0/1/2 use tenths of a skill point (951 = 95.1); variant 3 returns lock mode 0/1/2, or -1 when the player/skill is missing. Unknown names or variants return 0. Variant 2 may be negative if the base falls below its retained runtime baseline, including when a missing player yields base 0. This is not Boolean.

## Behavior

- Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point of future growth variant=2.
- An invalid variant displays a message and gives 0, but baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with Decimal glasses and have a different scale.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SkillVal

Reads the legacy skill value or its mode/increase.

Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point of future growth variant=2.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SkillVal`.

#### 2. ConvertSkillName

Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point of future growth variant=2.

An invalid variant displays a message and gives 0, but baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with Decimal glasses and have a different scale.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ConvertSkillName`.

#### 3. SkillVal

An invalid variant displays a message and gives 0, but baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with Decimal glasses and have a different scale.

Integer: variants 0/1/2 use tenths of a skill point (951 = 95.1); variant 3 returns lock mode 0/1/2, or -1 when the player/skill is missing. Unknown names or variants return 0. Variant 2 may be negative if the base falls below its retained runtime baseline, including when a missing player yields base 0. This is not Boolean.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SkillVal`.

#### 4. SkillBaseVal

An invalid variant displays a message and gives 0, but baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with Decimal glasses and have a different scale.

Integer: variants 0/1/2 use tenths of a skill point (951 = 95.1); variant 3 returns lock mode 0/1/2, or -1 when the player/skill is missing. Unknown names or variants return 0. Variant 2 may be negative if the base falls below its retained runtime baseline, including when a missing player yields base 0. This is not Boolean.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SkillBaseVal`.

#### 5. SkillLockVal

Skill name from the runtime skillNameToSkillId dictionary, for example "Mining". Lookup ignores case but does not trim whitespace or replace underscores. Numeric text is not an index in this legacy function; unknown names produce a message and 0.

Integer: variants 0/1/2 use tenths of a skill point (951 = 95.1); variant 3 returns lock mode 0/1/2, or -1 when the player/skill is missing. Unknown names or variants return 0. Variant 2 may be negative if the base falls below its retained runtime baseline, including when a missing player yields base 0. This is not Boolean.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SkillLockVal`.

Integer: variants 0/1/2 use tenths of a skill point (951 = 95.1); variant 3 returns lock mode 0/1/2, or -1 when the player/skill is missing. Unknown names or variants return 0. Variant 2 may be negative if the base falls below its retained runtime baseline, including when a missing player yields base 0. This is not Boolean.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the legacy skill value or its mode/increase.
#
# Integer: options 0/1/2 - whole tenths of a skill point (951 means 95.1); option 3 - 0/1/2
# (growth/decrease/blocking). The unknown skill/option gives 0, so it's not Boolean.

Sub Main()
    # Reads the legacy skill value or its mode/increase.

    # Reads the legacy skill value or its mode/increase.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Parameter and execution notes:**

- Reads the legacy skill value or its mode/increase.

### Explicit option

```vb
# Explicit option
#
# Reads the legacy skill value or its mode/increase.
#
# Integer: options 0/1/2 - whole tenths of a skill point (951 means 95.1); option 3 - 0/1/2
# (growth/decrease/blocking). The unknown skill/option gives 0, so it's not Boolean.

Sub Main()
    # Before choosing variant, take SkillBaseVal and, if the skill is being read for the first time, save
    # baseline. Therefore, even reading variant=0/1/3 sets the starting point of future growth
    # variant=2.

    # Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point of future growth variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Parameter and execution notes:**

- Before choosing variant, SkillBaseVal is taken and, if the skill is being read for the first time, baseline is saved. Therefore, even reading variant=0/1/3 sets the starting point of future growth variant=2.

### Complete helper function

```vb
# Complete helper function
#
# Reads the legacy skill value or its mode/increase.
#
# Integer: options 0/1/2 - whole tenths of a skill point (951 means 95.1); option 3 - 0/1/2
# (growth/decrease/blocking). The unknown skill/option gives 0, so it's not Boolean.

Sub Main()
    # An invalid variant displays a message and gives 0, but baseline may have already been created. Values
    # GetSkillValue/GetSkillCurrentValue are measured with Decimal glasses and have a different scale.

    # An invalid variant displays a message and gives 0, but baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with Decimal glasses and have a different scale.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Parameter and execution notes:**

- An invalid variant displays a message and gives 0, but baseline may have already been created. The GetSkillValue/GetSkillCurrentValue values ​​are measured with Decimal glasses and have a different scale.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
