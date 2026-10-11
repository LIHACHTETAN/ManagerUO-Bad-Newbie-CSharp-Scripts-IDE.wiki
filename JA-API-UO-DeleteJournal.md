[Українська](API-UO-DeleteJournal) · [Русский](RU-API-UO-DeleteJournal) · [English](EN-API-UO-DeleteJournal) · [Deutsch](DE-API-UO-DeleteJournal) · [Français](FR-API-UO-DeleteJournal) · [Italiano](IT-API-UO-DeleteJournal) · [Español](ES-API-UO-DeleteJournal) · [繁體中文](ZH-TW-API-UO-DeleteJournal) · [日本語](JA-API-UO-DeleteJournal) · [한국어](KO-API-UO-DeleteJournal)

# UO.DeleteJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.DeleteJournal();
void UO.DeleteJournal(object? arg0);
```

共有ローカルログから行を削除します。

## 引数

- `text` — 検索された部分文字列または | によるいくつかの代替 (例: success|failed)。各選択肢の端にあるスペースは削除され、空の選択肢はスキップされます。これは正規表現ではなくプレーンテキストです。空ではないテンプレートを使用してください。 DeleteJournal のみのオプション: 送信時に、一致する文字列は大文字と小文字を区別しない方法で削除されます。引数を指定しないと、バッファ全体が削除されます。

## 戻り値

void - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

## 動作

- 共有バッファはすべてのスクリプトで使用できます。削除された行はもう存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。
- テキスト フィルターを使用しない場合、システムを含むクラシック UO バッファー全体がクリアされます。ローカル ログ ファイルとサーバー メッセージは削除されません。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したログ領域をクリア - 直接スクリプト

**引数と実行の流れ：**

- 議論はありません。共有バッファのすべての行が削除されます。
- 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加できます。

```csharp
UO.DeleteJournal();
var count = UO.LineCount();
UO.Print("Search matches after clear: " + Convert.ToString(count));
```

### 2。待機前にクリア - スクリプト関数

**引数と実行の流れ：**

- クリアはタイムスタンプが保存される前に行われます。 1000 - ミリ秒単位の制限された待機時間。
- 通常、古いメッセージを除外するにはタイムスタンプで十分です。クリーンアップは他のスクリプトにも影響します。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteJournal();
    var started = Now();
    var found = UO.WaitJournalLine(started, "notice", 1000);
    UO.Print(Convert.ToString(found));
    return null;
}
```

### 3。 「選択したエントリをリセット」にチェックを入れる - スクリプトクラス

**引数と実行の流れ：**

- 現在のスクリプトのインデックス =-1 をクリーンアップした後、バッファーの一部のみが削除された場合でも。
- テキスト変数には以前に読み取られたコピーが保存されており、GetFoundedText はすでにクリアされています。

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
        UO.DeleteJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```

### 4。一致するテキストのみを削除 - 直接スクリプト

**引数と実行の流れ：**

- text には 2 つの部分文字列が含まれています。いずれの行も、大文字と小文字を区別せずに削除されます。残りのメッセージは残ります。
- 削除後に新しい一致するメッセージがない場合は、found=0。この実装の空のパターンはすべての文字列と一致します。

```csharp
UO.DeleteJournal("notice|warning");
var found = UO.InJournal("notice|warning", -1);
UO.Print(Convert.ToString(found));
```
