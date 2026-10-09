# UO.SetARExtParams

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

指定下次登入時的伺服器清單項目與角色，適合同一帳號以特定角色重新連線。

## 完整語法

```text
UO.SetARExtParams() -> Unit
UO.SetARExtParams(ShardName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any) -> Unit
UO.SetARExtParams(ShardName:Any, CharName:Any, UseAtEveryConnect:Any) -> Unit
```

## 參數

- `ShardName` — 可選的伺服器顯示名稱，不是 IP 或連接埠。省略或空字串使用目前 ShardName；去除前後空白。
- `CharName` — 可選的既有角色名稱。省略或空字串在已知時使用 self 名稱。不是欄位編號或 serial；非空名稱優先於設定檔的角色欄位。
- `UseAtEveryConnect` — 可選旗標：預設 FALSE/0 為一次成功登入；TRUE/1 或其他非零整數會保留選擇供本工作階段後續登入。

## 傳回值

Unit：沒有傳回值。設定未來登入，不代表已連線或角色存在。

## 行為

- 管理員中的一次性選擇會保留到成功進入世界，網路嘗試失敗不會清除它。之後回到設定檔選擇。持續選擇有效至再次設定或工作階段擁有者結束，不改寫設定檔。登入途中設定的新選擇仍供下一次登入使用。
- 獨立圖形客戶端將伺服器儲存為 LastServerName，角色由 LastCharacterManager 管理。成功登入也會記住最後角色，因此一次性不代表自動回到先前角色。持續 override 在目前處理程序內有效。
- 不會啟用自動重連或中斷連線；分別使用 SetARStatus、Connect、Disconnect。名稱須在伺服器清單中，忽略大小寫。管理員若關閉自動進入角色，仍需手動選擇。離線時 self 可能未知，請明確指定名稱。不更改帳號、密碼、IP、連接埠或 Encryption；沒有已知目前名稱的空值不會清除先前選擇。

### 內部函式：從呼叫到結果

指定下次登入時的伺服器清單項目與角色，適合同一帳號以特定角色重新連線。

#### 1. ExecuteClientApiCompatibility

可選的伺服器顯示名稱，不是 IP 或連接埠。省略或空字串使用目前 ShardName；去除前後空白。 可選的既有角色名稱。省略或空字串在已知時使用 self 名稱。不是欄位編號或 serial；非空名稱優先於設定檔的角色欄位。 可選旗標：預設 FALSE/0 為一次成功登入；TRUE/1 或其他非零整數會保留選擇供本工作階段後續登入。

Unit：沒有傳回值。設定未來登入，不代表已連線或角色存在。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. SetReconnectSelection

管理員中的一次性選擇會保留到成功進入世界，網路嘗試失敗不會清除它。之後回到設定檔選擇。持續選擇有效至再次設定或工作階段擁有者結束，不改寫設定檔。登入途中設定的新選擇仍供下一次登入使用。 獨立圖形客戶端將伺服器儲存為 LastServerName，角色由 LastCharacterManager 管理。成功登入也會記住最後角色，因此一次性不代表自動回到先前角色。持續 override 在目前處理程序內有效。

不會啟用自動重連或中斷連線；分別使用 SetARStatus、Connect、Disconnect。名稱須在伺服器清單中，忽略大小寫。管理員若關閉自動進入角色，仍需手動選擇。離線時 self 可能未知，請明確指定名稱。不更改帳號、密碼、IP、連接埠或 Encryption；沒有已知目前名稱的空值不會清除先前選擇。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `SetReconnectSelection`.

#### 3. BeginAttempt

管理員中的一次性選擇會保留到成功進入世界，網路嘗試失敗不會清除它。之後回到設定檔選擇。持續選擇有效至再次設定或工作階段擁有者結束，不改寫設定檔。登入途中設定的新選擇仍供下一次登入使用。

可選的既有角色名稱。省略或空字串在已知時使用 self 名稱。不是欄位編號或 serial；非空名稱優先於設定檔的角色欄位。

專案原始碼: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; 函式 `BeginAttempt`.

#### 4. CompleteLogin

管理員中的一次性選擇會保留到成功進入世界，網路嘗試失敗不會清除它。之後回到設定檔選擇。持續選擇有效至再次設定或工作階段擁有者結束，不改寫設定檔。登入途中設定的新選擇仍供下一次登入使用。

