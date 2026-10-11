[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.HTTP_Body();
```

讀取該腳本最後一個HTTP回應的文字。例如，在 HTTP_Get 之後，您可以使用設定解析 JSON 或將服務的回應與預期字串進行比較。閱讀本身不去網路。

## 參數

沒有參數。

## 傳回值

string — 儲存的文字。在此運行時中的第一個請求之前、流中的GET之後以及網路錯誤之後 - 空行。正常的答案也有空的主體，例如 HTTP 204。請勿將結果與true/false 進行比較作為交付的指示。

## 行為

- 最後的回應僅儲存在腳本的當前運行時。該運行時的下一個GET/POST將取代它；其他同時運行的腳本不會改變它。答案不會儲存到設定檔中。如果您在下一個請求後需要它，請提前將正文和標頭複製到變數中。
- GET/POST 在執行腳本執行緒中等待回應。請求和讀取正文的總時間為20秒。停止腳本會取消等待； HTTP_Body/HTTP_Header 沒什麼期待。即使FileStream被傳輸，整個body也會被載入到記憶體中；這不是大檔案的串流下載。
- 在缺少/未知編碼的情況下，文字根據回應的字元集進行解碼 - UTF-8。答案HTTP 4xx/5xx 也已閱讀。當網路錯誤或逾時時，用戶端寫入錯誤，body和headers變空； Try/Catch 不會取代對預期回應的檢查。腳本取消的範圍進一步擴大。 Try/Catch 可以擷取本機檔案寫入或無效參數錯誤。
- HTTP_Body 只讀取最後一個緩衝區：它不會重複請求，不會清除回應，也不會從其他腳本傳回資料。在二進位 GET 之後，使用 MemoryStream.ToArray() 或儲存的文件，而不是此文字緩衝區。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。僅允許使用預期文字進行操作 - 直接腳本

**參數與執行流程：**

- 該服務必須返回允許。另一個答案（包括空答案）給出false。範例僅計算解析度；不會觸發移動或戰鬥。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2。從兩個答案中收集描述 - 腳本函數

**參數與執行流程：**

- 首先，儲存路線名稱，然後請求描述。如果沒有routeName，第二個GET將取代第一個答案。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3。將二進位流與文字緩衝區分開 - 腳本類

**參數與執行流程：**

- 在 GET 和 System.IO.MemoryStream 之後，位元組位於流中，HTTP_Body 為空。這個規則也適用於正確的二元答案；空文本並不意味著沒有位元組。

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
