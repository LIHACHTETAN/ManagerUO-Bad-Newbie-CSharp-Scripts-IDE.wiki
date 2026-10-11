[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# 移動 — 2

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## 參考章節

[1](ZH-TW-UO-Topic-movement) · [2](ZH-TW-UO-Topic-movement-Part-2)

## 完整指令說明

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="uo-setrunmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRunMountTimer(object? arg0);
```

設定騎馬跑步的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setrunmounttimer-參數"></a>
### 參數

- `Value` — 所需的整數毫秒數。範圍100..2000；較小的值，包括0和負值，上升到100，較大的值下降到2000。

<a name="uo-setrunmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetRunMountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setrunmounttimer-行為"></a>
### 行為

- 此設定適用於騎乘模式。標準和最小允許值為100 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setrunmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setrunmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=100 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=200 將 100 毫秒加到標準間隔。這項變更僅適用於騎馬跑步。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=true。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於100。此範例不移動字元並恢復原始間距。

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="uo-setrununmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetRunUnmountTimer(object? arg0);
```

設定步行步幅間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setrununmounttimer-參數"></a>
### 參數

- `Value` — 所需的整數毫秒數。範圍200..2000；較小的值，包括0和負值，上升到200，較大的值下降到2000。

<a name="uo-setrununmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetRunUnmountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setrununmounttimer-行為"></a>
### 行為

- 此設定適用於步行模式。標準和最小允許值為200 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setrununmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setrununmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=200 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=300 將 100 毫秒加到標準間隔。這項變更僅適用於步行跑步。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=true。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於200。此範例不移動字元並恢復原始間距。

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="uo-setwalkmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetWalkMountTimer(object? arg0);
```

設定騎馬行走的步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setwalkmounttimer-參數"></a>
### 參數

- `Value` — 所需的整數毫秒數。範圍200..2000；較小的值，包括0和負值，上升到200，較大的值下降到2000。

<a name="uo-setwalkmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetWalkMountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setwalkmounttimer-行為"></a>
### 行為

- 此設定適用於騎乘模式。標準和最小允許值為200 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setwalkmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setwalkmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=200 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=300 將 100 毫秒加到標準間隔。這項變更僅適用於騎馬。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=false。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於200。此範例不移動字元並恢復原始間距。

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-簽章"></a>
### C# 簽章

```csharp
void UO.SetWalkUnmountTimer(object? arg0);
```

設定行走步數間隔。用於故意減慢或恢復到標準速度。您無法使用此命令將移動速度加快到超出標準速度。

<a name="uo-setwalkunmounttimer-參數"></a>
### 參數

- `Value` — 所需的整數毫秒數。範圍400..2000；較小的值，包括0和負值，上升到400，較大的值下降到2000。

<a name="uo-setwalkunmounttimer-傳回值"></a>
### 傳回值

void - 沒有值。使用單獨的線路撥打電話。若要讀取應用的間距，請使用 UO.GetWalkUnmountTimer()。這不是伺服器對步驟的確認。

<a name="uo-setwalkunmounttimer-行為"></a>
### 行為

- 此設定適用於步行模式。標準和最小允許值為400 ms；上限為2000毫秒。其他三種模式有單獨的設定。
- 這是角色的本地移動間隔，而不是 ping、FPS、尋路超時或測量的伺服器步驟持續時間。增加數量會減慢移動速度；低於標準間隔不會加快資料包的發送速度。
- 隊伍本身不會開始移動，不會登上坐騎，也不會改變步行/跑步模式。駕駛時選擇模式；客戶端也會考慮伺服器指定的速度模式和航班。
- 此設定對於該客戶端的移動是通用的：可以透過手動控制、地圖路線和其他腳本來使用。暫時更改，保留先前的值，操作結束後恢復；不要同時從多個程式更改一種模式。
- 轉身和斜步與正常動作不同。伺服器確認、通訊延遲和障礙可能會增加實際時間。客戶端不會發送一系列加速步驟來彌補遺失的幀。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-setwalkunmounttimer-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-setwalkunmounttimer-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1恢復標準節奏---直接腳本"></a>
#### 1。恢復標準節奏 - 直接腳本

**參數與執行流程：**

- 值=400 — 毫秒。該呼叫設定後續移動，但不啟動路線。

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2暫時減慢一個動作請求---腳本功能"></a>
#### 2。暫時減慢一個動作請求 - 腳本功能

**參數與執行流程：**

- 值=500 將 100 毫秒加到標準間隔。此變更僅適用於步行。例如，選擇一個自由方向。
- UO.Step 得到 Direction=2 且正在運行=false。代碼7只能表示轉彎；其他代碼不是true/false。 `finally` 在正常關機或錯誤處理時恢復先前的設定。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3檢查防止值過低的保護---腳本類"></a>
#### 3。檢查防止值過低的保護 - 腳本類

**參數與執行流程：**

- 應用 Value=1 後等於400。此範例不移動字元並恢復原始間距。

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="uo-step-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

請求單步/旋轉，如果發送了一步，則等待伺服器確認。

<a name="uo-step-參數"></a>
### 參數

- `Direction` - 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `Running` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。

<a name="uo-step-傳回值"></a>
### 傳回值

int: 7 — 此步驟已確認或僅執行轉彎； 5 — 伺服器拒絕了該步驟； 4 — 確認逾時（直到 10000 多發性硬化症）; 3 — 該步驟被客戶端阻止； 2 — 隊列已滿； 0 - 一般故障、關機或缺乏耐力。這不是 true/false：例如非零代碼 5 意味著拒絕。

<a name="uo-step-行為"></a>
### 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮moveCheckStamina、moveExitOnDisconnect 和moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在沒有分析結果的情況下循環重複該命令，並且UO.Wait：運動隊列和伺服器速度受到限制。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

<a name="uo-step-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-step-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1向東邁進---直接腳本"></a>
#### 1。向東邁進 - 直接腳本

**參數與執行流程：**

- Direction=2 — E，跑步=false — 步驟。
- 檢查確切的代碼7；要確認移動，請比較前後的 X/Y。

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2區分旋轉和平移---腳本函數"></a>
#### 2。區分旋轉和平移 - 腳本函數

**參數與執行流程：**

- Direction=0 — N. 在呼叫之前和之後讀取座標。
- 旋轉或故障時可能位置不變，因此單獨需要結果。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3運行時處理伺服器故障---腳本類"></a>
#### 3。運行時處理伺服器故障 - 腳本類

**參數與執行流程：**

- Direction=4 — S, Running=true.
- 代碼5—伺服器故障。 UO.Wait=250 ms 指定腳本暫停，不保證下次嘗試會成功。

<a name="uo-step-標準行駛速度"></a>
### 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="uo-stepq-c-簽章"></a>
### C# 簽章

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

請求通過隊列一步；附加表格可以等待隊列空閒並確認。

<a name="uo-stepq-參數"></a>
### 參數

- `direction` - 方向 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW。此實作適用於按位 &7;使用 0..7 為了清楚起見。
- `run` - true/1 - 運行請求，false/0 - 步驟。伺服器運動延遲仍然存在；這不是速度倍增器。
- `timeout` — 可選的佇列等待時間（以毫秒為單位）。 0/負數不等待釋放；waitForAck=true 且超時 =0 預計在 10000 毫秒前確認。如果值為正數，則等待確認會收到相同持續時間的單獨時間段。
- `queue` — 可選標誌，預設true。請求步驟時，false傳輸forcePacket；不會覆寫伺服器限製或清除累積的佇列。
- `waitForAck` - false/缺席 - 立即回傳語句的結果。 true — 對於發送的步驟，等待確認/拒絕。

<a name="uo-stepq-傳回值"></a>
### 傳回值

int 沒有 waitForAck: 0..255 — 發送請求的序列，包括有效的 0; 256 - 僅轉彎； -2 ——對顧客造成的障礙； -1 - 一般故障/佇列已滿/關閉/耐力。和 waitForAck=true: 7 - 確認， 5 - 伺服器故障， 4 - 暫停; -1/-2/256 保留之前的意思。數位 7 以一種無需等待的形式 - 順序，而不是確認。檢查具體的數字代碼；如果（結果）為 int V C# 不可接受的。

<a name="uo-stepq-行為"></a>
### 行為

- 一支隊伍可以先輪換角色；這並不一定意味著要移動到下一個方塊。
- 考慮moveCheckStamina、moveExitOnDisconnect 和moveOpenDoor。伺服器封禁和本地封禁是不同的。
- 不要在沒有分析結果的情況下循環重複該命令，並且UO.Wait：運動隊列和伺服器速度受到限制。
- 如果不等待，則命令不會確認位置變更。 LastStepQUsedDoor 表示嘗試開門，而不是該步驟的結果。
- 遊戲串流上的QueueStep檢查玩家、連接、方向、隊列、節奏和本地流量。在Player.Walk之前，每次呼叫分別記錄其序列和Walker的Confirm/Deny代；然後傳回 Result 以及此快照。 Step和pending StepControlled只檢查這個存儲的對，而不檢查下一個請求的公共字段；替補球員/沃克以普遍拒絕結束了等待。確認另一個常規命令不會確認此步驟。沒有移動的旋轉仍然是一個單獨的情況。

<a name="uo-stepq-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-stepq-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1無需等待即可取得序列---直接腳本"></a>
#### 1。無需等待即可取得序列 - 直接腳本

**參數與執行流程：**

- 方向=2 — E，跑=false。兩個參數表示正常設置，無需等待確認。
- 序列=0是有效的分階段成功；序列=256表示旋轉。

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2等待確認-腳本功能"></a>
#### 2。等待確認-腳本功能

**參數與執行流程：**

- direction=4 — S, run=true, timeout=1500 多發性硬化症。隊列=true, waitForAck=true.
- 等待座位然後確認可能需要最多兩個 1500 毫秒的時間間隔。 256需要單獨考慮旋轉。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3單獨處理本地wall-script類"></a>
#### 3。單獨處理本地wall-script類

**參數與執行流程：**

- 方向 =6 — W，跑=false；timeout=0不排隊等待；隊列=false請求forcePacket，waitForAck=false。
- ForcePacket不賦予穿牆的權利。對於-2，計算不同的路由，而不是再次發送到相同的小區。

<a name="uo-stepq-標準行駛速度"></a>
### 標準行駛速度

最小步數間隔：步行-步行400毫秒，跑步200毫秒；騎乘-步行200毫秒，跑步100毫秒。

這些是標準客戶端限制，而不是為您的分片自動定義的設定。伺服器速度和飛行模式是分開計算的。腳本計時器可以減慢移動速度，但不會減少這些限制。

步骤、路线、Follow、鼠标/按键控制和地图使用角色的共享队列。伺服器替換路線、轉彎或調整位置不會取消步驟請求後剩餘的暫停。延遲之後，沒有快速突發來補償遺失的幀。等待確認、障礙和溝通不良可能會減慢行動速度。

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="uo-movebetweentwocorners-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? arg0);
```

兩側方塊被遮蔽的對角線解析度。

<a name="uo-movebetweentwocorners-參數"></a>
### 參數

- `value` — 可選的新值。 0 禁止，非零變為1。無論客戶端的配置如何，伺服器都可能拒絕此類傳遞。

<a name="uo-movebetweentwocorners-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movebetweentwocorners-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movebetweentwocorners-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movebetweentwocorners-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。 0 禁止，非零變為1。無論客戶端的配置如何，伺服器都可能拒絕此類傳遞。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="uo-movecheckstamina-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? arg0);
```

移動指令的最低耐力。

<a name="uo-movecheckstamina-參數"></a>
### 參數

- `value` — 可選的新值。整數>=0；負數變成0。零關閉閾值檢查。

<a name="uo-movecheckstamina-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movecheckstamina-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 預設為1。值0禁用此本地檢查；正值設定最小耐力。低於閾值時，發射將被拒絕或停止移動，而不是等待耐力恢復。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movecheckstamina-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movecheckstamina-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveCheckStamina();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movecheckstamina-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

<a name="uo-movecheckstamina-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=15。整數>=0；負數變成0。零關閉閾值檢查。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveCheckStamina(15);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movecheckstamina-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? arg0);
```

