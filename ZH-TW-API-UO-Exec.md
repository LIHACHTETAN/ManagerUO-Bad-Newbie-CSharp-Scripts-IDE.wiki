[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Exec(object? arg0);
```

執行文字遊戲指令或執行註冊的 C# 委託或載入的 C# 檔案。

## 參數

- `arg0` - 指令字串：例如「useskill Hiding」、「exec Worker 42」或「exec Child.csx::Main '北門'42」。字串內的表達式 C#（如 2+3）不會自動求值。

## 傳回值

void：沒有結果。返回控制權並不意味著伺服器啟動或確認遊戲操作的結束。

## 行為

- 首先檢查本地註冊表RegisterRoutine。支援“Name args”、“exec Name args”和“_exec Name args”。委託接收string[]：參數42保留字串“42”，“00123”保留前導零。單引號或雙引號將參數與空格連接起來； '' 指定一個空字串。未閉合的引用會導致錯誤。在這條路線中，反斜線按字面意思保留；不要在預先編寫的命令文本中使用 C# 轉義語法。
- 本地委託異步運行。要等待它完成，請使用FunRunning和WaitAsync。重新啟動活動名稱不會建立副本，也不會消除暫停。幫助程式錯誤在檢查點傳遞到主腳本。
- 明確載入的檔案條目由目前管理器啟動，具有自己的 Args 和生命週期。僅接受啟動請求並不表示文件已完成工作。
- 常規遊戲指令會傳遞到本機調度程式。對應的 UO指令的參數契約存放在那裡；Print/Msg/Say/ConsolePrint/TextPrint 將行的其餘部分合併為文字。對於精確的 C# 類型和表達式，請使用像 UO.UseSkill("Hiding") 這樣的直接呼叫。未知指令、無效參數或引號可能會導致 try/catch 擷取異常。
- 控制台別名：sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## 已上傳C#-文件

除了本地委託之外，當前管理器還支援明確加載 C#- 使用 Child.csx::Main 等鍵進行輸入。 SubExists 和 FunRunning 接受這樣的密鑰； CallSub 運行文件，無需 Args, 一個 Exec("exec Child.csx::Main 'north gate' 42") 傳輸 Args。帶空格的鍵在裡面的引號裡 Exec。唯一的短名稱是可以接受的，模糊的名稱不會選擇隨機檔案。本地註冊優先。文件啟動在當前世界/管理器中擁有自己的上下文和生命週期；本地代表屬於註冊它們的執行。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。使用選定的技能-直接腳本

**參數與執行流程：**

- 隱藏是UseSkill的唯一參數。進入世界後，客戶端發送使用該技能的請求；隱藏成功與否由伺服器決定。直接呼叫同樣的操作：UO.UseSkill("Hiding")。

```csharp
UO.Exec("useskill Hiding");
```

### 2。將字串標籤傳遞給本地過程 - 腳本函數

**參數與執行流程：**

- SelectSavedRoute定義如下，記錄所選路由的名稱。 00123 周圍的引號保留前導零。 Exec 非同步運行註冊的委託。具有 FunRunning 和 WaitAsync 的循環明確等待其完成，然後腳本返回字串 00123。這是訓練名稱保存，不是移動指令。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3。運行單獨的觀察者 - 腳本類

**參數與執行流程：**

- 執行此C#腳本：RegisterRoutine將名稱WeightWatch與目前執行的宣告函數相關聯。 exec WeightWatch 以1000 ms 的間隔開始三個重量測量，並且不等待它們完成。當本地助手運行時，主腳本保持活動狀態；助理沒有單獨的經理索引。如果任務已經暫停，Exec 不會再次恢復它。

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
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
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

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4。從帶有空格的資料夾載入腳本 - 直接腳本

**參數與執行流程：**

- 將路徑替換為 Main 程式中現有的 C# 檔案。 startscript 載入檔案並要求 Main 運行。引號屬於文字指令；路徑反斜線被保留。請參閱IDE以了解啟動錯誤，因為 Exec 不會回傳確認。

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
