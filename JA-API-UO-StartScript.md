[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.StartScript(object? arg0);
```

## 引数

## 戻り値

int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。

## 動作

- 実行中および一時停止中の起動が考慮されます。完了済みでキャンセルリクエストを受け取ったものは除きます。通常、実行中のスクリプトはそれ自体を考慮します。 IDE タブをロードするだけでは起動とみなされません。
- インデックスは起動順の現在の位置です。スクリプトの開始/停止により位置がずれることがあります。異なる呼び出しでは、共通のアトミック スナップショットは形成されません。次の制御コマンドの前にリストを再読み取りします。
- GetScriptsList はインデックス、GetScriptsCount は数量、GetScriptState はスリーステートコードを与えます。一方を他方に置き換えたり、null 以外の結果を true として扱ったりしないでください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最初の呼び出しと結果 - 直接スクリプト

**引数と実行の流れ：**

- 指定された C#-スクリプトを実行します。渡される数字 0 はインデックスを表します。空の括弧は引数がないことを意味します。テキスト Print はメッセージの例にすぎません。
- 例の前に、指定された Worker.csx ファイルを別途作成します。無効またはアクセスできないパス、不適切なメイン、無効な C#、または無効な並列実行により、エラーが発生します。前回の実行がまだ停止している場合は、遅延再試行が可能です。開始を受け入れることは完了を意味しません。短いスクリプトは、返品された数量を読み取る前に終了する場合があります。
- int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。
- 必須 ScriptPath は文字列です。相対パスは、このクライアントの AutoLoad フォルダーから始まります。絶対パスも使用できます。パスはスペースで引用符で囲みます。トップレベルコードを備えた .csx、またはサポートされているエントリポイント C# を備えた通常の .cs/.csproj が必要です。

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ループまたは条件で使用する - スクリプト関数

**引数と実行の流れ：**

- コマンド共有の具体例です。配列のインデックス付けはゼロから始まります。長さをご確認の上お取り扱いください。 UO.Wait(250) が使用される場合、250 ミリ秒待機します。
- 例の前に、指定された Worker.csx ファイルを別途作成します。無効またはアクセスできないパス、不適切なメイン、無効な C#、または無効な並列実行により、エラーが発生します。前回の実行がまだ停止している場合は、遅延再試行が可能です。開始を受け入れることは完了を意味しません。短いスクリプトは、返品された数量を読み取る前に終了する場合があります。
- int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。
- 必須 ScriptPath は文字列です。相対パスは、このクライアントの AutoLoad フォルダーから始まります。絶対パスも使用できます。パスはスペースで引用符で囲みます。トップレベルコードを備えた .csx、またはサポートされているエントリポイント C# を備えた通常の .cs/.csproj が必要です。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Main の下には関数全体があります。そのパラメータと結果は、それが呼び出すAPI-コマンドとは別に説明されます。
- TryStartCSharp は結果を 65535 と比較し、true/false を返します。完了を待たず、数量をインデックスに変換しません。
- int: 受け入れられた実行後のアクティブな実行の数。 65535 (0xFFFF) = 起動エラー。これは新しいスクリプトのインデックスでも、bool でも、完了の結果でもありません。
- 必須 ScriptPath は文字列です。相対パスは、このクライアントの AutoLoad フォルダーから始まります。絶対パスも使用できます。パスはスペースで引用符で囲みます。トップレベルコードを備えた .csx、またはサポートされているエントリポイント C# を備えた通常の .cs/.csproj が必要です。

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
