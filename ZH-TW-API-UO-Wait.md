[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.Wait(object? waitTimeMS);
```

將目前腳本暫停指定的毫秒數。在重複狀態檢查之間很有用，可防止腳本連續循環運行。

## 參數

- `waitTimeMS` — 以毫秒為單位的整數時間：1000 = 一秒。使用0..2147483647。這不是步數，不是秒數，也不是伺服器確認逾時。

## 傳回值

void - 沒有結果。使用單獨的線路撥打電話。延遲結束並不意味著物體已經移動、法術已經完成、或連接已經建立：單獨檢查所需的狀態。

## 行為

- 零不會產生真正的延遲，也不適合作為快速循環中的暫停。負時間並不意味著無限大：UO.Wait將其減少到0； UO.Wait/sleep 可以透過主動回調來拒絕它，並且在沒有它們的客戶端橋中它不會等待。對於可移植腳本，僅使用非負時間。

## 範例.csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 簡單範例

將這段程式碼存為獨立的 `.csx` 檔案執行。參數直接出現在呼叫中；請將範例名稱、serial 和網址替換成自己的值。

指令是獨立的陳述式。前面的訊息表示呼叫開始，並非伺服器已完成動作的確認。

```csharp
UO.Print("Calling UO.Wait");
UO.Wait(250);
```

### 1。 UO.Wait - 1 - 直接脚本

**參數與執行流程：**

- 250 - 四分之一秒。等待後執行下一行；延遲完成訊息是範例的文本，而不是返回的結果。

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2。 UO.Wait — 2 — 腳本函數

**參數與執行流程：**

- WaitForOnline 已在此腳本中完整聲明。參數20表示最多二十個250毫秒的暫停。在暫停前檢查連接，並在最後一次暫停後再次檢查連接。助手返回狀態 Connected (1/0)； wait 指令本身不回傳任何內容，也不連接到伺服器。

```csharp
return  RunScenario();
 object? RunScenario()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.Wait - 3 - 場景類

**參數與執行流程：**

- 此循環恰好讀取三個重量讀數。讀數之間有兩次 500 毫秒的暫停，最後一次之後沒有暫停。第一次讀取和重量發生變化時會列印一則訊息。前面的變數儲存要比較的值，而不是調整遊戲權重。

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 命令實作

C# 區分大小寫。請使用正確的 UO 名稱。數值旗標應與 0 比較；只有回傳型別為 bool 時才使用 bool。

### `UO.Wait(waitTimeMS)` — `UO.Wait(Any)`

**參數:** `waitTimeMS` (Any)

**結果:** `void` / `Unit`.

**呼叫時:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`](ZH-TW-Runtime-Helpers-9#helper-9c101b0f584344bd).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ZH-TW-Runtime-Helpers-C#helper-cdc8797b38537800).
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](ZH-TW-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ZH-TW-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```

內部實作程式碼，不能作為獨立腳本執行。

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
