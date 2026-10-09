# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

傳回角色最後一次成功進入遊戲世界的日期時間。可在等待或暫停後，先檢查連線是否變更，再決定是否繼續工作。

## 完整語法

```text
UO.ConnectedTime() -> Any
```

## 參數

沒有參數。

## 傳回值

Decimal：自1899-12-30起的天數，小數部分為一天中的時間（OLE Automation date）。0表示這個工作階段所屬處理程序從未進入世界。斷線後仍保留最後登入時間。不是Boolean或經過秒數。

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

Decimal：自1899-12-30起的天數，小數部分為一天中的時間（OLE Automation date）。0表示這個工作階段所屬處理程序從未進入世界。斷線後仍保留最後登入時間。不是Boolean或經過秒數。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `UpdateConnectionState`.

使用電腦本機時鐘。差值乘以86400得到日曆秒數；時鐘或時區改變可能使結果失真。逾時請用單調遞增的Timer()。分別呼叫不是原子快照；時間戳記也不是唯一連線ID。


## 範例

### 要求首次登入

```vb
# 要求首次登入
#
# 傳回角色最後一次成功進入遊戲世界的日期時間。可在等待或暫停後，先檢查連線是否變更，再決定是否繼續工作。
#
# Decimal：自1899-12-30起的天數，小數部分為一天中的時間（OLE Automation
# date）。0表示這個工作階段所屬處理程序從未進入世界。斷線後仍保留最後登入時間。不是Boolean或經過秒數。

SUB Main()
    # 0檢查這個處理程序尚無登入紀錄。Connect僅使用已儲存設定檔要求登入。此範例刻意不恢復先前已結束的連線。
    # WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**參數與執行說明:**

- 0檢查這個處理程序尚無登入紀錄。Connect僅使用已儲存設定檔要求登入。此範例刻意不恢復先前已結束的連線。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

### 新登入後取消待處理目標

```vb
# 新登入後取消待處理目標
#
# 傳回角色最後一次成功進入遊戲世界的日期時間。可在等待或暫停後，先檢查連線是否變更，再決定是否繼續工作。
#
# Decimal：自1899-12-30起的天數，小數部分為一天中的時間（OLE Automation
# date）。0表示這個工作階段所屬處理程序從未進入世界。斷線後仍保留最後登入時間。不是Boolean或經過秒數。

SUB Main()
    # 30.0是Timer的觀察秒數，250是WAIT的毫秒間隔。登入時間改變時，CancelWaitTarget清除舊的待處理目標。沒有新登入便結束而不取消目標。
    # WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**參數與執行說明:**

- 30.0是Timer的觀察秒數，250是WAIT的毫秒間隔。登入時間改變時，CancelWaitTarget清除舊的待處理目標。沒有新登入便結束而不取消目標。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

### 繼續前檢查連線

```vb
# 繼續前檢查連線
#
# 傳回角色最後一次成功進入遊戲世界的日期時間。可在等待或暫停後，先檢查連線是否變更，再決定是否繼續工作。
#
# Decimal：自1899-12-30起的天數，小數部分為一天中的時間（OLE Automation
# date）。0表示這個工作階段所屬處理程序從未進入世界。斷線後仍保留最後登入時間。不是Boolean或經過秒數。

SUB Main()
    # SameConnection(login)傳回Boolean。儲存時間、等待500毫秒，離線或登入已變更就不繼續。這是重新檢查，不保證伺服器未來仍可用。
    # WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**參數與執行說明:**

- SameConnection(login)傳回Boolean。儲存時間、等待500毫秒，離線或登入已變更就不繼續。這是重新檢查，不保證伺服器未來仍可用。
- WAIT使用毫秒。斷線自動暫停與手動暫停都會延後範例執行，恢復後才繼續檢查時間。這些讀取命令不會解除暫停或啟用自動重連。

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
