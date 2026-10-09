# UO.UserObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是名稱 graphic/type。

## 完整語法

```text
UO.UserObject(serialOrName:Any) -> Unit
```

## 參數

- `id` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `ObjID` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。
- `serialOrName` — Serial/ID 物件：Integer、數字/hex 字串或已建立的別名，例如 "lasttarget"。這不是 graphic/type。在採取行動之前檢查裝載的物體。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- 使用路徑與UO.UseWorldObject相同。此指令不會建立自訂對象，也不會新增名稱 AddObject。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. UserObject

透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是名稱 graphic/type。

使用路徑與UO.UseWorldObject相同。此指令不會建立自訂對象，也不會新增名稱 AddObject。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `UserObject`.

#### 2. UseObject

使用路徑與UO.UseWorldObject相同。此指令不會建立自訂對象，也不會新增名稱 AddObject。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是
# 名稱 graphic/type。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是
    # 名稱 graphic/type。

    # 透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是名稱 graphic/type。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**參數與執行說明:**

- 透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是名稱 graphic/type。

### 顯式選項

```vb
# 顯式選項
#
# 透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是
# 名稱 graphic/type。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 使用路徑與UO.UseWorldObject相同。該命令不會建立自訂對象，並且
    # 不添加名稱 AddObject。

    # 使用路徑與UO.UseWorldObject相同。此指令不會建立自訂對象，也不會新增名稱 AddObject。
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.UserObject(id)
    End If
End Sub
```

**參數與執行說明:**

- 使用路徑與UO.UseWorldObject相同。此指令不會建立自訂對象，也不會新增名稱 AddObject。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 透過GetObject解析serialOrName並呼叫UseObject。字串名稱是物件別名，而不是
# 名稱 graphic/type。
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
        UO.UserObject(id)
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-UserObject) · [en](API-UO-UserObject-en) · [uk](API-UO-UserObject-uk) · [de](API-UO-UserObject-de) · [fr](API-UO-UserObject-fr) · [it](API-UO-UserObject-it) · [es](API-UO-UserObject-es) · [zh-tw](API-UO-UserObject-zh-tw) · [ja](API-UO-UserObject-ja) · [ko](API-UO-UserObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
