# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀取已儲存的使用者 static 記錄。

## 完整語法

```text
UO.GetUserStatic(id:Any) -> String
```

## 參數

- `id` — Integer ID，收到AddUserStatic；不是全世界的graphic/type，也不是serial。

## 傳回值

String－已儲存的序列化記錄；未知的 ID 給出一個空字串。

## 行為

- state.UserStatics.TryGetValue 傳回字串而不解析它。幾何符號-"graphic|x|y|z|hue|map"；舊的文字條目可能是不同的文字。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetUserStatic

讀取已儲存的使用者 static 記錄。

String－已儲存的序列化記錄；未知的 ID 給出一個空字串。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetUserStatic`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀取已儲存的使用者 static 記錄。
#
# String－已儲存的序列化記錄；未知的 ID 給出一個空字串。

Sub Main()
    # 讀取已儲存的使用者 static 記錄。

    # 讀取已儲存的使用者 static 記錄。
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**參數與執行說明:**

- 讀取已儲存的使用者 static 記錄。

### 顯式選項

```vb
# 顯式選項
#
# 讀取已儲存的使用者 static 記錄。
#
# String－已儲存的序列化記錄；未知的 ID 給出一個空字串。

Sub Main()
    # state.UserStatics.TryGetValue 傳回字串而不解析它。幾何符號 -
    # "graphic|x|y|z|hue|map";舊的文字條目可能是不同的文字。

    # state.UserStatics.TryGetValue 傳回字串而不解析它。幾何符號-"graphic|x|y|z|hue|map"；舊的文字條目可能是不同的文字。
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**參數與執行說明:**

- state.UserStatics.TryGetValue 傳回字串而不解析它。幾何符號-"graphic|x|y|z|hue|map"；舊的文字條目可能是不同的文字。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀取已儲存的使用者 static 記錄。
#
# String－已儲存的序列化記錄；未知的 ID 給出一個空字串。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
