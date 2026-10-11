[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## 參數

- `subrutineName` - 可選字串：正在運行的過程的名稱，例如 Harvest；或目錄中的確切金鑰，例如harvest.csx::Main。大小寫並不重要。 「all」表示停止所有，相當於UO.TerminateAll()。空字串與無參數一樣，選擇最後一個運行的過程。未知的非空名稱不會阻止任何事情。

## 傳回值

void：此指令不傳回數字，也不等待工作執行緒終止。她立即​​要求取消。執行在下一次取消檢查時停止；暫停、斷點和內建等待會中斷。取消之前已分派的伺服器操作不會回滾。

## 行為

- UO.Terminate() 按運行順序而不是按名稱、編輯器行、上次操作時間或顯示順序選擇過程。暫停的過程也被視為正在運行。
- 屬於本次運行的本地目標被清除，剩餘的自動路徑被取消。運動取消是在遊戲線程上進行的；如果該路線已被其他跑步或用戶替​​換，則前所有者不會停止該路線。發送到伺服器的步驟不會被撤回。
- 當啟用一次同時啟動的設定時，該命令仍然可用。取消的過程僅在其工作線程被清除後才釋放空間；在此之前，新的發布會被跳過。
- 按名稱停止也會取消對應的掛起啟動。已完成的程序不會改變。客戶端報告狀態中沒有合適的啟動。對不支援取消的第三方本機插件的卡住呼叫無法透過強制終止執行緒來安全地中斷。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。停止按名字收割，留下其他程式－直接腳本

**參數與執行流程：**

- 單一參數subrutineName接收值procedureName，即字串Harvest。
- 所有同時執行的名為 Harvest 的程式都會收到取消，包括來自不同檔案的取消。具有不同名稱的過程（例如 Heal）將繼續運行。
- Print表示取消請求已發送，而不是確認所有執行緒完成。此實用方法必須能夠運作；當禁止並行程式有效時，直接在命令巨集中使用相同的UO.Terminate("Harvest")。

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2。僅從特定檔案中選擇 Main - 腳本函數

**參數與執行流程：**

- subrutineName 參數接收完整金鑰harves.csx::Main：與 Autoload 相關的檔案名稱、兩個冒號和流程名稱。
- 將範例密鑰替換為您的流程的確切密鑰。對於同名的第二個廣告，目錄可能包含後綴#2。
- 此键与heal.csx::Main 不匹配：另一个文件仍在运行。如果未找到密鑰，則不選擇隨機過程。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3。透過 Exec - 腳本類別相容控制台形式

**參數與執行流程：**

- UO.Exec 接收一串指令參數。在該行內部，terminate 是一個命令，Harvest 是其唯一帶有過程名稱的參數。
- 這與UO.Terminate("Harvest")相同的停止請求。在遊戲聊天中，標準前綴是，終止收穫。
- 不要添加檔案名稱而不是沒有 ::; 的過程名稱。分隔符號。為了精確選擇，請使用上一個範例的形式。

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4。當健康狀況較低時停止上次運行 - 直接腳本

**參數與執行流程：**

- 不帶參數的表單選擇最後一個正在執行的腳本，包括暫停的腳本。這是一項以身作則的政策，而不是針對健康狀況不佳的強制性應對措施；在取消請求之前會顯示一條訊息。

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
