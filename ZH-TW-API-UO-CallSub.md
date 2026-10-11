[Українська](API-UO-CallSub) · [Русский](RU-API-UO-CallSub) · [English](EN-API-UO-CallSub) · [Deutsch](DE-API-UO-CallSub) · [Français](FR-API-UO-CallSub) · [Italiano](IT-API-UO-CallSub) · [Español](ES-API-UO-CallSub) · [繁體中文](ZH-TW-API-UO-CallSub) · [日本語](JA-API-UO-CallSub) · [한국어](KO-API-UO-CallSub)

# UO.CallSub

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.CallSub(object? arg0);
```

啟動前透過 RegisterRoutine(name, handler) 在目前執行中註冊的 C# 委託。呼叫在助手完成之前返回控制權；一項已註冊的任務不能強加給自己。

## 參數

- `arg0` 是RegisterRoutine 給出的字串名稱。邊緣周圍的空白被刪除；註冊名稱搜尋不區分大小寫。

## 傳回值

void - 無結果；未知名稱 CallSub 會導致錯誤，並且會跳過重新運行已啟動的名稱。

## 行為

- 註冊和任務屬於同一個執行。另一個角色、個人資料或後續運行都有自己的註冊表。
- RegisterRoutine 接受 `Action`、`Func<Task>` 或帶有Exec 字串參數陣列的委託。刪除註冊不會運行程式碼並阻止進一步搜尋該名稱。
- 主腳本在需要輔助程序時必須保持活動狀態：完成後，任務將被取消，註冊和訂閱將被釋放。
- FunRunning 不是管理者索引。 GetScriptsList和GetScriptState描述獨立檔案啟動；本地回呼不會收到單獨的索引。
- 回調錯誤將在下次檢查時傳遞給主腳本。 WaitAsync、UO.Wait 和偵測的 C# 循環支援暫停、取消和事件佇列處理。

## 已上傳C#-文件

除了本地委託之外，當前管理器還支援明確加載 C#- 使用 Child.csx::Main 等鍵進行輸入。 SubExists 和 FunRunning 接受這樣的密鑰； CallSub 運行文件，無需 Args, 一個 Exec("exec Child.csx::Main 'north gate' 42") 傳輸 Args。帶空格的鍵在裡面的引號裡 Exec。唯一的短名稱是可以接受的，模糊的名稱不會選擇隨機檔案。本地註冊優先。文件啟動在當前世界/管理器中擁有自己的上下文和生命週期；本地代表屬於註冊它們的執行。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。啟動觀察者並繼續Main - 直接腳本

**參數與執行流程：**

- WeightWatch 是下列過程的名稱。主返回77，無需等待三個樣本；77是Main的結果，而不是CallSub。
- 將範例儲存為單獨的文件，將其載入到 IDE/manager 並執行 Main，以便其餘過程最終位於該目錄中。 WeightWatch/ManaWatch - 訓練程序在這裡完整定義：三次重量/法力測量，間隔為UO.Wait(1000)，即1000毫秒，僅在進入世界時輸出。這不是持續監控；停頓可以延長時間。對於具有兩個任務的範例，必須允許同時啟動流程。

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。不要重新啟動活動或掛起的任務 - 腳本功能

**參數與執行流程：**

- StartIfIdle 先檢查定義，然後檢查活動。 false表示請求未發送。 true 表示仅发送了请求CallSub，未确认开始或完成。
- 將範例儲存為單獨的文件，將其載入到 IDE/manager 並執行 Main，以便其餘過程最終位於該目錄中。 WeightWatch/ManaWatch - 訓練程序在這裡完整定義：三次重量/法力測量，間隔為UO.Wait(1000)，即1000毫秒，僅在進入世界時輸出。這不是持續監控；停頓可以延長時間。對於具有兩個任務的範例，必須允許同時啟動流程。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
}

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。兩個獨立觀察者 - 場景類

**參數與執行流程：**

- 第一個CallSub從WeightWatch開始，第二個ManaWatch開始。運行是獨立的，不交換局部變數；不保證它們的輸出順序。
- 將範例儲存為單獨的文件，將其載入到 IDE/manager 並執行 Main，以便其餘過程最終位於該目錄中。 WeightWatch/ManaWatch - 訓練程序在這裡完整定義：三次重量/法力測量，間隔為UO.Wait(1000)，即1000毫秒，僅在進入世界時輸出。這不是持續監控；停頓可以延長時間。對於具有兩個任務的範例，必須允許同時啟動流程。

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
