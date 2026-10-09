# UO.StopScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

要求取消一個工作實例，包括暫停中的工作。這是結束本次執行，不是稍後繼續的暫停。

## 完整語法

```text
UO.StopScript(ScriptIndex:Any) -> Unit
```

## 參數

- `ScriptIndex` — ScriptIndex 為必要參數，是 GetScriptsList 提供的目前索引，從 0 開始，再依序為 1、2…；不是 serial、檔案路徑或 StartScript 的回傳值。負值或不存在的索引不會變更任何工作。

## 傳回值

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

## 行為

- 只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。
- 採合作式取消：喚醒暫停等待，由引擎檢查取消要求。已送出的伺服器動作不會撤銷。即使資源清理尚未完成，實例也會立即退出作用中清單。原索引可能已指向其他工作，不能用它確認原工作結束。

### 內部函式：從呼叫到結果

以下是實際的 C# 方法。FindNamedRun/FindFileRun 是一般 Basic 輔助函式，範例已提供完整定義。

#### 1. ExecuteClientApiCompatibility

派送器將索引轉為 Integer、名稱轉為 String，呼叫橋接層並回傳 Unit。

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. StopScript

橋接層將動作交給此工作階段的執行管理器。

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `StopScript`.

#### 3. StopScript

採合作式取消：喚醒暫停等待，由引擎檢查取消要求。已送出的伺服器動作不會撤銷。即使資源清理尚未完成，實例也會立即退出作用中清單。原索引可能已指向其他工作，不能用它確認原工作結束。

其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `StopScript`.

#### 4. TryStop

TryStop 要求取消並開啟 PauseGate，讓暫停中的工作可以結束。

採合作式取消：喚醒暫停等待，由引擎檢查取消要求。已送出的伺服器動作不會撤銷。即使資源清理尚未完成，實例也會立即退出作用中清單。原索引可能已指向其他工作，不能用它確認原工作結束。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `TryStop`.

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。


## 範例

### 停止一個程序

```vb
# 停止一個程序
#
# 要求取消一個工作實例，包括暫停中的工作。這是結束本次執行，不是稍後繼續的暫停。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # MineOre 是工作名稱。不傳入 -1，且 StopScript 後不再使用原索引。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.StopScript(index)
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

- MineOre 是工作名稱。不傳入 -1，且 StopScript 後不再使用原索引。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 取消暫停中的工作

```vb
# 取消暫停中的工作
#
# 要求取消一個工作實例，包括暫停中的工作。這是結束本次執行，不是稍後繼續的暫停。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 狀態 2 表示暫停。StopScript 要求結束而不是恢復，其他工作繼續執行。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 2 Then
            UO.StopScript(index)
        End If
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

- 狀態 2 表示暫停。StopScript 要求結束而不是恢復，其他工作繼續執行。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 停止指定檔案的實例

```vb
# 停止指定檔案的實例
#
# 要求取消一個工作實例，包括暫停中的工作。這是結束本次執行，不是稍後繼續的暫停。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 絕對路徑選取第一個作用中實例。不是刪除檔案，也不是停止其中所有程序。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.StopScript(index)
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

- 絕對路徑選取第一個作用中實例。不是刪除檔案，也不是停止其中所有程序。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

---

[ru](API-UO-StopScript) · [en](API-UO-StopScript-en) · [uk](API-UO-StopScript-uk) · [de](API-UO-StopScript-de) · [fr](API-UO-StopScript-fr) · [it](API-UO-StopScript-it) · [es](API-UO-StopScript-es) · [zh-tw](API-UO-StopScript-zh-tw) · [ja](API-UO-StopScript-ja) · [ko](API-UO-StopScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
