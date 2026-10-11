[Українська](API-UO-AutoSell) · [Русский](RU-API-UO-AutoSell) · [English](EN-API-UO-AutoSell) · [Deutsch](DE-API-UO-AutoSell) · [Français](FR-API-UO-AutoSell) · [Italiano](IT-API-UO-AutoSell) · [Español](ES-API-UO-AutoSell) · [繁體中文](ZH-TW-API-UO-AutoSell) · [日本語](JA-API-UO-AutoSell) · [한국어](KO-API-UO-AutoSell)

# UO.AutoSell

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AutoSell(object? arg0, object? arg1, object? arg2);
```

在目前設定檔Bad Newbie的主預設清單中建立、更新或刪除自動銷售規則。團隊配置NPC-賣家報價的未來處理；不說買/賣，不開店，也不確認交易。完整程序：[商店列表](ZH-TW-Shop-Lists)。

## 參數

- `ItemType` - 圖形產品0..65535：例如0x0F7A - 黑珍珠，0x0F51 - 匕首。這不是供應商/物品的serial，也不是角色的body。負數或大於65535的數將被拒絕。這裡0xFFFF是特定的graphic，不是所有商品的口罩。
- `ItemColor` — 產品色調：負數或 0xFFFF — 任意； 0 - 僅限未上漆的物品。對於精確的hue，請使用0..65534。請勿使用此範圍以外的顏色：正值將轉換為 ushort。必需的。
- `Quantity` — 每個商店報價收到的商品單位數量，而不是堆疊數量，也不是背包中所需的餘額。正值僅限於65535。 0/負數從Default中刪除匹配規則type+color；它不是「全部數量」。必需的。

## 傳回值

void - 無值。在單獨的一行上調用，不帶 var result = 且不帶 if。通話結束意味著設定結束，而不是交易成功。如果沒有設定檔或graphic無效，則不會建立規則；沒有錯誤的數值結果。透過背包內容、金幣以及伺服器回應來查看實際交易情況。

## 行為

- 所有 3 參數都是必需的。這是一個規則設置，而不是一個等待函數。
- 預設情況下，規則鍵為graphic，遮罩為hue。重複呼叫替換了該規則的數量等欄位；它不會在前一個限制之上添加另一個限制。如果沒有價格/名稱，先前對這些欄位的限制將被刪除。
- 新的/更新的 Enabled=true 規則。一般的買/賣開關是根據規則的存在來設定的，並且設定檔被儲存。停用的預設清單本身不會自動啟用：必須在設定中啟用常規模式和清單。其他命名清單未更改。
- 當貨物清單到達時，處理開始。该限制是在与一条规则匹配的行之间总共花费的。对于每个位置，使用第一个匹配的启用规则。当规则生效时，重新开业商店会提供新的优惠和新的限制。
- 與 Bad Newbie 完全配合使用；在 Classic 中，此自動化功能已停用。請勿替換參數中的名稱NPC或已儲存清單的名稱。 [AutoBuyEx](ZH-TW-API-UO-AutoBuyEx) 購買時添加價格/名稱過濾器； [ClearShopList](ZH-TW-API-UO-ClearShopList) ​​完全重置這兩個自動化。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。允許出售一把匕首 - 直接腳本

**參數與執行流程：**

- 0x0F51 - graphic 匕首，任 hue、1 - 每句話一個。團隊沒有選擇特定的serial，也沒有測試該項目的有用性/價值。選擇您的商品的確切type/顏色。

```csharp
UO.AutoSell(0x0F51, -1, 1);
```

### 2。僅出售某種顏色的長袍是腳本的功能

**參數與執行流程：**

- 0x1F03 是標準graphic 長袍的範例，0x0044 是hue 的範例。將兩者替換為您的產品。 5 — 單位，而非價格；不接受最低價格及名稱參數Sell/AutoSell。伺服器必須將商品包含在銷售報價中。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoSell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3。在進入NPC之前停用兩種類型的銷售 - 腳本類

**參數與執行流程：**

- 程式名稱是任意的； itemType和hue是它的參數。其他規則、採購和自訂命名清單均保留。如果另一個啟用的清單也出售這些商品，請透過設定來停用其中相應的規則。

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.AutoSell(itemType, hue, 0);
    }
}
```
