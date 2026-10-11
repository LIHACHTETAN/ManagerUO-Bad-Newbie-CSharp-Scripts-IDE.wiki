[Українська](API-UO-WaitJournalLineSystem) · [Русский](RU-API-UO-WaitJournalLineSystem) · [English](EN-API-UO-WaitJournalLineSystem) · [Deutsch](DE-API-UO-WaitJournalLineSystem) · [Français](FR-API-UO-WaitJournalLineSystem) · [Italiano](IT-API-UO-WaitJournalLineSystem) · [Español](ES-API-UO-WaitJournalLineSystem) · [繁體中文](ZH-TW-API-UO-WaitJournalLineSystem) · [日本語](JA-API-UO-WaitJournalLineSystem) · [한국어](KO-API-UO-WaitJournalLineSystem)

# UO.WaitJournalLineSystem

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.WaitJournalLineSystem(object? arg0, object? arg1, object? arg2);
```

作成者 System の名前を含む適切なメッセージを待ちます。

## 引数

- `StartTime` - 必須の開始ラベル: int Now() ミリ秒単位、0 - 実行の開始。 LineTime からの double OLE の日付 (現代の日付 20000…100000 日) も受け入れられます。 20000…100000 全体は常にミリ秒であり、日付ではありません。エントリーの年齢は伝えないでください。
- `Convert.ToString` — 検索された部分文字列または | によるいくつかの代替 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。大文字と小文字を区別しない検索。
- `MaxWaitTimeMS` — ミリ秒単位の必須の int タイムアウト。正の値は待機を制限します。0 は制限なしで待機することを意味します。負の値は0に制限されます。スクリプトを停止すると待機が中断されます。

## 戻り値

テキストが見つかった場合は bool - true、一致せずに正のタイムアウトが発生した場合は false。これは指標や数量ではありません。スクリプト内ではブール値を1/0として表示することもできます。

コマンドの結果は数値フラグです。1 は条件が満たされたことを意味し、0 は条件が満たされていないことを意味します。 var result = command(...) の後、(result != 0) または (result == 0) を確認します。 1 回の呼び出しの結果を保存します。呼び出しを繰り返すと、アクションを再度実行したり、すでに変更された状態を読み取ることができます。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 初期境界は呼び出されたときに固定され、ポーリングはほぼ 25 ミリ秒ごとに行われます。期待自体はスキルやアイテムをトリガーしません。待機後のLineCountは最後の検索を指します。
- この翻案では、システムは作成者の名前によって識別されます (大文字と小文字は区別されません)。チームは総合ジャーナル ClassicUO と協力しています。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。ラベルの保存後に待機 - 直接スクリプト

**引数と実行の流れ：**

- 開始済み — 待機するまでの制限。 3000 — ミリ秒単位の最大待機時間。パターンには 2 つの結果が含まれています。
- false — この期間内にテキストが見つかりませんでした。サーバーは別の表現を使用した可能性があります。

```csharp
var started = Now();
var found = UO.WaitJournalLineSystem(started, "success|failed", 3000);
if (Truth(found))
{
    UO.Print(UO.GetFoundedText());
}
else
{
    UO.Print("Timeout");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。実行開始からのショートチェック - スクリプト機能

**引数と実行の流れ：**

- 0 - ランタイムの開始。タイムアウトは無効になりません。 100 - タイムアウト。
- 見つかった行は、呼び出しの前にすでにログに存在している可能性があります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitJournalLineSystem(0, "notice", 100)))
    {
        var author = UO.LineName();
        UO.Print(author);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3。選択した行のカレンダー境界 - スクリプト クラス

**引数と実行の流れ：**

- スタンプは、Convert.ToInt32/Convert.ToString を使用せずに double LineTime を保存します。これは、Now() ではなく、カレンダーの日付です。 1500 — 待機するミリ秒。
- 境界線がオンになります。応答が含まれている場合は、選択した文字列自体が適切である可能性があります。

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
        var text = UO.Journal(0);
        if (Truth(UO.LineIndex() >= 0))
        {
            var stamp = UO.LineTime();
            var found = UO.WaitJournalLineSystem(stamp, "response", 1500);
            UO.Print(Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
