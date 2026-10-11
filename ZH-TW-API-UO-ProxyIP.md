[Українська](API-UO-ProxyIP) · [Русский](RU-API-UO-ProxyIP) · [English](EN-API-UO-ProxyIP) · [Deutsch](DE-API-UO-ProxyIP) · [Français](FR-API-UO-ProxyIP) · [Italiano](IT-API-UO-ProxyIP) · [Español](ES-API-UO-ProxyIP) · [繁體中文](ZH-TW-API-UO-ProxyIP) · [日本語](JA-API-UO-ProxyIP) · [한국어](KO-API-UO-ProxyIP)

# UO.ProxyIP

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.ProxyIP();
```

讀取目前設定檔的代理位址以在連接之前驗證所選路由。

## 參數

沒有參數。

## 傳回值

string：指定的 IP 或 DNS 代理名稱。用於直接連接的空字串。 DNS-name 這裡沒有轉換為IP；這不是遊戲伺服器位址。

## 行為

- 沒有參數。讀取此會話擁有者的設置，包括在沒有連接的情況下。不啟用或停用代理、不存取代理、不重新連線或洩漏密碼。沒有託管代理程式的常規 Full 傳回直接連線值。若要套用連線更改，請變更設定檔並重新啟動其會話。此設定檔用於登入和遊戲連線。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.ProxyIP - 1 - 直接脚本

**參數與執行流程：**

- Main 返回目前設定。對於 proxy.example.invalid:1080，位址為“proxy.example.invalid”，連接埠1080，UseProxy == 1。對於直接連接，分別為「」、0、0。範例域是存根，而不是工作代理。

```csharp
return UO.ProxyIP();
```

### 2。 UO.ProxyIP — 2 — 腳本函數

**參數與執行流程：**

- 此數組包含兩個完全匹配的已解析位址。只有當 UseProxy == 1 時，循環才會比較配置的名稱，如果匹配則回傳 1，否則回傳 0。將名稱替換為您自己的名稱。這是配置檢查，而不是遠端代理的真實性。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
    allowed[0] = "proxy.example.invalid";
    allowed[1] = "127.0.0.1";
    if (Truth(UO.UseProxy()))
    {
        var index = 0;
        while (Truth(index < ArrayLength(allowed)))
        {
            if (Truth(UO.ProxyIP() == allowed[index]))
            {
                return 1;
            }

            index = index + 1;
        }
    }

    return 0;
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.ProxyIP - 3 - 場景類

**參數與執行流程：**

- RequireRoute 接收位址=“proxy.example.invalid”，連接埠=1080。檢查直到 UO.Connect 的所有三個設定。不匹配導致 0 沒有連接。比賽要求連接並給予1；這是一個請求，而不是進入遊戲的確認。更換兩個插頭； UO.Connected 單獨檢查。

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
