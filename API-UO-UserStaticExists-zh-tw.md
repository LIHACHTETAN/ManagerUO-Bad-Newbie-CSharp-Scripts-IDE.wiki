# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

檢查用戶 static 記錄中是否存在 ID。

## 完整語法

```text
UO.UserStaticExists(id:Any) -> Integer
```

## 參數

- `id` — Integer ID AddUserStatic；不是 graphic/type 也不是 serial。

## 傳回值

Integer Boolean：1 - 金鑰在 state.UserStatics 中，0 - 遺失。

## 行為

- runtime字典中只檢查ContainsKey。不檢查地圖上物件的可見性、bridge 物件的成功創建以及伺服器世界。
- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. UserStaticExists

檢查用戶 static 記錄中是否存在 ID。

Integer Boolean：1 - 金鑰在 state.UserStatics 中，0 - 遺失。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UserStaticExists`.

讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。


## 範例

### 直接來電

```vb
# 直接來電
#
# 檢查用戶 static 記錄中是否存在 ID。
#
# Integer Boolean：1 - 金鑰在 state.UserStatics 中，0 - 遺失。

Sub Main()
    # 檢查用戶 static 記錄中是否存在 ID。

    # 檢查用戶 static 記錄中是否存在 ID。
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**參數與執行說明:**

- 檢查用戶 static 記錄中是否存在 ID。

### 顯式選項

```vb
# 顯式選項
#
# 檢查用戶 static 記錄中是否存在 ID。
#
# Integer Boolean：1 - 金鑰在 state.UserStatics 中，0 - 遺失。

Sub Main()
    # runtime字典中只檢查ContainsKey。地圖上的物件可見性，成功
    # bridge 物件創建和伺服器世界不被檢查。

    # runtime字典中只檢查ContainsKey。不檢查地圖上物件的可見性、bridge 物件的成功創建以及伺服器世界。
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**參數與執行說明:**

- runtime字典中只檢查ContainsKey。不檢查地圖上物件的可見性、bridge 物件的成功創建以及伺服器世界。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 檢查用戶 static 記錄中是否存在 ID。
#
# Integer Boolean：1 - 金鑰在 state.UserStatics 中，0 - 遺失。

Sub Main()
    # 讀取目前本地狀態。無包，target，自動更新；分開
    # 讀數可以看到不同的狀態。

    # 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**參數與執行說明:**

- 讀取目前本地狀態。無包，target，自動更新；個別讀取可能會看到不同的狀態。

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