連線中斷時停止/拒絕移動。

<a name="uo-moveexitondisconnect-參數"></a>
### 參數

- `value` — 可選的新值。 0 關閉，非零變成1。停用驗證可防止您在沒有連線的情況下在伺服器上移動。

<a name="uo-moveexitondisconnect-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveexitondisconnect-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveexitondisconnect-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveexitondisconnect-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=1。 0 關閉，非零變成1。停用驗證可防止您在沒有連線的情況下在伺服器上移動。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="uo-moveheuristicmult-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? arg0);
```

探路者啟發式乘數以百分比表示。

<a name="uo-moveheuristicmult-參數"></a>
### 參數

- `value` — 可選的新值。整數 >=0 被保留；在搜尋至少1之前。 100值對應於通常的估計； >100可能更喜歡更快的搜索，而沒有最低成本保證。當Optimized=false時，使用1。

<a name="uo-moveheuristicmult-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveheuristicmult-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveheuristicmult-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveheuristicmult-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=100。整數 >=0 被保留；在搜尋至少1之前。 100值對應於通常的估計； >100可能更喜歡更快的搜索，而沒有最低成本保證。當 Optimized=false 時，使用1。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="uo-moveopendoor-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? arg0);
```

嘗試打開行進方向的門。

<a name="uo-moveopendoor-參數"></a>
### 參數

