# UO.UseOtherPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。

## 完整語法

```text
UO.UseOtherPaperdollScroll(ObjID:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ObjID 指的是字符，而不是 ID 滾動按鈕。這個呼叫不會讀取paperdoll結構，也不會等待它被開啟。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteClientApiCompatibility

使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。

ObjID 指的是字符，而不是 ID 滾動按鈕。這個呼叫不會讀取paperdoll結構，也不會等待它被開啟。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteClientApiCompatibility`.

#### 2. UseObject

ObjID 指的是字符，而不是 ID 滾動按鈕。這個呼叫不會讀取paperdoll結構，也不會等待它被開啟。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。

    # 使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**參數與執行說明:**

- 使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。

### 顯式選項

```vb
# 顯式選項
#
# 使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ObjID 指的是字符，而不是 ID 滾動按鈕。此呼叫不會讀取結構體 paperdoll 並且
    # 不等它打開。

    # ObjID 指的是字符，而不是 ID 滾動按鈕。這個呼叫不會讀取paperdoll結構，也不會等待它被開啟。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**參數與執行說明:**

- ObjID 指的是字符，而不是 ID 滾動按鈕。這個呼叫不會讀取paperdoll結構，也不會等待它被開啟。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 使用指定的serial到bridge.UseObject，通常會解鎖paperdoll字元。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists 只檢查本地物件載入
    If UO.Exists(id) Then
        UO.UseOtherPaperdollScroll(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-UseOtherPaperdollScroll) · [en](API-UO-UseOtherPaperdollScroll-en) · [uk](API-UO-UseOtherPaperdollScroll-uk) · [de](API-UO-UseOtherPaperdollScroll-de) · [fr](API-UO-UseOtherPaperdollScroll-fr) · [it](API-UO-UseOtherPaperdollScroll-it) · [es](API-UO-UseOtherPaperdollScroll-es) · [zh-tw](API-UO-UseOtherPaperdollScroll-zh-tw) · [ja](API-UO-UseOtherPaperdollScroll-ja) · [ko](API-UO-UseOtherPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
