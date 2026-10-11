[Українська](API-UO-TerminateAll) · [Русский](RU-API-UO-TerminateAll) · [English](EN-API-UO-TerminateAll) · [Deutsch](DE-API-UO-TerminateAll) · [Français](FR-API-UO-TerminateAll) · [Italiano](IT-API-UO-TerminateAll) · [Español](ES-API-UO-TerminateAll) · [繁體中文](ZH-TW-API-UO-TerminateAll) · [日本語](JA-API-UO-TerminateAll) · [한국어](KO-API-UO-TerminateAll)

# UO.TerminateAll

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.TerminateAll();
```

## 參數

沒有參數。

## 傳回值

void：沒有結果。該命令請求取消所有當前運行，並將控制權傳回給呼叫程式碼（如果它本身尚未取消）。觸發取消檢查後，工作線程將被清理。

## 行為

- 確切的語法是UO.TerminateAll()，名稱內沒有空格，也沒有參數。支援 UO.Terminate("all") 作為相容的替代表示法。
- 停止運行過程、手動暫停和斷點過程、內建等待以及註冊的延遲運行。沒有工作時回電是安全的。
- 刪除本地景點和自動路線會考慮到它們的所有者。已停止腳本的剩餘路線在遊戲線程上被取消；用戶替換它的新路線將被保存。已發送的動議包不會被取消。
- 取消不會回滾已傳送到伺服器的操作。不支援取消的第三方本機外掛程式碼無法與串流一起安全銷毀。允許命令執行後新的明確啟動；當啟用該複選框時，它們會等待空間空閒，因為嘗試會被跳過，而不是排隊直到清理完成。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。停止所有腳本檢查工作腳本內部 - 直接腳本

**參數與執行流程：**

- TerminateAll沒有參數。条件UO.Dead()在下一次迭代之前检查角色的死亡。
- 當條件滿足時，目前的Main和剩餘的運行C#都被取消。訊息Print位於停止之前，因為在它之後該過程的程式碼停止。
- 在此範例中，WaitAsync(250) ​​指定檢查之間的暫停250 毫秒。 stop 指令不會更改正常腳本暫停的長度。

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。與所有腳本功能相容的形式

**參數與執行流程：**

- 此替代表示法使用 UO.Terminate 和一個參數 subrutineName="all"。這相當於UO.TerminateAll()。
- 字串 all 是一個特殊值，而不是需要宣告的過程的名稱。 EmergencyStop也被取消。
- 對於緊急遊戲鍵，請使用第一個範例中的單行命令：單獨的過程EmergencyStop本身受到並行運行禁止的約束。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

### 3。如果所需物件不可用，則停止常規操作 - 腳本類

**參數與執行流程：**

- GetSerial 存放 serial 所需的對象，這裡是它自己的背包。 Exists=0表示該物件目前對客戶端來說是未知的。
- 只有當違反所選條件時，才會不帶參數地呼叫TerminateAll。該政策停止了所有程序，而不僅僅是對特定背包的操作。
- 首先，顯示停止原因。一旦提出取消請求，則當前流程也終止；不能指望下一步。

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4。失去連接後停止所有工作 - 直接腳本

**參數與執行流程：**

- 如果沒有連接，所有啟動都會停止。該命令不會傳回已取消腳本的數量，並且也會取消目前執行。

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```