- `value` — 可選的新值。 0 關閉，非零變成1。 NewMoveXY/MoveXYZ 中的明確 openDoors 在呼叫期間取代此標誌。

<a name="uo-moveopendoor-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveopendoor-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 預設為0。在1，門禁單元在 A* 期間被認為可以通過；在該步驟之前嘗試打開特定的相鄰門。如果沒有已知的門對象，則使用OpenDoor查詢。
- 該標誌本身不會關閉門。關閉由角色打開的門是一個單獨的客戶端設定；鎖上的門或伺服器禁令可能會擾亂路線。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveopendoor-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveopendoor-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=1。 0 關閉，非零變成1。 NewMoveXY/MoveXYZ 中的明確 openDoors 在呼叫期間取代此標誌。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="uo-movethroughcorner-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? arg0);
```

一側單元被阻擋時單元間對角線的解析度。

<a name="uo-movethroughcorner-參數"></a>
### 參數

- `value` — 可選的新值。 0禁止，非零變為1。如果兩邊的方塊都被阻擋，則塗抹moveBetweenTwoCorners。

<a name="uo-movethroughcorner-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movethroughcorner-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movethroughcorner-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movethroughcorner-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。 0禁止，非零變為1。如果兩邊的方塊都被阻擋，則塗抹moveBetweenTwoCorners。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="uo-movethroughnpc-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

允許嘗試穿過字元。

<a name="uo-movethroughnpc-參數"></a>
### 參數

- `value` — 可選的新值。整數>=0，負數變成0；積極允許嘗試。顯式的avoidMobiles指定單一呼叫的反向約束。

<a name="uo-movethroughnpc-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-movethroughnpc-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 預設為1000。值0將載入的角色儲存為障礙物；值 >0 允許嘗試通過它們。這不是耐力閾值：值1和1000包含相同的狀態。伺服器的存取禁令仍然有效。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-movethroughnpc-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-movethroughnpc-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=0。整數>=0，負數變成0；積極允許嘗試。顯式 avoidMobiles 指定單一呼叫的反向約束。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="uo-moveturncost-c-簽章"></a>
### C# 簽章

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? arg0);
```

