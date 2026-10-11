[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

指定當觀察到的狀態改變時客戶端將運作的過程：例如，當生命值遺失、法力變化或出現新的mobile時。讓您將反應與主循環分開。註冊本身不運行任何東西：主腳本必須保持活動狀態； C#-控制點，WaitAsync和UO.Wait處理事件。

## 參數

- `Eventname` — 具有以下五個名稱之一的字串：ChangeHitPoints、ChangeMana、ChangeStamina、Death、SeeNewPlayer。大小寫並不重要；前綴 ev 是可以接受的，例如 evChangeMana。邊緣周圍的空白被刪除。沒有事件的數字目錄；任意名稱不會建立新事件。

## 傳回值

void - 無值。在单独的行上调用，没有 var 结果 = 并且不与 true/1 进行比较。完成注册并不确认处理程序已找到、启动，或者服务器已采取操作。如果在事件中找不到过程名称，则不会发生调用。

## 行為

- 兩個參數都是必需的。訂閱是重複的：新偵測到的變更會導致新的啟動嘗試。在一個正在執行的腳本中，一個處理程序被指派給一個規範化的事件名稱；重新註冊會取代它並更新初始快照。 SetEventProc(event, "") 在同一腳本中取消訂閱。一次性反應，請使用 SetEvent(event, true, false, "Handler")。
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

### 1。监控10秒的健康变化 - 直接脚本

**參數與執行流程：**

- ChangeHitPoints觀察HP的性格。 OnHealthChanged - 同一載入檔案中 Main 下方/上方的方法名稱。 UO.Wait 處理事件；第二個參數為空將禁用重複。
- 處理程序僅發出警告，不會自動選擇治療。當改變HP60→50→70時，會進行兩個反應；這不是點擊計數器。

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。在準備過程中監控法力和耐力是腳本功能

**參數與執行流程：**

- evChangeMana 和 ChangeMana 是一個事件。有兩個獨立的訂閱和兩個不同的處理程序，而不是同名的兩個處理程序。閾值 20 和 10 可以更改。
- 等待持續5秒。也會偵測資源回收，但當該值已高於閾值時不會發出警告。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。注意新手機，然後停用監控 - 腳本類

**參數與執行流程：**

- SeeNewPlayer 偵測載入的行動裝置集中serial 的出現，包括NPC。一次加載五個生物並不能保證五個召喚。
- GetMobiles() - 單獨讀取實際集合，而不是從事件中讀取ID。選擇敵人需要明確的條件；此範例無意攻擊任何人。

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