Unit：沒有傳回值。設定未來登入，不代表已連線或角色存在。

專案原始碼: `src/ClassicUO.Client/Game/Sessions/SessionReconnectSelection.cs`; 函式 `CompleteLogin`.

不會啟用自動重連或中斷連線；分別使用 SetARStatus、Connect、Disconnect。名稱須在伺服器清單中，忽略大小寫。管理員若關閉自動進入角色，仍需手動選擇。離線時 self 可能未知，請明確指定名稱。不更改帳號、密碼、IP、連接埠或 Encryption；沒有已知目前名稱的空值不會清除先前選擇。


## 範例

### SetARExtParams — 1

```vb
# SetARExtParams — 1
#
# 指定下次登入時的伺服器清單項目與角色，適合同一帳號以特定角色重新連線。
#
# Unit：沒有傳回值。設定未來登入，不代表已連線或角色存在。

SUB Main()
    # 例一須在線上。空字串讀取目前名稱，TRUE 保留選擇，SetARStatus(TRUE) 啟用重連，但不立刻重新登入。

    If Not UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("", "", TRUE)
    UO.SetARStatus(TRUE)
END SUB
```

**參數與執行說明:**

- 例一須在線上。空字串讀取目前名稱，TRUE 保留選擇，SetARStatus(TRUE) 啟用重連，但不立刻重新登入。

### SetARExtParams — 2

```vb
# SetARExtParams — 2
#
# 指定下次登入時的伺服器清單項目與角色，適合同一帳號以特定角色重新連線。
#
# Unit：沒有傳回值。設定未來登入，不代表已連線或角色存在。

SUB Main()
    # 例二從實際 GetCharsListForShard 清單找 Example Character。索引從 0 起；LCase 忽略大小寫。FALSE 代表一次成功登入，接著啟用重連並
    # Disconnect。請替換名稱。找不到時維持連線。自動暫停可能使 RETURN 等到重連後才執行。

    If Not UO.Connected() Then
        Return
    End If
    Dim wanted = "Example Character"
    Dim names = UO.GetCharsListForShard()
    Dim i = 0
    While i < GetArrayLength(names)
        If LCase(names[i]) = LCase(wanted) Then
            UO.SetARExtParams("", names[i], FALSE)
            UO.SetARStatus(TRUE)
            UO.Disconnect()
            Return
        End If
        i += 1
    Wend
END SUB
```

**參數與執行說明:**

- 例二從實際 GetCharsListForShard 清單找 Example Character。索引從 0 起；LCase 忽略大小寫。FALSE 代表一次成功登入，接著啟用重連並 Disconnect。請替換名稱。找不到時維持連線。自動暫停可能使 RETURN 等到重連後才執行。

### SetARExtParams — 3

```vb
# SetARExtParams — 3
#
# 指定下次登入時的伺服器清單項目與角色，適合同一帳號以特定角色重新連線。
#
# Unit：沒有傳回值。設定未來登入，不代表已連線或角色存在。

SUB Main()
    # 例三用於正在執行的離線腳本。替換 Example Shard 與 Example Character。TRUE 保留選擇，SetARStatus(FALSE) 關閉自動重試，Connect
    # 使用已儲存帳密要求一次登入，不等待世界準備好。自動暫停的腳本須先恢復。

    If UO.Connected() Then
        Return
    End If
    UO.SetARExtParams("Example Shard", "Example Character", TRUE)
    UO.SetARStatus(FALSE)
    UO.Connect()
END SUB
```

**參數與執行說明:**

- 例三用於正在執行的離線腳本。替換 Example Shard 與 Example Character。TRUE 保留選擇，SetARStatus(FALSE) 關閉自動重試，Connect 使用已儲存帳密要求一次登入，不等待世界準備好。自動暫停的腳本須先恢復。

---

[ru](API-UO-SetARExtParams) · [en](API-UO-SetARExtParams-en) · [uk](API-UO-SetARExtParams-uk) · [de](API-UO-SetARExtParams-de) · [fr](API-UO-SetARExtParams-fr) · [it](API-UO-SetARExtParams-it) · [es](API-UO-SetARExtParams-es) · [zh-tw](API-UO-SetARExtParams-zh-tw) · [ja](API-UO-SetARExtParams-ja) · [ko](API-UO-SetARExtParams-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
