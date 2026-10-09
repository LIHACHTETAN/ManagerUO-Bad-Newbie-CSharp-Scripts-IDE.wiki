# UO.WaitGumpCheck

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

最多更改目前 gump 的三個 checkbox 欄位。

## 完整語法

```text
UO.WaitGumpCheck(index:Any, state:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any, index3:Any, state3:Any) -> Unit
```

## 參數

- `index` — Integer ID 元素或零索引，如 SetGump。參數成對出現：selector、value。
- `index2` — Integer ID 元素或零索引，如 SetGump。參數成對出現：selector、value。
- `index3` — Integer ID 元素或零索引，如 SetGump。參數成對出現：selector、value。
- `state` — 透過 ToString 的欄位值。 Checkbox包括"checked"/"true"/非零數；textentry 接受文字。
- `text` — 透過 ToString 的欄位值。 Checkbox包括"checked"/"true"/非零數；textentry 接受文字。
- `state2` — 透過 ToString 的欄位值。 Checkbox包括"checked"/"true"/非零數；textentry 接受文字。
- `text2` — 透過 ToString 的欄位值。 Checkbox包括"checked"/"true"/非零數；textentry 接受文字。
- `state3` — 透過 ToString 的欄位值。 Checkbox包括"checked"/"true"/非零數；textentry 接受文字。
- `text3` — 透過 ToString 的欄位值。 Checkbox包括"checked"/"true"/非零數；textentry 接受文字。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", selector, value)。所有註冊形式均為 2、4 或 6 參數。
- Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。如果缺少字段，則會顯示錯誤。不發送按鈕響應。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

最多更改目前 gump 的三個 checkbox 欄位。

ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", selector, value)。所有註冊形式均為 2、4 或 6 參數。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", selector, value)。所有註冊形式均為 2、4 或 6 參數。

Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。如果缺少字段，則會顯示錯誤。不發送按鈕響應。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。如果缺少字段，則會顯示錯誤。不發送按鈕響應。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `TrySetGumpValueUnsafe`.

Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。如果缺少字段，則會顯示錯誤。不發送按鈕響應。


## 範例

### 直接來電

```vb
# 直接來電
#
# 最多更改目前 gump 的三個 checkbox 欄位。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 最多更改目前 gump 的三個 checkbox 欄位。

    # 最多更改目前 gump 的三個 checkbox 欄位。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1)
    End If
End Sub
```

**參數與執行說明:**

- 最多更改目前 gump 的三個 checkbox 欄位。

### 顯式選項

```vb
# 顯式選項
#
# 最多更改目前 gump 的三個 checkbox 欄位。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 成對地遍歷參數並呼叫 SetGumpValue(-1,
    # "checkbox"、selector、value）。所有註冊形式均為 2、4 或 6 參數。

    # ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", selector, value)。所有註冊形式均為 2、4 或 6 參數。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0)
    End If
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 成對地遍歷參數並為每個參數呼叫 SetGumpValue(-1, "checkbox", selector, value)。所有註冊形式均為 2、4 或 6 參數。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 最多更改目前 gump 的三個 checkbox 欄位。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。當
    # 如果缺少字段，則會顯示錯誤。不發送按鈕響應。

    # Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。如果缺少字段，則會顯示錯誤。不發送按鈕響應。
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0, 2, 1)
    End If
End Sub
```

**參數與執行說明:**

- Wait 這個名字並不意味著等待：未來的 gump 沒有阻塞，也沒有隊列。如果缺少字段，則會顯示錯誤。不發送按鈕響應。

---

[ru](API-UO-WaitGumpCheck) · [en](API-UO-WaitGumpCheck-en) · [uk](API-UO-WaitGumpCheck-uk) · [de](API-UO-WaitGumpCheck-de) · [fr](API-UO-WaitGumpCheck-fr) · [it](API-UO-WaitGumpCheck-it) · [es](API-UO-WaitGumpCheck-es) · [zh-tw](API-UO-WaitGumpCheck-zh-tw) · [ja](API-UO-WaitGumpCheck-ja) · [ko](API-UO-WaitGumpCheck-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
