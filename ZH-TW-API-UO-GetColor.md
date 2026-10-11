[Українська](API-UO-GetColor) · [Русский](RU-API-UO-GetColor) · [English](EN-API-UO-GetColor) · [Deutsch](DE-API-UO-GetColor) · [Français](FR-API-UO-GetColor) · [Italiano](IT-API-UO-GetColor) · [Español](ES-API-UO-GetColor) · [繁體中文](ZH-TW-API-UO-GetColor) · [日本語](JA-API-UO-GetColor) · [한국어](KO-API-UO-GetColor)

# UO.GetColor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

讀取 hue 物件並將其格式化為十六進位字串。

## 參數

- `id` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。

## 傳回值

string 形式為「0x0481」 - 代碼hue/顏色，0x 後的四個十六進位數字。對於缺少的對象，傳回「0x0000」；未繪製的項目也會出現相同的程式碼。顏色不是graphic/type或獨特的serial。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists以及特定動作的條件。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。找出最後一項的顏色 - 直接腳本

**參數與執行流程：**

- id=lastobject - 最後使用的物件。
- 結果已經是十六進位字串，不需要 Int2Hex。

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

### 2。搜尋相同顏色的物件 - 腳本函數

**參數與執行流程：**

- type和hue是樣本的不同特徵； FindType 接受兩種十六進位表示形式。
- 匹配 - 找到 serial 或空字串。顏色不能取代type。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。將hue轉換為整數進行比較 - 腳本類

**參數與執行流程：**

- GetColor 讀取self； Hex2Int 將十六進位文字轉換為 int。
- null hue 本身並不能判斷角色是否存在於世界中。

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
