# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

讀數為 state.UserStatics。

## 完整語法

```text
UO.GetUserStatics() -> Any
```

## 參數

沒有參數。

## 傳回值

Array 行 [id、serializedText]，依 id 排序。每個id - Integer，serializedText - String；空字典給出空數組。

## 行為

- 讀數為 state.UserStatics。幾何符號儲存為"graphic|x|y|z|hue|map"；較舊的 AddUserStatic 文字條目可能具有不同的格式。這些是本機使用者條目，並非所有靜態地圖。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. GetUserStatics

讀數為 state.UserStatics。

Array 行 [id、serializedText]，依 id 排序。每個id - Integer，serializedText - String；空字典給出空數組。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `GetUserStatics`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 讀數為 state.UserStatics。
#
# Array 行 [id、serializedText]，依 id 排序。每個 id - Integer、serializedText -
# String;空字典給出空數組。

Sub Main()
    # 讀數為 state.UserStatics。

    # 讀數為 state.UserStatics。
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**參數與執行說明:**

- 讀數為 state.UserStatics。

### 顯式選項

```vb
# 顯式選項
#
# 讀數為 state.UserStatics。
#
# Array 行 [id、serializedText]，依 id 排序。每個 id - Integer、serializedText -
# String;空字典給出空數組。

Sub Main()
    # 讀數為 state.UserStatics。幾何符號儲存為"graphic|x|y|z|hue|map"；老
    # AddUserStatic 文字條目可能具有不同的格式。這些是本地用戶
    # 記錄，並非所有靜態地圖。

    # 讀數為 state.UserStatics。幾何符號儲存為"graphic|x|y|z|hue|map"；較舊的 AddUserStatic 文字條目可能具有不同的格式。這些是本機使用者條目，並非所有靜態地圖。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**參數與執行說明:**

- 讀數為 state.UserStatics。幾何符號儲存為"graphic|x|y|z|hue|map"；較舊的 AddUserStatic 文字條目可能具有不同的格式。這些是本機使用者條目，並非所有靜態地圖。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 讀數為 state.UserStatics。
#
# Array 行 [id、serializedText]，依 id 排序。每個 id - Integer、serializedText -
# String;空字典給出空數組。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
