[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

寫入命名腳本設定以供以後透過UO.GetGlobal讀取。重複的條目會取代相同鍵的值。

## 參數

- `name` — 縮寫名稱。大小写很重要：“Loot”和“loot”是不同的键。这不是文件路径。
- `GlobalRegion` - GlobalRegion - 自訂區域標籤，VarName - 裡面的名稱；兩者都轉換為字串。在這種形式中，兩個部分的大小寫並不重要。標籤 0 和 1 有效，但不啟用跨設定檔共享，也不選擇伺服器儲存。請勿在這些名稱中使用 U+001F 控制分隔符號。
- `VarName` - GlobalRegion - 自訂區域標籤，VarName - 裡面的名稱；兩者都轉換為字串。在這種形式中，兩個部分的大小寫並不重要。標籤 0 和 1 有效，但不啟用跨設定檔共享，也不選擇伺服器儲存。請勿在這些名稱中使用 U+001F 控制分隔符號。

## 傳回值

void - 無回傳值。作為單獨的一行調用，不分配結果並與 true 進行比較。

## 行為

- 短形式和區域形式是當前運行時狀態下的兩個獨立的儲存。 SetGlobal("x", value) 不會寫入 GetGlobal(0, "x")。快照包括兩個存儲，但呼叫本身不保存檔案：寫入磁碟是由設定檔保存機製完成的。其他設定檔不會自動接收這些值。全域var/變數宣告和 GList 是獨立的機制。
- 保留的「N/A」（縮寫形式）和「」（區域形式）與缺少一個 GetGlobal 沒有什麼區別。對於設置，請選擇缺席標記以外的有效值，或建立單獨的缺席鍵。先檢查字串，然後轉換數字。
- [UO.GetGlobal](ZH-TW-API-UO-GetGlobal) · [UO.SetGlobal](ZH-TW-API-UO-SetGlobal) · [UO.GListGet](ZH-TW-API-UO-GListGet)
- 在常規用戶端主機中，此狀態資料取自GetPersistentState管理器，並且對於同一世界/設定檔的腳本/聊天/巨集是通用的，且不屬於一個腳本。另一個進程或明顯獨立的InjectionRuntimeState具有不同的狀態。載入/清除設定檔可以取代它；已儲存的serial仍然會根據載入的世界進行檢查。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 SetGlobal - 1 - 直接脚本

**參數與執行流程：**

- 延遲：manual.delay - 名稱； 350/600 - 毫秒。 GetGlobal 讀取該行，IsNumeric 在 Val 之前檢查它。 UO.Wait 僅暫停此腳本。此範例不會更改網路速度。

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2。 SetGlobal — 2 — 腳本函數

**參數與執行流程：**

- 模式：手動和聚集-不同區域標籤；模式鍵。讀取MANUAL/MODE可找到手動/模式。只有隱藏模式才會觸發隱藏技能； SetGlobal本身在遊戲中不會執行任何操作。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 SetGlobal - 3 - 場景類

**參數與執行流程：**

- ReadDelay（名稱，後備）完整顯示：對於缺失、非數字或超出50–5000 設定範圍的情況，返回備用 350 毫秒。此週期僅限於三次等待嘗試，而不是無限。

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
