# UO.StopAllScripts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

停止目前工作階段的所有 Basic 執行，包括呼叫此命令的腳本。

## 完整語法

```text
UO.StopAllScripts() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

## 行為

- 只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。
- 沒有參數。取消執行中及暫停中的工作、準備中的啟動要求和排隊的重新啟動。呼叫者也會被取消，必要的儲存或回報應放在呼叫前。其他設定檔與處理程序不受影響。

### 內部函式：從呼叫到結果

以下是實際的 C# 方法。FindNamedRun/FindFileRun 是一般 Basic 輔助函式，範例已提供完整定義。

#### 1. ExecuteClientApiCompatibility

派送器將索引轉為 Integer、名稱轉為 String，呼叫橋接層並回傳 Unit。

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. StopAllScripts

橋接層將動作交給此工作階段的執行管理器。

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `StopAllScripts`.

#### 3. StopAll

沒有參數。取消執行中及暫停中的工作、準備中的啟動要求和排隊的重新啟動。呼叫者也會被取消，必要的儲存或回報應放在呼叫前。其他設定檔與處理程序不受影響。

其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `StopAll`.

#### 4. TerminateProcedures

TerminateProcedures("all") 取消執行及準備中的啟動，不會要求網路 Disconnect。

沒有參數。取消執行中及暫停中的工作、準備中的啟動要求和排隊的重新啟動。呼叫者也會被取消，必要的儲存或回報應放在呼叫前。其他設定檔與處理程序不受影響。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `TerminateProcedures`.

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。


## 範例

### 立即全部停止

```vb
# 立即全部停止
#
# 停止目前工作階段的所有 Basic 執行，包括呼叫此命令的腳本。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 括號為空。請先儲存需要的資料，控制脚本自己也會停止。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    UO.StopAllScripts()
END SUB
```

**參數與執行說明:**

- 括號為空。請先儲存需要的資料，控制脚本自己也會停止。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 角色死亡時停止

```vb
# 角色死亡時停止
#
# 停止目前工作階段的所有 Basic 執行，包括呼叫此命令的腳本。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # Connected 檢查是否進入世界，Dead 檢查死亡。本例只檢查這兩個條件一次。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    If UO.Connected() Then
        If UO.Dead() Then
            UO.StopAllScripts()
        End If
    End If
END SUB
```

**參數與執行說明:**

- Connected 檢查是否進入世界，Dead 檢查死亡。本例只檢查這兩個條件一次。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 五秒後全部停止

```vb
# 五秒後全部停止
#
# 停止目前工作階段的所有 Basic 執行，包括呼叫此命令的腳本。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 5000 是 Wait 的毫秒數，不是 StopAllScripts 的參數。控制脚本的暫停可能延後動作，這不是獨立計時器。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim delayMs = 5000
    UO.Wait(delayMs)
    UO.StopAllScripts()
END SUB
```

**參數與執行說明:**

- 5000 是 Wait 的毫秒數，不是 StopAllScripts 的參數。控制脚本的暫停可能延後動作，這不是獨立計時器。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

---

[ru](API-UO-StopAllScripts) · [en](API-UO-StopAllScripts-en) · [uk](API-UO-StopAllScripts-uk) · [de](API-UO-StopAllScripts-de) · [fr](API-UO-StopAllScripts-fr) · [it](API-UO-StopAllScripts-it) · [es](API-UO-StopAllScripts-es) · [zh-tw](API-UO-StopAllScripts-zh-tw) · [ja](API-UO-StopAllScripts-ja) · [ko](API-UO-StopAllScripts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
