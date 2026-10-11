[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

## C# のシグネチャ

```csharp
dynamic UO.LineCount();
```

最後の検索から一致する行の数を読み取ります。

## 引数

パラメータはありません。

## 戻り値

int は、最後にチェックされた領域内の一致するレコードの数です。一致するものがない場合は 0; newestOnly=true の場合、1 以下です。これは、ログ全体の行数、1 つのメッセージ内の部分文字列の出現数、または見つかったテキストの位置ではありません。

## 動作

- 検索では、制限、時間、serial、hue、および 1 つの引数 SetJournalLine が考慮されます。直接 Journal/GetJournal はカウンターを再計算しません。掃除するとリセットされます。カウンタは現在のスクリプトのブリッジに属します。

## 単独で実行できる C# スクリプト

各サンプルは個別のファイル `.csx` として保存し、IDE で実行できます。 `UO` オブジェクトと待機関数は、現在のゲーム セッションのホストを提供します。デモの serial の名前、座標、アドレスを自分のものに置き換えます。

### 1。すべてのマッチは直接スクリプトです

**引数と実行の流れ：**

- 無制限に検索して登録してください。ライン内の鉱石の数ではなく、ラインがカウントされます。
- 結果 — 位置プラス 1;一致 - 別個の数量。

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2。最後の 10 行間の一致はスクリプトの機能です

**引数と実行の流れ：**

- 10 — チェックされる最大行数。場合が考慮されます。
- もっと古い一致がある場合でも、カウントの範囲は 0 から 10 までです。

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3。早期終了検索 - スクリプト クラス

**引数と実行の流れ：**

- serial/color=-1、time=0/0 — フィルターは無効になります。 true は、最初に一致した行で検索を停止します。
- checkedMatches は 0 または 1 と等しく、ログ全体の一致の総数を示しません。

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
