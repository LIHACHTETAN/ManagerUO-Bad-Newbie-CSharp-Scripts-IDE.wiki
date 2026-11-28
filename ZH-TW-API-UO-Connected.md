[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.Connected();
```

檢查當前會話是否在遊戲世界中以及其遊戲連線是否開啟。在角色動作之前或等待輸入時使用。

## 參數

沒有參數。

## 傳回值

int。 1 - 同時有一個玩家、一張載入的卡片和一個活動的遊戲套接字；否則0。登入階段開啟的客戶端視窗、字元清單或TCP連線並不表示1。數字標誌int：1（滿足條件），0（不符合條件）。這是一個數字標誌：在 C# 中檢查結果 != 0 或結果 == 0。 int 與 true/false 和 if（結果）的直接比較是不允許的。

該命令的結果是一個數字標誌： 1 表示滿足條件， 0 - 未實現。後 var 結果=命令（...）檢查是否（結果！= 0) 或 if (結果 == 0）。儲存一次呼叫的結果：重複呼叫可以再次執行該操作或讀取已經變更的狀態。

## 行為

- 無參數：serial、type、角色名、IP無法傳遞。 UO.Online()、UO.Connected() 和 UO.IsOnline() 檢查相同的內容。這是給定會話擁有者的狀態，而不是其他管理員設定檔的狀態。
- 此命令僅讀取本地狀態。它不發送 ping、不連接、不暫停，也不檢查 Internet 的可用性。閱讀後，連接可能會改變； 1不保證下一個動作成功。
- UO.Wait 需要毫秒。連線遺失時自動暫停和手動暫停會延遲範例的執行：只有在暫停解除後，逾時檢查才會繼續。這些命令不會自行取消暫停，也不會啟用自動重新連線。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

將一次呼叫的結果輸出到日誌。數值不會轉換成 `bool`；若結果是陣列，則顯示元素數量。

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1。不要離線執行遊戲技能-直接腳本

**參數與執行流程：**

- false 相當於0。 return 將 Main 終止到UseSkill。隱藏是技能名稱UseSkill的唯一參數。對於1，腳本只要求使用技能；結果取決於角色和伺服器的狀態。
- 此命令僅讀取本地狀態。它不發送 ping、不連接、不暫停，也不檢查 Internet 的可用性。閱讀後，連接可能會改變； 1不保證下一個動作成功。

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。無連線時請求連線-腳本函數

**參數與執行流程：**

- 與 0 比較檢查目前連接，而不是自動重新連接設定。不含參數的Connect使用已儲存的設置，不等待登入完成。在已經開始的登入期間重複命令不應建立第二個會話。
- 此命令僅讀取本地狀態。它不發送 ping、不連接、不暫停，也不檢查 Internet 的可用性。閱讀後，連接可能會改變； 1不保證下一個動作成功。

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。等待世界在時間限制下準備好 - 場景類

**參數與執行流程：**

- WaitForWorld(timeoutMs) ​​是一個完整顯示的使用者定義函數，而不是內建指令。 5000 — 預算（以毫秒為單位），UO.Wait(50) — 檢查間隔。負值給出false；0只允許現成的世界。 Timer 測量秒，因此差值乘以1000。必須提前關閉自動暫停，否則Main退出。函數不會呼叫Connect，並且不會在時間到期時取消已開始的輸入。
- 此命令僅讀取本地狀態。它不發送 ping、不連接、不暫停，也不檢查 Internet 的可用性。閱讀後，連接可能會改變； 1不保證下一個動作成功。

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

### `UO.Connected()` — `UO.Connected()`

**參數:** 沒有參數。

**結果:** `dynamic` / `Any`.

**呼叫時:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](ZH-TW-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
