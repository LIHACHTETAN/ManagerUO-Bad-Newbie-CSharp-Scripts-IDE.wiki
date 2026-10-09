# UO.InParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

根據客戶端的 Party 狀態檢查目前群組是否存在。

## 完整語法

```text
UO.InParty() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer 1 — 在 Party 中，已知一個非零領導者 serial。 Integer 0 - 沒有領導者。這不是參與者的數量或您自己的角色在列表中的索引。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。
- 結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。
- 此客戶端檢查 Party.Leader，而不僅僅是非空列表行的數量。如果邀請被接受，狀態將在伺服器更新後發生變更。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

根據客戶端的 Party 狀態檢查目前群組是否存在。

報名表：
```text
UO.InParty() -> Integer
```

讀取本機用戶端模型；無需向伺服器發出請求，無需等待或移動。

測試片段C#：
```csharp
case "inparty": return new InjectionValue(bridge.InParty());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. InParty

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

結果指的是閱讀的那一刻。在 WAIT 或其他操作之後，物件及其標誌可能會變更。

測試片段C#：
```csharp
public int InParty() => Invoke(() => _world.Party.Leader != 0 ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `InParty`.

Integer 1 — 在 Party 中，已知一個非零領導者 serial。 Integer 0 - 沒有領導者。這不是參與者的數量或您自己的角色在列表中的索引。


## 範例

### 基於群組可用性的分支腳本

```vb
# 基於群組可用性的分支腳本
#
# 根據客戶端的 Party 狀態檢查目前群組是否存在。
#
# Integer 1 — 在 Party 中，已知一個非零領導者 serial。 Integer 0 - 沒有領導者。這不是一個數字
# 參與者，而不是清單中您自己的角色的索引。

SUB Main()
    # 沒有爭論。檢查目前角色的群組。
    # 團隊不創建群組，也不接受邀請。

    IF UO.InParty() THEN
        UO.Print('Party is active')
    ELSE
        UO.Print('No active party')
    END IF
END SUB
```

**參數與執行說明:**

- 沒有爭論。檢查目前角色的群組。
- 團隊不創建群組，也不接受邀請。

### 保存狀態一次

```vb
# 保存狀態一次
#
# 根據客戶端的 Party 狀態檢查目前群組是否存在。
#
# Integer 1 — 在 Party 中，已知一個非零領導者 serial。 Integer 0 - 沒有領導者。這不是一個數字
# 參與者，而不是清單中您自己的角色的索引。

SUB Main()
    # inParty — 數字 Boolean，而不是參與者的數量。
    # 重複使用變數不會重新讀取更改的群組。

    VAR inParty = UO.InParty()
    UO.Print('Party 1/0: ' + STR(inParty))
END SUB
```

**參數與執行說明:**

- inParty — 數字 Boolean，而不是參與者的數量。
- 重複使用變數不會重新讀取更改的群組。

### 等待更新不超過幾次檢查

```vb
# 等待更新不超過幾次檢查
#
# 根據客戶端的 Party 狀態檢查目前群組是否存在。
#
# Integer 1 — 在 Party 中，已知一個非零領導者 serial。 Integer 0 - 沒有領導者。這不是一個數字
# 參與者，而不是清單中您自己的角色的索引。

SUB Main()
    # 不再 10 暫停 200 毫秒;此週期限制為大約兩秒加上命令執行。
    # 等待並不發送邀請或保證加入該群組。

    VAR attempts = 0
    WHILE UO.InParty() = 0 AND attempts < 10
        WAIT(200)
        attempts = attempts + 1
    WEND
    IF UO.InParty() THEN
        UO.Print('Party state received')
    ELSE
        UO.Print('Party still absent')
    END IF
END SUB
```

**參數與執行說明:**

- 不再 10 暫停 200 毫秒;此週期限制為大約兩秒加上命令執行。
- 等待並不發送邀請或保證加入該群組。

---

[ru](API-UO-InParty) · [en](API-UO-InParty-en) · [uk](API-UO-InParty-uk) · [de](API-UO-InParty-de) · [fr](API-UO-InParty-fr) · [it](API-UO-InParty-it) · [es](API-UO-InParty-es) · [zh-tw](API-UO-InParty-zh-tw) · [ja](API-UO-InParty-ja) · [ko](API-UO-InParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
