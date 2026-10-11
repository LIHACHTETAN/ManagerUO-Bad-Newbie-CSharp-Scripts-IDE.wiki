[Українська](API-UO-GetWorldNum) · [Русский](RU-API-UO-GetWorldNum) · [English](EN-API-UO-GetWorldNum) · [Deutsch](DE-API-UO-GetWorldNum) · [Français](FR-API-UO-GetWorldNum) · [Italiano](IT-API-UO-GetWorldNum) · [Español](ES-API-UO-GetWorldNum) · [繁體中文](ZH-TW-API-UO-GetWorldNum) · [日本語](JA-API-UO-GetWorldNum) · [한국어](KO-API-UO-GetWorldNum)

# UO.GetWorldNum

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetWorldNum();
```

從客戶端型號讀取目前卡號。

## 參數

沒有參數。

## 傳回值

int — 目前客戶端卡的索引，通常 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=泰爾穆爾。用戶伺服器可以使用不同的卡片組。 0 ——一張完整的地圖，沒有錯誤的跡象。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。顯示你的角色的目前值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫指的是 self。當前卡號被儲存在值中。
- Convert.ToString 轉換要輸出的數字，不改變結果的意義。

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

### 2。在應用程式驗證中使用值 - 腳本函數

**參數與執行流程：**

- 該值在沒有任何參數的情況下被讀取一次。當前卡號用於顯示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3。一秒看變化——腳本類

**參數與執行流程：**

- 兩個不帶參數的呼叫都會讀取它們的目前值。 UO.Wait(1000) 在兩次拍攝之間提供以毫秒為單位的暫停。
- 比較的變化就是目前卡的號碼。榜樣不會改變世界上的任何事情，也不會無止盡地等待。這一秒鐘內的事件可能會被錯過。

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
