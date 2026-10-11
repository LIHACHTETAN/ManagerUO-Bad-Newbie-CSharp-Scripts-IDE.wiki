[Українська](API-UO-LastJournalMessage) · [Русский](RU-API-UO-LastJournalMessage) · [English](EN-API-UO-LastJournalMessage) · [Deutsch](DE-API-UO-LastJournalMessage) · [Français](FR-API-UO-LastJournalMessage) · [Italiano](IT-API-UO-LastJournalMessage) · [Español](ES-API-UO-LastJournalMessage) · [繁體中文](ZH-TW-API-UO-LastJournalMessage) · [日本語](JA-API-UO-LastJournalMessage) · [한국어](KO-API-UO-LastJournalMessage)

# UO.LastJournalMessage

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.LastJournalMessage();
```

最新のローカル ログ エントリのテキストを読み取ります。

## 引数

パラメータはありません。

## 戻り値

string — 新しいエントリのテキスト。ログがない場合、またはエントリ自体に空のテキストが含まれている場合は、空の文字列。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- Journal(0) と同じ方法で、Line* の選択とフィールドを更新します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。 Read and save text - direct script

**引数と実行の流れ：**

- 引数はありません。 text は現在の最後の行をコピーします。
- 読み終わった後の印刷自体が最後のメッセージになる場合があります。

```csharp
var text = UO.LastJournalMessage();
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
    var text = UO.LastJournalMessage();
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
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```
