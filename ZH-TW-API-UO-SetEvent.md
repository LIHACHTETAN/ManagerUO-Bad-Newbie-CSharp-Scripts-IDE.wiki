[Українська](API-UO-SetEvent) · [Русский](RU-API-UO-SetEvent) · [English](EN-API-UO-SetEvent) · [Deutsch](DE-API-UO-SetEvent) · [Français](FR-API-UO-SetEvent) · [Italiano](IT-API-UO-SetEvent) · [Español](ES-API-UO-SetEvent) · [繁體中文](ZH-TW-API-UO-SetEvent) · [日本語](JA-API-UO-SetEvent) · [한국어](KO-API-UO-SetEvent)

# UO.SetEvent

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetEvent(object? arg0, object? arg1);
void UO.SetEvent(object? arg0, object? arg1, object? arg2);
void UO.SetEvent(object? arg0, object? arg1, object? arg2, object? arg3);
```

啟用或停用對角色狀態變化的監控，並允許您選擇一次性或重複反應。例如，您可以在死亡後取消一次剩餘目標，或收到有關耐力不足的警告。處理程序與條件分開指定；主腳本應該繼續執行UO.Wait。

## 參數

- `name` — 具有以下五個名稱之一的字串：ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大小寫並不重要；前綴 ev 是可以接受的，例如 evChangeMana。邊緣周圍的空白被刪除。沒有事件的數字目錄；任意名稱不會建立新事件。
- `nameValue` — 事件名稱與名稱相同；這是四參數形式中第一個參數的名稱，而非可選值。
- `stateValue` - true/1 開啟監聽，false/0 取消訂閱。傳遞不帶引號的布林值。在數值轉換中，任何非零整數都包含觀察值。停用不會等待或停止已執行的處理程序。
- `repeatOrHandler` — 第三個參數有兩個目的。非數字非空字串（例如“OnManaChanged”）指定自動重複處理程序。 Number/bool 設定僅重複：false/0 — 一次操作，true/1 — 重複；此表單中未指派任何處理程序。字串“1”也是數字，不是過程名稱。對於一次性處理程序，請使用四個參數。
- `repeatValue` - 採用具有四個參數的形式： false/0 - 在第一次偵測到轉換後刪除訂閱，true/1 - 將其保留以供下一次變更。當找不到處理程序或管理器拒絕其啟動時，一次性訂閱也會被取消；不要將事件的偵測與程式的成功完成混為一談。

## 傳回值

void - 無值。在单独的行上调用，没有 var 结果 = 并且不与 true/1 进行比较。完成注册并不确认处理程序已找到、启动，或者服务器已采取操作。如果在事件中找不到过程名称，则不会发生调用。

## 行為

- 兩個參數： false 停用該事件； true 涉及在沒有處理程序的情況下重複觀察。任何具有匹配名稱的過程都不會被自動替換。此表格不會回傳結果，也不會取代 HP/Mana/Dead 測試。
- 這四個參數明確指定事件名稱、啟用、重複和處理程序。兩個布林參數均不含引號寫入。 false/0 = 一次：在偵測到第一個轉換後而不是在處理程序結束後取消訂閱。
- 重新註冊一個事件會取代其先前的設置，並將當前狀態記住為新的參考點。對一個腳本中的一個規範化名稱的訂閱 SetEvent 和 SetEventProc 使用一筆記錄並且不會累積。
- ChangeHitPoints 將目前HP self 與先前的快照進行比較；在失去和恢復生命值時都會觸發。 ChangeMana 和 ChangeStamina 在兩個方向上的反應類似。這不僅僅是傷害、法力消耗或疲勞。
- 當生→死的轉變時會觸發死亡。註冊一個已經死亡的角色不會立即呼叫處理程序；復活後再次死亡可以再次觸發。
- SeeNewPlayer 比較已下載的手機集（不包括 0 和 self）。這個名字並不意味著測試實際的玩家：這包括NPC和生物。每次檢查一個或多個新的 serial 會導致一次啟動嘗試。離開的mobile從加載組中回歸也可以被認為是新的外觀。 ID 不會傳遞給處理程序 - 必須單獨找到必要的物件。
- UO.Wait 和 WaitAsync 將等待分為最多25 ms 的時間間隔，並在每個時間間隔後檢查事件； UO.Wait(0) 也執行檢查。這是輪詢可用狀態而不是攔截每個網路封包：可能會錯過檢查之間的快速變更和返回。在沒有UO.Wait或主腳本完成後的計算週期中沒有持續的監控。
- 處理程序名稱透過 RegisterRoutine 與 C# 委託預先關聯。回調在本次會話中非同步執行；一項任務不會與其自身疊加。主腳本結束後，禁止她進一步的行動。
- 訂閱是指正在運行的腳本的實例。在創建它的 Main 中將其刪除：單獨啟動的處理程序內的同名命令將更改其自己的訂閱。取消註冊不會停止已經執行的處理程序。使用 try/`finally` 來正常退出或可處理的錯誤；強制停止也會停止對此腳本的進一步輪詢。
- 註冊時，未知的非空事件名稱將被拒絕，並顯示系統訊息。空名稱沒有任何作用。僅在觸發時才檢查處理程序是否存在；最好透過SubExists提前檢測其名稱錯誤，並檢查IDE中的腳本。

在 C# 中，必須明確註冊處理程序：RegisterRoutine("Handler", Handler)。 HP、法力和耐力的更改透過本機事件隊列進行；死亡和SeeNewPlayer與當地世界的快照進行檢查。帶參數的直接訂閱可以透過 SubscribeEvent("UO.JournalEntry", handler) 和類似的本機名稱取得。當此執行完成或取消時，所有訂閱都會被釋放。

## 已上傳C#-文件

除了本地委託之外，當前管理器還支援明確加載 C#- 使用 Child.csx::Main 等鍵進行輸入。 SubExists 和 FunRunning 接受這樣的密鑰； CallSub 運行文件，無需 Args, 一個 Exec("exec Child.csx::Main 'north gate' 42") 傳輸 Args。帶空格的鍵在裡面的引號裡 Exec。唯一的短名稱是可以接受的，模糊的名稱不會選擇隨機檔案。本地註冊優先。文件啟動在當前世界/管理器中擁有自己的上下文和生命週期；本地代表屬於註冊它們的執行。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。死亡後取消一次不完整的目標 - 直接腳本

**參數與執行流程：**

- 觀察持續八秒。已經死亡的角色的死亡不會立即呼叫處理程序。本例不再處理復活後的第二次死亡事件。
- 處理程序在執行時檢查目標的活動遊標，然後呼叫CancelTarget。在此範例中，沒有取消沒有活動遊標的準備佇列。腳本不復活角色，停止所有腳本，也不結束主線。如果您想讓目標保持活動狀態，請不要執行該範例。

```csharp
var registrationOnFirstDeath = RegisterRoutine("OnFirstDeath", OnFirstDeath);
UO.SetEvent("Death", true, false, "OnFirstDeath");
try
{
    UO.Wait(8000);
}
finally
{
    UO.SetEvent("Death", false);
}

