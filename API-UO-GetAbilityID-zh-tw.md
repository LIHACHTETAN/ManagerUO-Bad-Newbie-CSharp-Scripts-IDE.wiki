# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

解析 ID 用戶端目錄中的武器能力名稱或數字字串。

## 完整語法

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## 參數

- `abilityName` — String：名稱 AbilityData、名稱 enum Ability 或十進位 ID。比較名稱時會刪除空格/標點符號，且不區分大小寫。

## 傳回值

Integer 1..AbilityData.Abilities.Length - 已知能力；0 - 未知名稱、空規範化字串或目錄外的數字 ID。

## 行為

- ResolveClassicUOAbilityId 先解析十進位的 int，然後將規範化的目錄名稱與 enum 進行比較。該命令不會啟動該能力或檢查與當前武器的兼容性。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetAbilityID

解析 ID 用戶端目錄中的武器能力名稱或數字字串。此階段稱為`ResolveAbility`。 ResolveClassicUOAbilityId先解析十進位int，然後將規範化的目錄名稱與enum進行比較。該命令不會啟動該能力或檢查與當前武器的兼容性。

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetAbilityID`.

#### 2. ResolveAbility

`ResolveAbility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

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

外部指令的結果：Integer 1..AbilityData.Abilities.Length - 已知能力；0 - 未知名稱、空規範化字串或目錄外的數字 ID。


## 範例

### 解析名稱

```vb
# 解析名稱
#
# 解析 ID 用戶端目錄中的武器能力名稱或數字字串。
#
# Integer 1..AbilityData.Abilities.Length - 已知能力；0 - 未知名稱、空規範化字串或目錄外的數字 ID。

SUB Main()
    # 數字代表目錄的ID，而不是能力的運用。

    # 數字代表目錄的ID，而不是能力的運用。
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**參數與執行說明:**

- 數字代表目錄的ID，而不是能力的運用。

### 數位串

```vb
# 數位串
#
# 解析 ID 用戶端目錄中的武器能力名稱或數字字串。
#
# Integer 1..AbilityData.Abilities.Length - 已知能力；0 - 未知名稱、空規範化字串或目錄外的數字 ID。

SUB Main()
    # 字串 1 通過解析器的數位路徑。

    # 字串 1 通過解析器的數位路徑。
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**參數與執行說明:**

- 字串 1 通過解析器的數位路徑。

### 未知名字

```vb
# 未知名字
#
# 解析 ID 用戶端目錄中的武器能力名稱或數字字串。
#
# Integer 1..AbilityData.Abilities.Length - 已知能力；0 - 未知名稱、空規範化字串或目錄外的數字 ID。

SUB Main()
    # 缺少名稱將傳回 0。

    # 缺少名稱將傳回 0。
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**參數與執行說明:**

- 缺少名稱將傳回 0。

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
