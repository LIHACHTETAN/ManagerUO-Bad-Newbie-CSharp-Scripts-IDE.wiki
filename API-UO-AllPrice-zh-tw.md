# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

將商品放入供應商的庫存後啟用自動價格輸入。團隊本身不攜帶物品。首先開啟模式，然後拖曳項目。價格僅在相應的伺服器請求後發送。第二個參數過濾項目的TYPE。

## 完整語法

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## 參數

- `price` — 第一個參數是整個暴露的 item/堆疊的總價格，從 0 到 2147483647。 125表示價格為125。 0 - 明顯零價格（如果伺服器允許則免費），無需關閉。負值關閉此模式；建議使用不含參數的 UO.AllPrice()。
- `type` — 第二個可選參數是從0到65535的TYPE/Graphic，數字或hex字串，例如0x0EED。 0 或缺席 - 任何類型。 Serial 的項目和物件名稱不符。顏色未經過濾。

## 傳回值

Unit：無值。 Activate AllPrice 報告已開啟。 sent price 行報告發送的回應，而不是接受伺服器確認的價格。

## 行為

- 形式：UO.AllPrice()、UO.AllPrice(price)、UO.AllPrice(price,type)。在聊天中使用標準前綴：，allprice 125 0x0EED。對於密鑰，請使用 Basic Command。
- 此模式適用於後續傳輸，直至關閉。在納入/轉移之前已待處理的價格請求不會自動填寫。不回應供應商/商店重命名請求。
- 要求容器屬於另一個客戶端已知的角色/NPC。管理供應商的權利和價格的可接受性由伺服器檢查。角色的常規背包、地上的箱子和土地不會自動定價。
- 對於標準供應商，無論客戶使用何種語言，都會識別價格請求 cliloc 1043303。也支援以Type in a price、Enter a price、Enter the price開頭的系統文字提示，輸入價格或輸入價格。留下未知邀請以供手動回應。
- 支援 ASCII 和 Unicode 伺服器請求。如果邀請未在 10 秒內到達，則延遲回覆將被取消。在批量傳輸期間，佇列也會停止。已發送的回覆將不會被撤回。
- 另一件 TYPE 的商品沒有定價。如果啟用MassMove，則下次提交等待價格請求被處理；未知或不適當的請求會停止佇列以避免混淆項目。
- AllPrice() 清除掛單價格並關閉此模式。 TerminateAll()、退出、死亡或換牌也會重置自動價格。此命令不會更改已列出產品的價格。

### 內部函數：參數、狀態與實際實現

下面是實際的 C# 方法和該指令的可執行分支。 BASIC呼叫使用上面的參數約定；C#-名稱用於檢查實作情況，不是附加的 UO-指令。

#### 1. ExecuteLegacyManualAlias

將商品放入供應商的庫存後啟用自動價格輸入。團隊本身不攜帶物品。首先開啟模式，然後拖曳項目。價格僅在相應的伺服器請求後發送。第二個參數過濾器 TYPE 主題。這個階段他們被稱為 `AllPrice`。形狀： UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type）。在使用標準前綴的聊天中： ,allprice 125 0x0EED。對於關鍵用途 Basic Command。此模式適用於後續傳輸，直至關閉。在納入/轉移之前已待處理的價格請求不會自動填寫。不回應供應商/商店重命名請求。要求容器屬於客戶端已知的另一個角色/NPC。管理供應商的權利和價格的可接受性由伺服器檢查。角色的常規背包、地上的箱子和土地不會自動定價。對於標準供應商，價格請求得到認可 cliloc 1043303 無論客戶的語言如何。系統文字提示開頭為 Type in a price, Enter a price, Enter the price，輸入價格或輸入價格。留下未知邀請以供手動回應。支援 ASCII 和 Unicode 伺服器請求。如果邀請函尚未送達 10 秒，延遲響應被取消。在批量傳輸期間，佇列也會停止。已發送的回覆將不會被撤回。另一個的主題 TYPE 沒有得到價格。如果啟用 MassMove，下一批貨正在等待價格請求處理；未知或不適當的請求會停止隊列以避免混淆項目。 AllPrice() 清除掛單價格並關閉此模式。 TerminateAll()、退出、死亡或換卡也會重置自動價格。此命令不會更改已列出產品的價格。

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

專案來源: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 功能 `ExecuteLegacyManualAlias`.

