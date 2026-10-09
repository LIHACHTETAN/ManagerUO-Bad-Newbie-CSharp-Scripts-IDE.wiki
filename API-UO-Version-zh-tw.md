# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印產品名稱和版本 runtime。

## 完整語法

```text
UO.Version() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 透過 SystemMessage 輸出 bridge.RuntimeProductName 和 bridge.RuntimeProductVersion。這是一個日誌字串，而不是傳回的版本號。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

列印產品名稱和版本 runtime。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 列印產品名稱和版本 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 列印產品名稱和版本 runtime。

    # 列印產品名稱和版本 runtime。
    UO.Version()
End Sub
```

**參數與執行說明:**

- 列印產品名稱和版本 runtime。

### 顯式選項

```vb
# 顯式選項
#
# 列印產品名稱和版本 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 輸出 bridge.RuntimeProductName 和 bridge.RuntimeProductVersion
    # 通過 SystemMessage。這是一個日誌字串，而不是傳回的版本號。

    # ExecuteLegacyManualAlias 透過 SystemMessage 輸出 bridge.RuntimeProductName 和 bridge.RuntimeProductVersion。這是一個日誌字串，而不是傳回的版本號。
    UO.Version()
    UO.Help()
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 透過 SystemMessage 輸出 bridge.RuntimeProductName 和 bridge.RuntimeProductVersion。這是一個日誌字串，而不是傳回的版本號。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 列印產品名稱和版本 runtime。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
