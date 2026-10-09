# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取目前設定檔的路徑。

## 完整語法

```text
UO.ShardPath() -> Any
```

## 參數

沒有參數。

## 傳回值

String — bridge.CurrentProfilePath 欄位的文字；如果沒有可用數據，則可能會出現空字串。這不是連接的標誌，也不是數字 ID。

## 行為

- ExecuteClientApiCompatibility 傳回 bridge.CurrentProfilePath 而不更改設定檔或伺服器選擇。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

讀取目前設定檔的路徑。

String — bridge.CurrentProfilePath 欄位的文字；如果沒有可用數據，則可能會出現空字串。這不是連接的標誌，也不是數字 ID。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取目前設定檔的路徑。
#
# String — bridge.CurrentProfilePath 欄位的文字；如果沒有可用數據，則可能會出現空字串。
# 這不是連接的標誌，也不是數字 ID。

Sub Main()
    # 讀取目前設定檔的路徑。

    # 讀取目前設定檔的路徑。
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**參數與執行說明:**

- 讀取目前設定檔的路徑。

### 顯式選項

```vb
# 顯式選項
#
# 讀取目前設定檔的路徑。
#
# String — bridge.CurrentProfilePath 欄位的文字；如果沒有可用數據，則可能會出現空字串。
# 這不是連接的標誌，也不是數字 ID。

Sub Main()
    # ExecuteClientApiCompatibility 返回 bridge.CurrentProfilePath 而不改變選擇
    # 設定檔或伺服器。

    # ExecuteClientApiCompatibility 傳回 bridge.CurrentProfilePath 而不更改設定檔或伺服器選擇。
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**參數與執行說明:**

- ExecuteClientApiCompatibility 傳回 bridge.CurrentProfilePath 而不更改設定檔或伺服器選擇。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取目前設定檔的路徑。
#
# String — bridge.CurrentProfilePath 欄位的文字；如果沒有可用數據，則可能會出現空字串。
# 這不是連接的標誌，也不是數字 ID。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
