# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

最多可註冊 3 個一次性 menu hooks。

## 完整語法

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## 參數

- `prompt` — 標頭模板行 server menu。對在訂單頭、元素中傳遞。
- `MenuCaption` — 標頭模板行 server menu。對在訂單頭、元素中傳遞。
- `prompt1` — 標頭模板行 server menu。對在訂單頭、元素中傳遞。
- `prompt2` — 標頭模板行 server menu。對在訂單頭、元素中傳遞。
- `prompt3` — 標頭模板行 server menu。對在訂單頭、元素中傳遞。
- `choice` — 相應標題的元素選擇行。不是普通 gump 的 ID 按鈕。
- `ElementCaption` — 相應標題的元素選擇行。不是普通 gump 的 ID 按鈕。
- `choice1` — 相應標題的元素選擇行。不是普通 gump 的 ID 按鈕。
- `choice2` — 相應標題的元素選擇行。不是普通 gump 的 ID 按鈕。
- `choice3` — 相應標題的元素選擇行。不是普通 gump 的 ID 按鈕。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 每對傳輸 _manager.AddMenuHook(prompt、choice、false)。註冊形式為 2/4/6 參數。 false表示一次性hook；AutoMenu/二參數 VendorMenu 使用常數 hook。
- 在選單出現之前不會阻止腳本。 Hook是經理用適當的選單度過的；伺服器執行的結果不回傳。要獲得選單，請使用 WaitingMenu，對於 hooks - MenuHookPresent。
- menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. WaitMenu

最多可註冊 3 個一次性 menu hooks。

每對傳輸 _manager.AddMenuHook(prompt、choice、false)。註冊形式為 2/4/6 參數。 false表示一次性hook；AutoMenu/二參數 VendorMenu 使用常數 hook。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `WaitMenu`.

#### 2. WaitMenu

每對傳輸 _manager.AddMenuHook(prompt、choice、false)。註冊形式為 2/4/6 參數。 false表示一次性hook；AutoMenu/二參數 VendorMenu 使用常數 hook。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `WaitMenu`.

#### 3. ProcessMenuHooks

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

專案來源: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 功能 `TrySelectYokoItem`.

#### 5. Select

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

專案來源: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 功能 `Select`.

在選單出現之前不會阻止腳本。 Hook是經理用適當的選單度過的；伺服器執行的結果不回傳。要獲得選單，請使用 WaitingMenu，對於 hooks - MenuHookPresent。


## 範例

### 直接來電

```vb
# 直接來電
#
# 最多可註冊 3 個一次性 menu hooks。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 最多可註冊 3 個一次性 menu hooks。

    # 最多可註冊 3 個一次性 menu hooks。
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**參數與執行說明:**

- 最多可註冊 3 個一次性 menu hooks。

### 顯式選項

```vb
# 顯式選項
#
# 最多可註冊 3 個一次性 menu hooks。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 每對傳輸 _manager.AddMenuHook(prompt、choice、false)。報名表 -
    # 2/4/6 參數。 false 表示一次性 hook；AutoMenu/二元VendorMenu
    # 使用常數 hook。

    # 每對傳輸 _manager.AddMenuHook(prompt、choice、false)。註冊形式為 2/4/6 參數。 false表示一次性hook；AutoMenu/二參數 VendorMenu 使用常數 hook。
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**參數與執行說明:**

- 每對傳輸 _manager.AddMenuHook(prompt、choice、false)。註冊形式為 2/4/6 參數。 false表示一次性hook；AutoMenu/二參數 VendorMenu 使用常數 hook。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 最多可註冊 3 個一次性 menu hooks。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在選單出現之前不會阻止腳本。 Hook是經理用合適的菜單度過的；
    # 伺服器執行的結果不回傳。要獲得選單，請使用 WaitingMenu，例如
    # hooks — MenuHookPresent.

    # 在選單出現之前不會阻止腳本。 Hook是經理用適當的選單度過的；伺服器執行的結果不回傳。要獲得選單，請使用 WaitingMenu，對於 hooks - MenuHookPresent。
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**參數與執行說明:**

- 在選單出現之前不會阻止腳本。 Hook是經理用適當的選單度過的；伺服器執行的結果不回傳。要獲得選單，請使用 WaitingMenu，對於 hooks - MenuHookPresent。

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
