[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.GetScriptPath(object? arg0);
```

アクティブな起動ソース ファイルのパスを読み取ります。

## 引数

- `ScriptIndex` - 必須 ScriptIndex - 整数、新しい GetScriptsList からのゼロからのインデックス。負のインデックスまたは欠落しているインデックスの場合は、記述された空/不明の結果が返されます。件名のserial、手順の名前、またはIDEからの起動のIDを渡さないでください。

## 戻り値

string: ソースファイルの保存されたパス、またはインデックスがない場合は「」。ファイルを実行するとき、これは通常フルパスです。コマンドまたはソースのメモリ内に通常のファイルがない可能性があります。

## 動作

- 実行中および一時停止中の起動が考慮されます。完了済みでキャンセルリクエストを受け取ったものは除きます。通常、実行中のスクリプトはそれ自体を考慮します。 IDE タブをロードするだけでは起動とみなされません。
- インデックスは起動順の現在の位置です。スクリプトの開始/停止により位置がずれることがあります。異なる呼び出しでは、共通のアトミック スナップショットは形成されません。次の制御コマンドの前にリストを再読み取りします。
- GetScriptsList はインデックス、GetScriptsCount は数量、GetScriptState はスリーステートコードを与えます。一方を他方に置き換えたり、null 以外の結果を true として扱ったりしないでください。
- ScriptIndex=0 は、最初の現在の実行を選択します。結果はそのソースを示します。このコマンドは、このファイルを開いたり、保存したり、実行したりしません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最初の呼び出しと結果 - 直接スクリプト

**引数と実行の流れ：**

- 指定された C#-スクリプトを実行します。渡される数字 0 はインデックスを表します。空の括弧は引数がないことを意味します。テキスト Print はメッセージの例にすぎません。
- ScriptIndex=0 は、最初の現在の実行を選択します。結果はそのソースを示します。このコマンドは、このファイルを開いたり、保存したり、実行したりしません。
- string: ソースファイルの保存されたパス、またはインデックスがない場合は「」。ファイルを実行するとき、これは通常フルパスです。コマンドまたはソースのメモリ内に通常のファイルがない可能性があります。
- 必須の ScriptIndex は整数で、新しい GetScriptsList からのゼロからのインデックスです。負のインデックスまたは欠落しているインデックスの場合は、記述された空/不明の結果が返されます。項目のserial、手順の名前、またはIDEからの起動のIDを渡さないでください。

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。ループまたは条件で使用する - スクリプト関数

**引数と実行の流れ：**

- コマンド共有の具体例です。配列のインデックス付けはゼロから始まります。長さをご確認の上お取り扱いください。 UO.Wait(250) が使用される場合、250 ミリ秒待機します。
- ScriptIndex=0 は、最初の現在の実行を選択します。結果はそのソースを示します。このコマンドは、このファイルを開いたり、保存したり、実行したりしません。
- string: ソースファイルの保存されたパス、またはインデックスがない場合は「」。ファイルを実行するとき、これは通常フルパスです。コマンドまたはソースのメモリ内に通常のファイルがない可能性があります。
- 必須の ScriptIndex は整数で、新しい GetScriptsList からのゼロからのインデックスです。負のインデックスまたは欠落しているインデックスの場合は、記述された空/不明の結果が返されます。項目のserial、手順の名前、またはIDEからの起動のIDを渡さないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3。完全なヘルパー関数 - スクリプト クラス

**引数と実行の流れ：**

- Main の下には関数全体があります。そのパラメータと結果は、それが呼び出すAPI-コマンドとは別に説明されます。
- ReadScriptPath は、パスが空の場合にのみフォールバック パラメータを置き換えます。これは別の関数であり、新しい GetScriptPath オーバーロードではありません。
- string: ソースファイルの保存されたパス、またはインデックスがない場合は「」。ファイルを実行するとき、これは通常フルパスです。コマンドまたはソースのメモリ内に通常のファイルがない可能性があります。
- 必須の ScriptIndex は整数で、新しい GetScriptsList からのゼロからのインデックスです。負のインデックスまたは欠落しているインデックスの場合は、記述された空/不明の結果が返されます。項目のserial、手順の名前、またはIDEからの起動のIDを渡さないでください。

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
