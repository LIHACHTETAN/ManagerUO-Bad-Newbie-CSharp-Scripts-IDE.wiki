# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印本地貿易線路清單。

## 完整語法

```text
UO.Shop() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 讀取 bridge.GetShopList 並透過 " | " 連接各行以獲得 SystemMessage。賣家菜單打不開，買/賣不進行。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

列印本地貿易線路清單。

ExecuteLegacyManualAlias 讀取 bridge.GetShopList 並透過 " | " 連接各行以獲得 SystemMessage。賣家菜單打不開，買/賣不進行。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias 讀取 bridge.GetShopList 並透過 " | " 連接各行以獲得 SystemMessage。賣家菜單打不開，買/賣不進行。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetShopList`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 列印本地貿易線路清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 列印本地貿易線路清單。

    # 列印本地貿易線路清單。
    UO.Shop()
End Sub
```

**參數與執行說明:**

- 列印本地貿易線路清單。

### 顯式選項

```vb
# 顯式選項
#
# 列印本地貿易線路清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 讀取 bridge.GetShopList 並透過 " | " 連接各行
    # SystemMessage。賣家菜單打不開，買/賣不進行。

    # ExecuteLegacyManualAlias 讀取 bridge.GetShopList 並透過 " | " 連接各行以獲得 SystemMessage。賣家菜單打不開，買/賣不進行。
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 讀取 bridge.GetShopList 並透過 " | " 連接各行以獲得 SystemMessage。賣家菜單打不開，買/賣不進行。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 列印本地貿易線路清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
