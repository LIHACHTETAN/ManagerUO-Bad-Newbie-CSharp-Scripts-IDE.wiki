# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

使用容器/對象，通常請求將其開啟。

## 完整語法

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## 參數

- `container` — 可選 serial/別名。預設為 bridge.LastTarget。此指令不檢查 IsContainer 或從屬關係。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- ExecuteLegacyManualAlias 呼叫 bridge.UseObject(Arg(0,bridge.LastTarget))。這是常規的 double-click 請求，而不是 Snooping 技能的單獨客戶端演算法。
- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. ExecuteLegacyManualAlias

使用容器/對象，通常請求將其開啟。

ExecuteLegacyManualAlias 呼叫 bridge.UseObject(Arg(0,bridge.LastTarget))。這是常規的 double-click 請求，而不是 Snooping 技能的單獨客戶端演算法。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias 呼叫 bridge.UseObject(Arg(0,bridge.LastTarget))。這是常規的 double-click 請求，而不是 Snooping 技能的單獨客戶端演算法。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `UseObject`.

Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。


## 範例

### 直接來電

```vb
# 直接來電
#
# 使用容器/對象，通常請求將其開啟。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 使用容器/對象，通常請求將其開啟。

    # 使用容器/對象，通常請求將其開啟。
    UO.Snoop()
End Sub
```

**參數與執行說明:**

- 使用容器/對象，通常請求將其開啟。

### 顯式選項

```vb
# 顯式選項
#
# 使用容器/對象，通常請求將其開啟。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # ExecuteLegacyManualAlias 呼叫 bridge.UseObject(Arg(0,bridge.LastTarget))。這是正常的
    # double-click 是一個請求，而不是 Snooping 技能的單獨客戶端演算法。

    # ExecuteLegacyManualAlias 呼叫 bridge.UseObject(Arg(0,bridge.LastTarget))。這是常規的 double-click 請求，而不是 Snooping 技能的單獨客戶端演算法。
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**參數與執行說明:**

- ExecuteLegacyManualAlias 呼叫 bridge.UseObject(Arg(0,bridge.LastTarget))。這是常規的 double-click 請求，而不是 Snooping 技能的單獨客戶端演算法。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 使用容器/對象，通常請求將其開啟。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # Bridge 在遊戲串流上發送請求。伺服器規則適用；內建等待
    # 沒有確認。

    # Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**參數與執行說明:**

- Bridge 在遊戲串流上發送請求。伺服器規則適用；沒有內建的等待確認。

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
