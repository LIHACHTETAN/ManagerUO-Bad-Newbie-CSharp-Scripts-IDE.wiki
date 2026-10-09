# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過 UseAbility 切換目前武器的選定能力：再次呼叫已選定的能力將刪除選擇。

## 完整語法

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## 參數

- `abilityName` — 由ResolveClassicUOAbilityId解析的能力名稱或數字字串；未知值給出 0。
- `abilityId` — Integer從1到目錄長度AbilityData.Abilities；該能力必須與目前角色的 primary 或 secondary 相符。

## 傳回值

Integer 1—客戶端呼叫目前primary/secondary能力；0 - 無角色、未知 ID 或能力與目前武器不符。

## 行為

- 1 描述了客戶端請求的接受，而不是伺服器的成功命中或資源耗盡。 ID不是目前的primary/secondary能力，即使它在目錄中也會回傳0。
- GameActions.UsePrimaryAbility/UseSecondaryAbility 檢查 0x80 位元。當該位元關閉時，取消選擇其他選項並發送所選能力；當已經開啟時，發送 ID 0 將其關閉。然後該位被切換。返回 1 確認對此客戶端分支的調用，包括關閉。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. UseAbility

啟動目前武器的選定能力；兩種形式都使用與 UO.UseAbility 相同的 UseAbility。此階段呼叫`ResolveAbility`、`UseAbility`。 1 描述了客戶端請求的接受，而不是伺服器的成功命中或資源消耗。 ID，不是目前的primary/secondary能力，即使在目錄中，也會回到0。

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UseAbility`.

#### 2. UseAbility

`UseAbility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。此階段稱為`UseAbility`。

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UseAbility`.

#### 3. ResolveAbility

`ResolveAbility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ResolveAbility`.

#### 4. UseAbility

`UseAbility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseAbility`.

#### 5. ResolveClassicUOAbilityId

`ResolveClassicUOAbilityId` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ResolveClassicUOAbilityId`.

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility 檢查 0x80 位元。當該位元關閉時，取消選擇其他選項並發送所選能力；當已經開啟時，發送 ID 0 將其關閉。然後該位被切換。返回 1 確認對此客戶端分支的調用，包括關閉。

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

專案來源: `src/ClassicUO.Client/Game/GameActions.cs`; 功能 `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility 檢查 0x80 位元。當該位元關閉時，取消選擇其他選項並發送所選能力；當已經開啟時，發送 ID 0 將其關閉。然後該位被切換。返回 1 確認對此客戶端分支的調用，包括關閉。

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

專案來源: `src/ClassicUO.Client/Game/GameActions.cs`; 功能 `UseSecondaryAbility`.

外部指令結果：Integer 1－客戶端呼叫目前primary/secondary 能力；0 - 無角色、未知 ID 或能力與目前武器不符。


## 範例

### 解析能力名稱

```vb
# 解析能力名稱
#
# 透過 UseAbility 切換目前武器的選定能力：再次呼叫已選定的能力將刪除選擇。
#
# Integer 1—客戶端呼叫目前primary/secondary能力；0 - 無角色、未知 ID 或能力與目前武器不符。

SUB Main()
    # 目錄中的可用性與武器相符是分開的。

    # 目錄中的可用性與武器相符是分開的。
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**參數與執行說明:**

- 目錄中的可用性與武器相符是分開的。

### 按名字呼喚

```vb
# 按名字呼喚
#
# 透過 UseAbility 切換目前武器的選定能力：再次呼叫已選定的能力將刪除選擇。
#
# Integer 1—客戶端呼叫目前primary/secondary能力；0 - 無角色、未知 ID 或能力與目前武器不符。

SUB Main()
    # 此名稱解析為 ID 並根據目前武器進行檢查。

    # 此名稱解析為 ID 並根據目前武器進行檢查。
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**參數與執行說明:**

- 此名稱解析為 ID 並根據目前武器進行檢查。

### 無效 ID

```vb
# 無效 ID
#
# 透過 UseAbility 切換目前武器的選定能力：再次呼叫已選定的能力將刪除選擇。
#
# Integer 1—客戶端呼叫目前primary/secondary能力；0 - 無角色、未知 ID 或能力與目前武器不符。

SUB Main()
    # 零在目錄之外，返回 0 而不啟動。

    # 零在目錄之外，返回 0 而不啟動。
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**參數與執行說明:**

- 零在目錄之外，返回 0 而不啟動。

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
