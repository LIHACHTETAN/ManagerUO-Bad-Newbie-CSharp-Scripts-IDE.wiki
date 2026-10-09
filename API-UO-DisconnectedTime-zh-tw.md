# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回最後一次遊戲斷線的日期時間。用於診斷斷線及估算已結束連線的持續時間，不是登入嘗試次數。

## 完整語法

```text
UO.DisconnectedTime() -> Any
```

## 參數

沒有參數。

## 傳回值

Decimal：自1899-12-30起的天數，含一天的小數部分。斷線後為用戶端偵測到斷線的時間；首次斷線前為建立工作階段擁有者的時間。不是離線旗標或毫秒。

## 行為

- 沒有參數。同一工作階段擁有者的所有腳本共用歷史；較晚啟動、暫停或關閉IDE均不改變它。新的擁有者處理程序會開始新歷史；這不是完整連線清單。
- 未進入世界的登入失敗不算成功連線。重複離線查詢不會更新斷線時間。請用UO.Connected()確認目前狀態，不要用日期非零判斷。
- 使用電腦本機時鐘。差值乘以86400得到日曆秒數；時鐘或時區改變可能使結果失真。逾時請用單調遞增的Timer()。分別呼叫不是原子快照；時間戳記也不是唯一連線ID。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

### 內部函式：從呼叫到結果

以下為實際C#內部步驟。範例中的使用者函式均完整定義。

#### 1. EnterWorld

EnterWorld記錄進入世界；Update偵測傳輸連線中斷；Clear在清空世界前記錄離開，並保留歷史。

沒有參數。同一工作階段擁有者的所有腳本共用歷史；較晚啟動、暫停或關閉IDE均不改變它。新的擁有者處理程序會開始新歷史；這不是完整連線清單。

專案原始碼: `src/ClassicUO.Client/Network/PacketHandlers.cs`; 函式 `EnterWorld`.

#### 2. Update

EnterWorld記錄進入世界；Update偵測傳輸連線中斷；Clear在清空世界前記錄離開，並保留歷史。

沒有參數。同一工作階段擁有者的所有腳本共用歷史；較晚啟動、暫停或關閉IDE均不改變它。新的擁有者處理程序會開始新歷史；這不是完整連線清單。

專案原始碼: `src/ClassicUO.Client/Game/World.cs`; 函式 `Update`.

#### 3. Clear

EnterWorld記錄進入世界；Update偵測傳輸連線中斷；Clear在清空世界前記錄離開，並保留歷史。

未進入世界的登入失敗不算成功連線。重複離線查詢不會更新斷線時間。請用UO.Connected()確認目前狀態，不要用日期非零判斷。

專案原始碼: `src/ClassicUO.Client/Game/World.cs`; 函式 `Clear`.

#### 4. Observe

Observe只在上線／離線轉換時更新日期。建構函式設定初始斷線時間，登入時間保持空值。

未進入世界的登入失敗不算成功連線。重複離線查詢不會更新斷線時間。請用UO.Connected()確認目前狀態，不要用日期非零判斷。

專案原始碼: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; 函式 `Observe`.

#### 5. GetConnectionTimes

橋接層在工作階段執行緒讀取兩個日期。Runtime使用這段歷史取代已還原腳本的過時狀態，並以ToOADate轉換DateTime。

沒有參數。同一工作階段擁有者的所有腳本共用歷史；較晚啟動、暫停或關閉IDE均不改變它。新的擁有者處理程序會開始新歷史；這不是完整連線清單。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `GetConnectionTimes`.

#### 6. UpdateConnectionState

橋接層在工作階段執行緒讀取兩個日期。Runtime使用這段歷史取代已還原腳本的過時狀態，並以ToOADate轉換DateTime。

Decimal：自1899-12-30起的天數，含一天的小數部分。斷線後為用戶端偵測到斷線的時間；首次斷線前為建立工作階段擁有者的時間。不是離線旗標或毫秒。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `UpdateConnectionState`.

使用電腦本機時鐘。差值乘以86400得到日曆秒數；時鐘或時區改變可能使結果失真。逾時請用單調遞增的Timer()。分別呼叫不是原子快照；時間戳記也不是唯一連線ID。


## 範例

### 估算已結束連線的時間

```vb
# 估算已結束連線的時間
#
# 傳回最後一次遊戲斷線的日期時間。用於診斷斷線及估算已結束連線的持續時間，不是登入嘗試次數。
#
# Decimal：自1899-12-30起的天數，含一天的小數部分。斷線後為用戶端偵測到斷線的時間；首次斷線前為建立工作階段擁有者的時間。不是離線旗標或毫秒。

SUB Main()
    # CompletedConnectionSeconds()傳回秒數；沒有已結束連線或讀取間登入已變更時傳回-1。86400為一天的秒數。僅使用最後登入／斷線這一組，不累加歷史。
    # WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**參數與執行說明:**

- CompletedConnectionSeconds()傳回秒數；沒有已結束連線或讀取間登入已變更時傳回-1。86400為一天的秒數。僅使用最後登入／斷線這一組，不累加歷史。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

### 短暫離線等待後要求登入

```vb
# 短暫離線等待後要求登入
#
# 傳回最後一次遊戲斷線的日期時間。用於診斷斷線及估算已結束連線的持續時間，不是登入嘗試次數。
#
# Decimal：自1899-12-30起的天數，含一天的小數部分。斷線後為用戶端偵測到斷線的時間；首次斷線前為建立工作階段擁有者的時間。不是離線旗標或毫秒。

SUB Main()
    # 若自動暫停已啟用，控制腳本立即結束；要離線執行必須事先停用。WAIT(1000)後重新檢查離線且斷線時間相同。Connect不保證成功，也不取代自動重連設定。
    # WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**參數與執行說明:**

- 若自動暫停已啟用，控制腳本立即結束；要離線執行必須事先停用。WAIT(1000)後重新檢查離線且斷線時間相同。Connect不保證成功，也不取代自動重連設定。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

### 發現兩次檢查之間的斷線

```vb
# 發現兩次檢查之間的斷線
#
# 傳回最後一次遊戲斷線的日期時間。用於診斷斷線及估算已結束連線的持續時間，不是登入嘗試次數。
#
# Decimal：自1899-12-30起的天數，含一天的小數部分。斷線後為用戶端偵測到斷線的時間；首次斷線前為建立工作階段擁有者的時間。不是離線旗標或毫秒。

SUB Main()
    # 比較previousLoss可在已重連後發現曾經斷線。30秒觀察需腳本能執行；WAIT(250)讓出執行緒。多次斷線可能只產生一則通知。
    # WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**參數與執行說明:**

- 比較previousLoss可在已重連後發現曾經斷線。30秒觀察需腳本能執行；WAIT(250)讓出執行緒。多次斷線可能只產生一則通知。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
