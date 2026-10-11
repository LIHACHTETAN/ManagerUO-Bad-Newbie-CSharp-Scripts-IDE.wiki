[Українська](API-UO-GameServerIPString) · [Русский](RU-API-UO-GameServerIPString) · [English](EN-API-UO-GameServerIPString) · [Deutsch](DE-API-UO-GameServerIPString) · [Français](FR-API-UO-GameServerIPString) · [Italiano](IT-API-UO-GameServerIPString) · [Español](ES-API-UO-GameServerIPString) · [繁體中文](ZH-TW-API-UO-GameServerIPString) · [日本語](JA-API-UO-GameServerIPString) · [한국어](KO-API-UO-GameServerIPString)

# UO.GameServerIPString

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.GameServerIPString();
```

構成されたサーバーアドレスをクライアントのグローバル設定から読み取ります。

## 引数

パラメータはありません。

## 戻り値

string — 設定。GlobalSettings.IP、または値がない場合は空の文字列。

## 動作

- 現在のブリッジのGameServerAddress は、グローバル設定 IP を読み取ります。これは DNS/ネットワーク リクエストではなく、実際のピアのアドレスをチェックするものでもありません。マネージャー セッションは独自の接続パラメーターを持つことができます。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。アドレスの読み取り - 直接スクリプト

**引数と実行の流れ：**

- 現在のグローバル設定を返します IP.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

### 2。空のアドレスのチェック - スクリプト関数

**引数と実行の流れ：**

- 空白の値は、構成がなく、ネットワーク障害が測定されていないことを示します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。スナップショットの保存 - スクリプト クラス

**引数と実行の流れ：**

- 変数には、最初の呼び出しで取得した文字列が格納されます。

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
