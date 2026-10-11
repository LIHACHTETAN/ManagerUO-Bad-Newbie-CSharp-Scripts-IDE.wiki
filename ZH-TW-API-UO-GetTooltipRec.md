[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

讀取結構化屬性：cliloc ID 和每個條目的參數OPL。

## 參數

- `ObjID` — 必需的 serial/ID 對象，而非 type 也不是 cliloc。接受 int、十進位/十六進位字串、self、backpack、lasttarget、finditem 或名稱 AddObject。 0表示沒有物體。

## 傳回值

Array<Array> 是屬性行的單一快照。每行等於 [clilocID:int,parameters:Array<string>]。 rows[i][0]是本地化訊息的編號，rows[i][1]是參數數組。 ArrayLength(行) — 屬性數； ArrayLength(參數) — 一個屬性的參數數。如果 ObjID=0 或未收到記錄，則為空數組。這不是 ID 項目清單或完成的文字。

## 行為

- 快取條目立即返回。如果缺少OPL，則查詢屬性最多等待120毫秒；取消該過程會中斷等待。已知的空OPL不會引起預期。
- 如ClilocLoader 所示，會跳過初始服務選項卡。清空內部參數儲存位置； #將號碼儲存為字串，以便後續本地化。未知參數會產生空數組。
- 更改傳回的數組不會更改客戶端的快取。對於文字使用GetTooltip/GetCliloc；翻譯一行 - GetClilocByID(clilocID, 參數)。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。查看所有房產號碼 - 直接腳本

**參數與執行流程：**

- ObjID=lasttarget — 物件。 rows 包含屬性，i 是0 的索引。 row[0] 是 cliloc，不是 serial。
- 循環在空數組上失敗。每筆記錄都被處理一次。

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。翻譯每筆記錄及其參數 - 腳本函數

**參數與執行流程：**

- GetClilocByID接收clilocID=row[0]並替換數組=row[1]。
- 參數保持有序。不要傳遞整行而不是參數數組。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。取得已知屬性的數字參數 - 腳本類

**參數與執行流程：**

- 想要 - ID 財產的範例；替換為所需的 cliloc。 args[0] 是第一個參數，最初是string。
- 在Val之前，檢查參數的數量和數字格式。此參數可以是文字或#cliloc 連結。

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
