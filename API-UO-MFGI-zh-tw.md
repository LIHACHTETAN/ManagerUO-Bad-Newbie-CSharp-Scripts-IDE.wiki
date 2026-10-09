# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

列印目前搜尋結果清單。

## 完整語法

```text
UO.MFGI() -> Unit
```

## 參數

沒有參數。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並將各行與分隔符號 " | " 連接起來。不執行新的搜尋；空列表給出空字串。
- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

列印目前搜尋結果清單。

ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並將各行與分隔符號 " | " 連接起來。不執行新的搜尋；空列表給出空字串。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並將各行與分隔符號 " | " 連接起來。不執行新的搜尋；空列表給出空字串。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `GetFoundItems`.

僅修改或顯示指定的本機資料。該命令沒有伺服器確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 列印目前搜尋結果清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 列印目前搜尋結果清單。

    # 列印目前搜尋結果清單。
    UO.MFGI()
End Sub
```

**參數與執行說明:**

- 列印目前搜尋結果清單。

### 顯式選項

```vb
# 顯式選項
#
# 列印目前搜尋結果清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX 並
    # 使用分隔符號 " | " 連接行。不執行新的搜尋；空列表給出空
    # 線。

    # ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並將各行與分隔符號 " | " 連接起來。不執行新的搜尋；空列表給出空字串。
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 讀取 GetFoundItems，將每個 serial 格式化為 0xXXXXXXXX，並將各行與分隔符號 " | " 連接起來。不執行新的搜尋；空列表給出空字串。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 列印目前搜尋結果清單。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 僅修改或顯示指定的本機資料。伺服器確認從這裡
    # 沒有團隊。

    # 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**參數與執行說明:**

- 僅修改或顯示指定的本機資料。該命令沒有伺服器確認。

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