void OnFirstDeath()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
        UO.Print("Death detected: active targeting cancelled");
    }
    else
    {
        UO.Print("Death detected: no active target");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。重複耐力警告：簡短形式 - 腳本功能

**參數與執行流程：**

- 24 × 250 毫秒 – 六秒。 10 是處理程序中的閾值，而不是附加參數SetEvent。耐力的增加也是由處理程序引起的，但對於 10 的值，不會顯示該訊息。
- true、「OnFatigue」與true、true不同：後一個選項指定重複而無需過程。該腳本不會增加耐力或改變伺服器速度。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnFatigue = RegisterRoutine("OnFatigue", OnFatigue);
    UO.SetEvent("evChangeStamina", true, "OnFatigue");
    try
    {
        for (int tick = (int)(1); tick <= 24; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEvent("ChangeStamina", false);
    }

    return null;
}

void OnFatigue()
{
    var staminaNow = UO.Stamina();
    if (Truth(staminaNow < 10))
    {
        UO.Print("Stamina is " + Convert.ToString(staminaNow) + ": consider resting");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。在不累積訂閱的情況下切換法力處理程序 - 腳本類

**參數與執行流程：**

- 在前兩秒，每個偵測到的變化都會觸發 OnManaLog。在接下來的三秒內，使用OnLowMana。註冊第二個處理程序本身不會觸發它。
- 替換不會中斷已經運行的舊過程。這些短處理程序不使用 Main 局部變數。如果禁止實施程序，則管理員可以拒絕啟動 - 對於此模式，請直接在 Main 檢查 Mana。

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
        var registrationOnManaLog = RegisterRoutine("OnManaLog", OnManaLog);
        var registrationOnLowMana = RegisterRoutine("OnLowMana", OnLowMana);
        UO.SetEvent("ChangeMana", true, true, "OnManaLog");
        try
        {
            UO.Wait(2000);
            UO.SetEvent("ChangeMana", true, true, "OnLowMana");
            UO.Wait(3000);
        }
        finally
        {
            UO.SetEvent("ChangeMana", false);
        }

        return null;
    }

    void OnManaLog()
    {
        UO.Print("Mana now: " + Convert.ToString(UO.Mana()));
    }

    void OnLowMana()
    {
        if (Truth(UO.Mana() < 20))
        {
            UO.Print("Mana below 20: check the cost before casting");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
