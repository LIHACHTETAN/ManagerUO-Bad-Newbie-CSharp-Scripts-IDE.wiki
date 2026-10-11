[Українська](API-UO-InJournalBetweenTimes) · [Русский](RU-API-UO-InJournalBetweenTimes) · [English](EN-API-UO-InJournalBetweenTimes) · [Deutsch](DE-API-UO-InJournalBetweenTimes) · [Français](FR-API-UO-InJournalBetweenTimes) · [Italiano](IT-API-UO-InJournalBetweenTimes) · [Español](ES-API-UO-InJournalBetweenTimes) · [繁體中文](ZH-TW-API-UO-InJournalBetweenTimes) · [日本語](JA-API-UO-InJournalBetweenTimes) · [한국어](KO-API-UO-InJournalBetweenTimes)

# UO.InJournalBetweenTimes

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
int UO.InJournalBetweenTimes(object? arg0, object? arg1);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2);
int UO.InJournalBetweenTimes(object? arg0, object? arg1, object? arg2, object? arg3);
```

2 つの実行タイムスタンプ間の文字列を検索し、一致する最新のエントリを保存します。

## 引数

- `pattern` — 検索された部分文字列または | によるいくつかの代替 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `text` — 検索された部分文字列または | によるいくつかの代替 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。
- `startTime` — 必須ラベル Now(): ランタイムの開始からの int ミリ秒。 0 - 実行の開始。これはレコードの経過時間や端数の日付 LineTime ではありません。
- `endTime` — オプションの Now() 終了ラベル。省略または正でない場合は、現在の時間が使用されます。正の境界は逆の順序で伝達できます。将来の境界は現在時刻に限定されます。
- `limit` - オプションの 4 番目の引数: -1 - 制限なし、大文字と小文字は区別されません。正の数 — 間隔内の最大行数 (大文字と小文字は区別されます)。 0 および -1 を除く負の値 - 文字列はチェックされません。
- `maxLinesOrIgnoreCase` — 互換性のある登録で制限する 4 番目の引数の別名: -1 は制限と大文字小文字の区別を無効にし、それ以外の場合は非負の行制限を無効にします。

## 戻り値
int: 0 – 適切なラインがありません。正の数値は、1 から始まるログ全体の終わりから数えた、最も新しい一致エントリの位置です。これは一致数やパターン代替数ではありません。ゼロインデックスには LineIndex/GetFoundedTextIndex を使用し、一致数には LineCount を使用し、代替番号には GetFoundedTextID を使用します。後続の新しいメッセージによってインデックスが変更される可能性がありますが、選択したレコードの保存されたフィールドは引き続き使用できます。

## 動作

- Search and Journal/GetJournal/LastJournalMessage は、現在のスクリプト内の 1 つのエントリのテキストとフィールドを保存します。新しいメッセージはこれらのフィールドを置き換えません。レコードが制限付きジャーナルから削除された場合、保持されたフィールドは残りますが、LineIndex/GetFoundedTextIndex は -1 を返します。次の検索または読み取りでは、別のエントリが選択されます。検索の失敗、インデックスの無効、およびこのスクリプトによるクリアにより、選択がリセットされます。
- 2 つまたは 3 つの引数を持つフォームでは大文字と小文字が区別されます。枠線が含まれています。間隔を計算してもスクリプトは一時停止しません。
- ここでは、ラベル全体を Now() に渡します。 LineTime は別のユニットを返します。プライマリディレクトリ: 。

Now() は、現在の実行のホストを提供します。これは、ログが使用する同じネイティブ クロックのミリ秒単位の整数です。これを、Environment.TickCount、Unix 時間、または独自のストップウォッチに置き換えないでください。原点は異なります。通常の .cs/.csproj プログラムでは、渡された CSharpScriptGlobals で context.Now() を呼び出します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。アクション後のメッセージを確認する - 直接スクリプト

**引数と実行の流れ：**

- 開始した内容はUseSkillまで保存されます。 endTime 省略 - 現在まで。 hidden はサーバー側テキストの例です。
- 大文字と小文字が考慮されます。メッセージは現在のステータスを証明するものではありません。 UO.Hidden() はキャラクターの状態を読み取ります。

```csharp
var started = Now();
UO.UseSkill("Hiding");
UO.Wait(500);
if (Truth(UO.InJournalBetweenTimes("hidden", started) > 0))
{
    UO.Print(UO.GetFoundedText());
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2。開始から一定間隔 - スクリプト機能

**引数と実行の流れ：**

- startTime=0 — 実行の開始。終了 — 保存された終了ラベル (ミリ秒単位)。
- 終了後の新規メッセージは含まれません。実行時前の古いレコードも間隔の外にあります。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ended = Now();
    var found = UO.InJournalBetweenTimes("notice", 0, ended);
    UO.Print("Search result: " + Convert.ToString(found));
    return null;
}
```

### 3。間隔と大文字小文字を区別しない代替手段 - スクリプト クラス

**引数と実行の流れ：**

- 最後の1 は行制限を削除し、大文字と小文字を区別します。 3 番目の引数は終了ラベルであり、遅延ではありません。
- 結果 ID: 成功の場合は 0、失敗の場合は 1 です。見つかった > 0 を確認する必要があります。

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
        var started = Now();
        UO.Wait(350);
        var found = UO.InJournalBetweenTimes("success|failed", started, Now(), -1);
        if (Truth(found > 0))
        {
            UO.Print(Convert.ToString(UO.GetFoundedTextID()));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
