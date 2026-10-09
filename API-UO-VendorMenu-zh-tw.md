# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用賣家或註冊永久menu hook。

## 完整語法

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## 參數

- `vendor` — 具有一個參數的形式：serial/賣方物件的別名。
- `menu` — 具有兩個參數的表單：標題和元素 menu，均為文字。這是一個不同的操作；第一個參數不是 serial。
- `choice` — 具有兩個參數的表單：標題和元素 menu，均為文字。這是一個不同的操作；第一個參數不是 serial。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 一個參數稱為 bridge.UseObject。這兩個參數呼叫 bridge.AddMenuHook(menu,choice,true)，其中 true 表示 hook 可迭代。
- 不會自動買進或賣出。選單的開啟和選擇由伺服器決定；已註冊的 hook 對以下適用選單有效，直到取消。
- menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

使用賣家或註冊永久menu hook。

一個參數稱為 bridge.UseObject。這兩個參數呼叫 bridge.AddMenuHook(menu,choice,true)，其中 true 表示 hook 可迭代。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

一個參數稱為 bridge.UseObject。這兩個參數呼叫 bridge.AddMenuHook(menu,choice,true)，其中 true 表示 hook 可迭代。

不會自動買進或賣出。選單的開啟和選擇由伺服器決定；已註冊的 hook 對以下適用選單有效，直到取消。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AddMenuHook`.

#### 3. UseObject

不會自動買進或賣出。選單的開啟和選擇由伺服器決定；已註冊的 hook 對以下適用選單有效，直到取消。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

#### 4. ProcessMenuHooks

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

專案來源: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 功能 `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

專案來源: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 功能 `TrySelectYokoItem`.

#### 6. Select

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

menu/choice 格式中，manager 選擇第一個標題包含 prompt 的選單，不區分大小寫；SessionMenu 同樣選擇第一個名稱包含 choice 的項目。空字串符合任何值；數值文字是名稱片段，不是索引。成功選取會傳送回覆並關閉本機選單。一次性 hook 只在成功後移除，持續性 hook 保留。

專案來源: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; 功能 `Select`.

不會自動買進或賣出。選單的開啟和選擇由伺服器決定；已註冊的 hook 對以下適用選單有效，直到取消。


## 範例

### 直接來電

```vb
# 直接來電
#
# 使用賣家或註冊永久menu hook。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 使用賣家或註冊永久menu hook。

    # 使用賣家或註冊永久menu hook。
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**參數與執行說明:**

- 使用賣家或註冊永久menu hook。

### 顯式選項

```vb
# 顯式選項
#
# 使用賣家或註冊永久menu hook。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 一個參數稱為 bridge.UseObject。兩個參數調用
    # bridge.AddMenuHook(menu,choice,true)，其中true表示可重複的hook。

    # 一個參數稱為 bridge.UseObject。這兩個參數呼叫 bridge.AddMenuHook(menu,choice,true)，其中 true 表示 hook 可迭代。
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**參數與執行說明:**

- 一個參數稱為 bridge.UseObject。這兩個參數呼叫 bridge.AddMenuHook(menu,choice,true)，其中 true 表示 hook 可迭代。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 使用賣家或註冊永久menu hook。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 不會自動買進或賣出。菜單的開啟和選擇由伺服器決定；
    # 註冊的 hook 對以下適用選單有效，直到取消。

    # 不會自動買進或賣出。選單的開啟和選擇由伺服器決定；已註冊的 hook 對以下適用選單有效，直到取消。
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**參數與執行說明:**

- 不會自動買進或賣出。選單的開啟和選擇由伺服器決定；已註冊的 hook 對以下適用選單有效，直到取消。

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
