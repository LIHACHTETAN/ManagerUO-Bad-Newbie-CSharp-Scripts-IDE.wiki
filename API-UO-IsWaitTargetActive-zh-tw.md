# UO.IsWaitTargetActive

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查準備好的回應是否保留在 target 佇列中。

## 完整語法

```text
UO.IsWaitTargetActive() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer 1 - 存在未取消的物件延遲目標、方塊或取消下一個瞄準；0 - 佇列為空。它沒有打開的遊標；遊標使用 TargetPresent/Targeting。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 讀取整個客戶端佇列。如果同時運行多個過程，則會考慮每個過程的回應。
- 零僅表示沒有待處理的回應。它並不確認在伺服器上成功使用技能或咒語。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

檢查準備好的回應是否保留在 target 佇列中。

報名表：
```text
UO.IsWaitTargetActive() -> Any
```

讀取整個客戶端佇列。如果同時運行多個過程，則會考慮每個過程的回應。

測試片段C#：
```csharp
case "iswaittargetactive": return new InjectionValue(Waiting());
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. Waiting

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

零僅表示沒有待處理的回應。它並不確認在伺服器上成功使用技能或咒語。

測試片段C#：
```csharp
public int Waiting() => bridge.GetWaitTargetQueue().Length > 0 ? 1 : 0;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Waiting`.

#### 3. GetWaitTargetQueue

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

零僅表示沒有待處理的回應。它並不確認在伺服器上成功使用技能或咒語。

測試片段C#：
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetWaitTargetQueue`.

Integer 1 - 存在未取消的物件延遲目標、方塊或取消下一個瞄準；0 - 佇列為空。它沒有打開的遊標；遊標使用 TargetPresent/Targeting。


## 範例

### 檢查準備

```vb
# 檢查準備
#
# 檢查準備好的回應是否保留在 target 佇列中。
#
# Integer 1 - 存在未取消的物件延遲目標、方塊或取消下一個瞄準；0
# — 隊列是空的。它沒有打開的遊標；供遊標使用
# TargetPresent/Targeting.

SUB Main()
    # 在 WaitTargetSelf 之後和伺服器 target 之前，預計為 1。
    # CancelWaitTarget 移除佇列；下次檢查將給予 0。

    UO.WaitTargetSelf()
    UO.Print(STR(UO.IsWaitTargetActive()))
    UO.CancelWaitTarget()
END SUB
```

**參數與執行說明:**

- 在 WaitTargetSelf 之後和伺服器 target 之前，預計為 1。
- CancelWaitTarget 移除佇列；下次檢查將給予 0。

### 必須等待響應被花費

```vb
# 必須等待響應被花費
#
# 檢查準備好的回應是否保留在 target 佇列中。
#
# Integer 1 - 存在未取消的物件延遲目標、方塊或取消下一個瞄準；0
# — 隊列是空的。它沒有打開的遊標；供遊標使用
# TargetPresent/Targeting.

SUB Main()
    # 該檢查沒有參數。 WAIT=50 ms，最大20期望。
    # 如果答案仍然存在，則取消。新增對伺服器操作結果的檢查
    # 分別。

    VAR attempts = 0
    WHILE UO.IsWaitTargetActive() AND attempts < 20
        WAIT(50)
        attempts = attempts + 1
    WEND
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**參數與執行說明:**

- 該檢查沒有參數。 WAIT=50 ms，最大20期望。
- 如果答案仍然存在，則取消。單獨新增對伺服器操作結果的檢查。

### 顯示突發和視線之間的差異

```vb
# 顯示突發和視線之間的差異
#
# 檢查準備好的回應是否保留在 target 佇列中。
#
# Integer 1 - 存在未取消的物件延遲目標、方塊或取消下一個瞄準；0
# — 隊列是空的。它沒有打開的遊標；供遊標使用
# TargetPresent/Targeting.

SUB Main()
    # 第一行顯示延遲響應，第二行顯示視線狀態。
    # 沒有遊標的佇列和沒有佇列的遊標都是可以的；這些值不可互換。

    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
    UO.Print('Cursor: ' + STR(UO.TargetPresent()))
END SUB
```

**參數與執行說明:**

- 第一行顯示延遲響應，第二行顯示視線狀態。
- 沒有遊標的佇列和沒有佇列的遊標都是可以的；這些值不可互換。

---

[ru](API-UO-IsWaitTargetActive) · [en](API-UO-IsWaitTargetActive-en) · [uk](API-UO-IsWaitTargetActive-uk) · [de](API-UO-IsWaitTargetActive-de) · [fr](API-UO-IsWaitTargetActive-fr) · [it](API-UO-IsWaitTargetActive-it) · [es](API-UO-IsWaitTargetActive-es) · [zh-tw](API-UO-IsWaitTargetActive-zh-tw) · [ja](API-UO-IsWaitTargetActive-ja) · [ko](API-UO-IsWaitTargetActive-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
