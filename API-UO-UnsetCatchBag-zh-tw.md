# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

清除 Grab 的接收容器。

## 完整語法

```text
UO.UnsetCatchBag() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 UnsetReceivingContainer； bridge 賦值為 ReceivingContainer=0。後續的Grab則採用背包。這不是去除袋子。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

清除 Grab 的接收容器。

ExecuteLegacyManualAlias 呼叫 UnsetReceivingContainer； bridge 賦值為 ReceivingContainer=0。後續的Grab則採用背包。這不是去除袋子。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias 呼叫 UnsetReceivingContainer； bridge 賦值為 ReceivingContainer=0。後續的Grab則採用背包。這不是去除袋子。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UnsetReceivingContainer`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 清除 Grab 的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 清除 Grab 的接收容器。

    # 清除 Grab 的接收容器。
    UO.UnsetCatchBag()
End Sub
```

**參數與執行說明:**

- 清除 Grab 的接收容器。

### 顯式選項

```vb
# 顯式選項
#
# 清除 Grab 的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 UnsetReceivingContainer; bridge 賦值
    # ReceivingContainer=0。後續的Grab則採用了背包。這不是去除袋子。

    # ExecuteLegacyManualAlias 呼叫 UnsetReceivingContainer； bridge 賦值為 ReceivingContainer=0。後續的Grab則採用背包。這不是去除袋子。
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 UnsetReceivingContainer； bridge 賦值為 ReceivingContainer=0。後續的Grab則採用背包。這不是去除袋子。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 清除 Grab 的接收容器。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
