[Українська](API-UO-GListGet) · [Русский](RU-API-UO-GListGet) · [English](EN-API-UO-GListGet) · [Deutsch](DE-API-UO-GListGet) · [Français](FR-API-UO-GListGet) · [Italiano](IT-API-UO-GListGet) · [Español](ES-API-UO-GListGet) · [繁體中文](ZH-TW-API-UO-GListGet) · [日本語](JA-API-UO-GListGet) · [한국어](KO-API-UO-GListGet)

# UO.GListGet

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GListGet(object? arg0);
```

按規則或計數器名稱從臨時清單中讀取值。

## 參數

- `nameValue` — object？被轉換為字串。名稱的比較不區分大小寫：「bandage」和「BANDAGE」是一個鍵。建議使用非空字串名稱；空名稱也是可以接受的。

## 傳回值

object？ — 相同類型的保存值。如果沒有鑰匙，int0。保留的0與缺失的GListGet無法區分；檢查名字。

## 行為

- 此清單屬於運行時實例。其他腳本運行有自己的清單。 GList不是共用的跨設定檔儲存空間；這些指令不會寫入文件，也不會進入已儲存的設定檔狀態。新的運行時得到一個空列表。它也不是var/變數聲明，也不是UO.SetGlobal。
- 新名稱添加到末尾。重複不區分大小寫的名稱會取代其原始位置的含義和拼字。閱讀不會刪除任何內容。如果您需要穩定的索引，則無法在搜尋過程中清除或新增記錄。
- 操作是本地的：沒有資料包、沒有物件搜尋、沒有延遲。 Set/Get 依序找出名稱；對於較大的集合，請使用字典。沒有單獨的命令用於刪除該系列中的一個鍵；清除會清除所有條目。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 GListGet - 1 - 直接脚本

**參數與執行流程：**

- BANDAGE找到繃帶鑰匙。 0x0E21 - graphic繃帶，不是他獨有的serial。

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。 GListGet — 2 — 腳本函數

**參數與執行流程：**

- 完整的函數HasEntry迭代名稱；所以已處理的0與缺失是不同的。對於自己的金鑰，此處使用ASCII-名稱。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 GListGet - 3 - 場景類

**參數與執行流程：**

- 延遲 — 毫秒數；僅當值在 50–5000 範圍內時才呼叫 UO.Wait。該範例等待 350 毫秒。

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
