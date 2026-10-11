[Українська](API-UO-IsMoving) · [Русский](RU-API-UO-IsMoving) · [English](EN-API-UO-IsMoving) · [Deutsch](DE-API-UO-IsMoving) · [Français](FR-API-UO-IsMoving) · [Italiano](IT-API-UO-IsMoving) · [Español](ES-API-UO-IsMoving) · [繁體中文](ZH-TW-API-UO-IsMoving) · [日本語](JA-API-UO-IsMoving) · [한국어](KO-API-UO-IsMoving)

# UO.IsMoving

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.IsMoving();
```

檢查角色的動作。

## 參數

沒有參數。

## 傳回值

int bool (1/0): 1 - 自動探路器處於活動狀態或角色佇列中仍有步驟； 0 - 兩者皆缺失或角色未載入。這並不是對實現目標或步驟數量的確認。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查自己的狀態-直接腳本

**參數與執行流程：**

- 空括號讀作 self。活動 — 編號 1 或 0；訊息文字用作分支處理的範例。
- 1 - 自動探路器處於活動狀態或角色佇列中仍有步驟； 0 - 兩者皆缺失或角色未載入。這並不是對實現目標或步驟數量的確認。

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。检查字符是否存在是脚本的一个功能

**參數與執行流程：**

- 這個指令沒有物件參數：即使在 Exists(self) 之後，它也只會讀取自己的狀態。
- Exists(self) 與請求的標誌分開檢查玩家的負載。世界可能會在支票之間發生變化。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。通知狀態變更而無需無限期等待 - 腳本類

**參數與執行流程：**

- 兩個不帶參數的呼叫讀取self； UO.Wait(500) - 暫停半秒。
- 比較兩個標誌快照。镜头之间的过渡可能会被跳过；它不是对所有服务器事件的订阅。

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
