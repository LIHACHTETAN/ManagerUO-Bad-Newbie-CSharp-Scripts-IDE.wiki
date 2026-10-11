[Українська](API-UO-GetName) · [Русский](RU-API-UO-GetName) · [English](EN-API-UO-GetName) · [Deutsch](DE-API-UO-GetName) · [Français](FR-API-UO-GetName) · [Italiano](IT-API-UO-GetName) · [Español](ES-API-UO-GetName) · [繁體中文](ZH-TW-API-UO-GetName) · [日本語](JA-API-UO-GetName) · [한국어](KO-API-UO-GetName)

# UO.GetName

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
string UO.GetName();
string UO.GetName(object? arg0);
```

讀取客戶已知的物品或角色的名稱。

## 參數

- `id` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。
- `ObjID` 是物件的 Serial/ID，而非 graphic/type。數字、十六進位字串、標準名稱 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 或名稱 AddObject。必須設定別名；存在性由Exists檢查。不含參數的註冊形式使用self。

## 傳回值

string — 物件名稱。未知物件或尚未獲得的名稱會導致空字串“”。這不是 serial，不是 type，也不是工具提示中的完整屬性清單。

## 行為

- 讀取客戶端已知的最新資料；更新請求不會傳送到伺服器。
- 未知物件和尚未檢索的屬性可以具有 null/空值。檢查Exists以及特定動作的條件。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。列印角色名稱 - 直接腳本

**參數與執行流程：**

- 如果沒有參數，則使用 self。
- 結果是名稱的文本，可以直接顯示。

```csharp
var name = UO.GetName();
UO.Print(name);
```

### 2。進程未知目標名稱 - 腳本函數

**參數與執行流程：**

- lasttarget — 物件別名。 GetName 不開啟新目標。
- 空名稱並不能證明物件不存在：關於沒有名稱的serial的資訊可能會先出現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。比較名稱大小寫不敏感 - 腳本類

**參數與執行流程：**

- ToLowerInvariant 將字串轉換為小寫以進行比較。
- 該名稱由伺服器設定並且可以本地化。若要依圖形類型過濾，請使用FindType/GetGraphic。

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
