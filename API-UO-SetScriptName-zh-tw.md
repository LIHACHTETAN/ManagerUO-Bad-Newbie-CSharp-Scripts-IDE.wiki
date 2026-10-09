# UO.SetScriptName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

變更一個工作實例的顯示名稱，方便在清單及 GetScriptName 中辨識。

## 完整語法

```text
UO.SetScriptName(ScriptIndex:Any, Value:Any) -> Unit
```

## 參數

- `ScriptIndex` — ScriptIndex 為必要參數，是 GetScriptsList 提供的目前索引，從 0 開始，再依序為 1、2…；不是 serial、檔案路徑或 StartScript 的回傳值。負值或不存在的索引不會變更任何工作。
- `Value` — Value 為必要參數，會轉換為 String。允許空白及空字串。只變更目前實例的標籤，不會重新命名檔案或原始碼中的程序。

## 傳回值

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

## 行為

- 只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。
- 只重新命名目前實例；再次啟動會恢復程序名稱。檔案、Sub 原始碼、路徑與程序鍵值都不變。允許空名稱或重複名稱，可用路徑進一步辨識。在名稱加入 paused 不代表真正暫停。

### 內部函式：從呼叫到結果

以下是實際的 C# 方法。FindNamedRun/FindFileRun 是一般 Basic 輔助函式，範例已提供完整定義。

#### 1. ExecuteClientApiCompatibility

派送器將索引轉為 Integer、名稱轉為 String，呼叫橋接層並回傳 Unit。

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. SetScriptName

橋接層將動作交給此工作階段的執行管理器。

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `SetScriptName`.

#### 3. SetScriptName

只重新命名目前實例；再次啟動會恢復程序名稱。檔案、Sub 原始碼、路徑與程序鍵值都不變。允許空名稱或重複名稱，可用路徑進一步辨識。在名稱加入 paused 不代表真正暫停。

其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `SetScriptName`.

#### 4. MarkRuntimeStateChanged

MarkRuntimeStateChanged 在改名後更新狀態修訂編號，讓介面能重新整理標籤。

只重新命名目前實例；再次啟動會恢復程序名稱。檔案、Sub 原始碼、路徑與程序鍵值都不變。允許空名稱或重複名稱，可用路徑進一步辨識。在名稱加入 paused 不代表真正暫停。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `MarkRuntimeStateChanged`.

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。


## 範例

### 為工作命名

```vb
# 為工作命名
#
# 變更一個工作實例的顯示名稱，方便在清單及 GetScriptName 中辨識。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 從作用中工作尋找 MineOre，改名為 Mining。引號內的範例名稱可以自行替換。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.SetScriptName(index, "Mining")
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**參數與執行說明:**

- 從作用中工作尋找 MineOre，改名為 Mining。引號內的範例名稱可以自行替換。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 以檔案區別工作

```vb
# 以檔案區別工作
#
# 變更一個工作實例的顯示名稱，方便在清單及 GetScriptName 中辨識。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 將 wantedPath 換成自己的絕對路徑。只變更第一個實例的名稱，磁碟上的檔案不會移動。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.SetScriptName(index, "Worker A")
    End If
END SUB

Function FindFileRun(wantedPath) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If LCase(Replace(UO.GetScriptPath(index), Chr(92), "/")) = LCase(Replace(wantedPath, Chr(92), "/")) Then
            Return index
        End If
    Next
    Return -1
End Function
```

**參數與執行說明:**

- 將 wantedPath 換成自己的絕對路徑。只變更第一個實例的名稱，磁碟上的檔案不會移動。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 在名稱標示狀態

```vb
# 在名稱標示狀態
#
# 變更一個工作實例的顯示名稱，方便在清單及 GetScriptName 中辨識。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 狀態 2 時在名稱加入 paused。這是一次性的標籤，不會在恢復後自動更新，也不會控制實際暫停。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim index = FindNamedRun("Mining")
    If index >= 0 Then
        Dim newName = "Mining"
        If UO.GetScriptState(index) = 2 Then
            newName = "Mining (paused)"
        End If
        UO.SetScriptName(index, newName)
    End If
END SUB

Function FindNamedRun(wanted) As Integer
    Dim indices = UO.GetScriptsList()
    For Each index In indices
        If UO.GetScriptName(index) = wanted Then
            Return index
        End If
    Next
    Return -1
End Function
```

**參數與執行說明:**

- 狀態 2 時在名稱加入 paused。這是一次性的標籤，不會在恢復後自動更新，也不會控制實際暫停。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

---

[ru](API-UO-SetScriptName) · [en](API-UO-SetScriptName-en) · [uk](API-UO-SetScriptName-uk) · [de](API-UO-SetScriptName-de) · [fr](API-UO-SetScriptName-fr) · [it](API-UO-SetScriptName-it) · [es](API-UO-SetScriptName-es) · [zh-tw](API-UO-SetScriptName-zh-tw) · [ja](API-UO-SetScriptName-ja) · [ko](API-UO-SetScriptName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
