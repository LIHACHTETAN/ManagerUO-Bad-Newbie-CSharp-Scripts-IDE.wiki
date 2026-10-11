[Українська](API-UO-Buy) · [Русский](RU-API-UO-Buy) · [English](EN-API-UO-Buy) · [Deutsch](DE-API-UO-Buy) · [Français](FR-API-UO-Buy) · [Italiano](IT-API-UO-Buy) · [Español](ES-API-UO-Buy) · [繁體中文](ZH-TW-API-UO-Buy) · [日本語](JA-API-UO-Buy) · [한국어](KO-API-UO-Buy)

# UO.Buy

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Buy(object? arg0);
void UO.Buy(object? arg0, object? arg1);
void UO.Buy(object? arg0, object? arg1, object? arg2);
void UO.Buy(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.Buy(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

在目前設定檔Bad Newbie的主預設清單中建立、更新或刪除自動購買規則。團隊配置NPC-賣家報價的未來處理；不說買/賣，不開店，也不確認交易。完整程序：[商店列表](ZH-TW-Shop-Lists)。

## 參數

- `type` - 圖形產品0..65535：例如0x0F7A - 黑珍珠，0x0F51 - 匕首。這不是供應商/物品的serial，也不是角色的body。負數或大於65535的數將被拒絕。這裡0xFFFF是特定的graphic，不是所有商品的口罩。
- `color` — 產品色調：負數或 0xFFFF — 任意； 0 - 僅限未上漆的物品。對於精確的hue，請使用0..65534。請勿使用此範圍以外的顏色：正值將轉換為 ushort。預設為1。
- `quantity` — 每個商店報價收到的商品單位數量，而不是堆疊數量，也不是背包中所需的餘額。正值仅限于65535。 0/负数从Default中删除匹配规则type+color；它不是“全部数量”。預設為1。
- `maxPrice` — 一個單位的最高價格，而不是整個交易。 0/負 – 沒有價格上限。價格高於正限的產品可以通過。價格不在伺服器上交易或更改。預設為0。
- `name` — 產品名稱的子字串，不區分大小寫；邊緣空間被刪除，空白行 - 無過濾器。這不是賣家的姓名或清單的名稱。例如，「Black Pearl」會檢查商店位置的文本，如果伺服器發送的正是這樣的名稱。預設為空字串。

## 傳回值

void - 無值。在單獨的一行上調用，不帶 var result = 且不帶 if。通話結束意味著設定結束，而不是交易成功。如果沒有設定檔或graphic無效，則不會建立規則；沒有錯誤的數值結果。透過背包內容、金幣以及伺服器回應來查看實際交易情況。

## 行為

- Buy 接受從 1 到 5 的參數；右側缺少顏色=-1，數量=1，maxPrice=0，名稱=“”。
- 預設情況下，規則鍵為graphic，遮罩為hue。重複呼叫替換了該規則的數量等欄位；它不會在前一個限制之上添加另一個限制。如果沒有價格/名稱，先前對這些欄位的限制將被刪除。
- 新的/更新的 Enabled=true 規則。一般的買/賣開關是根據規則的存在來設定的，並且設定檔被儲存。停用的預設清單本身不會自動啟用：必須在設定中啟用常規模式和清單。其他命名清單未更改。
- 當貨物清單到達時，處理開始。该限制是在与一条规则匹配的行之间总共花费的。对于每个位置，使用第一个匹配的启用规则。当规则生效时，重新开业商店会提供新的优惠和新的限制。
- 與 Bad Newbie 完全配合使用；在 Classic 中，此自動化功能已停用。請勿替換參數中的名稱NPC或已儲存清單的名稱。 [AutoBuyEx](ZH-TW-API-UO-AutoBuyEx) 購買時添加價格/名稱過濾器； [ClearShopList](ZH-TW-API-UO-ClearShopList) ​​完全重置這兩個自動化。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。準備購買一單位試劑-直接腳本

**參數與執行流程：**

- 0x0F7A - graphic 試劑，而非 ID NPC。數量 - 1；顏色 - 任意。本表格未規定價格上限。腳本本身沒有說什麼，也沒有打開商店。該規則繼續適用於後續句子，直到您更改/停用它。

```csharp
UO.Buy(0x0F7A);
```

### 2。為一個商店報價設定試劑供應 - 腳本功能

**參數與執行流程：**

- 20 - 一家商店回應的最大值，而不是「將數量增加到20」。 5 — 每單位價格，「Black Pearl」 — 產品名稱的子字串。如果伺服器對試劑的呼叫不同，請變更過濾器或傳遞「」。物品、金錢和伺服器規則的缺乏決定了結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

### 3。刪除選定的規則而不重置其他清單 - 腳本類

**參數與執行流程：**

- 助理接受graphic。僅刪除帶有AnyHue的預設規則；保留各個規則hue=0。這不會取消已傳送到伺服器的交易。若要刪除精確的顏色，請傳遞建立規則所使用的相同hue。

## Shop 列表 / 買賣列表

[Shop列表/買賣列表](ZH-TW-Shop-Lists)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.Buy(itemType, -1, 0);
    }
}
```
