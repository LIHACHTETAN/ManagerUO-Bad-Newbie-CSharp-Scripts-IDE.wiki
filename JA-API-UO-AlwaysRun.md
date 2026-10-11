[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

現在の ClassicUO プロファイルの常時実行設定を読み取るか変更します。

## 引数

- `enabled` - `0` は常時実行を無効にします。ゼロ以外の値を指定するとオンになります。

## 戻り値

引数のない形式は、設定が有効な場合は `1` を返し、そうでない場合は `0` を返します。引数形式は `null` を返します。

## 動作

- 値は現在のプロファイルから読み取られます。設定が `AlwaysRun` に変更され、現在のプロファイルが保存されます。アクティブなプロファイルがない場合、ゲッターは `0` を返し、セッターはクライアント ログにエラーを報告し、設定を変更しません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。設定を読んでください。 1 は、常時運転が有効であることを意味します。 - 直接スクリプト

**引数と実行の流れ：**

- 設定を読んでください。 1 は、常時運転が有効であることを意味します。

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2。常時実行を有効にし、現在のプロファイル設定を保存します。 - スクリプト機能

**引数と実行の流れ：**

- 常時実行を有効にし、現在のプロファイル設定を保存します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3。常時実行が現在有効になっている場合にのみ無効にします。 - スクリプトクラス

**引数と実行の流れ：**

- 常時実行が現在有効になっている場合にのみ無効にします。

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
