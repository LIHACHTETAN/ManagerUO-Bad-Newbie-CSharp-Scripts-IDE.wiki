[Українська](API-UO-GetDirection) · [Русский](RU-API-UO-GetDirection) · [English](EN-API-UO-GetDirection) · [Deutsch](DE-API-UO-GetDirection) · [Français](FR-API-UO-GetDirection) · [Italiano](IT-API-UO-GetDirection) · [Español](ES-API-UO-GetDirection) · [繁體中文](ZH-TW-API-UO-GetDirection) · [日本語](JA-API-UO-GetDirection) · [한국어](KO-API-UO-GetDirection)

# UO.GetDirection

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? arg0);
```

從客戶端模型讀取字元方向。

## 參數

- `ObjID` — 僅在指定單參數形式中的可選物件：serial 數字/十六進位字串、「self」、「lasttarget」或名稱 AddObject。這不是graphic/type。不爭論，就讀出了自己的性格。在讀取另一個物件之前，檢查UO.Exists；未知的名稱不會開啟範圍。

## 傳回值

int - 方向 mobile 沒有運行位： 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。對於未知的 mobile 回報 0，這也意味著北方。

## 行為

- 讀取已經接收到的本地資料。該請求不會開啟狀態，也不會強制伺服器發送更新。死亡、地圖轉換或物件刪除後，兩次呼叫之間的值可能會改變。
- 這些是讀取函數：將結果指派給變數來保存快照。它不會改變角色的特徵。名稱不區分大小寫；準確使用所示的形式和所需數量的參數。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。顯示你的角色的目前值 - 直接腳本

**參數與執行流程：**

- 不帶參數的呼叫指的是 self。角色的方向儲存在值中。
- Convert.ToString 轉換要輸出的數字，不改變結果的意義。

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

### 2。在應用程式驗證中使用值 - 腳本函數

**參數與執行流程：**

- 該值在沒有任何參數的情況下被讀取一次。角色的方向用於所示的計算或條件。
- 數字閾值是腳本條件的範例，而不是新的客戶端限制。此欄位儲存上述伺服器單元和限制。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。讀取所選物件的屬性 - 腳本類

**參數與執行流程：**

- 單一參數選擇物件lasttarget；其serial必須為客戶所知。圖文/type這裡就不轉了。
- 即使Exists為正，另一個物件的資料也可能是未知的。對於包中物品的座標，獲取的是容器的位置，而不是世界點。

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDirection("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
