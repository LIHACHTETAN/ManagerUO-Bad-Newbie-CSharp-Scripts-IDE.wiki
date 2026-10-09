# UO.PauseResumeScript

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

切換一個執行中工作實例的手動暫停，並保留目前執行狀態。

## 完整語法

```text
UO.PauseResumeScript(ScriptIndex:Any) -> Unit
```

## 參數

- `ScriptIndex` — ScriptIndex 為必要參數，是 GetScriptsList 提供的目前索引，從 0 開始，再依序為 1、2…；不是 serial、檔案路徑或 StartScript 的回傳值。負值或不存在的索引不會變更任何工作。

## 傳回值

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

## 行為

- 只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。
- 這是切換手動旗標，不是固定執行「繼續」。手動暫停與斷線暫停彼此獨立，切換前者不能解除後者；狀態 2 也不說明暫停原因。腳本暫停自己後，無法再執行自己的繼續命令，必須從 IDE、管理員或其他腳本恢復。

### 內部函式：從呼叫到結果

以下是實際的 C# 方法。FindNamedRun/FindFileRun 是一般 Basic 輔助函式，範例已提供完整定義。

#### 1. ExecuteClientApiCompatibility

派送器將索引轉為 Integer、名稱轉為 String，呼叫橋接層並回傳 Unit。

Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

專案原始碼: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 函式 `ExecuteClientApiCompatibility`.

#### 2. PauseResumeScript

橋接層將動作交給此工作階段的執行管理器。

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。

專案原始碼: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 函式 `PauseResumeScript`.

#### 3. PauseResumeScript

這是切換手動旗標，不是固定執行「繼續」。手動暫停與斷線暫停彼此獨立，切換前者不能解除後者；狀態 2 也不說明暫停原因。腳本暫停自己後，無法再執行自己的繼續命令，必須從 IDE、管理員或其他腳本恢復。

其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `PauseResumeScript`.

#### 4. ToggleManualPause

ToggleManualPause 在鎖定中變更 ManualPaused；UpdateGate 只有在兩種暫停都不存在時才允許繼續。

這是切換手動旗標，不是固定執行「繼續」。手動暫停與斷線暫停彼此獨立，切換前者不能解除後者；狀態 2 也不說明暫停原因。腳本暫停自己後，無法再執行自己的繼續命令，必須從 IDE、管理員或其他腳本恢復。

專案原始碼: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 函式 `ToggleManualPause`.

只作用於此工作階段的執行。未執行的編輯器分頁不是作用中的工作。停止不會刪除原始檔，也不會中斷伺服器連線。


## 範例

### 依名稱切換

```vb
# 依名稱切換
#
# 切換一個執行中工作實例的手動暫停，並保留目前執行狀態。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # MineOre 是工作名稱範例。FindNamedRun 傳回第一個符合的索引，找不到則為 -1。請由另一控制脚本呼叫；第二次呼叫會再次切換手動暫停。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- MineOre 是工作名稱範例。FindNamedRun 傳回第一個符合的索引，找不到則為 -1。請由另一控制脚本呼叫；第二次呼叫會再次切換手動暫停。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 只暫停執行中的工作

```vb
# 只暫停執行中的工作
#
# 切換一個執行中工作實例的手動暫停，並保留目前執行狀態。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # = 1 條件只選擇執行中的工作。狀態 2 也可能來自斷線，因此不能直接當成解除手動暫停的依據。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim index = FindNamedRun("MineOre")
    If index >= 0 Then
        If UO.GetScriptState(index) = 1 Then
            UO.PauseResumeScript(index)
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

- = 1 條件只選擇執行中的工作。狀態 2 也可能來自斷線，因此不能直接當成解除手動暫停的依據。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

### 依原始檔選取

```vb
# 依原始檔選取
#
# 切換一個執行中工作實例的手動暫停，並保留目前執行狀態。
#
# Unit：沒有回傳值，不能與 TRUE/1 比較。請另外讀取 GetScriptState：0 表示不存在，1 表示執行中，2 表示暫停。

SUB Main()
    # 將絕對路徑換成自己的路徑。FindFileRun 忽略大小寫並選擇該檔案的第一個實例；一個檔案可能有多個程序同時執行。
    # 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

    Dim wantedPath = "D:/Game/AutoLoad/Scripts/Worker.bas"
    Dim index = FindFileRun(wantedPath)
    If index >= 0 Then
        UO.PauseResumeScript(index)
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

- 將絕對路徑換成自己的路徑。FindFileRun 忽略大小寫並選擇該檔案的第一個實例；一個檔案可能有多個程序同時執行。
- 其他工作結束後，索引可能改變。多次 API 呼叫不是不可分割的單一操作。範例假設選取期間清單不變；每次操作前重新尋找目標，不要跨越 Wait 保留索引。

---

[ru](API-UO-PauseResumeScript) · [en](API-UO-PauseResumeScript-en) · [uk](API-UO-PauseResumeScript-uk) · [de](API-UO-PauseResumeScript-de) · [fr](API-UO-PauseResumeScript-fr) · [it](API-UO-PauseResumeScript-it) · [es](API-UO-PauseResumeScript-es) · [zh-tw](API-UO-PauseResumeScript-zh-tw) · [ja](API-UO-PauseResumeScript-ja) · [ko](API-UO-PauseResumeScript-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
