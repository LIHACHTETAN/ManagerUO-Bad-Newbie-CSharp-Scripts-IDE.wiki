[Українська](API-UO-GetStatus) · [Русский](RU-API-UO-GetStatus) · [English](EN-API-UO-GetStatus) · [Deutsch](DE-API-UO-GetStatus) · [Français](FR-API-UO-GetStatus) · [Italiano](IT-API-UO-GetStatus) · [Español](ES-API-UO-GetStatus) · [繁體中文](ZH-TW-API-UO-GetStatus) · [日本語](JA-API-UO-GetStatus) · [한국어](KO-API-UO-GetStatus)

# UO.GetStatus

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.GetStatus(object? arg0);
```

傳送指定 mobile 狀態的伺服器請求。

## 參數

- `id` — 物件的序號或支援的 self/backpack/lasttarget/saved 物件名稱；數字字串和 0x 字串由執行時間解析。

## 傳回值

void - 無回傳值。

## 行為

- string-form經由GetObject解析名稱；int形式直接渲染serial。網橋呼叫 GameActions.RequestMobileStatus(world,serial,true)。該命令不返回數據，也不等待回應。世界更新後分別閱讀GetHP/GetMaxHP和其他getter。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。請求自我狀態 - 直接腳本

**參數與執行流程：**

- 發送狀態請求而不等待回應。

```csharp
UO.GetStatus("self");
```

### 2。透過serial-腳本函數查詢

**參數與執行流程：**

- int 形式發送相同的請求。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

### 3。暂停后阅读——脚本课

**參數與執行流程：**

- 暫停並不能保證得到新的答案； getters 返回目前的本地模型。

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
