[Українська](API-UO-LastMessage) · [Русский](RU-API-UO-LastMessage) · [English](EN-API-UO-LastMessage) · [Deutsch](DE-API-UO-LastMessage) · [Français](FR-API-UO-LastMessage) · [Italiano](IT-API-UO-LastMessage) · [Español](ES-API-UO-LastMessage) · [繁體中文](ZH-TW-API-UO-LastMessage) · [日本語](JA-API-UO-LastMessage) · [한국어](KO-API-UO-LastMessage)

# UO.LastMessage

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
string UO.LastMessage();
```

最新のローカル ログ エントリのテキストを読み取ります。

## 引数

パラメータはありません。

## 戻り値

string — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空のテキストが含まれている場合は、空の文字列。

## 動作

- このゲッターは新しいエントリを読み取りますが、古い選択範囲 GetFoundedText/Line* を保持します。最後のエントリを選択するには、LastJournalMessage または Journal(0) を使用します。
- プライマリディレクトリ: https://forum.yoko.com.ua/viewtopic.php?p=27633。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 Read and save text - direct script

**引数と実行の流れ：**

- 引数はありません。 text は現在の最後の行をコピーします。
- 読み終わった後の印刷自体が最後のメッセージになる場合があります。

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

### 2。部分文字列のチェック - スクリプト関数

**引数と実行の流れ：**

- FindText は、1 または 0 からの位置を返します。最後の行のみがチェックされます。
- ログ全体を検索するには、InJournal を使用します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3。検索結果との比較 - スクリプトクラス

**引数と実行の流れ：**

- matched は最新が読み取られるまで保存されるため、新しい選択によって変更されることはありません。
- 最後のメッセージは、見つかったメッセージとは異なる場合があります。 found > 0 は検索が成功したことを意味します。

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
