[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

允許批量轉移一個 TYPE 的商品，並在供應商的庫存中自動定價。來源由第一次手動傳輸決定。每個堆疊都被完全轉移並被視為一個項目；在提出價格請求後，客戶做出回應，然後才繼續排隊。

## 參數

- `delay` — 第一個參數是傳輸請求之間的延遲（以毫秒為單位），是從 0 到 2147483647 的整數。 350 表示0,35 秒。對於0，每個遊戲幀發送的下一個進位不超過一個。 GrabDelay 不新增延遲。負值會停用該模式並清除佇列；對於關閉，最好使用清晰的UO.MassPriceMove()符號。
- `quantity` - 第二個參數是單一物品（items）的TOTAL限制，包括第一次手動傳輸。無論裡面的數量多少，一疊/一疊都被視為一件物品。 50 表示最多50 整個堆疊或50 單一項目。在此限制下堆栈不会分裂。 0 - 所有合适的物品。不允許使用負值。
- `type` - 第三個參數是物品類型代碼（Graphic/Type），整數0..65535，例如0x0EED或字串「0x0EED」代表黃金。这不是 serial/ID，也不是名称 AddObject。 0 通过第一次手动传输来确定类型。對於顯式類型，拖曳另一個類型不會啟動佇列；該模式繼續等待合適的項目。
- `price` — 第四個必需參數是顯示的每個完整項目/堆疊的總價格 0..2147483647。 0表示免費，不關機。負價被拒絕。
- `destination` - 第五個可選參數是 serial 或供應商庫存中保存的容器名稱。如果不存在，則取自手動重置。一個普通的背包，地上的箱子和目的地=0這裡就出現了偏差：無法在地上定價。
- `x` - 第六個參數 - 供應商容器內的 X：-1 或 65535 用於自動放置，否則為 0..65535。僅與 Y 和 Z 一起表示。
- `y` - 第七個參數 - 供應商容器內的 Y：-1/65535 用於自動放置，否則0..65535。僅與 X 和 Z 一起表示。
- `z` —第八個參數是高度-128..127，在容器內部通常是0。沒有明確的 X/Y/Z，對於給定的目的地，使用 -1、-1,0；手動分配時，將採用重置位置。

## 傳回值

void：沒有價值。啟動 MassPriceMove 啟用手動樣品等待。轉帳和價格訊息表明請求已提交，並不保證伺服器接受。

## 行為

- 帶有 0、4、5 或 8 參數的表單。精確順序：延遲、數量、type、價格、目的地、x、y、z。不支援部分座標三元組。
- 首先，呼叫命令，然後拾取並拖曳整個適當的項目。輸入0記住它TYPE；顯式類型會跳過其他類型的手動包裝。來源始終取自第一個合適的項目。
- 數量包括第一個手動項目。 50 表示100 中的50 完整堆疊，而不是堆疊中的50 單位。 0 - 所有合適的直物體。顏色不會被過濾，巢狀容器不會展開。
- 適用AllPrice價格請求識別規則，包括ASCII/Unicode和10秒等待。暫停延遲 - 最小間隔：緩慢的伺服器會增加它以免混淆價格。
- 普通模式AllPrice不需要啟用。該操作的價格優先於AllPrice。不建議在佇列期間更改價格AllPrice或手動傳輸其他項目：未知回應或伺服器故障會中斷佇列。
- MassPriceMove() 關閉目前傳輸佇列並取消掛起的價格回應；如果單獨啟用通用AllPrice，則會保留。 TerminateAll() 關閉兩種模式。這是與MassMove相同的一個隊列：新激活取代舊激活。
- 如果價格請求未被識別，則該命令將離開對話方塊以進行手動輸入並停止進一步的傳輸。伺服器故障、死亡、地圖更改和不可用的物品/容器也會停止工作。
- 正確地重複呼叫相同的命令，當模式仍在等待第一次滑鼠拖曳時，關閉等待：Deactivate MassMove/MassPriceMove 直接出現在遊戲視窗中。下一次呼叫將重新開啟該模式。第一次傳輸後，使用無參形式停止剩餘隊列。已經發送的請求不會被回滾。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。移動50與價格堆疊，用滑鼠確定類型-直接腳本

**參數與執行流程：**

- 延遲=350毫秒；單一物品的數量=50，包括第一個手動物品；type=0 記住TYPE樣本；每件商品的價格=125。
- 缺少目的地和座標：將範例直接拖曳到供應商的庫存中。
- 如果原始堆疊為100，則最多傳輸50滿堆疊。伺服器請求後，每個人都會收到一個價格125。

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2。將已知類型的所有項目放入所選供應商包中 - 腳本函數

**參數與執行流程：**

- AddObject 提示您選擇供應商包並將其儲存為vendor_bag。這是ID目的地； type 仍然是代碼 0x0F7A。
- 延遲=500，數量=0無限制，type=0x0F7A，價格=250，目的地=vendor_bag。
- X/Y/Z 缺失：-1，-1,0。若要啟動佇列，請手動拖曳適當類型的一項；由此確定原始套件。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3。指定所有八個參數以及包內的位置 - 場景類

**參數與執行流程：**

- 延遲=350毫秒；數量=10全品；type=itemType=0x0EED；每個全端的價格=1000。
- 目的地=vendorBag是您供應商袋子的真實ID，替換範例。這是第五個參數，而不是第四個。
- x=60，y=70是這個包包裡面的地方，z=0。這些不是角色在地圖上的座標。
- 呼叫後，手動從來源中拖放適當的範例。如果伺服器拒絕放置，則將停止進一步的請求。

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4。取消隊列和掛起價格響應 - 直接腳本

**參數與執行流程：**

- 如果不帶參數，則該命令將關閉一般批量傳輸佇列並清除其掛起的價格回應。
- 伺服器已接受的價格和轉帳不會回滾。若要停止其他程序並單獨啟用AllPrice，請使用UO.TerminateAll()。

## Shop 列表 / 買賣列表

[Shop列表/買賣列表](ZH-TW-Shop-Lists)

```csharp
UO.MassPriceMove();
```
