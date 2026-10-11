[Українська](API-UO-CircleTrans) · [Русский](RU-API-UO-CircleTrans) · [English](EN-API-UO-CircleTrans) · [Deutsch](DE-API-UO-CircleTrans) · [Français](FR-API-UO-CircleTrans) · [Italiano](IT-API-UO-CircleTrans) · [Español](ES-API-UO-CircleTrans) · [繁體中文](ZH-TW-API-UO-CircleTrans) · [日本語](JA-API-UO-CircleTrans) · [한국어](KO-API-UO-CircleTrans)

# UO.CircleTrans

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

讀取或更改活動設定檔的透明度圓設定。

## 參數

- `enabled` - int：0 停用，任何非零值啟用。如果沒有參數，則設定是唯讀的。

## 傳回值

不含參數 int 1/0；帶參數的表單回傳 null。

## 行為

- 在沒有設定檔的情況下閱讀給出0。沒有設定檔的條目會列印錯誤；如果有設定文件，則更改 UseCircleOfTransparency 並儲存設定檔。這是客戶端的視覺客製化。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。讀取設定-直接腳本

**參數與執行流程：**

- 閱讀不會改變個人資料。

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

### 2。啟用透明度 - 腳本函數

**參數與執行流程：**

- 錄音時透明圈保持開啟。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

### 3。恢復先前的值 - 腳本類

**參數與執行流程：**

- 臨時更改設定後，將恢復已儲存的標誌。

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```
