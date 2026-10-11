[Українська](API-UO-ClearSystemJournal) · [Русский](RU-API-UO-ClearSystemJournal) · [English](EN-API-UO-ClearSystemJournal) · [Deutsch](DE-API-UO-ClearSystemJournal) · [Français](FR-API-UO-ClearSystemJournal) · [Italiano](IT-API-UO-ClearSystemJournal) · [Español](ES-API-UO-ClearSystemJournal) · [繁體中文](ZH-TW-API-UO-ClearSystemJournal) · [日本語](JA-API-UO-ClearSystemJournal) · [한국어](KO-API-UO-ClearSystemJournal)

# UO.ClearSystemJournal

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
void UO.ClearSystemJournal();
```

著者名 System の行を削除します。

## 引数

パラメータはありません。

## 戻り値

void - 戻り値はありません。削除された行数は返されません。ヒット カウンタと現在のスクリプト選択がリセットされます。

## 動作

- 共有バッファはすべてのスクリプトで使用できます。削除された行はもう存在しません。他のスクリプトによって以前に保存されたスナップショットは残る場合がありますが、そのインデックスは -1 になります。
- システムは作成者の名前で認識され、大文字と小文字は区別されません。これは、ClassicUO の一般的なジャーナル フィルターです。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。選択したログ領域をクリア - 直接スクリプト

**引数と実行の流れ：**

- 引数はありません。 System 行のみが削除されます。
- 最後の検索カウンタは 0 になります。 Print はクリア後に新しい行を追加できます。

```csharp
UO.ClearSystemJournal();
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
    UO.ClearSystemJournal();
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
        UO.ClearSystemJournal();
        var index = UO.LineIndex();
        UO.Print(Convert.ToString(index));
        return null;
    }
}
```
