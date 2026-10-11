[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

檢查是否在指定時間內收到來自遊戲伺服器的新回應。在網路延遲後繼續腳本之前很方便。

## 參數

- `timeout` — 超時 / timeoutMS — 一次嘗試的等待時間（以毫秒為單位），轉換為 int。負值限制為零。使用0可以發送請求，但不需要回應；這不是無限超時。
- `timeoutMS` — 超時 / timeoutMS — 一次嘗試的等待時間（以毫秒為單位），轉換為 int。負值限制為零。使用0可以發送請求，但不需要回應；這不是無限超時。
- `retries` - 重試 - 嘗試總數，而不是額外重複的次數。轉換為 int 並限制為 1。例如，(250, 3) - 在 250 毫秒內最多嘗試 3 次；成功的回應會提前完成檢查。

## 傳回值

數字標誌int：1（滿足條件）-收到新回應；0（不滿足條件）- 請求不可能或過時限。单参数注册object？实际上返回这个int。這不是 ping 值或嘗試次數。

## 行為

- CheckLag() 嘗試一次，等待 10000 毫秒。 CheckLag(timeoutMS) - 一次具有指定期望的嘗試。 CheckLag(超時，重試)重複檢查，直到成功或嘗試總次數用完。
- 等待會延遲呼叫腳本而不是確認遊戲操作。該命令不會重新連接，也不會更改網路設定。伺服器可能不會回應 echo: failure 本身並不能證明連線已中斷。時間還取決於流調度；不要對每一幀調用主動檢查。停止腳本會中斷等待。
- [UO.GetPing](ZH-TW-API-UO-GetPing) · [UO.CheckLag](ZH-TW-API-UO-CheckLag) · [UO.IsOnline](ZH-TW-API-UO-IsOnline)

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 CheckLag - 1 - 直接脚本

**參數與執行流程：**

- 沒有參數的表單最多可以等 10 秒。 true 表示新的迴聲響應。隱藏由單獨的命令調用，並且可以被遊戲機制覆蓋。

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 CheckLag — 2 — 腳本函數

**參數與執行流程：**

- 250 — 等待一次嘗試，3 — 總嘗試次數。如果成功，則不再進行進一步的嘗試；使用 0 腳本不會繼續。這不是 250 ms ping 測量或三個額外的重複。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 CheckLag - 3 - 場景類

**參數與執行流程：**

- CanContinue(timeoutMs, attempts) 先檢查UO.IsOnline，然後檢查最新答案。 false 和 0 對這個謂詞來說是等價的。 500 ms 和2 嘗試次數分別指定；此功能不會觸發自動重連。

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
