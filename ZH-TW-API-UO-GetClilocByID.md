[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

從遊戲檔案翻譯 cliloc 模板並替換傳遞的參數。

## 參數

- `ClilocID` - 強制 int - 本地化訊息的ID，而不是物件的serial，也不是graphic。例如，結果GetTooltipRec的行[0]中的數字。
- `Params` — 強制替換陣列 <string>，順序為 ~1_...~、~2_...~。允許有一個標量值：它成為一個字串的陣列。對於不帶參數的模板，可以傳遞空字串。 #number 元素引用另一個 cliloc。元素轉換為字串；最好明確傳遞字串。

## 傳回值

string — 翻譯後的模板，帶有來自 Params 的替換。如果沒有 cliloc 載入程序，則傳回空字串。如果 ID 未知，則載入的 ClilocLoader 傳回診斷文字 MegaCliloc：缺少此編號和取代參數。不回傳 cliloc ID 或成功標誌。

## 行為

- 對於物件屬性，首先GetTooltipRec(ObjID)：訊息號碼和物件不同ID。對於所有屬性的現成文本，請使用 GetTooltip(ObjID)。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。不含通配符的範本 - 直接腳本

**參數與執行流程：**

- ClilocID=1042971 — 範例編號；替換為您需要的。 Params 是作為單一空值傳遞的空字串。
- 對於沒有通配符標記的模式，空參數不會變更文字。如果模板需要數據，請傳遞數組，如下例所示。

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2。傳遞兩個值——腳本函數

**參數與執行流程：**

- ClilocID=1042971 是模板的範例。 args[0]和args[1]佔據第一個和第二個參數的位置。
- 索引變數宣告[1]建立兩個元素：0到1。使用 ID 模板，它需要適當的參數。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3。翻譯第一個不動產 - 腳本類

**參數與執行流程：**

- 第一個參數是clilocID屬性；第二個是現成的參數陣列。
- 檢查至少一筆記錄的存在。所有參數均從伺服器接收並與其ID一起傳送。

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
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
