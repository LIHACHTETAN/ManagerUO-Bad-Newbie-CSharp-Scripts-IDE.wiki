[Українська](API-UO-OpenIDE) · [Русский](RU-API-UO-OpenIDE) · [English](EN-API-UO-OpenIDE) · [Deutsch](DE-API-UO-OpenIDE) · [Français](FR-API-UO-OpenIDE) · [Italiano](IT-API-UO-OpenIDE) · [Español](ES-API-UO-OpenIDE) · [繁體中文](ZH-TW-API-UO-OpenIDE) · [日本語](JA-API-UO-OpenIDE) · [한국어](KO-API-UO-OpenIDE)

# UO.OpenIDE

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? arg0);
```

## 引数

- `filePath` — オプションのパス。空白/空白 - ファイルを選択せず​​にエディタを開きます。相対は _manager.AutoloadPath から解決され、絶対は保持されます。

## 戻り値

void - 値がありません。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.OpenIDE は要求されたパスを準備し、Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは OpenIDE コマンドでは実行されません。
- エディターはグラフィカル ウィンドウであり、外部の Launch アプリケーションではありません。ファイルの読み取り/表示は、パスとエディター ロジックの存在に依存します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。直接呼び出し - 直接スクリプト

**引数と実行の流れ：**

- グラフィックエディター C# IDE を開きます。

```csharp
UO.OpenIDE();
```

### 2。明示的なオプション - スクリプト関数

**引数と実行の流れ：**

- Bridge.OpenIDE は要求されたパスを準備し、Invoke は YokoScriptEditorGump.Open(_world,requested) を呼び出します。ファイルのスクリプトは OpenIDE コマンドでは実行されません。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- エディターはグラフィカル ウィンドウであり、外部の Launch アプリケーションではありません。ファイルの読み取り/表示は、パスとエディター ロジックの存在に依存します。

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```
