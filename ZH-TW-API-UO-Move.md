[Українська](API-UO-Move) · [Русский](RU-API-UO-Move) · [English](EN-API-UO-Move) · [Deutsch](DE-API-UO-Move) · [Français](FR-API-UO-Move) · [Italiano](IT-API-UO-Move) · [Español](ES-API-UO-Move) · [繁體中文](ZH-TW-API-UO-Move) · [日本語](JA-API-UO-Move) · [한국어](KO-API-UO-Move)

# UO.Move

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.Move();
```

讀取是否有尚未完成的自動路線或角色步驟。

## 參數

沒有參數。

## 傳回值

int 1 — 探路者處於活動狀態或步驟保留在角色動畫佇列中； 0 - 兩者皆缺失或角色未載入。這不是步數、達到先前目標的結果，也不是按住滑鼠的標誌。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 此命令僅讀取狀態。如果結果非零，則更新相容定時器TicksAnim。滑鼠/按鍵請求的步數在保留在佇列中時也會被計數。
- 若要停止自動路線，請使用MoverStop。 MoveOff 控制其他鍵盤步驟。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。顯示狀態 - 直接腳本

**參數與執行流程：**

- 沒有爭論。
- 0並不能證明目標已經達成：路線本來可以取消。

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

### 2。有界等待停止 - 腳本函數

**參數與執行流程：**

- 100 等待50 毫秒，設定約5 秒的限制。
- 執行此檢查本身不會啟動或停止運動。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。停止活動路由 - 腳本類

**參數與執行流程：**

- Move() 檢查活動，MoverStop() 刪除路線。
- 已經發送的資料包仍然可以被伺服器確認。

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
