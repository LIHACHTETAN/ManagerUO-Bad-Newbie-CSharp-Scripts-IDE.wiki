# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

從 ID 目錄中傳回武器能力的名稱。

## 完整語法

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## 參數

- `abilityId` — Integer：ID 索引從 1 開始；bridge 讀取為 AbilityData.Abilities[abilityId-1]。

## 傳回值

String 目錄名。如果 ID 小於 1 或大於目錄長度，則傳回空字串。

## 行為

- 讀取是本地的，不會啟動能力。目錄中的ID並不意味著目前武器中存在該能力。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. GetAbilityName

從 ID 目錄中傳回武器能力的名稱。此階段稱為`GetAbilityName`。讀取是本地的，不會啟動能力。目錄中的ID並不意味著目前武器中存在該能力。

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetAbilityName`.

#### 2. GetAbilityName

`GetAbilityName` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetAbilityName`.

外部指令的結果：String 目錄名。如果 ID 小於 1 或大於目錄長度，則傳回空字串。


## 範例

### 名字

```vb
# 名字
#
# 從 ID 目錄中傳回武器能力的名稱。
#
# String 目錄名。如果 ID 小於 1 或大於目錄長度，則傳回空字串。

SUB Main()
    # ID 1 符合第一個目錄元素。

    # ID 1 符合第一個目錄元素。
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**參數與執行說明:**

- ID 1 符合第一個目錄元素。

### 反向解析度

```vb
# 反向解析度
#
# 從 ID 目錄中傳回武器能力的名稱。
#
# String 目錄名。如果 ID 小於 1 或大於目錄長度，則傳回空字串。

SUB Main()
    # 根據解析器找到的 ID 傳回名稱。

    # 根據解析器找到的 ID 傳回名稱。
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**參數與執行說明:**

- 根據解析器找到的 ID 傳回名稱。

### 無效 ID

```vb
# 無效 ID
#
# 從 ID 目錄中傳回武器能力的名稱。
#
# String 目錄名。如果 ID 小於 1 或大於目錄長度，則傳回空字串。

SUB Main()
    # ID 0 傳回長度為 0 的字串。

    # ID 0 傳回長度為 0 的字串。
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**參數與執行說明:**

- ID 0 傳回長度為 0 的字串。

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
