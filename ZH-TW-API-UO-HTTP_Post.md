[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

使用 POST 方法將文字傳送至其 HTTP 服務並回傳回應文字。例如，腳本可以報告路線停靠點。這不是現成的 Telegram/Discord 命令：它們的協定、授權和請求格式需要單獨的支援。

## 參數

- `URL` - 必需 string：完整地址 http:// 或 https://. 將 example.com 替換為您的服務地址。此請求不需要遊戲和遊戲伺服器；使用進程的正常網路連接，而不是遊戲代理設定檔。
- `PostData` — 強制 string 帶請求正文。由UTF-8發送，內容類型：text/plain；字符集=utf-8。沒有自動表單編碼並切換到 application/json。 System.Text.Json.JsonSerializer.Serialize 僅產生文字：範例伺服器應完全接受 JSON 作為文字/純文字。您無法使用這些命令配置自訂標頭。

## 傳回值

string — 响应文本；也可以通过 HTTP_Body() 访问它。这不是bool，也不是代码HTTP。空字串並不表示錯誤，但非空字串並不表示伺服器上的操作成功。

## 行為

- 最後的回應僅儲存在腳本的當前運行時。該運行時的下一個GET/POST將取代它；其他同時運行的腳本不會改變它。答案不會儲存到設定檔中。如果您在下一個請求後需要它，請提前將正文和標頭複製到變數中。
- GET/POST 在執行腳本執行緒中等待回應。請求和讀取正文的總時間為20秒。停止腳本會取消等待； HTTP_Body/HTTP_Header 沒什麼期待。即使FileStream被傳輸，整個body也會被載入到記憶體中；這不是大檔案的串流下載。
- 在缺少/未知編碼的情況下，文字根據回應的字元集進行解碼 - UTF-8。答案HTTP 4xx/5xx 也已閱讀。當網路錯誤或逾時時，用戶端寫入錯誤，body和headers變空； Try/Catch 不會取代對預期回應的檢查。腳本取消的範圍進一步擴大。 Try/Catch 可以擷取本機檔案寫入或無效參數錯誤。
- POST 更新主體和標頭，並傳回與字串相同的主體。不要因為回應為空就自動重複POST：伺服器可能已經執行了該操作。範例中的已接受/狀態檢查是與您的服務達成的協議，而不是HTTP-成功的內建標誌。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。檢查服務的約定回應-直接腳本

**參數與執行流程：**

- 該服務接受文字“路線已停止”，並根據協議以“接受”進行回應。 Main 仅返回此文本的 true；这是对服务协议的检查，而不是对 HTTP 代码的检查。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2。發送序列化的JSON並解析JSON響應 - 腳本函數

**參數與執行流程：**

- System.Text.Json.JsonSerializer 轉義字典字串。檢查JSON後讀取狀態值；將演示地址替換為您的地址。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3。儲存回應直到下一個請求 - 腳本類

**參數與執行流程：**

- firstReply和firstHeaders存儲答案POST。隨後的GET取代了內部緩衝區，但局部變數仍然包含第一個回應。
- example.com 地址僅供參考，不提供此類服務。用你自己的替換它們；運行該範例會產生一個真正的HTTP查詢。此範例不執行遊戲操作。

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
