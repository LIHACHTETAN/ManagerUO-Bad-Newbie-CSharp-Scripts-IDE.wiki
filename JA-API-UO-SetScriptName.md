[Українська](API-UO-SetScriptName) · [Русский](RU-API-UO-SetScriptName) · [English](EN-API-UO-SetScriptName) · [Deutsch](DE-API-UO-SetScriptName) · [Français](FR-API-UO-SetScriptName) · [Italiano](IT-API-UO-SetScriptName) · [Español](ES-API-UO-SetScriptName) · [繁體中文](ZH-TW-API-UO-SetScriptName) · [日本語](JA-API-UO-SetScriptName) · [한국어](KO-API-UO-SetScriptName)

# UO.SetScriptName

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetScriptName(object? arg0, object? arg1);
```

1 つのアクティブな実行の表示名を変更します。リスト内で実行中のタスクと GetScriptName を介して実行中のタスクを区別するのに役立ちます。

## 引数

- `ScriptIndex` - 必須 ScriptIndex - 現在の起動インデックス: 0 は最初のインデックスを意味し、次に 1、2... GetScriptsList を介して取得します。これはファイル名である serial ではなく、StartScript の結果でもありません。負のインデックスまたは欠落したインデックスは何も変わりません。
- `Value` - 必須の値 - 文字列に変換された新しい名前。スペースは使用できます。空の文字列も受け入れられます。これは現在の実行の署名であり、ソース内のファイルまたはプロシージャの新しい名前ではありません。

## 戻り値

void - 戻り値はありません。この通話を true/1 と比較しないでください。別途GetScriptStateを読んで状態を確認してください。このような読み取りの結果は、0 (開始なし)、1 (実行中)、2 (一時停止) になります。

## 動作

- 現在のセッションの実行でのみ機能します。実行せずに開いているタブはアクティブな起動ではありません。停止しても元のファイルは削除されず、サーバーへの接続も切断されません。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。タスクに明確な名前を付けます - 直接スクリプト

**引数と実行の流れ：**

- MineOre はアクティブな実行で検索され、マイニングは新しい署名です。引用符内の名前はユーザーが作成したもので、置き換えることができます。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.SetScriptName(index, "Mining");
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。異なるファイルからのタスクを区別する - スクリプト機能

**引数と実行の流れ：**

- wantedPath を絶対パスに置き換えます。このファイルの最初のアクティブな起動の署名は変更されますが、ディスク上のファイルは同じ場所に残ります。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
    var index = FindFileRun(wantedPath);
    if (Truth(index >= 0))
    {
        UO.SetScriptName(index, "Worker A");
    }

    return null;
}

dynamic FindFileRun(dynamic wantedPath)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
        {
            return index;
        }
    }

    return -1;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
```

### 3。署名に状態を追加 - スクリプト クラス

**引数と実行の流れ：**

- GetScriptState = 2 は、一時停止したテキストを名前に追加します。これは 1 回限りの署名です。継続後に自動的に更新されず、一時停止自体は制御されません。
- インデックスは動的です。別の実行が完了した後に位置が移動する可能性があります。複数の API 呼び出しはアトミックな操作ではありません。これらの例は、リストへの変更が並行して行われないように設計されています。アクションの前に目的の起動を再度探し、UO.Wait 経由でインデックスを保存しないでください。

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
        var index = FindNamedRun("Mining");
        if (Truth(index >= 0))
        {
            var newName = "Mining";
            if (Truth(UO.GetScriptState(index) == 2))
            {
                newName = "Mining (paused)";
            }

            UO.SetScriptName(index, newName);
        }

        return null;
    }

    dynamic FindNamedRun(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
