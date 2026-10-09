# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在換衣服請求之間設定暫停。

## 完整語法

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## 參數

- `delayms` — Integer，毫秒。值僅限於 10..10000（含）。

## 傳回值

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

## 行為

- SetDressSpeed 保存 state.DressSpeed = max(10, min(10000, delayms))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。
- 小於 10 的值變成 10，大於 10000 的值變成 10000。團隊不穿脫物品。
- 一般客戶端 host 的這些狀態資料來自 manager.GetPersistentState，同一世界/設定檔的腳本、聊天與巨集共用，並非單一腳本私有。另一行程或明確獨立的 InjectionRuntimeState 使用其他狀態。載入或清理設定檔可能替換它；儲存的 serial 仍須驗證目前世界是否已載入該物件。

### 內部函數：從呼叫到結果

以下步驟說明了該團隊的實際專案方法和資料流程。腳本函數在範例中定義。

#### 1. SetDressSpeed

在換衣服請求之間設定暫停。

Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `SetDressSpeed`.

小於 10 的值變成 10，大於 10000 的值變成 10000。團隊不穿脫物品。


## 範例

### 直接來電

```vb
# 直接來電
#
# 在換衣服請求之間設定暫停。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 在換衣服請求之間設定暫停。

    # 在換衣服請求之間設定暫停。
    UO.SetDressSpeed(250)
End Sub
```

**參數與執行說明:**

- 在換衣服請求之間設定暫停。

### 顯式選項

```vb
# 顯式選項
#
# 在換衣服請求之間設定暫停。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # SetDressSpeed 保存 state.DressSpeed = max(10, min(10000, delayms))。他們利用這一點
    # 保存集的操作；伺服器允許的操作速度不會改變。

    # SetDressSpeed 保存 state.DressSpeed = max(10, min(10000, delayms))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**參數與執行說明:**

- SetDressSpeed 保存 state.DressSpeed = max(10, min(10000, delayms))。保存集的操作利用了這一點；伺服器允許的操作速度不會改變。

### 完整的輔助功能

```vb
# 完整的輔助功能
#
# 在換衣服請求之間設定暫停。
#
# Unit - 無值。使用單獨的線路撥打電話；完成並不確認伺服器的操作。

Sub Main()
    # 小於 10 的值變成 10，大於 10000 的值變成 10000。團隊不穿不脫
    # 項目。

    # 小於 10 的值變成 10，大於 10000 的值變成 10000。團隊不穿脫物品。
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**參數與執行說明:**

- 小於 10 的值變成 10，大於 10000 的值變成 10000。團隊不穿脫物品。

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
