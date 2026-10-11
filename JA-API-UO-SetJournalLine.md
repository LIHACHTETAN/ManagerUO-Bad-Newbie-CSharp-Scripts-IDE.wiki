[Українська](API-UO-SetJournalLine) · [Русский](RU-API-UO-SetJournalLine) · [English](EN-API-UO-SetJournalLine) · [Deutsch](DE-API-UO-SetJournalLine) · [Français](FR-API-UO-SetJournalLine) · [Italiano](IT-API-UO-SetJournalLine) · [Español](ES-API-UO-SetJournalLine) · [繁體中文](ZH-TW-API-UO-SetJournalLine) · [日本語](JA-API-UO-SetJournalLine) · [한국어](KO-API-UO-SetJournalLine)

# UO.SetJournalLine

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.SetJournalLine(object? arg0);
void UO.SetJournalLine(object? arg0, object? arg1);
```

行のテキストを変更します。別の 1 引数形式で検索の下限を指定します。

## 引数

- `index` — フォーム (インデックス,テキスト) の場合: 0 からの現在のインデックス。0 は改行です。フォーム (インデックス) の場合: インデックス Journal ではなく、内部バッファの先頭からスキップされた古い行の数。 0 では制限が解除されます。負の 1 つの引数の範囲は 0 に制限されます。
- `StringIndex` — 互換性のある 2 つの引数のログのインデックスの名前: 0 からの現在のインデックス Journal。
- `text` — 空白行を含む、既存の行の新しいテキスト。テキスト置換フォームでは必須です。
- `Text` — 互換性のある登録内の同じテキスト値。

## 戻り値

void - 戻り値はありません。インデックスが無効な場合、2 引数形式は何も変更しません。引数が 1 つの形式ではテキストは変更されません。

## 動作

- 置換はローカルで行われ、サーバーには何も送信されません。著者/時間フィールドは保持されます。すでに選択されているテキスト スナップショットは、Journal まで、または検索が繰り返されるまで同じままです。
- 1 つの引数の境界は、非推奨の拡張機能です。つまり、現在のバッファー内の古い行の数です。記録が追放/削除されると、その意味が変わります。アクション間の信頼できる境界を得るには、Now() で InJournalBetweenTimes を使用します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。最後の行をマーク - 直接スクリプト

**引数と実行の流れ：**

- 0 — 新しい行; 2 番目の引数は新しい全文です。
- これにより、ローカル バッファが変更されます。読み取りと書き込みの間に新しいメッセージが到着する場合があります。インデックスは一定ではありません ID。

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.SetJournalLine(0, "[read] " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。テキストを空の文字列に置換 - スクリプト関数

**引数と実行の流れ：**

- 空行はテキストを置き換えますが、エントリやその作成者は削除されません。
- 無効なインデックスはスキップされます。存在する場合は、text="" であっても true にすることができます。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetJournalLine(0, "");
    var text = UO.Journal(0);
    var exists = UO.LineIndex() >= 0;
    UO.Print(Convert.ToString(exists));
    return null;
}
```

### 3。検索制限の解除 - スクリプトクラス

**引数と実行の流れ：**

- 1 つの引数 0 は、古い行をスキップしないことを意味します。これはコマンドの別の形式です。
- 制限なしで大文字と小文字を区別せずに検索します。このフォームではテキストは置き換えられません。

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
        UO.SetJournalLine(0);
        var found = UO.InJournal("notice", -1);
        UO.Print(Convert.ToString(found));
        return null;
    }
}
```
