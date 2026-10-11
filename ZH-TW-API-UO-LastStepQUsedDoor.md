[Українська](API-UO-LastStepQUsedDoor) · [Русский](RU-API-UO-LastStepQUsedDoor) · [English](EN-API-UO-LastStepQUsedDoor) · [Deutsch](DE-API-UO-LastStepQUsedDoor) · [Français](FR-API-UO-LastStepQUsedDoor) · [Italiano](IT-API-UO-LastStepQUsedDoor) · [Español](ES-API-UO-LastStepQUsedDoor) · [繁體中文](ZH-TW-API-UO-LastStepQUsedDoor) · [日本語](JA-API-UO-LastStepQUsedDoor) · [한국어](KO-API-UO-LastStepQUsedDoor)

# UO.LastStepQUsedDoor

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

讀取或手動更改最後一個 StepQ 指令的開門嘗試標誌。

## 參數

- `value` — 可選整數。這個數字與參數一起儲存；如果沒有參數，則執行讀取。

## 傳回值

int — 已儲存標記。通常的StepQ將其重設為0，並且當啟用moveOpenDoor時，記錄TryOpenDoorForStep的結果：如果檢測到嘗試，則記錄1，否則記錄0。手動表格允許其他數字。這不是serial門或對其打開的確認。

## 行為

- 檢查不會從伺服器讀取門狀態。回退呼叫 OpenDoor 不會更改零標記。
- 如果 StepQ 由於連接/耐用性而提前失敗，則尚未執行重置，因此可能會保留先前的值。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。閱讀標記-直接腳本

**參數與執行流程：**

- 如果沒有參數，則讀取儲存的數字。
- 不要像 ID 那樣使用 UseObject。

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

### 2。在嘗試步驟之前重置 - 腳本功能

**參數與執行流程：**

- value=0 清除之前的標記。方向=2 — E；運行=false。
- 結果StepQ和門標記有不同的意義。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

### 3。儲存和恢復標記 - 腳本類

**參數與執行流程：**

- 上一個 — 已儲存的值。
- 手動恢復不會對門執行任何操作。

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```
