# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過ID刪除用戶static記錄。

## 完整語法

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## 參數

- `ID` — Integer ID，返回AddUserStatic；不是 graphic/type。

## 傳回值

Integer Boolean：1 - 條目已刪除，0 - ID 遺失。

## 行為

- 首先state.UserStatics.Remove；只有當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。
- 本機自訂幾何體將從目前狀態中刪除。伺服器項目和其他ID不變。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

透過ID刪除用戶static記錄。

首先state.UserStatics.Remove；只有當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

首先state.UserStatics.Remove；只有當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。

Integer Boolean：1 - 條目已刪除，0 - ID 遺失。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `RemoveUserStatic`.

本機自訂幾何體將從目前狀態中刪除。伺服器項目和其他ID不變。


## 範例

### 直接來電

```vb
# 直接來電
#
# 透過ID刪除用戶static記錄。
#
# Integer Boolean：1 - 條目已刪除，0 - ID 遺失。

Sub Main()
    # 透過ID刪除用戶static記錄。

    # 透過ID刪除用戶static記錄。
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**參數與執行說明:**

- 透過ID刪除用戶static記錄。

### 顯式選項

```vb
# 顯式選項
#
# 透過ID刪除用戶static記錄。
#
# Integer Boolean：1 - 條目已刪除，0 - ID 遺失。

Sub Main()
    # 首先state.UserStatics.Remove；僅當刪除成功時調用
    # bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。

    # 首先state.UserStatics.Remove；只有當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**參數與執行說明:**

- 首先state.UserStatics.Remove；只有當刪除成功時，才會呼叫bridge.RemoveUserStatic(id)。刪除不適用於標準靜態地圖檔。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 透過ID刪除用戶static記錄。
#
# Integer Boolean：1 - 條目已刪除，0 - ID 遺失。

Sub Main()
    # 本機自訂幾何體將從目前狀態中刪除。伺服器項目和
    # 其他ID不變。

    # 本機自訂幾何體將從目前狀態中刪除。伺服器項目和其他ID不變。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**參數與執行說明:**

- 本機自訂幾何體將從目前狀態中刪除。伺服器項目和其他ID不變。

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
