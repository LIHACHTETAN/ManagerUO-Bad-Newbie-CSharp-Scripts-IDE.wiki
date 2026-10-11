[Українська](API-UO-FindFullQuantity) · [Русский](RU-API-UO-FindFullQuantity) · [English](EN-API-UO-FindFullQuantity) · [Deutsch](DE-API-UO-FindFullQuantity) · [Français](FR-API-UO-FindFullQuantity) · [Italiano](IT-API-UO-FindFullQuantity) · [Español](ES-API-UO-FindFullQuantity) · [繁體中文](ZH-TW-API-UO-FindFullQuantity) · [日本語](JA-API-UO-FindFullQuantity) · [한국어](KO-API-UO-FindFullQuantity)

# UO.FindFullQuantity

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.FindFullQuantity();
```

讀取上次搜尋快照中的單元總數。

## 參數

沒有參數。

## 傳回值

int — 找到的項目的總和 max(1, 數量)；找到的每個字元都會加1。 0 沒有匹配項。兩堆50產生100，FindCount產生2。這是搜尋時的快照，而不是不斷更新的數量。

## 行為

- 該數據屬於該腳本最後一次正常搜尋的數據。 FindType 與 1–5 參數、FindTypeEx、Count/CountEx/CountGround 替換結果。更改此快照不需要高級過濾字元命令。
- 沒有匹配項的新搜尋將清除 FindItem、FindCount 和 FindFullQuantity，並清除 GetFoundItems。單獨讀取結果不會觸發新的搜尋。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。測量黃金搜尋結果 - 直接腳本

**參數與執行流程：**

- type=0x0EED – 金；顏色=-1 — 任何hue； backpack - 僅背包的直接內容以此形式FindType。
- int — 找到的項目的總和 max(1, 數量)；找到的每個字元都會加1。 0 沒有匹配項。兩堆50產生100，FindCount產生2。這是搜尋時的快照，而不是不斷更新的數量。

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

### 2。比較項目和單位 - 腳本函數

**參數與執行流程：**

- 所有四個讀取都屬於一次搜索，直到在其間調用另一次搜索。
- 例如兩疊50：物品=2，第一疊=50，所有單位=100；第一個ID包含一個堆疊的唯一ID。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3。儲存結果直到下一次搜尋 - 腳本類

**參數與執行流程：**

- 第一個type是金，第二個0x0F7A是一種單獨類型的試劑。新團隊改變了整體鏡頭。
- 保存的仍然是第一次搜尋的號碼。即使沒有匹配，第二個讀數也適用於試劑。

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```
