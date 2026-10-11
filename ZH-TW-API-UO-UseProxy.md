[Українська](API-UO-UseProxy) · [Русский](RU-API-UO-UseProxy) · [English](EN-API-UO-UseProxy) · [Deutsch](DE-API-UO-UseProxy) · [Français](FR-API-UO-UseProxy) · [Italiano](IT-API-UO-UseProxy) · [Español](ES-API-UO-UseProxy) · [繁體中文](ZH-TW-API-UO-UseProxy) · [日本語](JA-API-UO-UseProxy) · [한국어](KO-API-UO-UseProxy)

# UO.UseProxy

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

## C# 簽章

```csharp
dynamic UO.UseProxy();
```

檢查此會話是否配置為透過代理連線。

## 參數

沒有參數。

## 傳回值

若配置了代理，則為int 1 (true)，否則為0 (false)。在 C# 中檢查 if (result != 0) 或 if (result == 1); result 的類型為 int，因此不允許 if (result) 和與 true 進行比較。該單位不確認代理可用性或成功授權。

## 行為

- 沒有參數。讀取此會話擁有者的設置，包括在沒有連接的情況下。不啟用或停用代理、不存取代理、不重新連線或洩漏密碼。沒有託管代理程式的常規 Full 傳回直接連線值。若要套用連線更改，請變更設定檔並重新啟動其會話。此設定檔用於登入和遊戲連線。

## 獨立的 C# 腳本

每個範例都可以儲存為單獨的檔案`.csx`並在IDE中運行。 `UO`物件和等待函數提供當前遊戲會話的主機。將演示 serial 名稱、座標和地址替換為您自己的。

### 1。 UO.UseProxy - 1 - 直接脚本

**參數與執行流程：**

- Main 返回目前設定。對於 proxy.example.invalid:1080，位址為“proxy.example.invalid”，連接埠1080，UseProxy == 1。對於直接連接，分別為「」、0、0。範例域是存根，而不是工作代理。

```csharp
return UO.UseProxy();
```

### 2。 UO.UseProxy — 2 — 腳本函數

**參數與執行流程：**

- RouteLabel 建構已設定路由的簽章：位址：連接埠或直接連接的「direct」。登入名稱和密碼不可讀。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。 UO.UseProxy - 3 - 場景類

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
