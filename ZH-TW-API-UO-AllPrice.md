[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

將商品放入供應商的庫存後啟用自動價格輸入。团队本身不携带物品。首先打开模式，然后拖动项目。价格仅在相应的服务器请求后发送。第二个参数过滤项目的TYPE。

## 參數

- `price` — 第一個參數是整個公開項目/堆疊的總價格，從 0 到 2147483647。 125表示價格125。 0 - 明顯零價格（如果伺服器允許則免費），無需關機。負值關閉此模式；建議使用不含參數的UO.AllPrice()。
- `type` — 第二個可選參數是TYPE/從0到65535的圖形，數字或十六進位字串，例如0x0EED。 0 或缺席 - 任何類型。項目序號和物件名稱不合適。颜色未经过过滤。

## 傳回值

void：沒有價值。啟動 AllPrice 報告啟動。發送的價格行表示回應已發送，而不是接受伺服器確認的價格。

## 行為

- 此模式適用於後續傳輸，直至關閉。在納入/轉移之前已待處理的價格請求不會自動填寫。不回應供應商/商店重命名請求。
- 要求容器屬於客戶端已知的另一個角色/NPC。管理供應商的權利和價格的可接受性由伺服器檢查。角色的常規背包、地上的箱子和土地不會自動定價。
- 對於標準供應商，無論客戶使用何種語言，都會識別 cliloc 1043303 價格請求。也支援以「鍵入價格」、「輸入價格」、「輸入價格」、「輸入價格」或「輸入價格」開頭的系統文字提示。留下未知邀請以供手動回應。
- 支援ASCII和Unicode伺服器查詢。若邀請未在10秒內到達，延遲回覆將被取消。在批量傳輸期間，佇列也會停止。已發送的回覆將不會被撤回。
- 其他TYPE商品沒有收到價格。如果啟用MassMove，則下次提交等待價格請求被處理；未知或不適當的請求會停止佇列以避免混淆項目。
- AllPrice() 清除掛單價格並關閉模式。 TerminateAll()、退出、死亡或換牌也會重設自動價格。此命令不會更改已列出產品的價格。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。任何類型的後續項目均價 - 直接腳本

**參數與執行流程：**

- Price=125 — 每件商品的總價格。 type 不存在：所有類型都適用。
- 啟動後，手動將商品新增至供應商的庫存。客戶將以 125 回覆價格請求。每個後續項目都會收到相同的價格，直到它關閉。
- Print僅類似於動作；此過程本身不傳輸任何內容。

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2。僅針對給定類型的自動定價 - 腳本函數

**參數與執行流程：**

- salePrice 傳輸為價格=250。 itemType 作為type=0x0F7A 傳輸，而不是單獨產品的serial。
- 價格250指的是顯示的整個堆疊。該命令不會將價格乘以其中的單位數量。
- 其他類型仍然沒有自動回應。對於這些，請手動輸入價格或使用不同的過濾器包含 AllPrice。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3。免費明確公開項目 - 腳本類

**參數與執行流程：**

- Price=0 — 將字串 0 作為價格傳送至伺服器。這並不是取消對話或關閉。
- type=0x0F7A 限制該類型的免費價格。免費銷售的行為取決於伺服器規則。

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4。停用自動定價 - 直接腳本

**參數與執行流程：**

- 無參數：模式關閉並刪除待處理的回應。
- 伺服器已經設定的價格不會改變。用戶自己填寫下一個價格請求。

## Shop 列表 / 買賣列表

[Shop列表/買賣列表](ZH-TW-Shop-Lists)

```csharp
UO.AllPrice();
```