尋找路徑時改變方向的額外成本。

<a name="uo-moveturncost-參數"></a>
### 參數

- `value` — 可選的新值。整數>=0，負數變成0。這是路線的權重，而不是毫秒：直步花費 10，對角線花費 14，這是每轉的附加價值。

<a name="uo-moveturncost-傳回值"></a>
### 傳回值

int 是目前儲存的值。不帶參數僅讀取；帶參數傳回應用上述規則後的值。這是一種設置，而不是運動的結果。

<a name="uo-moveturncost-行為"></a>
### 行為

- 此設定儲存在運行時狀態中，並在啟動時由相應命令使用；變更不會自動覆蓋已建置的路徑。
- 傳回原始值顯示為正常完成。崩潰後，不會執行以下恢復行。
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

<a name="uo-moveturncost-獨立的-c-腳本"></a>
### 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

<a name="uo-moveturncost-簡單範例"></a>
#### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1讀取設定-直接腳本"></a>
#### 1。讀取設定-直接腳本

**參數與執行流程：**

- 沒有爭論，狀態就不會改變。
- value 是該設定的數值。

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2設定顯式值---腳本函數"></a>
#### 2。設定顯式值 - 腳本函數

**參數與執行流程：**

- 值=14。整數>=0，負數變成0。這是路線的權重，而不是毫秒：直步花費 10，對角線花費 14，這是每轉的附加價值。
- 應用程式顯示的是節省的價值，而不是目標的成功實現。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3應用於腳本的某一部分---腳本類"></a>
#### 3。應用於腳本的某一部分 - 腳本類

**參數與執行流程：**

- previous 儲存初始設定； NewMoveXY 僅限於 3000 毫秒。
- 最後一條指令在正常運動返回後恢復設定。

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
