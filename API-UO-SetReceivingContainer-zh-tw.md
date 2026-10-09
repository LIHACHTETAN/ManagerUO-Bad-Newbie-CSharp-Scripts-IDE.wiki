# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

指定未來 Grab 的接收容器。

## 完整語法

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## 參數

- `id` — 可選 serial/別名。 "my"/"backpack" - 目前背包。正值 ID 被儲存而不檢查是否存在；0/負數/無參數清除設定。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 允許使用字串 GetObject，特殊 my/backpack 除外。 Bridge.SetReceivingContainer 分配 State.ReceivingContainer。此呼叫不會傳輸該項目。
- 通關後，Grab使用了一個沒有明確目的的背包。正值 ID 本身並不確認容器已載入或可供伺服器存取。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetReceivingContainer

指定未來 Grab 的接收容器。

允許使用字串 GetObject，特殊 my/backpack 除外。 Bridge.SetReceivingContainer 分配 State.ReceivingContainer。此呼叫不會傳輸該項目。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetReceivingContainer`.

#### 2. SetReceivingContainer

允許使用字串 GetObject，特殊 my/backpack 除外。 Bridge.SetReceivingContainer 分配 State.ReceivingContainer。此呼叫不會傳輸該項目。

通關後，Grab使用了一個沒有明確目的的背包。正值 ID 本身並不確認容器已載入或可供伺服器存取。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

通關後，Grab使用了一個沒有明確目的的背包。正值 ID 本身並不確認容器已載入或可供伺服器存取。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UnsetReceivingContainer`.

通關後，Grab使用了一個沒有明確目的的背包。正值 ID 本身並不確認容器已載入或可供伺服器存取。


## 範例

### 直接來電

```vb
# 直接來電
#
# 指定未來 Grab 的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 指定未來 Grab 的接收容器。

    # 指定未來 Grab 的接收容器。
    UO.SetReceivingContainer("backpack")
End Sub
```

**參數與執行說明:**

- 指定未來 Grab 的接收容器。

### 顯式選項

```vb
# 顯式選項
#
# 指定未來 Grab 的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 允許使用字串 GetObject，特殊 my/backpack 除外。 Bridge.SetReceivingContainer
    # 分配 State.ReceivingContainer。此呼叫不會傳輸該項目。

    # 允許使用字串 GetObject，特殊 my/backpack 除外。 Bridge.SetReceivingContainer 分配 State.ReceivingContainer。此呼叫不會傳輸該項目。
    UO.SetReceivingContainer()
End Sub
```

**參數與執行說明:**

- 允許使用字串 GetObject，特殊 my/backpack 除外。 Bridge.SetReceivingContainer 分配 State.ReceivingContainer。此呼叫不會傳輸該項目。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 指定未來 Grab 的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 通關後，Grab使用了一個沒有明確目的的背包。正 ID 本身不是
    # 確認容器已載入或可供伺服器存取。

    # 通關後，Grab使用了一個沒有明確目的的背包。正值 ID 本身並不確認容器已載入或可供伺服器存取。
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**參數與執行說明:**

- 通關後，Grab使用了一個沒有明確目的的背包。正值 ID 本身並不確認容器已載入或可供伺服器存取。

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
