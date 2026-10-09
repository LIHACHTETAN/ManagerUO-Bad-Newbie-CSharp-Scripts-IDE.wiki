# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取你的角色所啟動的戰鬥能力的名稱。

## 完整語法

```text
UO.GetActiveAbility() -> Any
```

## 參數

沒有參數。

## 傳回值

String是啟動能力的英文名稱，例如Armor Ignore。如果沒有啟動任何能力或缺少角色，則為字串 "0"。這不是Integer 0，也不是ID的能力，也不是成功擊中的確認。

## 行為

- 讀取目前字元的 PrimaryAbility/SecondaryAbility 標誌。如果兩者都處於活動狀態，則選擇主要能力。在搜尋名稱之前，活動標誌會從號碼中刪除。
- 資料在本地讀取；getter本身不發動該能力，也不消耗法力。攻擊後，伺服器可以解除啟動。
- 主目錄：

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteClientApiCompatibility

讀取你的角色所啟動的戰鬥能力的名稱。此階段稱為`GetActiveAbility`。讀取目前字元的 PrimaryAbility/SecondaryAbility 標誌。如果兩者都處於活動狀態，則選擇主要能力。在搜尋名稱之前，活動標誌會從號碼中刪除。資料在本地讀取；getter本身不發動能力，也不消耗法力。攻擊後，伺服器可以解除啟動。主目錄：

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

`GetActiveAbility` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetActiveAbility`.

外部指令概要：String是啟動能力的英文名稱，例如Armor Ignore。如果沒有啟動任何能力或缺少角色，則為字串 "0"。這不是Integer 0，也不是ID的能力，也不是成功擊中的確認。


## 範例

### 展現主動能力

```vb
# 展現主動能力
#
# 讀取你的角色所啟動的戰鬥能力的名稱。
#
# String是啟動能力的英文名稱，例如Armor Ignore。如果沒有啟動任何能力或缺少角色，則為字串 "0"。這不是Integer 0，也不是ID的能力，也不是成功擊中的確認。

SUB Main()
    # 沒有爭論；讀取當前客戶端的字元。
    # 如果沒有激活，則列印字串 0。

    # 沒有爭論；讀取當前客戶端的字元。
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**參數與執行說明:**

- 沒有爭論；讀取當前客戶端的字元。
- 如果沒有激活，則列印字串 0。

### 僅當沒有啟動的主要能力時才啟動主要能力

```vb
# 僅當沒有啟動的主要能力時才啟動主要能力
#
# 讀取你的角色所啟動的戰鬥能力的名稱。
#
# String是啟動能力的英文名稱，例如Armor Ignore。如果沒有啟動任何能力或缺少角色，則為字串 "0"。這不是Integer 0，也不是ID的能力，也不是成功擊中的確認。

SUB Main()
    # 與字串 0 進行比較。 UsePrimaryAbility 單獨呼叫。
    # 這是啟動請求，而不是成功攻擊的證明。可用性取決於武器和伺服器規則。

    # 與字串 0 進行比較。 UsePrimaryAbility 單獨呼叫。
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**參數與執行說明:**

- 與字串 0 進行比較。 UsePrimaryAbility 單獨呼叫。
- 這是啟動請求，而不是成功攻擊的證明。可用性取決於武器和伺服器規則。

### 將名稱轉換為 ID 能力

```vb
# 將名稱轉換為 ID 能力
#
# 讀取你的角色所啟動的戰鬥能力的名稱。
#
# String是啟動能力的英文名稱，例如Armor Ignore。如果沒有啟動任何能力或缺少角色，則為字串 "0"。這不是Integer 0，也不是ID的能力，也不是成功擊中的確認。

SUB Main()
    # GetAbilityID 接收 getter 傳回的名稱。
    # ID 能力不是 serial 武器或角色。首先，排除缺乏主動能力的情況。

    # GetAbilityID 接收 getter 傳回的名稱。
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**參數與執行說明:**

- GetAbilityID 接收 getter 傳回的名稱。
- ID 能力不是 serial 武器或角色。首先，排除缺乏主動能力的情況。

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
