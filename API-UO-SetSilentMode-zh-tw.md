# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

更改本地標誌 SilentMode runtime。

## 完整語法

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## 參數

- `Value` — 0 關閉；任何非零整數包括。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

更改本地標誌 SilentMode runtime。

將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GumpLinesResult`.

將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。


## 範例

### 直接來電

```vb

Sub Main()
    # 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0
    # 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1
    # 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

    UO.SetSilentMode(1)
End Sub
```

**參數與執行說明:**

- 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

### 顯式選項

```vb

Sub Main()
    # 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0
    # 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1
    # 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

    UO.SetSilentMode(0)
End Sub
```

**參數與執行說明:**

- 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

### 完整的輔助功能

```vb

Sub Main()
    # 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0
    # 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1
    # 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**參數與執行說明:**

- 將 SilentMode 儲存為 0/1。GumpLinesResult 讀取此旗標：0 時，GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription 的非空結果也會顯示在文字視窗並開啟它；1 時，停用這項額外顯示。傳回的陣列不變。其他 Print、音效與伺服器訊息不受影響。

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
