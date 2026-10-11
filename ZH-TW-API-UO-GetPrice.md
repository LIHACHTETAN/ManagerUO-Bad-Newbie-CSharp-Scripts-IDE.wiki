[Українська](API-UO-GetPrice) · [Русский](RU-API-UO-GetPrice) · [English](EN-API-UO-GetPrice) · [Deutsch](DE-API-UO-GetPrice) · [Français](FR-API-UO-GetPrice) · [Italiano](IT-API-UO-GetPrice) · [Español](ES-API-UO-GetPrice) · [繁體中文](ZH-TW-API-UO-GetPrice) · [日本語](JA-API-UO-GetPrice) · [한국어](KO-API-UO-GetPrice)

# UO.GetPrice

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetPrice(object? arg0);
```

讀取客戶端已知的 serial 商品的 Item.Price。

## 參數

- `ObjID` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

## 傳回值

int — uint Item.Price 到 int 未經檢查的轉換。缺少的物品給出0；2147483647以上的價格顯示為負值int。

## 行為

- 該團隊不請求供應商提案。該值取決於客戶端先前收到的資料。零可以表示未知/零价格或缺少商品；要测试对象，请使用Exists。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。所選商品的價格 - 直接腳本

**參數與執行流程：**

- 結果就是快取的 Item.Price。

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。零serial – 腳本函數

**參數與執行流程：**

- 缺少的物品給出0。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

### 3。價格快照 - 腳本類

**參數與執行流程：**

- 只有新的呼叫才會重新讀取模型；暫停本身並不要求代價。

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
