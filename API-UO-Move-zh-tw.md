# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取是否有尚未完成的自動路線或角色步驟。

## 完整語法

```text
UO.Move() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer 1 - Pathfinder 處於活動狀態或步驟保留在角色動畫佇列中；0 - 兩者皆缺失或角色未載入。這不是步數、達到先前目標的結果，也不是按住滑鼠的標誌。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 此命令僅讀取狀態。如果結果非零，則更新相容定時器 TicksAnim。滑鼠/按鍵請求的步數在保留在佇列中時也會被計數。
- 若要停止自動路由，請使用 MoverStop。 MoveOff 控制其他鍵盤步驟。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Move

讀取是否有尚未完成的自動路線或角色步驟。

報名表：
```text
UO.Move() -> Integer
```

此命令僅讀取狀態。如果結果非零，則更新相容定時器 TicksAnim。滑鼠/按鍵請求的步數在保留在佇列中時也會被計數。

測試片段C#：
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Move`.

#### 2. Move

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

若要停止自動路由，請使用 MoverStop。 MoveOff 控制其他鍵盤步驟。

測試片段C#：
```csharp
public int Move() => IsMoving();
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Move`.

Integer 1 - Pathfinder 處於活動狀態或步驟保留在角色動畫佇列中；0 - 兩者皆缺失或角色未載入。這不是步數、達到先前目標的結果，也不是按住滑鼠的標誌。


## 範例

### 顯示狀態

```vb
# 顯示狀態
#
# 讀取是否有尚未完成的自動路線或角色步驟。
#
# Integer 1 - Pathfinder 處於活動狀態或步驟保留在角色動畫佇列中；0 - 兩者
# 缺失或角色未載入。這不是步驟的數量，也不是實現前面的結果
# 目標而不是滑鼠按住的跡象。

SUB Main()
    # 沒有爭論。
    # 0並不能證明目標已經實現：該航線本來可以取消。

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- 0並不能證明目標已經實現：該航線本來可以取消。

### 有限等待停車

```vb
# 有限等待停車
#
# 讀取是否有尚未完成的自動路線或角色步驟。
#
# Integer 1 - Pathfinder 處於活動狀態或步驟保留在角色動畫佇列中；0 - 兩者
# 缺失或角色未載入。這不是步驟的數量，也不是實現前面的結果
# 目標而不是滑鼠按住的跡象。

SUB Main()
    # 100 等待 50 毫秒 設定 5 秒的近似限制。
    # 執行此檢查本身不會啟動或停止運動。

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**參數與執行說明:**

- 100 等待 50 毫秒 設定 5 秒的近似限制。
- 執行此檢查本身不會啟動或停止運動。

### 停止活動路線

```vb
# 停止活動路線
#
# 讀取是否有尚未完成的自動路線或角色步驟。
#
# Integer 1 - Pathfinder 處於活動狀態或步驟保留在角色動畫佇列中；0 - 兩者
# 缺失或角色未載入。這不是步驟的數量，也不是實現前面的結果
# 目標而不是滑鼠按住的跡象。

SUB Main()
    # Move() 檢查活動，MoverStop() 刪除路由。
    # 已經發送的資料包仍然可以被伺服器確認。

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**參數與執行說明:**

- Move() 檢查活動，MoverStop() 刪除路由。
- 已經發送的資料包仍然可以被伺服器確認。

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
