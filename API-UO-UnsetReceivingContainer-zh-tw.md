# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除保存的接收容器。

## 完整語法

```text
UO.UnsetReceivingContainer() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- UnsetReceivingContainer 賦值為 ReceivingContainer=0。隨後的Grab使用了一個沒有明確用途的背包。物品不會轉移。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. UnsetReceivingContainer

清除保存的接收容器。

UnsetReceivingContainer 賦值為 ReceivingContainer=0。隨後的Grab使用了一個沒有明確用途的背包。物品不會轉移。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer 賦值為 ReceivingContainer=0。隨後的Grab使用了一個沒有明確用途的背包。物品不會轉移。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UnsetReceivingContainer`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 清除保存的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 清除保存的接收容器。

    # 清除保存的接收容器。
    UO.UnsetReceivingContainer()
End Sub
```

**參數與執行說明:**

- 清除保存的接收容器。

### 顯式選項

```vb
# 顯式選項
#
# 清除保存的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # UnsetReceivingContainer 賦值為 ReceivingContainer=0。後續Grab無顯式
    # 目的地使用背包。物品不會轉移。

    # UnsetReceivingContainer 賦值為 ReceivingContainer=0。隨後的Grab使用了一個沒有明確用途的背包。物品不會轉移。
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**參數與執行說明:**

- UnsetReceivingContainer 賦值為 ReceivingContainer=0。隨後的Grab使用了一個沒有明確用途的背包。物品不會轉移。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 清除保存的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