#### 2. AllPrice

`AllPrice` 方法執行客戶端實現的以下部分；它的參數和結果分支在原始程式碼中可見。

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

專案來源: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 功能 `AllPrice`.

外部指令結果：Unit：無值。 Activate AllPrice 報告已開啟。 sent price 行報告發送的回應，而不是接受伺服器確認的價格。


## 範例

### 任何類型的後續商品均價

```vb
# 任何類型的後續商品均價
#
# 將商品放入供應商的庫存後啟用自動價格輸入。團隊本身不攜帶物品。首先開啟模式，然後拖曳項目。價格僅在相應的伺服器請求後發送。第二個參數過濾項目的TYPE。
#
# Unit：無值。 Activate AllPrice 報告已開啟。 sent price 行報告發送的回應，而不是接受伺服器確認的價格。

# price=125 - 每個 item 的整體價格。 type缺失：任何類型都適用。
# 啟動後，手動將商品新增至供應商的庫存。客戶將以 125 回應價格請求。每個後續項目都會收到相同的價格，直到它關閉。
# Print 只類似動作；此過程本身不傳送任何內容。

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**參數與執行說明:**

- price=125 - 每個 item 的整體價格。 type缺失：任何類型都適用。
- 啟動後，手動將商品新增至供應商的庫存。客戶將以 125 回應價格請求。每個後續項目都會收到相同的價格，直到它關閉。
- Print 只類似動作；此過程本身不傳送任何內容。

### 僅針對給定類型自動定價

```vb
# 僅針對給定類型自動定價
#
# 將商品放入供應商的庫存後啟用自動價格輸入。團隊本身不攜帶物品。首先開啟模式，然後拖曳項目。價格僅在相應的伺服器請求後發送。第二個參數過濾項目的TYPE。
#
# Unit：無值。 Activate AllPrice 報告已開啟。 sent price 行報告發送的回應，而不是接受伺服器確認的價格。

# salePrice 傳輸為 price=250。 itemType 被傳輸為 type=0x0F7A，而不是單獨產品的 serial。
# 價格 250 是指展示的整個堆疊。該命令不會將價格乘以其中的單位數量。
# 其他類型仍然沒有自動回應。對於他們，請手動輸入價格或使用不同的過濾器包含 AllPrice。

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**參數與執行說明:**

- salePrice 傳輸為 price=250。 itemType 被傳輸為 type=0x0F7A，而不是單獨產品的 serial。
- 價格 250 是指展示的整個堆疊。該命令不會將價格乘以其中的單位數量。
- 其他類型仍然沒有自動回應。對於他們，請手動輸入價格或使用不同的過濾器包含 AllPrice。

### 明確免費展示物品

```vb
# 明確免費展示物品
#
# 將商品放入供應商的庫存後啟用自動價格輸入。團隊本身不攜帶物品。首先開啟模式，然後拖曳項目。價格僅在相應的伺服器請求後發送。第二個參數過濾項目的TYPE。
#
# Unit：無值。 Activate AllPrice 報告已開啟。 sent price 行報告發送的回應，而不是接受伺服器確認的價格。

# price=0 — 將字串 0 作為價格傳送到伺服器。這並不是取消對話或關閉。
# type=0x0F7A 將免費價格限制為該類型。免費銷售的行為取決於伺服器規則。

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**參數與執行說明:**

- price=0 — 將字串 0 作為價格傳送到伺服器。這並不是取消對話或關閉。
- type=0x0F7A 將免費價格限制為該類型。免費銷售的行為取決於伺服器規則。

### 停用自動定價

```vb
# 停用自動定價
#
# 將商品放入供應商的庫存後啟用自動價格輸入。團隊本身不攜帶物品。首先開啟模式，然後拖曳項目。價格僅在相應的伺服器請求後發送。第二個參數過濾項目的TYPE。
#
# Unit：無值。 Activate AllPrice 報告已開啟。 sent price 行報告發送的回應，而不是接受伺服器確認的價格。

# 無參數：模式關閉並刪除待處理的回應。
# 伺服器已經設定的價格不會改變。用戶自己填寫下一個價格請求。

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**參數與執行說明:**

- 無參數：模式關閉並刪除待處理的回應。
- 伺服器已經設定的價格不會改變。用戶自己填寫下一個價格請求。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
