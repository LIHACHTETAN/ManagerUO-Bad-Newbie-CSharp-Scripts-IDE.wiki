# UO.GetFlying

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查角色現在是否正在飛行，通常用於 Gargoyle 開始路線或要求起飛之前。不帶引數時就是詢問「我現在正在飛嗎？」。只讀取狀態，不會起飛、降落或移動角色。

## 完整語法

```text
UO.GetFlying() -> Integer
UO.GetFlying(value:Any) -> Integer
```

## 參數

- `value` — 選用的 mobile serial：數字、十六進位字串、self、lasttarget 或 UO.AddObject 名稱。省略時使用自己的角色。這是物件 ID，不是 graphic/type 或 Z。未知名稱、缺少或已銷毀的 mobile，以及物品，均回傳 0。

## 傳回值

Integer Boolean：1 = TRUE，0 = FALSE。可與數字或不加引號的邏輯常數比較。 mobile 具有 IsFlying 時回傳 1；否則或不存在時回傳 0。僅有高度 Z 並不表示飛行。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 主要用途是 Gargoyle 飛行，但 getter 不檢查種族。通訊協定 7.0.0.0 起讀取 mobile 位元 0x04；舊版回傳 0。屋頂、高 Z、翅膀動畫或種族本身都不能證明已啟用飛行。
- 另一個動作 UO.ToggleFly() 請求切換狀態，不是保證啟用。飛行時呼叫會請求降落。伺服器可能拒絕，應在有限等待中重新讀取 Flying。FALSE 也可能表示沒有角色或資料；動作前先檢查 Connected。
- 讀取本機模型：不開啟 target、不要求 status、不變更旗標，也不傳送封包。已銷毀的物件即使仍留在字典中，也視為不存在。
- 每個結果都是獨立讀取。Exists 與下一次呼叫之間世界可能改變；多次查詢不是不可分割的快照。

### 內部函式：從呼叫到結果

以下為實際的 C# 內部步驟。ReadState 是範例中完整定義的輔助函式，不是隱藏的內建命令。

#### 1. RegisterCharacterGetterAliases

建立 runtime 時，RegisterCharacterGetterAliases 登錄名稱與呼叫形式。沒有引數時使用 bridge.Self；有引數時使用選定的 serial。既有登錄保持不變。

mobile 具有 IsFlying 時回傳 1；否則或不存在時回傳 0。僅有高度 Z 並不表示飛行。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `RegisterCharacterGetterAliases`.

#### 2. TryGetObject

TryGetObject 解析數字、十六進位字串與已儲存名稱。每次呼叫都重新解析 AddObject 名稱；不搜尋 graphic/type，也不開啟互動選取。

選用的 mobile serial：數字、十六進位字串、self、lasttarget 或 UO.AddObject 名稱。省略時使用自己的角色。這是物件 ID，不是 graphic/type 或 Z。未知名稱、缺少或已銷毀的 mobile，以及物品，均回傳 0。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `TryGetObject`.

#### 3. Invoke

Invoke 在遊戲執行緒讀取；工作執行緒等待管理器處理請求。取消腳本會中斷等待。不增加額外延遲或網路查詢。

每個結果都是獨立讀取。Exists 與下一次呼叫之間世界可能改變；多次查詢不是不可分割的快照。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `Invoke`.

#### 4. Flying

檢查角色現在是否正在飛行，通常用於 Gargoyle 開始路線或要求起飛之前。不帶引數時就是詢問「我現在正在飛嗎？」。只讀取狀態，不會起飛、降落或移動角色。

主要用途是 Gargoyle 飛行，但 getter 不檢查種族。通訊協定 7.0.0.0 起讀取 mobile 位元 0x04；舊版回傳 0。屋頂、高 Z、翅膀動畫或種族本身都不能證明已啟用飛行。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `Flying`.

讀取本機模型：不開啟 target、不要求 status、不變更旗標，也不傳送封包。已銷毀的物件即使仍留在字典中，也視為不存在。


## 範例

### 下一個腳本階段前檢查模式

```vb
# 空括號代表 self。TRUE = 1、FALSE = 0；可寫 IF UO.Flying() THEN。此例不切換狀態。
SUB Main()
    # Read once; no toggle request is sent.
    VAR active = UO.GetFlying()
    IF active = TRUE THEN
        UO.Print("Flying mode active")
    ELSE
        UO.Print("Ground mode or character data unavailable")
    END IF
END SUB
```

**參數與執行說明:**

- 空括號代表 self。TRUE = 1、FALSE = 0；可寫 IF UO.Flying() THEN。此例不切換狀態。

### 檢查先前選取的角色

```vb
# ReadState(obj) 接受 serial/別名並回傳狀態；完整函式先檢查存在。其他角色也只使用已載入資料。
SUB Main()
    # Previously selected mobile; no target cursor is opened.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF target <> 0 AndAlso UO.Exists(target) THEN
        IF ReadState(target) THEN
            UO.AddObject("flying_mobile", target)
        END IF
    END IF
END SUB

FUNCTION ReadState(obj)
    IF NOT UO.Exists(obj) THEN
        RETURN FALSE
    END IF
    RETURN UO.GetFlying(obj)
END FUNCTION
```

**參數與執行說明:**

- ReadState(obj) 接受 serial/別名並回傳狀態；完整函式先檢查存在。其他角色也只使用已載入資料。

### 僅請求一次飛行並等待狀態

```vb
# 適用於支援飛行伺服器上的自己的 Gargoyle。EnsureFlight(timeoutMs) 觀察到飛行時回傳 1/TRUE，否則 0/FALSE。上限 2000 毫秒，每 50 毫秒檢查。已在飛行就不發送請求，否則最多一次。腳本暫停或排程延遲會增加實際耗時。
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.GetFlying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.GetFlying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.GetFlying()
END FUNCTION
```

**參數與執行說明:**

- 適用於支援飛行伺服器上的自己的 Gargoyle。EnsureFlight(timeoutMs) 觀察到飛行時回傳 1/TRUE，否則 0/FALSE。上限 2000 毫秒，每 50 毫秒檢查。已在飛行就不發送請求，否則最多一次。腳本暫停或排程延遲會增加實際耗時。

---

[ru](API-UO-GetFlying) · [en](API-UO-GetFlying-en) · [uk](API-UO-GetFlying-uk) · [de](API-UO-GetFlying-de) · [fr](API-UO-GetFlying-fr) · [it](API-UO-GetFlying-it) · [es](API-UO-GetFlying-es) · [zh-tw](API-UO-GetFlying-zh-tw) · [ja](API-UO-GetFlying-ja) · [ko](API-UO-GetFlying-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
