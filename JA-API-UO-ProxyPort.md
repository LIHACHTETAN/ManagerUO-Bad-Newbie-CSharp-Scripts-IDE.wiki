[Українська](API-UO-ProxyPort) · [Русский](RU-API-UO-ProxyPort) · [English](EN-API-UO-ProxyPort) · [Deutsch](DE-API-UO-ProxyPort) · [Français](FR-API-UO-ProxyPort) · [Italiano](IT-API-UO-ProxyPort) · [Español](ES-API-UO-ProxyPort) · [繁體中文](ZH-TW-API-UO-ProxyPort) · [日本語](JA-API-UO-ProxyPort) · [한국어](KO-API-UO-ProxyPort)

# UO.ProxyPort

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.ProxyPort();
```

現在のプロファイルのプロキシ ポートを読み取り、アドレスとポートのペアを確認します。

## 引数

パラメータはありません。

## 戻り値

int: 1..65535 に設定されたプロキシ ポート。 0 直接接続用。これはゲームサーバーのポートではありません。

## 動作

- パラメータはありません。接続なしの場合も含めて、このセッションの所有者の設定を読み取ります。プロキシを有効または無効にせず、プロキシにアクセスせず、再接続したり、パスワードを公開したりしません。マネージド プロキシを使用しない通常の Full は、直接接続値を返します。接続の変更を適用するには、プロファイルを変更し、セッションを再起動します。プロファイルはログインとゲーム接続の両方に使用されます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 UO.ProxyPort - 1 - 直接スクリプト

**引数と実行の流れ：**

- Main は現在の設定を返します。 proxy.example.invalid:1080 の場合、アドレスは「proxy.example.invalid」、ポート 1080、UseProxy == 1 です。直接接続の場合は、それぞれ「」、0、0。サンプル ドメインはスタブであり、動作するプロキシではありません。

```csharp
return UO.ProxyPort();
```

### 2。 UO.ProxyPort — 2 — スクリプト関数

**引数と実行の流れ：**

- RouteLabel は、設定されたルートの署名を構築します: アドレス:ポート、または直接接続の場合は「direct」。ログイン名とパスワードが読み取れません。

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

### 3。 UO.ProxyPort - 3 - シナリオクラス

**引数と実行の流れ：**

- RequireRoute はアドレス = "proxy.example.invalid"、ポート = 1080 を受け取ります。 UO.Connect までの 3 つの設定をすべて確認します。不一致がある場合、接続なしで 0 が与えられます。マッチは接続を要求し、1 を与えます。これはリクエストであり、ゲームへの参加を確認するものではありません。両方のプラグを交換します。 UO.Connected 別途ご確認ください。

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
