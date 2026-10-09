# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

顯示 Basic IDE 的本地提示。

## 完整語法

```text
UO.Help() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 透過 SystemMessage 列印一行關於 UO.*、設定的聊天前綴和 Options > Basic IDE > Manual。幫助請求不會發送到伺服器。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

顯示 Basic IDE 的本地提示。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 顯示 Basic IDE 的本地提示。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 顯示 Basic IDE 的本地提示。

    # 顯示 Basic IDE 的本地提示。
    UO.Help()
End Sub
```

**參數與執行說明:**

- 顯示 Basic IDE 的本地提示。

### 顯式選項

```vb
# 顯式選項
#
# 顯示 Basic IDE 的本地提示。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 列印一行關於 UO.*、設定的聊天前綴和 Options > Basic
    # IDE > Manual 通過 SystemMessage。幫助請求不會發送到伺服器。

    # ExecuteLegacyManualAlias 透過 SystemMessage 列印一行關於 UO.*、設定的聊天前綴和 Options > Basic IDE > Manual。幫助請求不會發送到伺服器。
    UO.Help()
    UO.OpenIDE()
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 透過 SystemMessage 列印一行關於 UO.*、設定的聊天前綴和 Options > Basic IDE > Manual。幫助請求不會發送到伺服器。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 顯示 Basic IDE 的本地提示。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
