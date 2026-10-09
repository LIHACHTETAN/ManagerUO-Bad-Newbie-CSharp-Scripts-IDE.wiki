# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將 serial 新增或刪除到正常搜尋忽略清單。

## 完整語法

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `stateValue` — 可選模式。數位0關閉，非零開啟。 "off"、"false"（不區分大小寫）和 "0" 行被關閉；任何其他行包括。沒有模式參數 - 新增。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- Ignore(id) 呼叫 bridge.Ignore(serial)，將 serial 加入到 State.IgnoredSerials。 Ignore(id,stateValue)選擇Ignore或Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。
- 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. Ignore

將 serial 新增或刪除到正常搜尋忽略清單。

Ignore(id) 呼叫 bridge.Ignore(serial)，將 serial 加入到 State.IgnoredSerials。 Ignore(id,stateValue)選擇Ignore或Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `Ignore`.

#### 2. Ignore

Ignore(id) 呼叫 bridge.Ignore(serial)，將 serial 加入到 State.IgnoredSerials。 Ignore(id,stateValue)選擇Ignore或Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。

這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Ignore`.

#### 3. Unignore

這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `Unignore`.

這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。


## 範例

### 直接來電

```vb
# 直接來電
#
# 將 serial 新增或刪除到正常搜尋忽略清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 將 serial 新增或刪除到正常搜尋忽略清單。

    # 將 serial 新增或刪除到正常搜尋忽略清單。
    UO.Ignore("lasttarget")
End Sub
```

**參數與執行說明:**

- 將 serial 新增或刪除到正常搜尋忽略清單。

### 顯式選項

```vb
# 顯式選項
#
# 將 serial 新增或刪除到正常搜尋忽略清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Ignore(id) 呼叫 bridge.Ignore(serial)，將 serial 加入到 State.IgnoredSerials。
    # Ignore(id,stateValue)選擇Ignore或Unignore。無法計算任何非空字串
    # true：列出的開關字單獨處理。

    # Ignore(id) 呼叫 bridge.Ignore(serial)，將 serial 加入到 State.IgnoredSerials。 Ignore(id,stateValue)選擇Ignore或Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。
    UO.Ignore("lasttarget", "off")
End Sub
```

**參數與執行說明:**

- Ignore(id) 呼叫 bridge.Ignore(serial)，將 serial 加入到 State.IgnoredSerials。 Ignore(id,stateValue)選擇Ignore或Unignore。任何非空字串都不能被視為 true：列出的轉義詞將單獨處理。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 將 serial 新增或刪除到正常搜尋忽略清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器
    # 是分開存放的。

    # 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**參數與執行說明:**

- 這是一個搜尋過濾器，而不是隱藏或刪除物件。 AddIgnoreList 類型的命名過濾器單獨儲存。

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
