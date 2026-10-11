[Українська](API-UO-GetLayer) · [Русский](RU-API-UO-GetLayer) · [English](EN-API-UO-GetLayer) · [Deutsch](DE-API-UO-GetLayer) · [Français](FR-API-UO-GetLayer) · [Italiano](IT-API-UO-GetLayer) · [Español](ES-API-UO-GetLayer) · [繁體中文](ZH-TW-API-UO-GetLayer) · [日本語](JA-API-UO-GetLayer) · [한국어](KO-API-UO-GetLayer)

# UO.GetLayer

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetLayer();
string UO.GetLayer(object? arg0);
```

## 參數

- `id` — 特定物件的序列或可解析的別名，例如「self」、「backpack」、「lasttarget」或AddObject保存的名稱。圖文/type這裡就不轉了。無參形式使用self。

## 傳回值

string 是圖層的名稱，例如「Rhand」、「Lhand」、「Hat」、「Bpack」或「Mount」。傳回層編號的第一個規範名稱，因此 Helmet 輸出為“Hat”，Backpack 輸出為“Bpack”。第 0 層、未知項目或self給出「無效」。未知的非零數字的格式為“0xNN”。它不是serial，不是graphic，也不是Z高度。

## 行為

- 此命令讀取客戶端的本機資料。它不發送目標，也不更改伺服器上的物件。
- 數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性的值。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。确定右手中对象的图层 - 直接脚本

**參數與執行流程：**

- ObjAtLayer("Rhand") 選出右手上的項目； 0表示空槽​​。
- GetLayer 接收找到的項目的 serial 並傳回字串「Rhand」。

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。檢查背包層名稱 - 腳本函數

**參數與執行流程：**

- id="backpack" — 目前角色背包的serial。
- 檢查規格名稱 Bpack，而不是別名 Backpack。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。處理設備不足 - 腳本類

**參數與執行流程：**

- lastobject 必須是該物件的實際別名。
- 無效意味著零層。這本身並不能證明該物品遺失：包包裡的物品也沒有配備。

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
