# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查目前工作階段是否已進入遊戲世界且遊戲連線開啟。用於角色操作前或等待登入時。

## 完整語法

```text
UO.Connected() -> Any
```

## 參數

沒有參數。

## 傳回值

Integer. 同時有玩家、已載入地圖及有效遊戲通訊端才為1，否則為0。開啟視窗、角色清單或登入中的TCP連線都還不夠。 Integer Boolean：1 = TRUE，0 = FALSE。可與數字或不加引號的邏輯常數比較。

這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

## 行為

- 沒有參數。不可傳入serial、type、角色名稱或IP。UO.Online()、UO.Connected()、UO.IsOnline()檢查相同條件，對象是這個工作階段擁有者，不是其他設定檔。
- 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

### 內部函式：從呼叫到結果

以下為實際的 C# 內部步驟。ReadState 是範例中完整定義的輔助函式，不是隱藏的內建命令。

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

沒有參數。不可傳入serial、type、角色名稱或IP。UO.Online()、UO.Connected()、UO.IsOnline()檢查相同條件，對象是這個工作階段擁有者，不是其他設定檔。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnline在工作階段執行緒檢查World.InGame && NetClient.Socket.IsConnected。World.InGame需要Player及Map，結果轉為1或0。

Invoke 在遊戲執行緒讀取；工作執行緒等待管理器處理請求。取消腳本會中斷等待。不增加額外延遲或網路查詢。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `IsOnline`.

只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。


## 範例

### 離線時不使用技能

```vb
# 離線時不使用技能
#
# 檢查目前工作階段是否已進入遊戲世界且遊戲連線開啟。用於角色操作前或等待登入時。
#
# Integer. 同時有玩家、已載入地圖及有效遊戲通訊端才為1，否則為0。開啟視窗、角色清單或登入中的TCP連線都還不夠。 Integer Boolean：1 = TRUE，0 =
# FALSE。可與數字或不加引號的邏輯常數比較。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # FALSE等於0。RETURN在UseSkill前離開Main。Hiding是UseSkill唯一的參數，即技能名稱。為1也只是要求使用技能，成敗由角色及伺服器決定。
    # 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**參數與執行說明:**

- FALSE等於0。RETURN在UseSkill前離開Main。Hiding是UseSkill唯一的參數，即技能名稱。為1也只是要求使用技能，成敗由角色及伺服器決定。
- 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。

### 離線時要求連線

```vb
# 離線時要求連線
#
# 檢查目前工作階段是否已進入遊戲世界且遊戲連線開啟。用於角色操作前或等待登入時。
#
# Integer. 同時有玩家、已載入地圖及有效遊戲通訊端才為1，否則為0。開啟視窗、角色清單或登入中的TCP連線都還不夠。 Integer Boolean：1 = TRUE，0 =
# FALSE。可與數字或不加引號的邏輯常數比較。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # 與0比較是查詢連線狀態，不是自動重連設定。無參數的Connect使用已儲存設定，不等待進入世界。登入期間重複要求不應建立另一工作階段。
    # 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**參數與執行說明:**

- 與0比較是查詢連線狀態，不是自動重連設定。無參數的Connect使用已儲存設定，不等待進入世界。登入期間重複要求不應建立另一工作階段。
- 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。

### 以時限等待遊戲世界

```vb
# 以時限等待遊戲世界
#
# 檢查目前工作階段是否已進入遊戲世界且遊戲連線開啟。用於角色操作前或等待登入時。
#
# Integer. 同時有玩家、已載入地圖及有效遊戲通訊端才為1，否則為0。開啟視窗、角色清單或登入中的TCP連線都還不夠。 Integer Boolean：1 = TRUE，0 =
# FALSE。可與數字或不加引號的邏輯常數比較。
#
# 這是邏輯結果：1 = TRUE，0 = FALSE。以 VAR result = command(...) 儲存後，可用 IF result = TRUE THEN 或 IF result
# = 1 THEN；否定結果用 IF result = FALSE THEN 或 IF result = 0 THEN。TRUE/FALSE
# 不加引號。只呼叫一次並儲存結果；重複呼叫可能再次執行動作或讀取已變更的狀態。

SUB Main()
    # WaitForWorld(timeoutMs)是完整定義的使用者函式。5000是毫秒預算，WAIT(50)是檢查間隔。負值傳回FALSE；0只接受已準備好的世界。Timer以秒計算，所以乘以1000。須事先關閉自動暫停，否則Main結束。函式不呼叫Connect，逾時也不取消進行中的登入。
    # 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**參數與執行說明:**

- WaitForWorld(timeoutMs)是完整定義的使用者函式。5000是毫秒預算，WAIT(50)是檢查間隔。負值傳回FALSE；0只接受已準備好的世界。Timer以秒計算，所以乘以1000。須事先關閉自動暫停，否則Main結束。函式不呼叫Connect，逾時也不取消進行中的登入。
- 只讀取本機狀態。不傳送ping、不連線、不恢復腳本，也不測試網際網路。讀取後可能斷線；1不保證下一個動作成功。

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
