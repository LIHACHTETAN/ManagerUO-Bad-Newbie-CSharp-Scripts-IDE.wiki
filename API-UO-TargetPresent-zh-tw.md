# UO.TargetPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查客戶端是否有活動的目標選擇遊標。

## 完整語法

```text
UO.TargetPresent() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 1 — TargetManager.IsTargeting 已安裝； 0 - 沒有活動遊標。本地 callback 視線也被考慮在內。這不是 serial 或佇列狀態 WaitTarget。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取狀態一次；不等待遊標出現。
- 若要在遊戲操作後等待伺服器十字準線，請使用 WaitForTarget。對於本地結果 ClientRequest* - WaitForClientTargetResponse。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查客戶端是否有活動的目標選擇遊標。

報名表：
```text
UO.TargetPresent() -> Any
```

讀取狀態一次；不等待遊標出現。

測試片段C#：
```csharp
case "targetpresent": return new InjectionValue(IsTargeting());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. IsTargeting

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

若要在遊戲操作後等待伺服器十字準線，請使用 WaitForTarget。對於本地結果 ClientRequest* - WaitForClientTargetResponse。

測試片段C#：
```csharp
public int IsTargeting() => bridge.IsTargeting();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `IsTargeting`.

#### 3. IsTargeting

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

若要在遊戲操作後等待伺服器十字準線，請使用 WaitForTarget。對於本地結果 ClientRequest* - WaitForClientTargetResponse。

測試片段C#：
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `IsTargeting`.

Integer 1 — TargetManager.IsTargeting 已安裝； 0 - 沒有活動遊標。本地 callback 視線也被考慮在內。這不是 serial 或佇列狀態 WaitTarget。


## 範例

### 顯示狀態

```vb
# 顯示狀態
#
# 檢查客戶端是否有活動的目標選擇遊標。
#
# Integer 1 — TargetManager.IsTargeting 已安裝； 0 - 沒有活動遊標。也考慮到了
# 當地callback視線。這不是 serial 或佇列狀態 WaitTarget。

SUB Main()
    # 沒有爭論。
    # 輸出 1 或 0。

    UO.Print(STR(UO.TargetPresent()))
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- 輸出 1 或 0。

### 取消開啟的遊標

```vb
# 取消開啟的遊標
#
# 檢查客戶端是否有活動的目標選擇遊標。
#
# Integer 1 — TargetManager.IsTargeting 已安裝； 0 - 沒有活動遊標。也考慮到了
# 當地callback視線。這不是 serial 或佇列狀態 WaitTarget。

SUB Main()
    # 透過活動遊標檢查條件。
    # 該客戶端中的 CancelTarget 也會清除準備好的回應。

    IF UO.TargetPresent() THEN
        UO.CancelTarget()
    END IF
END SUB
```

**參數與執行說明:**

- 透過活動遊標檢查條件。
- 該客戶端中的 CancelTarget 也會清除準備好的回應。

### 請求遊戲操作後

```vb
# 請求遊戲操作後
#
# 檢查客戶端是否有活動的目標選擇遊標。
#
# Integer 1 — TargetManager.IsTargeting 已安裝； 0 - 沒有活動遊標。也考慮到了
# 當地callback視線。這不是 serial 或佇列狀態 WaitTarget。

SUB Main()
    # UseSkill請求技能，WaitForTarget等待3000毫秒。
    # TargetToObject僅回應主伺服器target；當逾時時分支不會
    # 正在運行。

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        IF UO.TargetPresent() THEN
            UO.TargetToObject('self')
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- UseSkill請求技能，WaitForTarget等待3000毫秒。
- TargetToObject僅回應主伺服器target；如果逾時，則不執行該分支。

---

[ru](API-UO-TargetPresent) · [en](API-UO-TargetPresent-en) · [uk](API-UO-TargetPresent-uk) · [de](API-UO-TargetPresent-de) · [fr](API-UO-TargetPresent-fr) · [it](API-UO-TargetPresent-it) · [es](API-UO-TargetPresent-es) · [zh-tw](API-UO-TargetPresent-zh-tw) · [ja](API-UO-TargetPresent-ja) · [ko](API-UO-TargetPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
