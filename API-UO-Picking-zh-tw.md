# UO.Picking

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查客戶端的遊標是否被拾取的項目佔據。

## 完整語法

```text
UO.Picking() -> Integer
```

## 參數

沒有參數。

## 傳回值

Integer 1 — ItemHold.Enabled 已安裝； 0 - 未安裝。這是客戶端狀態，而不是 ID 或伺服器傳送確認。考慮由滑鼠或其他腳本拾取的物件。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 閱讀不會拿起或放下物品。
- 對於您自己的轉賬，也請檢查結果Drag/DragItem；別人的遊標忙碌並不代表所需的項目已成功取得。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Picking

檢查客戶端的遊標是否被拾取的項目佔據。

報名表：
```text
UO.Picking() -> Integer
```

閱讀不會拿起或放下物品。

測試片段C#：
```csharp
public int Picking() => bridge.Picking();
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Picking`.

#### 2. Picking

輸入值和呼叫取自前一階段。具體方法僅讀取/修改如下所示的資料。

對於您自己的轉賬，也請檢查結果Drag/DragItem；別人的遊標忙碌並不代表所需的項目已成功取得。

測試片段C#：
```csharp
public int Picking() => Invoke(() => Client.UO.World.ItemHold.Enabled ? 1 : 0);
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Picking`.

Integer 1 — ItemHold.Enabled 已安裝； 0 - 未安裝。這是客戶端狀態，而不是 ID 或伺服器傳送確認。考慮由滑鼠或其他腳本拾取的物件。


## 範例

### 顯示狀態

```vb
# 顯示狀態
#
# 檢查客戶端的遊標是否被拾取的項目佔據。
#
# Integer 1 — ItemHold.Enabled 已安裝； 0 - 未安裝。這是客戶端的狀態，不是 ID 也不是
# 伺服器交付確認。考慮由滑鼠或其他腳本拾取的物件。

SUB Main()
    # 沒有爭論。
    # 輸出 1 或 0。

    UO.Print(STR(UO.Picking()))
END SUB
```

**參數與執行說明:**

- 沒有爭論。
- 輸出 1 或 0。

### 抓握前檢查被佔用的手

```vb
# 抓握前檢查被佔用的手
#
# 檢查客戶端的遊標是否被拾取的項目佔據。
#
# Integer 1 — ItemHold.Enabled 已安裝； 0 - 未安裝。這是客戶端的狀態，不是 ID 也不是
# 伺服器交付確認。考慮由滑鼠或其他腳本拾取的物件。

SUB Main()
    # 一個參數 Drag 表示整個堆疊，timeout=0。
    # Picking 檢查客戶端的共享遊標。不要同時運行兩個獨立的遷移。

    IF UO.Picking() = 0 THEN
        IF UO.Drag('loot') THEN
            VAR dropped = UO.DropItem('backpack', -1, -1, 0)
        END IF
    END IF
END SUB
```

**參數與執行說明:**

- 一個參數 Drag 表示整個堆疊，timeout=0。
- Picking 檢查客戶端的共享遊標。不要同時運行兩個獨立的遷移。

### 等待有限制的空閒遊標

```vb
# 等待有限制的空閒遊標
#
# 檢查客戶端的遊標是否被拾取的項目佔據。
#
# Integer 1 — ItemHold.Enabled 已安裝； 0 - 未安裝。這是客戶端的狀態，不是 ID 也不是
# 伺服器交付確認。考慮由滑鼠或其他腳本拾取的物件。

SUB Main()
    # 此檢查最多重複二十次，暫停 50 毫秒。
    # 該命令不會釋放遊標或取消其他人的移動。

    VAR tries = 0
    WHILE UO.Picking() AND tries < 20
        WAIT(50)
        tries = tries + 1
    WEND
    IF UO.Picking() THEN
        UO.Print('Cursor is still occupied')
    END IF
END SUB
```

**參數與執行說明:**

- 此檢查最多重複二十次，暫停 50 毫秒。
- 該命令不會釋放遊標或取消其他人的移動。

---

[ru](API-UO-Picking) · [en](API-UO-Picking-en) · [uk](API-UO-Picking-uk) · [de](API-UO-Picking-de) · [fr](API-UO-Picking-fr) · [it](API-UO-Picking-it) · [es](API-UO-Picking-es) · [zh-tw](API-UO-Picking-zh-tw) · [ja](API-UO-Picking-ja) · [ko](API-UO-Picking-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
