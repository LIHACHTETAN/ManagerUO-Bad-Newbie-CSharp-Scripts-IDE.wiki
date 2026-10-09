# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: zh-tw -->

在目前設定檔 Bad Newbie 的主清單 Default 中建立、更新或刪除自動購買規則。該命令配置 NPC 賣家報價的未來處理；她本人不發音buy/sell，不開店，不確認交易。完整程序：[商店列表](Shop-Lists)。

## 完整語法

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## 參數

- `type` — Graphic 產品 0..65535：例如 0x0F7A - Black Pearl、0x0F51 - 匕首。這不是 serial 供應商/物品或 body 字元。負數或大於 65535 的數將被拒絕。這裡0xFFFF是具體的graphic，並不是所有產品的遮罩。
- `color` — 乘積Hue：負數或0xFFFF-任；0 - 僅限未上漆的物品。對於精確的 hue，請使用 0..65534。請勿使用此範圍以外的顏色：正值將轉換為 ushort。預設-1。
- `quantity` — 每個商店收到的商品的單位數量，而不是堆疊數量，也不是背包中所需的餘額。正面僅限於65535。 0/負數將Default中的匹配規則type+color去掉；它不是「全部數量」。預設1。
- `maxPrice` — 一個單位的最高價格，而不是整個交易的最高價格。 0/負 - 無價格上限。價格高於正限的產品可以通過。價格不在伺服器上交易或更改。預設為 0。
- `name` — 產品名稱的子字串，不區分大小寫；邊緣空間被刪除，空行 - 無過濾器。這不是賣家的姓名或清單的名稱。例如，如果伺服器發送的正是這樣的名稱，則 "Black Pearl" 檢查商店位置的文字。預設為空字串。

## 傳回值

Unit - 無值。以單獨的線路進行呼叫，不含 VAR result = 且不含 IF。通話結束意味著設定結束，而不是交易成功。如果沒有設定檔或無效的graphic，則不會建立規則；沒有錯誤的數值結果。透過背包內容、金幣以及伺服器回應來查看實際交易情況。

## 行為

- Buy 接受來自 1 到 5 論據；右側缺失 color=-1, quantity=1, maxPrice=0, name="".
- 規則金鑰為graphic，遮罩為Default中的hue。重複呼叫替換了該規則的數量等欄位；它不會在前一個限制之上添加另一個限制。如果沒有價格/名稱，先前對這些欄位的限制將被刪除。
- 新的/更新的規則 Enabled=true。一般的買/賣開關是根據規則的存在來設定的，並且設定檔被儲存。停用的 Default 清單本身不會自動開啟：必須在設定中啟用常規模式和清單。其他命名清單未更改。
- 當貨物清單到達時，處理開始。此限制是在與一條規則相符的行之間總共花費的。對於每個位置，使用第一個符合的啟用規則。當規則生效時，重新開業商店會提供新的優惠和新的限制。
- 適用於 Full 和 Bad Newbie；在 Classic 中，此自動化被停用。請勿將名稱 NPC 或已儲存清單的名稱替換為參數。 [AutoBuyEx](API-UO-AutoBuyEx-zh-tw) 購買時加入價格/名稱篩選；[ClearShopList](API-UO-ClearShopList-zh-tw) 完全重置這兩個自動化。

### 內部函數：執行順序

下面描述該引擎的實作。內部方法名稱不是附加的 BASIC 指令。

#### 1. ExecuteLegacyManualAlias

讀取位置參數並將其傳遞給 SetAutoBuyRule 或 SetAutoSellRule。

腳本返回Unit；言語和期待沒有被喚起。

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetAutoShopRule

尋找匹配規則 Default，更新/刪除它，儲存設定檔。

數量<=0刪除，>0包含規則。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

稍後將從 NPC 接收到的字串與啟用的規則相對於每個規則的總限制進行比對。

選擇serial和要求的數量；交易的結果由伺服器決定。

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

設定和後續交易是不同的階段。下面的腳本不等待虛擬結果 Buy/Sell。


## 範例

### 準備購買一單位試劑

```vb
SUB Main()
    # 標準type Black Pearl；團隊維持規則。
    UO.Buy(0x0F7A)
    # 現在轉到NPC並透過他的選單/語音開啟Buy。
    # 完成腳本不會從設定檔中刪除規則。
END SUB
```

**參數與執行說明:**

- 0x0F7A - graphic 試劑，而不是 ID NPC。數量-1；顏色 - 任意。本表格未規定價格上限。腳本本身沒有說什麼，也沒有打開商店。該規則繼續適用於後續句子，直到您更改/停用它。

### 為一家商店報價設定試劑供應

```vb
SUB Main()
    # 精確的 hue 0，限制適當線路的 20 單元總數。
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # 進行交易，開Buy；然後檢查金幣和背包。
END SUB
```

**參數與執行說明:**

- 20 - 商店一次回應中的最大值，而不是「將數量帶到 20」。 5 是單位價格，"Black Pearl" 是產品名稱的子字串。如果伺服器對試劑的調用不同，請更換過濾器或通過 ""。物品、金錢和伺服器規則的缺乏決定了結果。

### 刪除選定的規則而不重置剩餘列表

```vb
SUB DisableReagentRule(itemType)
    # 0 — 刪除此 type 的規則，其遮罩為任何 hue。
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**參數與執行說明:**

- 助理接受graphic。只刪除Default和AnyHue的規則；保留單一規則 hue=0。這不會取消已傳送到伺服器的交易。若要刪除精確的顏色，請傳遞您建立規則所使用的相同 hue。

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
