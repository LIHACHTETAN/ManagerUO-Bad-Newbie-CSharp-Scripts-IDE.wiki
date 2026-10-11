[Українська](API-UO-GetGraphic) · [Русский](RU-API-UO-GetGraphic) · [English](EN-API-UO-GetGraphic) · [Deutsch](DE-API-UO-GetGraphic) · [Français](FR-API-UO-GetGraphic) · [Italiano](IT-API-UO-GetGraphic) · [Español](ES-API-UO-GetGraphic) · [繁體中文](ZH-TW-API-UO-GetGraphic) · [日本語](JA-API-UO-GetGraphic) · [한국어](KO-API-UO-GetGraphic)

# UO.GetGraphic

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

讀取項目的 graphic 或字元的 body 並以十六進位文字傳回。

## 參數

- `id` — 特定物件的序列或可解析的別名，例如「self」、「backpack」、「lasttarget」或AddObject保存的名稱。圖文/type這裡就不轉了。無參形式使用self。

## 傳回值

“0x0EED”形式的string - 圖形type/body 物件。這不是一個獨特的ID/serial。對於未知對象，bridge 傳回graphic 0，其格式為「0x0000」。該指令不回傳true/false。

## 行為

- 此命令讀取客戶端的本機資料。它不發送目標，也不更改伺服器上的物件。
- 數字0可能是有效的數據值。透過 Exists(serial) 檢查物件是否不存在，而不僅僅是透過其屬性的值。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查找到的項目的type - 直接腳本

**參數與執行流程：**

- FindType收到type黃金並返還serial。
- GetGraphic(serial) ​​傳回文字「0x0EED」；變數 item 和 graphic 具有不同的意義。

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。讀取角色的body - 腳本函數

**參數與執行流程：**

- 無參形式使用 self。
- body是角色的外觀程式碼，而不是他的serial。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

### 3。將讀取的graphic傳遞給新的搜尋 - 腳本類

**參數與執行流程：**

- lastobject——樣品；graphic 是FindType 接受為type 的十六進位字串。
- -1允許任何顏色，backpack指定搜尋區域。 sameType又是serial。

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
